# Auswertung – 2026-11-30

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 16.11.2026 bis 28.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 112 | 111 | 97 % | +16.1 % | 80 % | 86 % | 0.70 |
| Historien-Modus | 112 | 111 | 97 % | +16.1 % | 80 % | 86 % | 0.70 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 20 | 20 | 95 % | +16.1 % | 80 % | 80 % | 0.41 |
| gelb | 75 | 74 | 97 % | +14.8 % | 80 % | 91 % | 0.72 |
| rot | 17 | 17 | 100 % | +25.4 % | 81 % | 71 % | 0.68 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 79 | 78 | 96 % | +14.1 % | 81 % | 86 % | 0.77 |
| 20 % – 35 % | 18 | 18 | 100 % | +22.1 % | 67 % | 94 % | 0.65 |
| 35 % – 60 % | 7 | 7 | 100 % | +36.4 % | 100 % | 57 % | 0.68 |
| 60 % – 100 % | 5 | 5 | 100 % | +71.9 % | 100 % | 100 % | 0.26 |
| ≥ 100 % | 3 | 3 | 100 % | +162.7 % | 67 % | 67 % | 0.00 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +11.6 % | 100 % | 60 % | 0.20 |
| 2 % – 4 % | 23 | 23 | 95 % | +14.1 % | 91 % | 70 % | 0.46 |
| 4 % – 7 % | 84 | 83 | 97 % | +17.6 % | 76 % | 92 % | 0.74 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 77 | 77 | 99 % | +17.7 % | 88 % | 83 % | 0.65 |
| 200 – 1.000 | 22 | 21 | 94 % | +13.6 % | 67 % | 90 % | 0.77 |
| 1.000 – 5.000 | 11 | 11 | 86 % | +6.0 % | 43 % | 91 % | 0.90 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3287 | 11.7 % |
| kein Spread nach Über-/Unterbieten | 265 | 0.9 % |
| Kaufpreis unter Minimum | 6139 | 21.9 % |
| ROI unter Minimum | 2350 | 8.4 % |
| ROI über Maximum (Ausreißer) | 6284 | 22.4 % |
| zu wenig Nachfrage im Orderbuch | 5947 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1640 | 5.9 % |
| keine ausreichende Historie | 1416 | 5.1 % |
| Tagesvolumen unter Minimum | 412 | 1.5 % |
| Volatilität zu hoch | 161 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 107 | 0.4 % |
