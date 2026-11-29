# Auswertung – 2026-11-29

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 15.11.2026 bis 26.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 102 | 101 | 96 % | +16.0 % | 80 % | 84 % | 0.67 |
| Historien-Modus | 102 | 101 | 96 % | +16.0 % | 80 % | 84 % | 0.67 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 17 | 17 | 94 % | +16.1 % | 82 % | 76 % | 0.60 |
| gelb | 71 | 70 | 95 % | +14.4 % | 80 % | 90 % | 0.70 |
| rot | 14 | 14 | 100 % | +25.4 % | 79 % | 64 % | 0.50 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 68 | 67 | 95 % | +13.8 % | 80 % | 84 % | 0.71 |
| 20 % – 35 % | 20 | 20 | 94 % | +21.9 % | 65 % | 95 % | 0.68 |
| 35 % – 60 % | 7 | 7 | 100 % | +38.0 % | 100 % | 57 % | 0.35 |
| 60 % – 100 % | 6 | 6 | 100 % | +72.0 % | 100 % | 100 % | 0.31 |
| ≥ 100 % | 1 | 1 | 100 % | +102.1 % | 100 % | 0 % | 0.00 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 6 | 100 % | +13.4 % | 100 % | 67 % | 0.19 |
| 2 % – 4 % | 25 | 25 | 92 % | +13.5 % | 88 % | 72 % | 0.46 |
| 4 % – 7 % | 71 | 70 | 97 % | +17.6 % | 76 % | 90 % | 0.71 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 74 | 74 | 99 % | +17.6 % | 89 % | 82 % | 0.60 |
| 200 – 1.000 | 18 | 17 | 87 % | +13.0 % | 60 % | 88 % | 0.71 |
| 1.000 – 5.000 | 9 | 9 | 80 % | +6.0 % | 40 % | 89 % | 0.90 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3300 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 289 | 1.0 % |
| Kaufpreis unter Minimum | 6110 | 21.8 % |
| ROI unter Minimum | 2339 | 8.4 % |
| ROI über Maximum (Ausreißer) | 6285 | 22.4 % |
| zu wenig Nachfrage im Orderbuch | 5923 | 21.1 % |
| zu wenig Angebot im Orderbuch | 1667 | 6.0 % |
| keine ausreichende Historie | 1444 | 5.2 % |
| Tagesvolumen unter Minimum | 412 | 1.5 % |
| Volatilität zu hoch | 133 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 106 | 0.4 % |
