# Auswertung – 2026-12-21

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 07.12.2026 bis 18.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 98 | 97 % | +15.4 % | 81 % | 92 % | 0.79 |
| Historien-Modus | 110 | 98 | 97 % | +15.4 % | 81 % | 92 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 20 | 94 % | +20.3 % | 78 % | 100 % | 0.65 |
| gelb | 79 | 71 | 98 % | +15.2 % | 83 % | 88 % | 0.79 |
| rot | 7 | 7 | 83 % | +14.2 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 62 | 59 | 96 % | +13.5 % | 77 % | 89 % | 0.80 |
| 20 % – 35 % | 34 | 26 | 96 % | +21.6 % | 88 % | 96 % | 0.84 |
| 35 % – 60 % | 6 | 5 | 100 % | +42.6 % | 50 % | 100 % | 0.74 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 13 | 9 | 86 % | +14.9 % | 57 % | 100 % | 0.26 |
| 4 % – 7 % | 92 | 86 | 97 % | +15.3 % | 82 % | 91 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 43 | 37 | 94 % | +19.1 % | 88 % | 91 % | 0.79 |
| 200 – 1.000 | 60 | 54 | 98 % | +15.0 % | 74 % | 91 % | 0.72 |
| 1.000 – 5.000 | 5 | 5 | 100 % | +14.6 % | 100 % | 100 % | 1.28 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +22.5 % | 100 % | 100 % | 0.96 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3368 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 262 | 0.9 % |
| Kaufpreis unter Minimum | 6084 | 21.7 % |
| ROI unter Minimum | 2291 | 8.2 % |
| ROI über Maximum (Ausreißer) | 9058 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4186 | 14.9 % |
| zu wenig Angebot im Orderbuch | 1103 | 3.9 % |
| keine ausreichende Historie | 1127 | 4.0 % |
| Tagesvolumen unter Minimum | 308 | 1.1 % |
| Volatilität zu hoch | 149 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 93 | 0.3 % |
