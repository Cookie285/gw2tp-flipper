# Auswertung – 2026-12-27

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 13.12.2026 bis 25.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 119 | 116 | 94 % | +15.3 % | 80 % | 95 % | 0.80 |
| Historien-Modus | 119 | 116 | 94 % | +15.3 % | 80 % | 95 % | 0.80 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 19 | 18 | 100 % | +18.4 % | 94 % | 100 % | 0.65 |
| gelb | 89 | 87 | 95 % | +14.9 % | 79 % | 93 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 83 | 83 | 92 % | +13.3 % | 79 % | 95 % | 0.84 |
| 20 % – 35 % | 27 | 24 | 100 % | +23.1 % | 78 % | 96 % | 0.74 |
| 35 % – 60 % | 1 | 1 | 100 % | +49.6 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 8 | 8 | 100 % | +93.2 % | 100 % | 88 % | 0.46 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 16 | 14 | 100 % | +15.9 % | 83 % | 100 % | 0.97 |
| 4 % – 7 % | 97 | 97 | 93 % | +15.0 % | 81 % | 95 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 44 | 41 | 97 % | +16.4 % | 75 % | 92 % | 0.72 |
| 200 – 1.000 | 57 | 57 | 95 % | +14.6 % | 87 % | 96 % | 0.82 |
| 1.000 – 5.000 | 8 | 8 | 71 % | +7.6 % | 43 % | 88 % | 0.37 |
| 5.000 – 20.000 | 10 | 10 | 100 % | +20.3 % | 89 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3369 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 279 | 1.0 % |
| Kaufpreis unter Minimum | 6082 | 21.7 % |
| ROI unter Minimum | 2122 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9102 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4194 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1156 | 4.1 % |
| keine ausreichende Historie | 1163 | 4.1 % |
| Tagesvolumen unter Minimum | 301 | 1.1 % |
| Volatilität zu hoch | 150 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 111 | 0.4 % |
