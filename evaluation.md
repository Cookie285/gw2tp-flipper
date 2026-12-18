# Auswertung – 2026-12-18

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 04.12.2026 bis 15.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 116 | 105 | 98 % | +15.9 % | 81 % | 94 % | 0.81 |
| Historien-Modus | 116 | 105 | 98 % | +15.9 % | 81 % | 94 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 28 | 24 | 95 % | +19.8 % | 80 % | 100 % | 0.74 |
| gelb | 86 | 79 | 99 % | +15.0 % | 81 % | 92 % | 0.83 |
| rot | 2 | 2 | 100 % | +15.1 % | 100 % | 100 % | 0.83 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 63 | 60 | 100 % | +13.6 % | 80 % | 93 % | 0.80 |
| 20 % – 35 % | 40 | 33 | 94 % | +20.8 % | 84 % | 97 % | 0.86 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 5 | 5 | 100 % | +84.3 % | 100 % | 80 % | 0.50 |
| ≥ 100 % | 1 | 1 | 100 % | +127.9 % | 100 % | 100 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 19 | 15 | 91 % | +17.0 % | 73 % | 100 % | 0.39 |
| 4 % – 7 % | 95 | 89 | 99 % | +15.4 % | 81 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 39 | 34 | 97 % | +19.3 % | 97 % | 94 % | 0.75 |
| 200 – 1.000 | 67 | 61 | 98 % | +15.1 % | 74 % | 93 % | 0.82 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3363 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 273 | 1.0 % |
| Kaufpreis unter Minimum | 6074 | 21.7 % |
| ROI unter Minimum | 2242 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9024 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4267 | 15.2 % |
| zu wenig Angebot im Orderbuch | 1090 | 3.9 % |
| keine ausreichende Historie | 1125 | 4.0 % |
| Tagesvolumen unter Minimum | 292 | 1.0 % |
| Volatilität zu hoch | 175 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 103 | 0.4 % |
