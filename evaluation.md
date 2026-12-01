# Auswertung – 2026-12-01

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 17.11.2026 bis 28.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 103 | 102 | 98 % | +16.1 % | 81 % | 85 % | 0.68 |
| Historien-Modus | 103 | 102 | 98 % | +16.1 % | 81 % | 85 % | 0.68 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 19 | 19 | 100 % | +16.2 % | 84 % | 79 % | 0.35 |
| gelb | 68 | 67 | 97 % | +15.1 % | 80 % | 90 % | 0.71 |
| rot | 16 | 16 | 100 % | +21.9 % | 80 % | 75 % | 0.69 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 74 | 73 | 97 % | +14.4 % | 82 % | 85 % | 0.77 |
| 20 % – 35 % | 16 | 16 | 100 % | +22.5 % | 64 % | 94 % | 0.61 |
| 35 % – 60 % | 6 | 6 | 100 % | +36.0 % | 100 % | 67 % | 0.76 |
| 60 % – 100 % | 4 | 4 | 100 % | +71.7 % | 100 % | 100 % | 0.17 |
| ≥ 100 % | 3 | 3 | 100 % | +162.7 % | 67 % | 67 % | 0.00 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +11.6 % | 100 % | 60 % | 0.20 |
| 2 % – 4 % | 19 | 19 | 100 % | +14.3 % | 94 % | 68 % | 0.46 |
| 4 % – 7 % | 79 | 78 | 97 % | +17.1 % | 76 % | 91 % | 0.71 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 71 | 71 | 100 % | +17.7 % | 88 % | 83 % | 0.65 |
| 200 – 1.000 | 22 | 21 | 94 % | +13.6 % | 67 % | 90 % | 0.77 |
| 1.000 – 5.000 | 8 | 8 | 83 % | +7.3 % | 50 % | 88 % | 0.73 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3288 | 11.7 % |
| kein Spread nach Über-/Unterbieten | 264 | 0.9 % |
| Kaufpreis unter Minimum | 6134 | 21.9 % |
| ROI unter Minimum | 2301 | 8.2 % |
| ROI über Maximum (Ausreißer) | 6288 | 22.4 % |
| zu wenig Nachfrage im Orderbuch | 5942 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1673 | 6.0 % |
| keine ausreichende Historie | 1454 | 5.2 % |
| Tagesvolumen unter Minimum | 412 | 1.5 % |
| Volatilität zu hoch | 147 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
