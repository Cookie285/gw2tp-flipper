# Auswertung – 2026-12-11

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 27.11.2026 bis 08.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 110 | 96 % | +16.8 % | 79 % | 95 % | 0.79 |
| Historien-Modus | 113 | 110 | 96 % | +16.8 % | 79 % | 95 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 37 | 36 | 97 % | +20.5 % | 85 % | 94 % | 0.65 |
| gelb | 71 | 69 | 95 % | +14.1 % | 74 % | 96 % | 0.82 |
| rot | 5 | 5 | 100 % | +21.4 % | 100 % | 100 % | 0.79 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 69 | 97 % | +13.7 % | 81 % | 97 % | 0.81 |
| 20 % – 35 % | 27 | 26 | 92 % | +20.5 % | 77 % | 100 % | 0.73 |
| 35 % – 60 % | 7 | 7 | 100 % | +36.4 % | 57 % | 100 % | 0.74 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 57 % | 0.06 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 19 | 18 | 94 % | +19.5 % | 88 % | 100 % | 0.58 |
| 4 % – 7 % | 92 | 90 | 97 % | +15.4 % | 77 % | 96 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 46 | 45 | 95 % | +18.9 % | 93 % | 98 % | 0.74 |
| 200 – 1.000 | 52 | 50 | 98 % | +15.1 % | 76 % | 92 % | 0.81 |
| 1.000 – 5.000 | 11 | 11 | 91 % | +8.0 % | 45 % | 100 % | 0.64 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3310 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 251 | 0.9 % |
| Kaufpreis unter Minimum | 6106 | 21.8 % |
| ROI unter Minimum | 2178 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9021 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4316 | 15.4 % |
| zu wenig Angebot im Orderbuch | 1133 | 4.0 % |
| keine ausreichende Historie | 1167 | 4.2 % |
| Tagesvolumen unter Minimum | 287 | 1.0 % |
| Volatilität zu hoch | 159 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 99 | 0.4 % |
