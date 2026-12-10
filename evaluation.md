# Auswertung – 2026-12-10

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 26.11.2026 bis 08.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 120 | 96 % | +16.4 % | 77 % | 94 % | 0.79 |
| Historien-Modus | 123 | 120 | 96 % | +16.4 % | 77 % | 94 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 38 | 37 | 97 % | +20.5 % | 86 % | 95 % | 0.64 |
| gelb | 79 | 77 | 94 % | +14.0 % | 72 % | 95 % | 0.82 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 78 | 76 | 96 % | +13.7 % | 80 % | 95 % | 0.81 |
| 20 % – 35 % | 30 | 29 | 93 % | +20.4 % | 71 % | 100 % | 0.67 |
| 35 % – 60 % | 7 | 7 | 100 % | +36.4 % | 57 % | 100 % | 0.74 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 57 % | 0.06 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 19 | 18 | 94 % | +19.5 % | 88 % | 100 % | 0.58 |
| 4 % – 7 % | 102 | 100 | 96 % | +15.3 % | 74 % | 94 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 51 | 50 | 96 % | +18.6 % | 92 % | 96 % | 0.74 |
| 200 – 1.000 | 55 | 53 | 96 % | +14.5 % | 72 % | 92 % | 0.82 |
| 1.000 – 5.000 | 13 | 13 | 92 % | +7.2 % | 42 % | 92 % | 0.75 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3304 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 254 | 0.9 % |
| Kaufpreis unter Minimum | 6100 | 21.8 % |
| ROI unter Minimum | 2138 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9030 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4339 | 15.5 % |
| zu wenig Angebot im Orderbuch | 1129 | 4.0 % |
| keine ausreichende Historie | 1167 | 4.2 % |
| Tagesvolumen unter Minimum | 294 | 1.0 % |
| Volatilität zu hoch | 168 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 104 | 0.4 % |
