# Auswertung – 2026-12-31

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 17.12.2026 bis 29.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 124 | 123 | 94 % | +16.0 % | 81 % | 97 % | 0.79 |
| Historien-Modus | 124 | 123 | 94 % | +16.0 % | 81 % | 97 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 24 | 100 % | +26.7 % | 96 % | 100 % | 0.65 |
| gelb | 91 | 90 | 94 % | +14.0 % | 77 % | 96 % | 0.80 |
| rot | 9 | 9 | 75 % | +14.9 % | 75 % | 100 % | 1.05 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 83 | 82 | 92 % | +13.3 % | 81 % | 96 % | 0.88 |
| 20 % – 35 % | 30 | 30 | 96 % | +26.1 % | 79 % | 97 % | 0.67 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 8 | 8 | 100 % | +87.0 % | 88 % | 100 % | 0.46 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 6 | 100 % | +31.7 % | 67 % | 83 % | 0.60 |
| 2 % – 4 % | 19 | 19 | 100 % | +16.0 % | 88 % | 100 % | 0.67 |
| 4 % – 7 % | 99 | 98 | 92 % | +15.5 % | 81 % | 97 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 41 | 40 | 94 % | +24.6 % | 69 % | 95 % | 0.71 |
| 200 – 1.000 | 58 | 58 | 95 % | +15.1 % | 91 % | 98 % | 0.79 |
| 1.000 – 5.000 | 10 | 10 | 75 % | +8.2 % | 50 % | 90 % | 0.37 |
| 5.000 – 20.000 | 15 | 15 | 100 % | +17.6 % | 91 % | 100 % | 1.10 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3384 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 319 | 1.1 % |
| Kaufpreis unter Minimum | 6055 | 21.6 % |
| ROI unter Minimum | 2194 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9112 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4148 | 14.8 % |
| zu wenig Angebot im Orderbuch | 1138 | 4.1 % |
| keine ausreichende Historie | 1121 | 4.0 % |
| Tagesvolumen unter Minimum | 303 | 1.1 % |
| Volatilität zu hoch | 146 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 109 | 0.4 % |
