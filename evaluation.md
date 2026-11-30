# Auswertung – 2026-11-30

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 16.11.2026 bis 27.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 102 | 101 | 98 % | +16.1 % | 79 % | 84 % | 0.70 |
| Historien-Modus | 102 | 101 | 98 % | +16.1 % | 79 % | 84 % | 0.70 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 17 | 17 | 94 % | +16.1 % | 76 % | 76 % | 0.47 |
| gelb | 68 | 67 | 98 % | +15.1 % | 80 % | 90 % | 0.71 |
| rot | 17 | 17 | 100 % | +25.4 % | 81 % | 71 % | 0.68 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 70 | 69 | 97 % | +14.0 % | 79 % | 84 % | 0.78 |
| 20 % – 35 % | 18 | 18 | 100 % | +22.1 % | 67 % | 94 % | 0.65 |
| 35 % – 60 % | 7 | 7 | 100 % | +36.4 % | 100 % | 57 % | 0.68 |
| 60 % – 100 % | 5 | 5 | 100 % | +71.9 % | 100 % | 100 % | 0.26 |
| ≥ 100 % | 2 | 2 | 100 % | +133.3 % | 50 % | 50 % | 0.00 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +11.6 % | 100 % | 60 % | 0.20 |
| 2 % – 4 % | 22 | 22 | 95 % | +14.0 % | 90 % | 68 % | 0.46 |
| 4 % – 7 % | 75 | 74 | 98 % | +17.1 % | 74 % | 91 % | 0.73 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 72 | 72 | 99 % | +17.6 % | 87 % | 82 % | 0.62 |
| 200 – 1.000 | 19 | 18 | 93 % | +13.3 % | 60 % | 89 % | 0.77 |
| 1.000 – 5.000 | 10 | 10 | 100 % | +8.6 % | 50 % | 90 % | 0.92 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3283 | 11.7 % |
| kein Spread nach Über-/Unterbieten | 275 | 1.0 % |
| Kaufpreis unter Minimum | 6126 | 21.9 % |
| ROI unter Minimum | 2350 | 8.4 % |
| ROI über Maximum (Ausreißer) | 6285 | 22.4 % |
| zu wenig Nachfrage im Orderbuch | 5945 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1659 | 5.9 % |
| keine ausreichende Historie | 1430 | 5.1 % |
| Tagesvolumen unter Minimum | 415 | 1.5 % |
| Volatilität zu hoch | 137 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 103 | 0.4 % |
