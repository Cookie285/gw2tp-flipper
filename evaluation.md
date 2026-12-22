# Auswertung – 2026-12-22

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 08.12.2026 bis 19.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 99 | 94 % | +15.6 % | 81 % | 94 % | 0.80 |
| Historien-Modus | 110 | 99 | 94 % | +15.6 % | 81 % | 94 % | 0.80 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 21 | 17 | 93 % | +20.2 % | 80 % | 100 % | 0.65 |
| gelb | 80 | 73 | 97 % | +15.2 % | 84 % | 92 % | 0.79 |
| rot | 9 | 9 | 75 % | +14.2 % | 62 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 64 | 62 | 93 % | +13.5 % | 77 % | 93 % | 0.80 |
| 20 % – 35 % | 33 | 25 | 96 % | +21.4 % | 87 % | 96 % | 0.87 |
| 35 % – 60 % | 5 | 4 | 100 % | +49.6 % | 67 % | 100 % | 0.74 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 12 | 8 | 83 % | +17.5 % | 67 % | 100 % | 0.58 |
| 4 % – 7 % | 93 | 88 | 95 % | +15.3 % | 81 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 40 | 34 | 94 % | +18.9 % | 87 % | 91 % | 0.77 |
| 200 – 1.000 | 60 | 55 | 94 % | +15.1 % | 76 % | 94 % | 0.81 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +14.6 % | 100 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.32 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3369 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 290 | 1.0 % |
| Kaufpreis unter Minimum | 6067 | 21.6 % |
| ROI unter Minimum | 2224 | 7.9 % |
| ROI über Maximum (Ausreißer) | 9091 | 32.4 % |
| zu wenig Nachfrage im Orderbuch | 4176 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1108 | 4.0 % |
| keine ausreichende Historie | 1143 | 4.1 % |
| Tagesvolumen unter Minimum | 298 | 1.1 % |
| Volatilität zu hoch | 152 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 110 | 0.4 % |
