# firmware/oled_hud

Firmware für den XIAO (Phase 0: ESP32-C6, später ESP32-S3 Sense).

Geplant:
- WLAN verbinden (Zugangsdaten in `secrets.h`, nicht im Repo)
- HTTP-Endpunkt `POST /text` nimmt einen Text entgegen
- Text gespiegelt auf dem 0,96" OLED (SSD1306) anzeigen, damit er über den Strahlteiler richtig herum erscheint

Verkabelung OLED → XIAO:

| OLED | XIAO |
|---|---|
| GND | GND |
| VCC | 3V3 |
| SCL | D5 |
| SDA | D4 |
