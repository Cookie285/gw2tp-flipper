# Auswertung – 2026-12-07

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 23.11.2026 bis 05.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 116 | 116 | 96 % | +17.1 % | 81 % | 92 % | 0.80 |
| Historien-Modus | 116 | 116 | 96 % | +17.1 % | 81 % | 92 % | 0.80 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 32 | 32 | 97 % | +20.6 % | 90 % | 88 % | 0.62 |
| gelb | 78 | 78 | 96 % | +15.1 % | 77 % | 95 % | 0.83 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 76 | 76 | 96 % | +14.4 % | 81 % | 93 % | 0.83 |
| 20 % – 35 % | 27 | 27 | 96 % | +20.5 % | 72 % | 100 % | 0.84 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 8 | 8 | 100 % | +144.3 % | 88 % | 50 % | 0.04 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 19 | 19 | 94 % | +18.0 % | 94 % | 95 % | 0.64 |
| 4 % – 7 % | 94 | 94 | 97 % | +16.6 % | 77 % | 94 % | 0.86 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 63 | 63 | 97 % | +17.9 % | 92 % | 90 % | 0.73 |
| 200 – 1.000 | 36 | 36 | 97 % | +15.1 % | 77 % | 94 % | 0.91 |
| 1.000 – 5.000 | 13 | 13 | 91 % | +6.4 % | 36 % | 92 % | 0.70 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3328 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 232 | 0.8 % |
| Kaufpreis unter Minimum | 6123 | 21.9 % |
| ROI unter Minimum | 2222 | 7.9 % |
| ROI über Maximum (Ausreißer) | 6363 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5934 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1697 | 6.1 % |
| keine ausreichende Historie | 1455 | 5.2 % |
| Tagesvolumen unter Minimum | 396 | 1.4 % |
| Volatilität zu hoch | 154 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
