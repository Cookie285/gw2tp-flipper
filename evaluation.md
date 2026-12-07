# Auswertung – 2026-12-07

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 23.11.2026 bis 04.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 106 | 106 | 96 % | +17.1 % | 82 % | 92 % | 0.79 |
| Historien-Modus | 106 | 106 | 96 % | +17.1 % | 82 % | 92 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 29 | 29 | 97 % | +20.5 % | 90 % | 86 % | 0.60 |
| gelb | 71 | 71 | 95 % | +15.1 % | 79 % | 94 % | 0.81 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 70 | 70 | 95 % | +14.4 % | 83 % | 93 % | 0.83 |
| 20 % – 35 % | 23 | 23 | 95 % | +20.5 % | 71 % | 100 % | 0.70 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 8 | 8 | 100 % | +144.3 % | 88 % | 50 % | 0.04 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 18 | 18 | 94 % | +18.0 % | 94 % | 94 % | 0.66 |
| 4 % – 7 % | 85 | 85 | 96 % | +16.6 % | 78 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 61 | 61 | 97 % | +17.9 % | 92 % | 90 % | 0.73 |
| 200 – 1.000 | 31 | 31 | 96 % | +13.8 % | 74 % | 94 % | 0.90 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3325 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 251 | 0.9 % |
| Kaufpreis unter Minimum | 6098 | 21.8 % |
| ROI unter Minimum | 2252 | 8.0 % |
| ROI über Maximum (Ausreißer) | 6355 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5936 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1693 | 6.0 % |
| keine ausreichende Historie | 1456 | 5.2 % |
| Tagesvolumen unter Minimum | 401 | 1.4 % |
| Volatilität zu hoch | 137 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
