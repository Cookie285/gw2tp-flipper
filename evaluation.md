# Auswertung – 2026-12-16

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 02.12.2026 bis 14.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 113 | 97 % | +16.4 % | 80 % | 94 % | 0.82 |
| Historien-Modus | 123 | 113 | 97 % | +16.4 % | 80 % | 94 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 31 | 27 | 96 % | +20.3 % | 83 % | 100 % | 0.74 |
| gelb | 90 | 84 | 97 % | +15.1 % | 79 % | 91 % | 0.85 |
| rot | 2 | 2 | 100 % | +15.1 % | 100 % | 100 % | 0.83 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 68 | 65 | 98 % | +13.6 % | 79 % | 94 % | 0.86 |
| 20 % – 35 % | 40 | 34 | 94 % | +20.8 % | 85 % | 97 % | 0.85 |
| 35 % – 60 % | 8 | 7 | 100 % | +39.1 % | 50 % | 100 % | 0.74 |
| 60 % – 100 % | 4 | 4 | 100 % | +73.4 % | 100 % | 75 % | 0.45 |
| ≥ 100 % | 3 | 3 | 100 % | +129.3 % | 100 % | 67 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 19 | 16 | 92 % | +18.6 % | 77 % | 100 % | 0.51 |
| 4 % – 7 % | 102 | 96 | 98 % | +15.9 % | 81 % | 93 % | 0.85 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 43 | 39 | 95 % | +20.2 % | 95 % | 95 % | 0.77 |
| 200 – 1.000 | 70 | 64 | 98 % | +15.2 % | 74 % | 92 % | 0.84 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +11.3 % | 60 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3359 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 263 | 0.9 % |
| Kaufpreis unter Minimum | 6080 | 21.7 % |
| ROI unter Minimum | 2277 | 8.1 % |
| ROI über Maximum (Ausreißer) | 9031 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4233 | 15.1 % |
| zu wenig Angebot im Orderbuch | 1103 | 3.9 % |
| keine ausreichende Historie | 1139 | 4.1 % |
| Tagesvolumen unter Minimum | 290 | 1.0 % |
| Volatilität zu hoch | 151 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 102 | 0.4 % |
