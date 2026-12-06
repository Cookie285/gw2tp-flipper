# Auswertung – 2026-12-06

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 22.11.2026 bis 04.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 114 | 114 | 96 % | +16.6 % | 80 % | 91 % | 0.79 |
| Historien-Modus | 114 | 114 | 96 % | +16.6 % | 80 % | 91 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 30 | 30 | 97 % | +20.5 % | 90 % | 87 % | 0.62 |
| gelb | 77 | 77 | 96 % | +14.7 % | 78 % | 94 % | 0.79 |
| rot | 7 | 7 | 100 % | +13.5 % | 67 % | 86 % | 0.79 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 77 | 77 | 96 % | +14.3 % | 82 % | 92 % | 0.81 |
| 20 % – 35 % | 24 | 24 | 95 % | +20.4 % | 68 % | 100 % | 0.68 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 8 | 8 | 100 % | +144.3 % | 88 % | 50 % | 0.04 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 20 | 20 | 95 % | +17.4 % | 95 % | 95 % | 0.66 |
| 4 % – 7 % | 91 | 91 | 96 % | +16.2 % | 76 % | 92 % | 0.79 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 67 | 67 | 97 % | +17.8 % | 91 % | 90 % | 0.71 |
| 200 – 1.000 | 33 | 33 | 97 % | +13.7 % | 69 % | 94 % | 0.87 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3327 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 225 | 0.8 % |
| Kaufpreis unter Minimum | 6133 | 21.9 % |
| ROI unter Minimum | 2208 | 7.9 % |
| ROI über Maximum (Ausreißer) | 6352 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5940 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1708 | 6.1 % |
| keine ausreichende Historie | 1466 | 5.2 % |
| Tagesvolumen unter Minimum | 395 | 1.4 % |
| Volatilität zu hoch | 146 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 109 | 0.4 % |
