# Auswertung – 2026-12-30

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 16.12.2026 bis 28.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 121 | 119 | 94 % | +15.7 % | 81 % | 97 % | 0.79 |
| Historien-Modus | 121 | 119 | 94 % | +15.7 % | 81 % | 97 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 24 | 100 % | +27.2 % | 96 % | 100 % | 0.65 |
| gelb | 86 | 84 | 94 % | +13.6 % | 78 % | 95 % | 0.80 |
| rot | 11 | 11 | 80 % | +14.9 % | 70 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 83 | 82 | 92 % | +13.0 % | 80 % | 96 % | 0.88 |
| 20 % – 35 % | 27 | 26 | 96 % | +25.4 % | 77 % | 96 % | 0.70 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 8 | 8 | 100 % | +93.2 % | 100 % | 100 % | 0.46 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 8 | 7 | 100 % | +32.0 % | 71 % | 86 % | 0.52 |
| 2 % – 4 % | 18 | 18 | 100 % | +15.9 % | 88 % | 100 % | 0.68 |
| 4 % – 7 % | 95 | 94 | 92 % | +14.4 % | 81 % | 97 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 42 | 40 | 94 % | +23.8 % | 71 % | 95 % | 0.75 |
| 200 – 1.000 | 57 | 57 | 95 % | +14.2 % | 89 % | 98 % | 0.79 |
| 1.000 – 5.000 | 10 | 10 | 75 % | +8.2 % | 50 % | 90 % | 0.37 |
| 5.000 – 20.000 | 12 | 12 | 100 % | +17.6 % | 91 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3385 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 314 | 1.1 % |
| Kaufpreis unter Minimum | 6053 | 21.6 % |
| ROI unter Minimum | 2212 | 7.9 % |
| ROI über Maximum (Ausreißer) | 9137 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4116 | 14.7 % |
| zu wenig Angebot im Orderbuch | 1138 | 4.1 % |
| keine ausreichende Historie | 1128 | 4.0 % |
| Tagesvolumen unter Minimum | 293 | 1.0 % |
| Volatilität zu hoch | 145 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
