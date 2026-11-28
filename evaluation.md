# Auswertung – 2026-11-28

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 14.11.2026 bis 26.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 112 | 111 | 96 % | +16.0 % | 78 % | 85 % | 0.70 |
| Historien-Modus | 112 | 111 | 96 % | +16.0 % | 78 % | 85 % | 0.70 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 20 | 20 | 95 % | +17.5 % | 85 % | 80 % | 0.66 |
| gelb | 78 | 77 | 96 % | +14.3 % | 76 % | 90 % | 0.71 |
| rot | 14 | 14 | 100 % | +25.4 % | 79 % | 64 % | 0.50 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 74 | 73 | 96 % | +13.0 % | 79 % | 85 % | 0.71 |
| 20 % – 35 % | 22 | 22 | 95 % | +21.9 % | 63 % | 95 % | 0.70 |
| 35 % – 60 % | 8 | 8 | 100 % | +36.8 % | 88 % | 50 % | 0.60 |
| 60 % – 100 % | 7 | 7 | 100 % | +72.2 % | 100 % | 100 % | 0.36 |
| ≥ 100 % | 1 | 1 | 100 % | +102.1 % | 100 % | 0 % | 0.00 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 7 | 7 | 100 % | +15.1 % | 100 % | 71 % | 0.20 |
| 2 % – 4 % | 29 | 29 | 93 % | +13.5 % | 86 % | 72 % | 0.54 |
| 4 % – 7 % | 76 | 75 | 97 % | +16.7 % | 73 % | 91 % | 0.71 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 80 | 80 | 99 % | +17.6 % | 87 % | 82 % | 0.62 |
| 200 – 1.000 | 21 | 20 | 89 % | +13.5 % | 61 % | 90 % | 0.76 |
| 1.000 – 5.000 | 10 | 10 | 83 % | +6.8 % | 33 % | 90 % | 0.83 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3294 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 270 | 1.0 % |
| Kaufpreis unter Minimum | 6131 | 21.9 % |
| ROI unter Minimum | 2307 | 8.2 % |
| ROI über Maximum (Ausreißer) | 6279 | 22.4 % |
| zu wenig Nachfrage im Orderbuch | 5940 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1675 | 6.0 % |
| keine ausreichende Historie | 1465 | 5.2 % |
| Tagesvolumen unter Minimum | 409 | 1.5 % |
| Volatilität zu hoch | 134 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
