# Auswertung – 2026-12-30

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 16.12.2026 bis 27.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 111 | 110 | 94 % | +15.7 % | 81 % | 96 % | 0.79 |
| Historien-Modus | 111 | 110 | 94 % | +15.7 % | 81 % | 96 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 21 | 21 | 100 % | +18.4 % | 95 % | 100 % | 0.66 |
| gelb | 79 | 78 | 94 % | +13.6 % | 78 % | 95 % | 0.80 |
| rot | 11 | 11 | 80 % | +14.9 % | 70 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 79 | 79 | 92 % | +13.2 % | 79 % | 96 % | 0.87 |
| 20 % – 35 % | 23 | 22 | 100 % | +24.8 % | 77 % | 95 % | 0.74 |
| 35 % – 60 % | 2 | 2 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 7 | 7 | 100 % | +93.7 % | 100 % | 100 % | 0.52 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 7 | 6 | 100 % | +62.4 % | 67 % | 83 % | 0.60 |
| 2 % – 4 % | 16 | 16 | 100 % | +15.7 % | 87 % | 100 % | 0.67 |
| 4 % – 7 % | 88 | 88 | 93 % | +14.9 % | 80 % | 97 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 35 | 34 | 97 % | +20.3 % | 70 % | 94 % | 0.77 |
| 200 – 1.000 | 54 | 54 | 94 % | +14.4 % | 89 % | 98 % | 0.79 |
| 1.000 – 5.000 | 10 | 10 | 75 % | +8.2 % | 50 % | 90 % | 0.37 |
| 5.000 – 20.000 | 12 | 12 | 100 % | +17.6 % | 91 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3391 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 320 | 1.1 % |
| Kaufpreis unter Minimum | 6058 | 21.6 % |
| ROI unter Minimum | 2220 | 7.9 % |
| ROI über Maximum (Ausreißer) | 9112 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4125 | 14.7 % |
| zu wenig Angebot im Orderbuch | 1127 | 4.0 % |
| keine ausreichende Historie | 1132 | 4.0 % |
| Tagesvolumen unter Minimum | 296 | 1.1 % |
| Volatilität zu hoch | 142 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 106 | 0.4 % |
