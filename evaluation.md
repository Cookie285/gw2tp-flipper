# Auswertung – 2026-12-16

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 02.12.2026 bis 13.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 114 | 104 | 97 % | +16.6 % | 80 % | 95 % | 0.81 |
| Historien-Modus | 114 | 104 | 97 % | +16.6 % | 80 % | 95 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 30 | 26 | 96 % | +20.3 % | 83 % | 100 % | 0.74 |
| gelb | 83 | 77 | 97 % | +15.1 % | 79 % | 93 % | 0.85 |
| rot | 1 | 1 | 100 % | +15.1 % | 100 % | 100 % | 0.61 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 62 | 59 | 98 % | +13.5 % | 79 % | 95 % | 0.85 |
| 20 % – 35 % | 38 | 32 | 94 % | +20.8 % | 84 % | 97 % | 0.84 |
| 35 % – 60 % | 8 | 7 | 100 % | +39.1 % | 50 % | 100 % | 0.74 |
| 60 % – 100 % | 3 | 3 | 100 % | +84.3 % | 100 % | 100 % | 0.50 |
| ≥ 100 % | 3 | 3 | 100 % | +129.3 % | 100 % | 67 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 18 | 15 | 92 % | +18.7 % | 75 % | 100 % | 0.51 |
| 4 % – 7 % | 94 | 88 | 98 % | +16.1 % | 80 % | 94 % | 0.84 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 38 | 34 | 94 % | +20.3 % | 94 % | 97 % | 0.77 |
| 200 – 1.000 | 66 | 60 | 98 % | +15.2 % | 74 % | 93 % | 0.84 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3359 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 262 | 0.9 % |
| Kaufpreis unter Minimum | 6086 | 21.7 % |
| ROI unter Minimum | 2288 | 8.2 % |
| ROI über Maximum (Ausreißer) | 9025 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4233 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1098 | 3.9 % |
| keine ausreichende Historie | 1135 | 4.0 % |
| Tagesvolumen unter Minimum | 279 | 1.0 % |
| Volatilität zu hoch | 159 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
