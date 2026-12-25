# Auswertung – 2026-12-25

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 11.12.2026 bis 22.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 105 | 95 % | +15.9 % | 79 % | 93 % | 0.81 |
| Historien-Modus | 110 | 105 | 95 % | +15.9 % | 79 % | 93 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 15 | 13 | 100 % | +25.5 % | 91 % | 100 % | 0.77 |
| gelb | 85 | 82 | 96 % | +15.3 % | 79 % | 91 % | 0.79 |
| rot | 10 | 10 | 75 % | +10.2 % | 62 % | 100 % | 1.15 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 70 | 92 % | +13.3 % | 74 % | 94 % | 0.83 |
| 20 % – 35 % | 28 | 24 | 100 % | +23.1 % | 82 % | 91 % | 0.85 |
| 35 % – 60 % | 2 | 2 | 100 % | +66.9 % | 100 % | 100 % | 0.50 |
| 60 % – 100 % | 9 | 9 | 100 % | +92.8 % | 100 % | 89 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 12 | 10 | 100 % | +14.9 % | 71 % | 100 % | 0.89 |
| 4 % – 7 % | 92 | 90 | 94 % | +15.3 % | 81 % | 93 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 42 | 39 | 97 % | +16.7 % | 74 % | 89 % | 0.75 |
| 200 – 1.000 | 55 | 53 | 94 % | +15.1 % | 84 % | 96 % | 0.83 |
| 1.000 – 5.000 | 7 | 7 | 80 % | +8.7 % | 60 % | 86 % | 0.36 |
| 5.000 – 20.000 | 6 | 6 | 100 % | +20.4 % | 83 % | 100 % | 1.24 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3359 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 293 | 1.0 % |
| Kaufpreis unter Minimum | 6103 | 21.8 % |
| ROI unter Minimum | 2151 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9114 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4199 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1135 | 4.0 % |
| keine ausreichende Historie | 1135 | 4.0 % |
| Tagesvolumen unter Minimum | 305 | 1.1 % |
| Volatilität zu hoch | 132 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 103 | 0.4 % |
