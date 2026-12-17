# Auswertung – 2026-12-17

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 03.12.2026 bis 14.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 115 | 105 | 98 % | +16.4 % | 80 % | 94 % | 0.82 |
| Historien-Modus | 115 | 105 | 98 % | +16.4 % | 80 % | 94 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 28 | 24 | 95 % | +19.4 % | 81 % | 100 % | 0.74 |
| gelb | 85 | 79 | 99 % | +15.1 % | 79 % | 92 % | 0.85 |
| rot | 2 | 2 | 100 % | +15.1 % | 100 % | 100 % | 0.83 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 64 | 61 | 100 % | +13.8 % | 79 % | 93 % | 0.86 |
| 20 % – 35 % | 38 | 32 | 94 % | +20.8 % | 84 % | 97 % | 0.85 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 4 | 4 | 100 % | +73.4 % | 100 % | 75 % | 0.45 |
| ≥ 100 % | 2 | 2 | 100 % | +128.6 % | 100 % | 100 % | 0.76 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 17 | 14 | 91 % | +17.0 % | 73 % | 100 % | 0.39 |
| 4 % – 7 % | 96 | 90 | 99 % | +16.1 % | 80 % | 93 % | 0.85 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 38 | 34 | 97 % | +20.3 % | 97 % | 94 % | 0.78 |
| 200 – 1.000 | 67 | 61 | 98 % | +15.1 % | 72 % | 93 % | 0.84 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3367 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 271 | 1.0 % |
| Kaufpreis unter Minimum | 6075 | 21.7 % |
| ROI unter Minimum | 2272 | 8.1 % |
| ROI über Maximum (Ausreißer) | 9046 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4233 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1092 | 3.9 % |
| keine ausreichende Historie | 1128 | 4.0 % |
| Tagesvolumen unter Minimum | 281 | 1.0 % |
| Volatilität zu hoch | 165 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 98 | 0.3 % |
