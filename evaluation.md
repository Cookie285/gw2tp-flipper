# Auswertung – 2026-12-12

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 28.11.2026 bis 09.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 108 | 96 % | +16.6 % | 81 % | 95 % | 0.79 |
| Historien-Modus | 113 | 108 | 96 % | +16.6 % | 81 % | 95 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 36 | 34 | 97 % | +20.5 % | 88 % | 94 % | 0.66 |
| gelb | 74 | 71 | 96 % | +14.2 % | 76 % | 96 % | 0.82 |
| rot | 3 | 3 | 100 % | +15.1 % | 100 % | 100 % | 0.61 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 69 | 67 | 97 % | +13.7 % | 84 % | 97 % | 0.80 |
| 20 % – 35 % | 30 | 28 | 93 % | +20.4 % | 75 % | 100 % | 0.81 |
| 35 % – 60 % | 7 | 6 | 100 % | +39.1 % | 50 % | 100 % | 0.75 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 6 | 6 | 100 % | +144.3 % | 100 % | 50 % | 0.07 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 20 | 19 | 94 % | +18.9 % | 82 % | 100 % | 0.58 |
| 4 % – 7 % | 90 | 87 | 96 % | +15.3 % | 80 % | 95 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 45 | 43 | 95 % | +19.0 % | 95 % | 98 % | 0.74 |
| 200 – 1.000 | 53 | 50 | 98 % | +14.6 % | 76 % | 92 % | 0.82 |
| 1.000 – 5.000 | 9 | 9 | 89 % | +8.0 % | 44 % | 100 % | 0.64 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3321 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 271 | 1.0 % |
| Kaufpreis unter Minimum | 6100 | 21.8 % |
| ROI unter Minimum | 2141 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9037 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4280 | 15.3 % |
| zu wenig Angebot im Orderbuch | 1138 | 4.1 % |
| keine ausreichende Historie | 1181 | 4.2 % |
| Tagesvolumen unter Minimum | 288 | 1.0 % |
| Volatilität zu hoch | 166 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 104 | 0.4 % |
