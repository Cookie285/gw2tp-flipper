# Auswertung – 2026-12-20

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 06.12.2026 bis 17.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 101 | 97 % | +15.3 % | 81 % | 93 % | 0.79 |
| Historien-Modus | 113 | 101 | 97 % | +15.3 % | 81 % | 93 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 23 | 19 | 94 % | +20.2 % | 76 % | 100 % | 0.65 |
| gelb | 83 | 75 | 99 % | +15.0 % | 84 % | 90 % | 0.80 |
| rot | 7 | 7 | 83 % | +14.2 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 65 | 62 | 98 % | +13.5 % | 81 % | 92 % | 0.81 |
| 20 % – 35 % | 35 | 27 | 92 % | +20.8 % | 84 % | 96 % | 0.84 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 6 | 6 | 100 % | +89.3 % | 100 % | 83 % | 0.45 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 4 | 2 | 100 % | +94.0 % | 100 % | 100 % | 0.38 |
| 2 % – 4 % | 15 | 11 | 88 % | +15.9 % | 62 % | 100 % | 0.39 |
| 4 % – 7 % | 94 | 88 | 98 % | +15.2 % | 82 % | 92 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 39 | 33 | 97 % | +19.1 % | 93 % | 94 % | 0.75 |
| 200 – 1.000 | 67 | 61 | 96 % | +14.6 % | 73 % | 92 % | 0.76 |
| 1.000 – 5.000 | 5 | 5 | 100 % | +14.6 % | 100 % | 100 % | 1.28 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +22.5 % | 100 % | 100 % | 0.96 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3358 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 284 | 1.0 % |
| Kaufpreis unter Minimum | 6070 | 21.7 % |
| ROI unter Minimum | 2249 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9042 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4224 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1113 | 4.0 % |
| keine ausreichende Historie | 1130 | 4.0 % |
| Tagesvolumen unter Minimum | 303 | 1.1 % |
| Volatilität zu hoch | 158 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 97 | 0.3 % |
