# Auswertung – 2026-12-03

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 19.11.2026 bis 30.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 102 | 102 | 97 % | +16.7 % | 82 % | 88 % | 0.71 |
| Historien-Modus | 102 | 102 | 97 % | +16.7 % | 82 % | 88 % | 0.71 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 22 | 22 | 95 % | +19.3 % | 91 % | 82 % | 0.51 |
| gelb | 66 | 66 | 97 % | +16.1 % | 80 % | 91 % | 0.77 |
| rot | 14 | 14 | 100 % | +16.7 % | 77 % | 86 % | 0.67 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 71 | 97 % | +15.1 % | 85 % | 90 % | 0.81 |
| 20 % – 35 % | 19 | 19 | 94 % | +22.0 % | 65 % | 95 % | 0.57 |
| 35 % – 60 % | 5 | 5 | 100 % | +36.4 % | 100 % | 80 % | 0.68 |
| 60 % – 100 % | 2 | 2 | 100 % | +71.0 % | 100 % | 100 % | 0.13 |
| ≥ 100 % | 5 | 5 | 100 % | +159.2 % | 80 % | 40 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 4 | 4 | 100 % | +58.4 % | 100 % | 50 % | 0.13 |
| 2 % – 4 % | 18 | 18 | 94 % | +14.8 % | 94 % | 78 % | 0.54 |
| 4 % – 7 % | 80 | 80 | 97 % | +17.1 % | 78 % | 92 % | 0.75 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 69 | 69 | 99 % | +17.7 % | 90 % | 86 % | 0.67 |
| 200 – 1.000 | 22 | 22 | 95 % | +13.4 % | 68 % | 95 % | 0.77 |
| 1.000 – 5.000 | 10 | 10 | 88 % | +8.6 % | 50 % | 90 % | 0.75 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3315 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 261 | 0.9 % |
| Kaufpreis unter Minimum | 6112 | 21.8 % |
| ROI unter Minimum | 2185 | 7.8 % |
| ROI über Maximum (Ausreißer) | 6295 | 22.5 % |
| zu wenig Nachfrage im Orderbuch | 5940 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1669 | 6.0 % |
| keine ausreichende Historie | 1566 | 5.6 % |
| Tagesvolumen unter Minimum | 408 | 1.5 % |
| Volatilität zu hoch | 150 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 107 | 0.4 % |
