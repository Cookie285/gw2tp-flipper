# Auswertung – 2026-12-24

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 10.12.2026 bis 22.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 120 | 113 | 94 % | +15.3 % | 77 % | 93 % | 0.81 |
| Historien-Modus | 120 | 113 | 94 % | +15.3 % | 77 % | 93 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 18 | 16 | 93 % | +21.6 % | 79 % | 100 % | 0.79 |
| gelb | 92 | 87 | 96 % | +15.1 % | 78 % | 91 % | 0.78 |
| rot | 10 | 10 | 75 % | +10.2 % | 62 % | 100 % | 1.15 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 74 | 73 | 92 % | +13.3 % | 73 % | 93 % | 0.82 |
| 20 % – 35 % | 34 | 28 | 96 % | +22.4 % | 77 % | 93 % | 0.84 |
| 35 % – 60 % | 3 | 3 | 100 % | +66.9 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 9 | 9 | 100 % | +92.8 % | 100 % | 89 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 14 | 11 | 88 % | +12.5 % | 62 % | 100 % | 0.97 |
| 4 % – 7 % | 100 | 97 | 94 % | +15.3 % | 79 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 44 | 40 | 94 % | +16.5 % | 72 % | 89 % | 0.76 |
| 200 – 1.000 | 61 | 58 | 94 % | +15.1 % | 81 % | 95 % | 0.81 |
| 1.000 – 5.000 | 9 | 9 | 83 % | +9.4 % | 67 % | 89 % | 0.37 |
| 5.000 – 20.000 | 6 | 6 | 100 % | +19.0 % | 75 % | 100 % | 1.24 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3373 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 290 | 1.0 % |
| Kaufpreis unter Minimum | 6090 | 21.7 % |
| ROI unter Minimum | 2146 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9097 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4230 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1141 | 4.1 % |
| keine ausreichende Historie | 1128 | 4.0 % |
| Tagesvolumen unter Minimum | 304 | 1.1 % |
| Volatilität zu hoch | 135 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 95 | 0.3 % |
