# Auswertung – 2026-12-26

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 12.12.2026 bis 23.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 106 | 94 % | +15.2 % | 78 % | 94 % | 0.82 |
| Historien-Modus | 110 | 106 | 94 % | +15.2 % | 78 % | 94 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 15 | 13 | 100 % | +23.8 % | 91 % | 100 % | 0.77 |
| gelb | 84 | 82 | 95 % | +14.9 % | 78 % | 93 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 74 | 74 | 91 % | +13.1 % | 75 % | 95 % | 0.86 |
| 20 % – 35 % | 27 | 23 | 100 % | +23.1 % | 81 % | 95 % | 0.81 |
| 35 % – 60 % | 1 | 1 | 100 % | +49.6 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 8 | 8 | 100 % | +93.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 6 | 5 | 100 % | +92.8 % | 60 % | 80 % | 0.52 |
| 2 % – 4 % | 11 | 9 | 100 % | +12.5 % | 67 % | 100 % | 1.57 |
| 4 % – 7 % | 93 | 92 | 93 % | +15.1 % | 80 % | 95 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 40 | 37 | 97 % | +16.7 % | 73 % | 91 % | 0.75 |
| 200 – 1.000 | 53 | 52 | 94 % | +14.6 % | 84 % | 96 % | 0.82 |
| 1.000 – 5.000 | 8 | 8 | 67 % | +4.6 % | 50 % | 88 % | 0.37 |
| 5.000 – 20.000 | 9 | 9 | 100 % | +20.3 % | 89 % | 100 % | 1.15 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3370 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 281 | 1.0 % |
| Kaufpreis unter Minimum | 6098 | 21.8 % |
| ROI unter Minimum | 2138 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9141 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4173 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1147 | 4.1 % |
| keine ausreichende Historie | 1155 | 4.1 % |
| Tagesvolumen unter Minimum | 290 | 1.0 % |
| Volatilität zu hoch | 136 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 100 | 0.4 % |
