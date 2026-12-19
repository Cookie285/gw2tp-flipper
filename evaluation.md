# Auswertung – 2026-12-19

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 05.12.2026 bis 17.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 111 | 97 % | +15.4 % | 80 % | 94 % | 0.81 |
| Historien-Modus | 123 | 111 | 97 % | +15.4 % | 80 % | 94 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 26 | 22 | 94 % | +20.3 % | 78 % | 100 % | 0.69 |
| gelb | 90 | 82 | 99 % | +15.0 % | 81 % | 91 % | 0.82 |
| rot | 7 | 7 | 83 % | +14.2 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 68 | 98 % | +13.5 % | 79 % | 92 % | 0.81 |
| 20 % – 35 % | 39 | 31 | 93 % | +21.4 % | 83 % | 97 % | 0.86 |
| 35 % – 60 % | 7 | 6 | 100 % | +35.6 % | 40 % | 100 % | 0.58 |
| 60 % – 100 % | 6 | 6 | 100 % | +89.3 % | 100 % | 83 % | 0.45 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 4 | 2 | 100 % | +94.0 % | 100 % | 100 % | 0.38 |
| 2 % – 4 % | 16 | 12 | 88 % | +15.9 % | 62 % | 100 % | 0.26 |
| 4 % – 7 % | 103 | 97 | 98 % | +15.3 % | 81 % | 93 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 41 | 35 | 97 % | +19.3 % | 94 % | 94 % | 0.75 |
| 200 – 1.000 | 72 | 66 | 97 % | +15.1 % | 75 % | 92 % | 0.81 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3368 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 284 | 1.0 % |
| Kaufpreis unter Minimum | 6062 | 21.6 % |
| ROI unter Minimum | 2237 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9039 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4206 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1117 | 4.0 % |
| keine ausreichende Historie | 1142 | 4.1 % |
| Tagesvolumen unter Minimum | 314 | 1.1 % |
| Volatilität zu hoch | 158 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 102 | 0.4 % |
