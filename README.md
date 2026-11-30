# Zephyr IoT-projekt

Dette repository indeholder Zephyr-baseret firmware til UCL IoT-projektet. Den aktive og primære applikation er `modem_wifi_tls_mqtt_project/`, som kører på ESP32-C6 DevKitC og understøtter Wi-Fi eller cellular/modem, TLS/MQTT, Sparkplug B JSON og Modbus RTU.

## Indhold

| Sti | Beskrivelse | Status |
|---|---|---|
| `modem_wifi_tls_mqtt_project/` | Aktiv ESP32-C6-applikation: Wi-Fi/cellular, SNTP, TLS, MQTT 3.1.1, Sparkplug B JSON, Modbus RTU, batch-publicering. | Aktiv / primær |
| `esp32c6-app/` | Tidligere/simpel ESP32-C6 Zephyr-app. Beholdes i repoet, men er ikke den aktive projekt-app. | Sekundær / historisk |
| `docs/` | Git-workflow og øvelsesnoter. | Støtte |
| `Setup-Zephyr.sh` | Script til opsætning af Zephyr-workspace/miljø. | Støtte |

## Hurtig start

1. Klargør Zephyr-miljø (Zephyr workspace, west, Python venv, ESP32 toolchain/SDK) som beskrevet i dit lokale setup og evt. `Setup-Zephyr.sh`.
2. Gå til den aktive applikation:

   ```bash
   cd modem_wifi_tls_mqtt_project
   ```

3. Læs den detaljerede handoff-dokumentation:

   - [`modem_wifi_tls_mqtt_project/README.md`](modem_wifi_tls_mqtt_project/README.md)

## Aktiv applikation: `modem_wifi_tls_mqtt_project`

Kort overblik over current behavior på `main`:

- **Board**: `esp32c6_devkitc/esp32c6/hpcore`, 4 MB flash.
- **Netværk**: Wi-Fi eller Stamp CatM/modem (PPP) vælges via conf/overlay.
- **Tid/sikkerhed**: SNTP før TLS; TLS med CA fra `src/tls_credentials.h`, IP-SAN, ingen SNI; TLS 1.3-ciphers/key exchange er aktiveret i `prj.conf`.
- **MQTT**: MQTT 3.1.1 over TLS med valgfrit brugernavn/password fra konfiguration.
- **Sparkplug B JSON**: NBIRTH ved connect, NDEATH som Last Will, NDATA for Modbus-samples.
- **Modbus RTU**: læser holding registers hvert 5. sekund; samples samles og publiceres som batch hvert 30. sekund (eller når batch er fuld), som separate NDATA-beskeder.

For build, flash, monitor, konfiguration, payloadformat, fejlsøgning og kendte begrænsninger: se [`modem_wifi_tls_mqtt_project/README.md`](modem_wifi_tls_mqtt_project/README.md).

## Branches og status

- `main` dokumenterer og indeholder current behavior.
- Udviklings-/testbranches kan indeholde eksperimenter eller funktioner, der ikke er på `main`; brug branchens egen dokumentation for den adfærd.

## Sikkerhed

- Commit ikke secrets: Wi-Fi SSID/PSK, MQTT-passwords, private keys eller andre credentials.
- `wifi-local.conf` er gitignored; brug lokal konfiguration baseret på eksempel/conf-skabeloner.
- Gennemgå lokale/committede conf-filer før deling; credentials må ikke eksponeres i logs, chats eller offentlige repos.
