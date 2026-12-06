# Auswertung – 2026-12-06

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 22.11.2026 bis 03.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 104 | 104 | 96 % | +16.4 % | 80 % | 90 % | 0.78 |
| Historien-Modus | 104 | 104 | 96 % | +16.4 % | 80 % | 90 % | 0.78 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 26 | 26 | 96 % | +20.6 % | 88 % | 85 % | 0.59 |
| gelb | 71 | 71 | 95 % | +14.7 % | 77 % | 93 % | 0.79 |
| rot | 7 | 7 | 100 % | +13.5 % | 67 % | 86 % | 0.79 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 71 | 96 % | +14.3 % | 82 % | 92 % | 0.81 |
| 20 % – 35 % | 22 | 22 | 95 % | +20.5 % | 65 % | 100 % | 0.68 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 43 % | 0.02 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 2 | 100 % | +101.8 % | 100 % | 0 % | 0.04 |
| 2 % – 4 % | 17 | 17 | 94 % | +16.0 % | 94 % | 94 % | 0.67 |
| 4 % – 7 % | 85 | 85 | 96 % | +16.2 % | 76 % | 92 % | 0.79 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 62 | 62 | 97 % | +17.7 % | 90 % | 89 % | 0.72 |
| 200 – 1.000 | 28 | 28 | 96 % | +13.3 % | 67 % | 93 % | 0.81 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3318 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 227 | 0.8 % |
| Kaufpreis unter Minimum | 6117 | 21.8 % |
| ROI unter Minimum | 2227 | 8.0 % |
| ROI über Maximum (Ausreißer) | 6352 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5929 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1690 | 6.0 % |
| keine ausreichende Historie | 1498 | 5.3 % |
| Tagesvolumen unter Minimum | 397 | 1.4 % |
| Volatilität zu hoch | 145 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
