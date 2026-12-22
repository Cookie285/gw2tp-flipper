# Auswertung – 2026-12-22

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 08.12.2026 bis 20.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 120 | 109 | 95 % | +15.3 % | 78 % | 93 % | 0.79 |
| Historien-Modus | 120 | 109 | 95 % | +15.3 % | 78 % | 93 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 21 | 17 | 93 % | +20.2 % | 80 % | 100 % | 0.65 |
| gelb | 88 | 81 | 97 % | +15.2 % | 79 % | 91 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 69 | 94 % | +13.3 % | 74 % | 93 % | 0.81 |
| 20 % – 35 % | 36 | 28 | 96 % | +21.6 % | 81 % | 96 % | 0.84 |
| 35 % – 60 % | 5 | 4 | 100 % | +49.6 % | 67 % | 100 % | 0.74 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 15 | 11 | 88 % | +12.5 % | 62 % | 100 % | 1.04 |
| 4 % – 7 % | 100 | 95 | 95 % | +15.3 % | 78 % | 93 % | 0.79 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 44 | 38 | 94 % | +17.8 % | 79 % | 92 % | 0.77 |
| 200 – 1.000 | 64 | 59 | 95 % | +15.2 % | 76 % | 95 % | 0.79 |
| 1.000 – 5.000 | 9 | 9 | 100 % | +11.3 % | 86 % | 89 % | 0.89 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.32 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3367 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 298 | 1.1 % |
| Kaufpreis unter Minimum | 6080 | 21.7 % |
| ROI unter Minimum | 2191 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9105 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4176 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1130 | 4.0 % |
| keine ausreichende Historie | 1116 | 4.0 % |
| Tagesvolumen unter Minimum | 308 | 1.1 % |
| Volatilität zu hoch | 154 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 104 | 0.4 % |
