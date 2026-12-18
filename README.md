# LSR-Glasses

Selbstgebaute Smart Glasses mit Kamera und kleinem HUD-Display im Brillenglas.
Ziel: Personen im Blickfeld erkennen und passende Infos direkt ins Sichtfeld einblenden.

> Status: frühe Prototyp-Phase (Tischaufbau). Noch nichts davon ist tragbar.

## Idee

Die Brille selbst bleibt „dumm“: Sie nimmt Bilder auf und zeigt Text an.
Die eigentliche Erkennung läuft auf einem Laptop (später Handy), weil ein Mikrocontroller
dafür zu schwach ist.

```
Kamera (Brille) ──WLAN──▶ Laptop: Gesichtserkennung ──WLAN──▶ OLED-HUD (Brille)
```

## Hardware (geplant)

| Teil | Zweck |
|---|---|
| Seeed XIAO ESP32-S3 Sense | Kamera + WLAN + Akku-Laden |
| 0,96" OLED (SSD1306, I²C) | Display fürs HUD |
| Linsen f ≈ 45 mm + Strahlteiler-Folie auf Plexiglas | Bild des OLEDs ins Sichtfeld spiegeln |
| LiPo 3,7 V, 500 mAh | Stromversorgung |

Für den ersten Aufbau (Phase 0) nutzen wir einen XIAO ESP32-C6 ohne Kamera und die Laptop-Webcam.

## Phasen

- [ ] **Phase 0** – Tisch-Prototyp: Webcam → Erkennung am Laptop → Name auf dem OLED
- [ ] **Phase 1** – Optik-Prüfstand: Linse + Strahlteiler, Abstand und Schärfe einstellen
- [ ] **Phase 2** – Kamera an der Brille (XIAO S3 Sense), Akku-Betrieb
- [ ] **Phase 3** – Gehäuse / Gestell (3D-Druck)

## Ordner

```
firmware/    Code für den Mikrocontroller (Arduino / ESP32)
software/    Erkennung auf dem Laptop (Python)
hardware/    Verkabelung, Stückliste, CAD
docs/        Doku
```

## Datenschutz

Gesichtserkennung von anderen Menschen ist heikel (DSGVO). Im Repo landen deshalb **keine**
Fotos, Gesichtsdaten oder Namen echter Personen. Die bleiben lokal im Ordner `data/`,
der per `.gitignore` ausgeschlossen ist. Erkannt werden sollen nur Leute, die zugestimmt haben.

## Team

Lenni & Max
