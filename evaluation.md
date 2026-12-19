# Auswertung – 2026-12-19

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 05.12.2026 bis 16.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 101 | 98 % | +15.4 % | 80 % | 94 % | 0.81 |
| Historien-Modus | 113 | 101 | 98 % | +15.4 % | 80 % | 94 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 25 | 21 | 94 % | +20.2 % | 76 % | 100 % | 0.74 |
| gelb | 84 | 76 | 99 % | +15.0 % | 81 % | 92 % | 0.82 |
| rot | 4 | 4 | 100 % | +15.1 % | 67 % | 100 % | 1.14 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 62 | 59 | 100 % | +13.5 % | 80 % | 93 % | 0.81 |
| 20 % – 35 % | 39 | 31 | 93 % | +21.4 % | 83 % | 97 % | 0.86 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 5 | 5 | 100 % | +88.8 % | 100 % | 80 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 1 | 100 % | +94.2 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 16 | 12 | 88 % | +15.9 % | 62 % | 100 % | 0.26 |
| 4 % – 7 % | 94 | 88 | 99 % | +15.4 % | 81 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 37 | 31 | 96 % | +19.8 % | 96 % | 93 % | 0.80 |
| 200 – 1.000 | 66 | 60 | 98 % | +15.2 % | 74 % | 93 % | 0.81 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3368 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 283 | 1.0 % |
| Kaufpreis unter Minimum | 6063 | 21.6 % |
| ROI unter Minimum | 2244 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9043 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4201 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1112 | 4.0 % |
| keine ausreichende Historie | 1141 | 4.1 % |
| Tagesvolumen unter Minimum | 300 | 1.1 % |
| Volatilität zu hoch | 173 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 101 | 0.4 % |
