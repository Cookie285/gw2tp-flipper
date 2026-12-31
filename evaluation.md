# Auswertung – 2026-12-31

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 17.12.2026 bis 28.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 114 | 113 | 93 % | +15.9 % | 81 % | 96 % | 0.79 |
| Historien-Modus | 114 | 113 | 93 % | +15.9 % | 81 % | 96 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 23 | 23 | 100 % | +23.8 % | 96 % | 100 % | 0.66 |
| gelb | 82 | 81 | 93 % | +13.6 % | 77 % | 95 % | 0.81 |
| rot | 9 | 9 | 75 % | +14.9 % | 75 % | 100 % | 1.05 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 78 | 77 | 91 % | +13.0 % | 80 % | 96 % | 0.88 |
| 20 % – 35 % | 26 | 26 | 96 % | +25.4 % | 77 % | 96 % | 0.70 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 7 | 7 | 100 % | +92.8 % | 100 % | 100 % | 0.52 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 6 | 100 % | +31.7 % | 67 % | 83 % | 0.60 |
| 2 % – 4 % | 18 | 18 | 100 % | +15.9 % | 88 % | 100 % | 0.68 |
| 4 % – 7 % | 90 | 89 | 92 % | +14.6 % | 81 % | 97 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 39 | 38 | 94 % | +23.8 % | 70 % | 95 % | 0.75 |
| 200 – 1.000 | 53 | 53 | 94 % | +14.2 % | 91 % | 98 % | 0.79 |
| 1.000 – 5.000 | 10 | 10 | 75 % | +8.2 % | 50 % | 90 % | 0.37 |
| 5.000 – 20.000 | 12 | 12 | 100 % | +17.6 % | 91 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3381 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 343 | 1.2 % |
| Kaufpreis unter Minimum | 6033 | 21.5 % |
| ROI unter Minimum | 2244 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9132 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4141 | 14.8 % |
| zu wenig Angebot im Orderbuch | 1127 | 4.0 % |
| keine ausreichende Historie | 1089 | 3.9 % |
| Tagesvolumen unter Minimum | 286 | 1.0 % |
| Volatilität zu hoch | 148 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
