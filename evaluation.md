# Auswertung – 2026-12-11

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 27.11.2026 bis 09.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 117 | 96 % | +16.8 % | 79 % | 96 % | 0.79 |
| Historien-Modus | 123 | 117 | 96 % | +16.8 % | 79 % | 96 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 38 | 36 | 97 % | +20.5 % | 85 % | 94 % | 0.65 |
| gelb | 79 | 75 | 95 % | +14.1 % | 74 % | 96 % | 0.86 |
| rot | 6 | 6 | 100 % | +21.4 % | 100 % | 100 % | 0.74 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 76 | 73 | 97 % | +13.7 % | 81 % | 97 % | 0.81 |
| 20 % – 35 % | 31 | 29 | 92 % | +20.5 % | 77 % | 100 % | 0.79 |
| 35 % – 60 % | 8 | 7 | 100 % | +36.4 % | 57 % | 100 % | 0.74 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 57 % | 0.06 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 20 | 18 | 94 % | +19.5 % | 88 % | 100 % | 0.58 |
| 4 % – 7 % | 100 | 97 | 97 % | +15.4 % | 77 % | 96 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 48 | 46 | 95 % | +18.9 % | 93 % | 98 % | 0.74 |
| 200 – 1.000 | 58 | 54 | 98 % | +15.1 % | 76 % | 93 % | 0.81 |
| 1.000 – 5.000 | 11 | 11 | 91 % | +8.0 % | 45 % | 100 % | 0.64 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3320 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 253 | 0.9 % |
| Kaufpreis unter Minimum | 6099 | 21.8 % |
| ROI unter Minimum | 2165 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9027 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4303 | 15.4 % |
| zu wenig Angebot im Orderbuch | 1143 | 4.1 % |
| keine ausreichende Historie | 1165 | 4.2 % |
| Tagesvolumen unter Minimum | 297 | 1.1 % |
| Volatilität zu hoch | 158 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 97 | 0.3 % |
