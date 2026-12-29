# Auswertung – 2026-12-29

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 15.12.2026 bis 26.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 108 | 94 % | +15.5 % | 81 % | 96 % | 0.79 |
| Historien-Modus | 110 | 108 | 94 % | +15.5 % | 81 % | 96 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 22 | 22 | 100 % | +23.8 % | 95 % | 100 % | 0.67 |
| gelb | 78 | 76 | 94 % | +13.6 % | 79 % | 95 % | 0.79 |
| rot | 10 | 10 | 78 % | +13.3 % | 67 % | 100 % | 1.15 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 77 | 77 | 91 % | +13.2 % | 80 % | 96 % | 0.83 |
| 20 % – 35 % | 24 | 22 | 100 % | +24.6 % | 76 % | 95 % | 0.71 |
| 35 % – 60 % | 1 | 1 | 100 % | +44.9 % | 100 % | 100 % | 3.73 |
| 60 % – 100 % | 8 | 8 | 100 % | +93.2 % | 100 % | 100 % | 0.83 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 7 | 6 | 100 % | +62.4 % | 67 % | 83 % | 0.60 |
| 2 % – 4 % | 17 | 16 | 100 % | +17.1 % | 86 % | 100 % | 0.89 |
| 4 % – 7 % | 86 | 86 | 92 % | +14.4 % | 81 % | 96 % | 0.79 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 40 | 38 | 97 % | +19.3 % | 73 % | 95 % | 0.75 |
| 200 – 1.000 | 52 | 52 | 94 % | +14.2 % | 90 % | 98 % | 0.78 |
| 1.000 – 5.000 | 8 | 8 | 71 % | +7.6 % | 43 % | 88 % | 0.37 |
| 5.000 – 20.000 | 10 | 10 | 100 % | +20.3 % | 89 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3386 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 308 | 1.1 % |
| Kaufpreis unter Minimum | 6059 | 21.6 % |
| ROI unter Minimum | 2188 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9108 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4163 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1155 | 4.1 % |
| keine ausreichende Historie | 1125 | 4.0 % |
| Tagesvolumen unter Minimum | 292 | 1.0 % |
| Volatilität zu hoch | 140 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 104 | 0.4 % |
