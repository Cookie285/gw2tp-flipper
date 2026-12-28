# Auswertung – 2026-12-28

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 14.12.2026 bis 25.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 111 | 109 | 94 % | +15.1 % | 80 % | 94 % | 0.79 |
| Historien-Modus | 111 | 109 | 94 % | +15.1 % | 80 % | 94 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 18 | 18 | 100 % | +18.4 % | 94 % | 100 % | 0.65 |
| gelb | 82 | 80 | 95 % | +13.9 % | 78 % | 92 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 79 | 79 | 92 % | +13.3 % | 79 % | 95 % | 0.84 |
| 20 % – 35 % | 24 | 22 | 100 % | +23.1 % | 76 % | 95 % | 0.71 |
| 60 % – 100 % | 8 | 8 | 100 % | +93.2 % | 100 % | 88 % | 0.46 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 15 | 14 | 100 % | +15.9 % | 83 % | 100 % | 0.97 |
| 4 % – 7 % | 90 | 90 | 93 % | +14.3 % | 81 % | 94 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 40 | 38 | 97 % | +16.1 % | 73 % | 92 % | 0.70 |
| 200 – 1.000 | 53 | 53 | 94 % | +14.2 % | 88 % | 96 % | 0.79 |
| 1.000 – 5.000 | 8 | 8 | 71 % | +7.6 % | 43 % | 88 % | 0.37 |
| 5.000 – 20.000 | 10 | 10 | 100 % | +20.3 % | 89 % | 100 % | 1.14 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3376 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 264 | 0.9 % |
| Kaufpreis unter Minimum | 6094 | 21.7 % |
| ROI unter Minimum | 2143 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9120 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4171 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1155 | 4.1 % |
| keine ausreichende Historie | 1153 | 4.1 % |
| Tagesvolumen unter Minimum | 297 | 1.1 % |
| Volatilität zu hoch | 143 | 0.5 % |
| Abwärtstrend | 2 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 111 | 0.4 % |
