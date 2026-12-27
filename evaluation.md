# Auswertung – 2026-12-27

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 13.12.2026 bis 24.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 107 | 94 % | +15.1 % | 79 % | 94 % | 0.80 |
| Historien-Modus | 110 | 107 | 94 % | +15.1 % | 79 % | 94 % | 0.80 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 15 | 14 | 100 % | +18.4 % | 92 % | 100 % | 0.65 |
| gelb | 84 | 82 | 95 % | +14.3 % | 78 % | 93 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 78 | 78 | 92 % | +13.3 % | 77 % | 95 % | 0.84 |
| 20 % – 35 % | 24 | 21 | 100 % | +23.0 % | 75 % | 95 % | 0.79 |
| 35 % – 60 % | 1 | 1 | 100 % | +49.6 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 7 | 7 | 100 % | +93.7 % | 100 % | 86 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 12 | 10 | 100 % | +15.3 % | 75 % | 100 % | 0.97 |
| 4 % – 7 % | 92 | 92 | 93 % | +14.8 % | 80 % | 95 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 39 | 36 | 97 % | +16.0 % | 72 % | 91 % | 0.73 |
| 200 – 1.000 | 53 | 53 | 94 % | +14.6 % | 86 % | 96 % | 0.82 |
| 1.000 – 5.000 | 8 | 8 | 71 % | +7.6 % | 43 % | 88 % | 0.37 |
| 5.000 – 20.000 | 10 | 10 | 100 % | +20.3 % | 89 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3369 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 280 | 1.0 % |
| Kaufpreis unter Minimum | 6086 | 21.7 % |
| ROI unter Minimum | 2115 | 7.5 % |
| ROI über Maximum (Ausreißer) | 9125 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4204 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1153 | 4.1 % |
| keine ausreichende Historie | 1136 | 4.1 % |
| Tagesvolumen unter Minimum | 305 | 1.1 % |
| Volatilität zu hoch | 151 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
