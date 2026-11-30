# modem_wifi_tls_mqtt_project

ESP32-C6/Zephyr test- og udviklingsapplikation for UCL IoT-projektet. Applikationen kan køre over Wi-Fi eller cellular/modem (Stamp CatM over PPP), læser Modbus RTU-data, synkroniserer tid via SNTP, forbinder til MQTT-broker over TLS og publicerer Sparkplug B JSON-beskeder.

> **Scope**: Dette README beskriver *current behavior på `main`*. Det er en test-/udviklingsapp og ikke fuld Project A acceptance. Verifikationsstatus er historiske testobservationer og skal læses med forbehold.

## Indholdsfortegnelse

- [1. Formål og current behavior](#1-formål-og-current-behavior)
- [2. Arkitektur og dataflow](#2-arkitektur-og-dataflow)
- [3. Sparkplug B, MQTT og payloadformat](#3-sparkplug-b-mqtt-og-payloadformat)
- [4. Hardware og forbindelser](#4-hardware-og-forbindelser)
- [5. Filoversigt](#5-filoversigt)
- [6. Konfiguration](#6-konfiguration)
- [7. Build, flash og monitor](#7-build-flash-og-monitor)
- [8. Forventede logs og verifikation](#8-forventede-logs-og-verifikation)
- [9. Fejlsøgning](#9-fejlsøgning)
- [10. Sikkerhed](#10-sikkerhed)
- [11. Kendte begrænsninger og åbne punkter](#11-kendte-begrænsninger-og-åbne-punkter)

## 1. Formål og current behavior

Applikationen demonstrerer fælles højere-lagsfunktionalitet på tværs af netværkstyper:

- **Netværk**: Wi-Fi station eller cellular/modem via PPP.
- **Tid**: SNTP synkroniserer realtidsur før TLS.
- **TLS**: MQTT over TLS mod broker-IP på TCP 8883 med CA fra `src/tls_credentials.h`, IP-SAN/hostname sat til broker-IP og ingen IP-as-SNI. `prj.conf` aktiverer MbedTLS/TLS 1.3-relaterede ciphers/key exchange options.
- **MQTT**: MQTT 3.1.1 CONNECT/CONNACK. Brugernavn/password kan konfigureres via `CONFIG_MQTT_USERNAME`/`CONFIG_MQTT_PASSWORD`.
- **Sparkplug B JSON**: NBIRTH ved etableret MQTT-session, NDEATH som MQTT Last Will, NDATA for Modbus-samples.
- **Modbus RTU**: client læser holding registers 0 og 1 fra slave-ID 1 hvert 5. sekund.
- **Batching**: samples buffres og publiceres som batch hvert 30. sekund. Hver sample sendes som en separat NDATA-besked (ældste først); ved fuld batch publiceres med det samme. Ved publish-fejl droppes resten af den aktuelle batch.

## 2. Arkitektur og dataflow

### 2.1 Overordnet flow

```text
Boot
  -> Modbus init
  -> TLS credentials init
  -> Network start (Wi-Fi eller cellular/PPP)
  -> Vent på IPv4
  -> Netværks-precheck (cellular: TCP precheck; Wi-Fi: ingen precheck)
  -> SNTP synkronisering
  -> MQTT/TLS establish + NDEATH Last Will
  -> NBIRTH publish
  -> Start sample batch
  -> Loop:
       - mqtt_transport_process() hvis connected
       - hvis disconnected: vent, kræv IPv4 og evt. SNTP, re-establish
       - hvert 5000 ms: Modbus sample -> batch buffer
       - ved fuld batch eller batch-deadline: publish buffered samples som NDATA
```

### 2.2 Wi-Fi variant

- Konfiguration: `wifi.conf` + `wifi-local.conf` + `mqtt-login-local.conf`.
- Overlays: `modbus-uart0.overlay` + `usb.overlay`.
- Forbinder til konfigureret SSID/PSK, får DHCP IPv4, og kører derefter fælles SNTP/TLS/MQTT/Modbus-flow.

### 2.3 Cellular/modem variant

- Konfiguration: `cellular.conf` + `cellular-local.conf` + `mqtt-login-local.conf`.
- Overlays: `modem-uart1.overlay` + `modbus-uart0.overlay` + `usb.overlay`.
- Ved opstart lukkes evt. gammel CMUX-session og modem resettes med `AT+CFUN=1,1` før normal init.
- PPP bringes op; DNS fra PPP bruges til navneopslag; SNTP/TLS/MQTT/Modbus deler samme applikationslogik som Wi-Fi.
- Modem-precheck laver plain TCP-forbindelse til broker før TLS/MQTT.

### 2.4 Vigtige runtime-regler

- **Certifikatdatoer**: `cellular.conf` aktiverer `CONFIG_MBEDTLS_HAVE_TIME_DATE=y`. Hvis uret ikke er sat, må TLS ikke starte.
- **SNTP**: server styres af `CONFIG_MQTT_SNTP_SERVER` (default `pool.ntp.org`). Fejl logges med DNS-serverinformation.
- **MQTT reconnect**: ved disconnect forsøger main-loop at genetablere forbindelse; før reconnect ventes på IPv4 og evt. SNTP.
- **Modbus-fejl**: læsefejl logges og sample springes over; batch-deadline sikrer at en batch med fejlet read stadig kan publiceres til tiden.
- **Batch-fejl**: ved publish-fejl logges fejl, og resten af den aktuelle batch droppes. Ny session starter ny tom batch.

## 3. Sparkplug B, MQTT og payloadformat

### 3.1 Identitet og topics

Koden bruger:

- Group ID: `GR4`
- Edge Node ID: `CONFIG_MQTT_CLIENT_ID`

| Type | Topic | QoS | Tidspunkt |
|---|---|---:|---|
| NBIRTH | `spBv1.0/GR4/NBIRTH/<edge_node_id>` | 0 | Efter MQTT CONNACK |
| NDATA | `spBv1.0/GR4/NDATA/<edge_node_id>` | 0 | Ved batch-publish af Modbus-samples |
| NDEATH | `spBv1.0/GR4/NDEATH/<edge_node_id>` | 1 | MQTT Last Will ved connect |

### 3.2 Sekvens og bdSeq

- `bdSeq` starter som `-1` og incrementeres ved hver ny MQTT-session-etablering.
- NBIRTH sender `seq=0` og inkluderer `bdSeq` i payload.
- Efter vellykket NBIRTH sættes næste NDATA-seq til `1`.
- `seq` incrementeres efter hver vellykket NDATA-publish og wrap'er `0..255`.

### 3.3 NBIRTH payload (eksempelstruktur)

```json
{
  "timestamp": 1710000000000,
  "device_id": "esp32c6-node01",
  "seq": 0,
  "bdSeq": 3,
  "metrics": [
    {"name": "bdSeq", "value": 3},
    {"name": "node_state", "value": "ONLINE"}
  ]
}
```

### 3.4 NDATA payload (current behavior)

Samples buffres, men publiceres som **separate NDATA-beskeder**. Payload-timestamp er publish-tid; hver metric har sin egen sample-timestamp.

```json
{
  "timestamp": 1710000030000,
  "device_id": "esp32c6-node01",
  "seq": 7,
  "metrics": [
    {"name": "adc_millivolts", "timestamp": 1710000025000, "value": 3150},
    {"name": "uptime_seconds", "timestamp": 1710000025000, "value": 120}
  ]
}
```

Felter:

- `timestamp`: payload publish-tid i Unix ms.
- `device_id`: `CONFIG_MQTT_CLIENT_ID`.
- `seq`: Sparkplug sequence.
- `metrics[].timestamp`: sample-tid for den målte værdi.
- `adc_millivolts`: Modbus holding register 0.
- `uptime_seconds`: Modbus holding register 1.

### 3.5 NDEATH payload

NDEATH konfigureres som MQTT Last Will (QoS 1) og indeholder timestamp, device_id og bdSeq.

## 4. Hardware og forbindelser

### 4.1 Board og konsol

- **Board**: ESP32-C6 DevKitC, target `esp32c6_devkitc/esp32c6/hpcore`.
- **Flash**: 4 MB (`-S espressif-flash-4M`).
- **Konsol**: USB Serial/JTAG (`usb.overlay` sætter `zephyr,console` og `zephyr,shell-uart` til `usb_serial`).
- **Typisk device**: `/dev/serial/by-id/usb-Espressif*` eller `/dev/ttyACM0`.

### 4.2 Modbus RTU (begge varianter)

Defineret i `modbus-uart0.overlay`:

| Signal | ESP32-C6 GPIO | Note |
|---|---:|---|
| UART0 TX | GPIO22 | Modbus RTU TX |
| UART0 RX | GPIO23 | Modbus RTU RX, pull-up |

- Baud: 9600, 8N1.
- HW-519 auto-direction antages; ingen DE-pin styres.
- Slave ID: `1`.
- Holding registers: `0` = `adc_millivolts`, `1` = `uptime_seconds`.
- Læse-timeout: 500000 µs.

### 4.3 Cellular/modem

Defineret i `modem-uart1.overlay`:

| Signal | ESP32-C6 GPIO | Note |
|---|---:|---|
| UART1 TX | GPIO18 | Til modem RX |
| UART1 RX | GPIO19 | Fra modem TX |

- Modem: `simcom,sim7080` compatible (Stamp CatM).
- APN: `onomondo` (`cellular.conf`).
- PWRKEY er ikke eksponeret på header; overlay indeholder påkrævet dummy `mdm-power-gpios`.
- GPIO16/17 undgås, da de deler net med CP2102N på DevKitC.

## 5. Filoversigt

### 5.1 Vigtige filer

| Fil/sti | Formål |
|---|---|
| `src/main.c` | Applikationsflow: init, SNTP, Sparkplug NBIRTH/NDATA/NDEATH, Modbus sampling, batch publish, reconnect. |
| `src/network.h` | Fælles netværksinterface. |
| `src/network_wifi.c` | Wi-Fi STA connect, IPv4 wait, status. |
| `src/network_modem.c` | Modem reset/CMUX cleanup, PPP bring-up, registration/signal/logging, TCP precheck. |
| `src/mqtt_transport.c/.h` | TLS cred registration, MQTT client, login, Last Will, publish, process/poll. |
| `src/modbus_reader.c/.h` | Modbus RTU client init og læsning af holding registers. |
| `src/tls_credentials.h` | CA-certifikat brugt til TLS. |
| `prj.conf` | Fælles Kconfig: netværk, Modbus, MQTT/TLS, SNTP, MbedTLS, logging. |
| `Kconfig` | App-specifikke Kconfig-symboler inkl. MQTT login. |
| `wifi.conf` | Wi-Fi-specifik Kconfig. |
| `wifi-local.conf.example` | Eksempel på lokal Wi-Fi/MQTT-konfiguration. |
| `cellular.conf` | Cellular/modem-specifik Kconfig. |
| `cellular-local.conf` | Broker/client for modem-build (ingen Wi-Fi credentials). |
| `mqtt-login-local.conf` | MQTT username/password for build (behandl som følsom lokal konfiguration). |
| `modbus-uart0.overlay` | UART0/Modbus RTU overlay. |
| `modem-uart1.overlay` | UART1/modem overlay. |
| `usb.overlay` | USB Serial/JTAG console overlay. |
| `run-build.sh` | Build-script for `wifi` eller `modem`. |
| `run-flash.sh` | Flash-script for valgt variant. |
| `run-monitor.sh` | Serial monitor for valgt variant. |

### 5.2 Git-hygiejne

- **Committet**: kildekode, fælles conf, overlays, scripts, README, example/conf-skabeloner.
- **Gitignored**: `build*/`, `wifi-local.conf`, lokale pass-/credential-filer efter ignore-regler, genererede artefakter.
- **Bemærk**: `mqtt-login-local.conf` og `cellular-local.conf` findes i arbejdstræet og kan være committet i denne repo-status. Del ikke credentials videre, og fjern/roter dem hvis de ikke må være i git.

## 6. Konfiguration

### 6.1 App-Kconfig (`Kconfig`)

| Symbol | Default | Beskrivelse |
|---|---:|---|
| `CONFIG_WIFI_SAMPLE_SSID` | `CHANGE_ME_WIFI_SSID` | Wi-Fi SSID. |
| `CONFIG_WIFI_SAMPLE_PSK` | `CHANGE_ME_WIFI_PSK` | Wi-Fi PSK. |
| `CONFIG_MQTT_BROKER_ADDRESS` | `CHANGE_ME_BROKER_IP` | Broker IPv4-adresse. Bruges af `inet_pton`; skal være IPv4. |
| `CONFIG_MQTT_CLIENT_ID` | `esp32c6-node01` | MQTT client ID og Sparkplug edge node ID. |
| `CONFIG_MQTT_USERNAME` | tom | MQTT brugernavn. Tom = intet login. |
| `CONFIG_MQTT_PASSWORD` | tom | MQTT password. Kræver brugernavn. |
| `CONFIG_MQTT_SNTP_SERVER` | `pool.ntp.org` | SNTP-server før TLS. |
| `CONFIG_NETWORK_CELLULAR` | `n` | Vælg cellular/modem i stedet for Wi-Fi. |
| `CONFIG_NETWORK_IPV4_TIMEOUT_SECONDS` | `30` | Timeout for IPv4-vent. Cellular.conf sætter 180. |

### 6.2 Lokal Wi-Fi konfiguration

Opret `wifi-local.conf` ud fra `wifi-local.conf.example` og udfyld lokale værdier:

```conf
CONFIG_WIFI_SAMPLE_SSID="..."
CONFIG_WIFI_SAMPLE_PSK="..."
CONFIG_MQTT_BROKER_ADDRESS="..."
CONFIG_MQTT_CLIENT_ID="..."
```

`wifi-local.conf` er gitignored og må ikke committes.

### 6.3 MQTT login

`run-build.sh` inkluderer `mqtt-login-local.conf` for både Wi-Fi og modem-build. Filen skal definere:

```conf
CONFIG_MQTT_USERNAME="..."
CONFIG_MQTT_PASSWORD="..."
```

Behandl filen som hemmelig. Hvis et password er blevet delt/committet utilsigtet, skal det roteres.

### 6.4 Cellular konfiguration

- `cellular.conf` indeholder netværks-/modem-indstillinger (PPP, DNS, SNTP/tidskontrol, APN, CMUX-buffer, AT shell).
- `cellular-local.conf` indeholder broker/client uden Wi-Fi credentials.
- Tjek APN, SIM-status og broker-adresse før test.

### 6.5 Certifikater

- `src/tls_credentials.h` indeholder CA-certifikat, som firmwaren registrerer som TLS CA.
- Brokerens servercertifikat skal være signeret af denne CA og have korrekt IP-SAN for `CONFIG_MQTT_BROKER_ADDRESS`.
- `server-cert.conf` er en OpenSSL-konfigurationsskabelon; hold den konsistent med den broker/IP der faktisk bruges.

## 7. Build, flash og monitor

### 7.1 Forudsætninger

- Zephyr workspace med west, Python venv, CMake, Ninja, Espressif toolchain/hal blobs.
- Bruger i `dialout`/`plugdev` (Linux) og USB-datakabel.
- ESP32-C6 DevKitC tilsluttet via USB Serial/JTAG.

### 7.2 Anbefalet: projekt-scripts

Scripts ligger i `modem_wifi_tls_mqtt_project/`:

```bash
cd modem_wifi_tls_mqtt_project
./run-build.sh wifi      # eller modem
./run-flash.sh wifi      # flasher build-wifi/build-cellular
./run-monitor.sh wifi    # serial monitor, Ctrl+] for at afslutte
```

**Vigtigt om scripts**: `run-build.sh`, `run-flash.sh` og `run-monitor.sh` har hardcodede stier:

- `ZEPHYR_WS="$HOME/Work/zephyrproject"`
- `source "$HOME/.venvs/zephyr-4.4.0/bin/activate"`

Tilpas dem hvis dit Zephyr workspace/venv ligger andetsteds.

### 7.3 Manuel build (eksempel)

Kør fra dit Zephyr workspace med aktiveret venv:

```bash
west build -p always -b esp32c6_devkitc/esp32c6/hpcore -S espressif-flash-4M \
  -d /path/to/repo/modem_wifi_tls_mqtt_project/build-wifi \
  /path/to/repo/modem_wifi_tls_mqtt_project -- \
  -DEXTRA_CONF_FILE="/path/to/repo/modem_wifi_tls_mqtt_project/wifi.conf;/path/to/repo/modem_wifi_tls_mqtt_project/wifi-local.conf;/path/to/repo/modem_wifi_tls_mqtt_project/mqtt-login-local.conf" \
  -DEXTRA_DTC_OVERLAY_FILE="/path/to/repo/modem_wifi_tls_mqtt_project/modbus-uart0.overlay;/path/to/repo/modem_wifi_tls_mqtt_project/usb.overlay"
```

Cellular build bruger tilsvarende:

- Build dir: `build-cellular`
- `EXTRA_CONF_FILE`: `cellular.conf;cellular-local.conf;mqtt-login-local.conf`
- `EXTRA_DTC_OVERLAY_FILE`: `modem-uart1.overlay;modbus-uart0.overlay;usb.overlay`

### 7.4 Flash og monitor manuelt

```bash
west flash -d build-wifi --esp-baud-rate 460800 --esp-device /dev/ttyACM0
```

Monitor kan køres via projektets `run-monitor.sh` eller tilsvarende `idf_monitor.py` invocation.

## 8. Forventede logs og verifikation

### 8.1 Forventede logpunkter

Ved normalt forløb bør loggen vise milepæle som:

- `Modbus RTU client ready; sample interval 5000 ms, batch interval 30000 ms`
- Wi-Fi connected / IPv4 modtaget eller modem PPP/IP assigned
- `Realtime clock synchronized before TLS`
- `MQTT CONNACK accepted`
- `Publishing Sparkplug B NBIRTH ...`
- `Modbus sample 1/6: adc = ... mV, uptime = ... s`
- `Publishing to spBv1.0/GR4/NDATA/<client> ...`
- `Batch published: ... of ... samples`

### 8.2 Historisk verifikationsstatus (genbrugt/tilpasset)

> Observationer nedenfor er historiske testresultater fra tidligere dokumentation/kørsler. De er ikke fuld Project A acceptance og kan afhænge af netværk, SIM, broker, hardware og miljø. Nogle detaljer (topic-navne/intervaller) kan afvige fra nuværende main, hvor batch/interval er ændret.

| Dato | Observation | Forbehold |
|---|---|---|
| 2026-10-27 | Wi-Fi: Modbus/UART0 + USB Serial/JTAG build/flash på ESP32-C6FH4; læste Modbus-registre og publicerede Modbus-baserede payloads; subscriber modtog værdier. | Syntetisk testdatavej; ikke fuld acceptance. |
| 2026-10-27 | Cellular: PPP/IP, TCP til broker, SNTP, TLS, MQTT CONNACK og Modbus/MQTT publish observeret. | Én integreret testkørsel; keepalive/reconnect og længere stabilitet ikke testet. |
| 2026-10-28 | Begge varianter bygget med `run-build.sh`; genereret `.config` identisk før/efter script/CMake-justering i den test. | Runtime ikke kørt efter denne ændring. |

### 8.3 Hvad der bør verificeres manuelt efter ændringer

- MQTT payload modtages på broker/subscriber i aktuelt miljø.
- NBIRTH/NDATA/NDEATH topics og payloadfelter matcher forventet consumer.
- Batch-timing: 5 s samples, 30 s batch-deadline, fuld batch publish.
- Keepalive/PINGREQ/PINGRESP og reconnect ved netværksafbrydelse.
- Cellular stabilitet over længere tid og efter flere boots/strømcykler.
- Certifikatdato-afvisning ved forkert/usat ur og ved udløbet certifikat.

## 9. Fejlsøgning

| Symptom | Mulig årsag | Handling |
|---|---|---|
| `run-build.sh` stopper med manglende conf | Lokal conf-fil mangler | Opret `wifi-local.conf` eller tjek `cellular-local.conf` og `mqtt-login-local.conf`. |
| Build finder ikke Zephyr/west | Forkert venv/workspace | Aktivér korrekt venv; tjek hardcodede paths i scripts. |
| Ingen serial output | Forkert port/kabel/reset | Brug USB Serial/JTAG-datakabel; tjek `/dev/ttyACM0`; tryk RST/EN; undgå DTR/RTS-toggle. |
| SNTP fejler | DNS/netværk/ur-server | Tjek DNS-server logs, netværksforbindelse, `CONFIG_MQTT_SNTP_SERVER`. |
| TLS fejler med cert verify | Forkert CA, forkert IP-SAN, ur ikke sat | Tjek `tls_credentials.h`, broker cert SAN, SNTP sync, cert-datoer. |
| MQTT CONNACK timeout/fejl | Broker utilgængelig, login forkert, TLS/socket problem | Tjek broker IP/port 8883, credentials, TCP reachability, logs. |
| Modem registration 0/not searching | SIM/antenne/netværk/APN/modem-state | Tjek AT `CPIN?`, `CSQ`, `CEREG?`, `COPS?`; verificér APN/SIM/antenne. |
| CMUX buffer/DLCI overrun | For små CMUX-buffere under TLS bursts | Justér `CONFIG_MODEM_CMUX_WORK_BUFFER_SIZE_EXTRA` forsigtigt og retest. |
| Modbus timeout | RS485 wiring, slave svarer ikke, forkert UART/pins/baud | Tjek GPIO22/23, 9600 8N1, slave ID 1, transceiver/auto-direction, slave-strøm. |
| Batch published med færre samples | Publish-fejl eller read-fejl i batchvindue | Tjek MQTT connection/logs; se om enkelte Modbus reads fejlede. |

## 10. Sikkerhed

- **Ingen secrets i git**: SSID, PSK, MQTT-passwords, private keys, tokens må ikke committes.
- **Lokal konfiguration**: `wifi-local.conf` er gitignored. MQTT-login og andre credentials bør også holdes lokale/hemmelige.
- **Roter credentials**: hvis credentials har været eksponeret i chat, logs, screenshots eller repo, skal de roteres.
- **Certifikater**: Public CA kan være i repo/firmware hvis bevidst. Private server-/CA-nøgler må ikke kopieres ind i repoet.
- **Logging**: undgå at tilføje credential-logging; vær opmærksom på at miljødetaljer kan fremgå af logs.

## 11. Kendte begrænsninger og åbne punkter

- **Batch-adfærd**: samples tages hvert 5 s og batches over 30 s; hver sample sendes som separat NDATA ved batch-publish. En publish-fejl dropper resten af batchen.
- **QoS 0 NDATA/NBIRTH**: lokal accept betyder ikke nødvendigvis end-to-end broker-levering; verificér med subscriber.
- **Keepalive/reconnect**: implementeret, men PINGREQ/PINGRESP/reconnect er ikke fuldt dokumenteret som end-to-end observeret i alle scenarier.
- **Modem DNS/SNTP timing**: navneopslag over PPP kan være langsomme i nogle kørsler.
- **Certifikatdato-kontrol**: historisk testet med usat ur i cellular-sammenhæng; ikke fuldt dækket for alle scenarier/certifikattilfælde.
- **Modem robusthed**: opstartsoprydning/CMUX-reset er set i begrænsede testkørsler; længere stabilitetstest mangler.
- **Modbus/RS485**: afhængig af korrekt wiring/transceiver; HW-519 auto-direction kan være fejlkilde ved RX-problemer.
- **Script-stier**: run-scripts indeholder hardcodede lokale paths og skal tilpasses andre udviklingsmaskiner.

---

For repo-overblik se [`../README.md`](../README.md). For historisk git-workflownote se [`../docs/git-workflow.md`](../docs/git-workflow.md).
