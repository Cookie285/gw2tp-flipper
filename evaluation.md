# Auswertung – 2026-12-25

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 11.12.2026 bis 23.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 120 | 115 | 95 % | +15.6 % | 81 % | 94 % | 0.83 |
| Historien-Modus | 120 | 115 | 95 % | +15.6 % | 81 % | 94 % | 0.83 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 16 | 14 | 100 % | +24.7 % | 92 % | 100 % | 0.92 |
| gelb | 93 | 90 | 96 % | +15.2 % | 81 % | 92 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 79 | 78 | 93 % | +13.3 % | 77 % | 95 % | 0.86 |
| 20 % – 35 % | 30 | 26 | 100 % | +23.1 % | 83 % | 92 % | 0.84 |
| 35 % – 60 % | 2 | 2 | 100 % | +66.9 % | 100 % | 100 % | 0.50 |
| 60 % – 100 % | 9 | 9 | 100 % | +92.8 % | 100 % | 89 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 12 | 10 | 100 % | +14.9 % | 71 % | 100 % | 0.89 |
| 4 % – 7 % | 102 | 100 | 95 % | +15.3 % | 83 % | 94 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 44 | 41 | 97 % | +16.7 % | 76 % | 90 % | 0.75 |
| 200 – 1.000 | 59 | 57 | 94 % | +14.6 % | 85 % | 96 % | 0.83 |
| 1.000 – 5.000 | 8 | 8 | 80 % | +8.7 % | 60 % | 88 % | 0.37 |
| 5.000 – 20.000 | 9 | 9 | 100 % | +20.3 % | 89 % | 100 % | 1.15 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3360 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 275 | 1.0 % |
| Kaufpreis unter Minimum | 6096 | 21.7 % |
| ROI unter Minimum | 2159 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9125 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4195 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1128 | 4.0 % |
| keine ausreichende Historie | 1138 | 4.1 % |
| Tagesvolumen unter Minimum | 308 | 1.1 % |
| Volatilität zu hoch | 136 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 109 | 0.4 % |
