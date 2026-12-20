# Auswertung – 2026-12-20

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 06.12.2026 bis 18.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 120 | 108 | 97 % | +15.3 % | 81 % | 92 % | 0.79 |
| Historien-Modus | 120 | 108 | 97 % | +15.3 % | 81 % | 92 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 26 | 22 | 95 % | +20.3 % | 80 % | 100 % | 0.65 |
| gelb | 87 | 79 | 99 % | +15.0 % | 83 % | 90 % | 0.79 |
| rot | 7 | 7 | 83 % | +14.2 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 69 | 66 | 98 % | +13.5 % | 81 % | 91 % | 0.80 |
| 20 % – 35 % | 36 | 28 | 92 % | +21.1 % | 85 % | 96 % | 0.84 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 15 | 11 | 88 % | +15.9 % | 62 % | 100 % | 0.39 |
| 4 % – 7 % | 100 | 94 | 98 % | +15.2 % | 82 % | 91 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 45 | 39 | 97 % | +19.3 % | 91 % | 92 % | 0.75 |
| 200 – 1.000 | 68 | 62 | 96 % | +14.6 % | 73 % | 92 % | 0.74 |
| 1.000 – 5.000 | 5 | 5 | 100 % | +14.6 % | 100 % | 100 % | 1.28 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +22.5 % | 100 % | 100 % | 0.96 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3366 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 271 | 1.0 % |
| Kaufpreis unter Minimum | 6073 | 21.7 % |
| ROI unter Minimum | 2244 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9042 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4222 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1112 | 4.0 % |
| keine ausreichende Historie | 1134 | 4.0 % |
| Tagesvolumen unter Minimum | 297 | 1.1 % |
| Volatilität zu hoch | 171 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 97 | 0.3 % |
