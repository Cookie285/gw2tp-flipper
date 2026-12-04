# Auswertung – 2026-12-04

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 20.11.2026 bis 01.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 103 | 103 | 97 % | +16.2 % | 80 % | 88 % | 0.77 |
| Historien-Modus | 103 | 103 | 97 % | +16.2 % | 80 % | 88 % | 0.77 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 24 | 96 % | +19.2 % | 88 % | 83 % | 0.55 |
| gelb | 68 | 68 | 97 % | +15.3 % | 79 % | 91 % | 0.80 |
| rot | 11 | 11 | 100 % | +15.6 % | 70 % | 82 % | 0.71 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 71 | 97 % | +15.1 % | 85 % | 90 % | 0.84 |
| 20 % – 35 % | 22 | 22 | 95 % | +21.2 % | 60 % | 95 % | 0.65 |
| 35 % – 60 % | 4 | 4 | 100 % | +40.2 % | 100 % | 75 % | 0.72 |
| 60 % – 100 % | 1 | 1 | 100 % | +70.4 % | 100 % | 100 % | 0.00 |
| ≥ 100 % | 5 | 5 | 100 % | +159.2 % | 80 % | 40 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 18 | 18 | 94 % | +14.8 % | 94 % | 78 % | 0.63 |
| 4 % – 7 % | 82 | 82 | 97 % | +16.7 % | 76 % | 93 % | 0.78 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 65 | 65 | 98 % | +17.7 % | 91 % | 85 % | 0.71 |
| 200 – 1.000 | 24 | 24 | 95 % | +13.3 % | 67 % | 96 % | 0.80 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3321 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 247 | 0.9 % |
| Kaufpreis unter Minimum | 6103 | 21.8 % |
| ROI unter Minimum | 2184 | 7.8 % |
| ROI über Maximum (Ausreißer) | 6295 | 22.5 % |
| zu wenig Nachfrage im Orderbuch | 5926 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1680 | 6.0 % |
| keine ausreichende Historie | 1592 | 5.7 % |
| Tagesvolumen unter Minimum | 413 | 1.5 % |
| Volatilität zu hoch | 147 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 101 | 0.4 % |
