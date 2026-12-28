# Auswertung – 2026-12-28

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 14.12.2026 bis 26.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 119 | 117 | 94 % | +15.3 % | 81 % | 95 % | 0.80 |
| Historien-Modus | 119 | 117 | 94 % | +15.3 % | 81 % | 95 % | 0.80 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 23 | 23 | 100 % | +23.8 % | 95 % | 100 % | 0.68 |
| gelb | 85 | 83 | 95 % | +13.9 % | 79 % | 93 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 83 | 83 | 92 % | +13.3 % | 79 % | 95 % | 0.84 |
| 20 % – 35 % | 26 | 24 | 100 % | +23.8 % | 78 % | 96 % | 0.74 |
| 35 % – 60 % | 1 | 1 | 100 % | +44.9 % | 100 % | 100 % | 3.73 |
| 60 % – 100 % | 9 | 9 | 100 % | +92.8 % | 100 % | 89 % | 0.52 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 7 | 6 | 100 % | +62.4 % | 67 % | 83 % | 0.60 |
| 2 % – 4 % | 18 | 17 | 100 % | +17.1 % | 86 % | 100 % | 0.89 |
| 4 % – 7 % | 94 | 94 | 93 % | +14.5 % | 81 % | 95 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 45 | 43 | 97 % | +16.8 % | 76 % | 93 % | 0.75 |
| 200 – 1.000 | 56 | 56 | 94 % | +14.2 % | 89 % | 96 % | 0.79 |
| 1.000 – 5.000 | 8 | 8 | 71 % | +7.6 % | 43 % | 88 % | 0.37 |
| 5.000 – 20.000 | 10 | 10 | 100 % | +20.3 % | 89 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3388 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 315 | 1.1 % |
| Kaufpreis unter Minimum | 6066 | 21.6 % |
| ROI unter Minimum | 2186 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9120 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4146 | 14.8 % |
| zu wenig Angebot im Orderbuch | 1147 | 4.1 % |
| keine ausreichende Historie | 1129 | 4.0 % |
| Tagesvolumen unter Minimum | 287 | 1.0 % |
| Volatilität zu hoch | 137 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
