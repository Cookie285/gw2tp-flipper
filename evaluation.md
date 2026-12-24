# Auswertung – 2026-12-24

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 10.12.2026 bis 21.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 103 | 94 % | +15.3 % | 76 % | 92 % | 0.82 |
| Historien-Modus | 110 | 103 | 94 % | +15.3 % | 76 % | 92 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 17 | 15 | 92 % | +23.8 % | 77 % | 100 % | 0.81 |
| gelb | 83 | 78 | 96 % | +15.1 % | 78 % | 90 % | 0.79 |
| rot | 10 | 10 | 75 % | +10.2 % | 62 % | 100 % | 1.15 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 67 | 66 | 92 % | +13.3 % | 71 % | 92 % | 0.83 |
| 20 % – 35 % | 31 | 25 | 96 % | +22.0 % | 78 % | 92 % | 0.85 |
| 35 % – 60 % | 3 | 3 | 100 % | +66.9 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 9 | 9 | 100 % | +92.8 % | 100 % | 89 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 12 | 9 | 83 % | +12.5 % | 67 % | 100 % | 1.64 |
| 4 % – 7 % | 92 | 89 | 94 % | +15.2 % | 78 % | 92 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 43 | 39 | 94 % | +16.7 % | 74 % | 89 % | 0.77 |
| 200 – 1.000 | 57 | 54 | 94 % | +15.1 % | 80 % | 94 % | 0.83 |
| 1.000 – 5.000 | 8 | 8 | 83 % | +9.4 % | 67 % | 88 % | 0.63 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +13.0 % | 50 % | 100 % | 1.41 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3371 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 285 | 1.0 % |
| Kaufpreis unter Minimum | 6076 | 21.7 % |
| ROI unter Minimum | 2161 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9096 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4206 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1141 | 4.1 % |
| keine ausreichende Historie | 1148 | 4.1 % |
| Tagesvolumen unter Minimum | 303 | 1.1 % |
| Volatilität zu hoch | 137 | 0.5 % |
| Abwärtstrend | 3 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 102 | 0.4 % |
