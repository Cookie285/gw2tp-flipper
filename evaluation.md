# Auswertung – 2026-12-13

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 29.11.2026 bis 11.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 115 | 96 % | +16.6 % | 80 % | 94 % | 0.79 |
| Historien-Modus | 123 | 115 | 96 % | +16.6 % | 80 % | 94 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 37 | 35 | 94 % | +20.5 % | 82 % | 94 % | 0.74 |
| gelb | 83 | 77 | 97 % | +14.6 % | 78 % | 93 % | 0.82 |
| rot | 3 | 3 | 100 % | +15.1 % | 100 % | 100 % | 0.61 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 68 | 65 | 98 % | +13.6 % | 83 % | 95 % | 0.80 |
| 20 % – 35 % | 39 | 35 | 91 % | +20.3 % | 74 % | 97 % | 0.84 |
| 35 % – 60 % | 9 | 8 | 100 % | +42.6 % | 57 % | 100 % | 0.75 |
| 60 % – 100 % | 2 | 2 | 100 % | +75.0 % | 100 % | 100 % | 1.13 |
| ≥ 100 % | 5 | 5 | 100 % | +129.3 % | 100 % | 40 % | 0.09 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 22 | 20 | 89 % | +19.5 % | 78 % | 100 % | 0.61 |
| 4 % – 7 % | 98 | 93 | 98 % | +15.4 % | 80 % | 94 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 46 | 43 | 93 % | +20.3 % | 93 % | 95 % | 0.78 |
| 200 – 1.000 | 62 | 57 | 98 % | +14.8 % | 75 % | 91 % | 0.81 |
| 1.000 – 5.000 | 10 | 10 | 100 % | +11.3 % | 56 % | 100 % | 0.69 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3334 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 260 | 0.9 % |
| Kaufpreis unter Minimum | 6111 | 21.8 % |
| ROI unter Minimum | 2132 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9040 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4267 | 15.2 % |
| zu wenig Angebot im Orderbuch | 1134 | 4.0 % |
| keine ausreichende Historie | 1206 | 4.3 % |
| Tagesvolumen unter Minimum | 277 | 1.0 % |
| Volatilität zu hoch | 158 | 0.6 % |
| Abwärtstrend | 2 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
