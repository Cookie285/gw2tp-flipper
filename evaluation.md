# Auswertung – 2026-12-10

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 26.11.2026 bis 07.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 112 | 95 % | +15.5 % | 76 % | 94 % | 0.79 |
| Historien-Modus | 113 | 112 | 95 % | +15.5 % | 76 % | 94 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 33 | 33 | 97 % | +20.5 % | 87 % | 94 % | 0.65 |
| gelb | 74 | 73 | 94 % | +13.7 % | 71 % | 95 % | 0.85 |
| rot | 6 | 6 | 100 % | +14.5 % | 80 % | 83 % | 0.88 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 73 | 72 | 95 % | +13.7 % | 79 % | 94 % | 0.82 |
| 20 % – 35 % | 26 | 26 | 92 % | +20.3 % | 68 % | 100 % | 0.83 |
| 35 % – 60 % | 6 | 6 | 100 % | +39.5 % | 67 % | 100 % | 0.72 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 7 | 7 | 100 % | +159.2 % | 86 % | 57 % | 0.06 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 17 | 17 | 93 % | +18.9 % | 87 % | 100 % | 0.61 |
| 4 % – 7 % | 94 | 93 | 95 % | +14.8 % | 74 % | 94 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 49 | 49 | 96 % | +18.5 % | 92 % | 96 % | 0.74 |
| 200 – 1.000 | 49 | 48 | 95 % | +14.1 % | 71 % | 92 % | 0.89 |
| 1.000 – 5.000 | 11 | 11 | 91 % | +6.4 % | 36 % | 91 % | 0.75 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.3 % | 33 % | 100 % | 1.02 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3301 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 260 | 0.9 % |
| Kaufpreis unter Minimum | 6109 | 21.8 % |
| ROI unter Minimum | 2153 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9003 | 32.1 % |
| zu wenig Nachfrage im Orderbuch | 4342 | 15.5 % |
| zu wenig Angebot im Orderbuch | 1128 | 4.0 % |
| keine ausreichende Historie | 1169 | 4.2 % |
| Tagesvolumen unter Minimum | 290 | 1.0 % |
| Volatilität zu hoch | 166 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
