# Auswertung – 2026-12-17

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 03.12.2026 bis 15.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 124 | 113 | 98 % | +16.1 % | 81 % | 95 % | 0.81 |
| Historien-Modus | 124 | 113 | 98 % | +16.1 % | 81 % | 95 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 30 | 26 | 95 % | +19.8 % | 82 % | 100 % | 0.74 |
| gelb | 92 | 85 | 99 % | +15.1 % | 81 % | 93 % | 0.84 |
| rot | 2 | 2 | 100 % | +15.1 % | 100 % | 100 % | 0.83 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 69 | 66 | 100 % | +13.7 % | 80 % | 94 % | 0.82 |
| 20 % – 35 % | 41 | 34 | 94 % | +20.7 % | 84 % | 97 % | 0.85 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 5 | 5 | 100 % | +84.3 % | 100 % | 80 % | 0.50 |
| ≥ 100 % | 2 | 2 | 100 % | +128.6 % | 100 % | 100 % | 0.76 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 20 | 16 | 92 % | +17.8 % | 75 % | 100 % | 0.51 |
| 4 % – 7 % | 102 | 96 | 99 % | +15.9 % | 82 % | 94 % | 0.84 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 44 | 39 | 97 % | +19.8 % | 97 % | 95 % | 0.78 |
| 200 – 1.000 | 70 | 64 | 98 % | +15.0 % | 73 % | 94 % | 0.82 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3375 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 272 | 1.0 % |
| Kaufpreis unter Minimum | 6067 | 21.6 % |
| ROI unter Minimum | 2231 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9032 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4247 | 15.2 % |
| zu wenig Angebot im Orderbuch | 1103 | 3.9 % |
| keine ausreichende Historie | 1145 | 4.1 % |
| Tagesvolumen unter Minimum | 285 | 1.0 % |
| Volatilität zu hoch | 174 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 98 | 0.3 % |
