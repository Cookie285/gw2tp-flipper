# Auswertung – 2026-12-01

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 17.11.2026 bis 29.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 112 | 97 % | +16.2 % | 81 % | 85 % | 0.68 |
| Historien-Modus | 113 | 112 | 97 % | +16.2 % | 81 % | 85 % | 0.68 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 23 | 23 | 96 % | +17.4 % | 83 % | 74 % | 0.35 |
| gelb | 73 | 72 | 97 % | +15.3 % | 80 % | 90 % | 0.72 |
| rot | 17 | 17 | 100 % | +19.3 % | 81 % | 76 % | 0.68 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 80 | 79 | 97 % | +14.4 % | 82 % | 86 % | 0.78 |
| 20 % – 35 % | 18 | 18 | 94 % | +22.0 % | 62 % | 94 % | 0.53 |
| 35 % – 60 % | 6 | 6 | 100 % | +36.0 % | 100 % | 67 % | 0.76 |
| 60 % – 100 % | 4 | 4 | 100 % | +71.7 % | 100 % | 100 % | 0.17 |
| ≥ 100 % | 5 | 5 | 100 % | +159.2 % | 80 % | 40 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 6 | 100 % | +13.4 % | 100 % | 50 % | 0.19 |
| 2 % – 4 % | 21 | 21 | 95 % | +14.3 % | 90 % | 71 % | 0.46 |
| 4 % – 7 % | 86 | 85 | 97 % | +17.6 % | 77 % | 91 % | 0.71 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 77 | 77 | 99 % | +17.7 % | 88 % | 83 % | 0.65 |
| 200 – 1.000 | 25 | 24 | 95 % | +13.4 % | 71 % | 88 % | 0.74 |
| 1.000 – 5.000 | 9 | 9 | 86 % | +6.1 % | 43 % | 89 % | 0.75 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3303 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 252 | 0.9 % |
| Kaufpreis unter Minimum | 6114 | 21.8 % |
| ROI unter Minimum | 2289 | 8.2 % |
| ROI über Maximum (Ausreißer) | 6302 | 22.5 % |
| zu wenig Nachfrage im Orderbuch | 5934 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1660 | 5.9 % |
| keine ausreichende Historie | 1483 | 5.3 % |
| Tagesvolumen unter Minimum | 406 | 1.4 % |
| Volatilität zu hoch | 153 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 112 | 0.4 % |
