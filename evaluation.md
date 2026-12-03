# Auswertung – 2026-12-03

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 19.11.2026 bis 01.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 112 | 112 | 97 % | +16.4 % | 81 % | 89 % | 0.75 |
| Historien-Modus | 112 | 112 | 97 % | +16.4 % | 81 % | 89 % | 0.75 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 24 | 96 % | +19.2 % | 88 % | 83 % | 0.55 |
| gelb | 73 | 73 | 97 % | +15.4 % | 79 % | 92 % | 0.77 |
| rot | 15 | 15 | 100 % | +22.5 % | 79 % | 87 % | 0.68 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 75 | 75 | 97 % | +15.1 % | 86 % | 91 % | 0.81 |
| 20 % – 35 % | 24 | 24 | 95 % | +21.2 % | 59 % | 96 % | 0.65 |
| 35 % – 60 % | 6 | 6 | 100 % | +38.9 % | 100 % | 83 % | 0.72 |
| 60 % – 100 % | 2 | 2 | 100 % | +71.0 % | 100 % | 100 % | 0.13 |
| ≥ 100 % | 5 | 5 | 100 % | +159.2 % | 80 % | 40 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 4 | 4 | 100 % | +58.4 % | 100 % | 50 % | 0.13 |
| 2 % – 4 % | 19 | 19 | 95 % | +15.2 % | 95 % | 79 % | 0.58 |
| 4 % – 7 % | 89 | 89 | 98 % | +16.7 % | 77 % | 93 % | 0.77 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 72 | 72 | 99 % | +17.8 % | 90 % | 86 % | 0.68 |
| 200 – 1.000 | 25 | 25 | 95 % | +13.3 % | 68 % | 96 % | 0.78 |
| 1.000 – 5.000 | 12 | 12 | 90 % | +8.8 % | 50 % | 92 % | 0.72 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3320 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 259 | 0.9 % |
| Kaufpreis unter Minimum | 6113 | 21.8 % |
| ROI unter Minimum | 2187 | 7.8 % |
| ROI über Maximum (Ausreißer) | 6305 | 22.5 % |
| zu wenig Nachfrage im Orderbuch | 5906 | 21.1 % |
| zu wenig Angebot im Orderbuch | 1667 | 6.0 % |
| keine ausreichende Historie | 1591 | 5.7 % |
| Tagesvolumen unter Minimum | 406 | 1.4 % |
| Volatilität zu hoch | 147 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
