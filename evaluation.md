# Auswertung – 2026-12-09

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 25.11.2026 bis 06.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 112 | 112 | 95 % | +16.4 % | 79 % | 95 % | 0.81 |
| Historien-Modus | 112 | 112 | 95 % | +16.4 % | 79 % | 95 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 31 | 31 | 97 % | +20.6 % | 90 % | 94 % | 0.64 |
| gelb | 75 | 75 | 94 % | +14.1 % | 74 % | 96 % | 0.89 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 73 | 73 | 95 % | +14.2 % | 82 % | 96 % | 0.89 |
| 20 % – 35 % | 26 | 26 | 92 % | +20.3 % | 68 % | 100 % | 0.83 |
| 35 % – 60 % | 5 | 5 | 100 % | +42.6 % | 80 % | 100 % | 0.77 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 57 % | 0.06 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 17 | 17 | 93 % | +18.9 % | 93 % | 100 % | 0.61 |
| 4 % – 7 % | 93 | 93 | 95 % | +15.3 % | 76 % | 95 % | 0.87 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 53 | 53 | 96 % | +18.2 % | 92 % | 94 % | 0.74 |
| 200 – 1.000 | 44 | 44 | 95 % | +14.2 % | 76 % | 95 % | 0.90 |
| 1.000 – 5.000 | 11 | 11 | 91 % | +6.4 % | 36 % | 91 % | 0.75 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3309 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 266 | 0.9 % |
| Kaufpreis unter Minimum | 6093 | 21.7 % |
| ROI unter Minimum | 2180 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9043 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4329 | 15.4 % |
| zu wenig Angebot im Orderbuch | 1101 | 3.9 % |
| keine ausreichende Historie | 1149 | 4.1 % |
| Tagesvolumen unter Minimum | 300 | 1.1 % |
| Volatilität zu hoch | 153 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 103 | 0.4 % |
