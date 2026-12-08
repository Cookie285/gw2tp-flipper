# Auswertung – 2026-12-08

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 24.11.2026 bis 05.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 112 | 112 | 96 % | +17.1 % | 80 % | 92 % | 0.82 |
| Historien-Modus | 112 | 112 | 96 % | +17.1 % | 80 % | 92 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 31 | 31 | 97 % | +20.6 % | 90 % | 87 % | 0.64 |
| gelb | 75 | 75 | 96 % | +15.1 % | 76 % | 95 % | 0.84 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 72 | 72 | 95 % | +14.4 % | 80 % | 93 % | 0.89 |
| 20 % – 35 % | 27 | 27 | 96 % | +20.5 % | 72 % | 100 % | 0.84 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 8 | 8 | 100 % | +144.3 % | 88 % | 50 % | 0.04 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 17 | 17 | 94 % | +18.7 % | 94 % | 94 % | 0.67 |
| 4 % – 7 % | 92 | 92 | 96 % | +16.2 % | 76 % | 93 % | 0.87 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 59 | 59 | 97 % | +18.2 % | 91 % | 90 % | 0.78 |
| 200 – 1.000 | 36 | 36 | 97 % | +15.1 % | 77 % | 94 % | 0.91 |
| 1.000 – 5.000 | 13 | 13 | 91 % | +6.4 % | 36 % | 92 % | 0.70 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3325 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 272 | 1.0 % |
| Kaufpreis unter Minimum | 6091 | 21.7 % |
| ROI unter Minimum | 2191 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9047 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4330 | 15.4 % |
| zu wenig Angebot im Orderbuch | 1091 | 3.9 % |
| keine ausreichende Historie | 1124 | 4.0 % |
| Tagesvolumen unter Minimum | 300 | 1.1 % |
| Volatilität zu hoch | 146 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 109 | 0.4 % |
