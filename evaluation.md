# Auswertung – 2026-12-13

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 29.11.2026 bis 10.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 106 | 96 % | +16.2 % | 78 % | 94 % | 0.79 |
| Historien-Modus | 113 | 106 | 96 % | +16.2 % | 78 % | 94 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 36 | 34 | 94 % | +20.4 % | 81 % | 94 % | 0.70 |
| gelb | 74 | 69 | 97 % | +14.3 % | 75 % | 94 % | 0.82 |
| rot | 3 | 3 | 100 % | +15.1 % | 100 % | 100 % | 0.61 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 63 | 61 | 98 % | +13.7 % | 82 % | 95 % | 0.80 |
| 20 % – 35 % | 36 | 32 | 91 % | +20.3 % | 72 % | 100 % | 0.80 |
| 35 % – 60 % | 8 | 7 | 100 % | +39.1 % | 50 % | 100 % | 0.77 |
| 60 % – 100 % | 1 | 1 | 100 % | +60.3 % | 100 % | 100 % | 1.75 |
| ≥ 100 % | 5 | 5 | 100 % | +129.3 % | 100 % | 40 % | 0.09 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 2 | 100 % | +55.7 % | 100 % | 50 % | 0.38 |
| 2 % – 4 % | 21 | 19 | 88 % | +18.9 % | 76 % | 100 % | 0.64 |
| 4 % – 7 % | 89 | 85 | 98 % | +15.3 % | 78 % | 94 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 42 | 39 | 92 % | +19.6 % | 92 % | 97 % | 0.78 |
| 200 – 1.000 | 56 | 52 | 98 % | +14.8 % | 73 % | 90 % | 0.80 |
| 1.000 – 5.000 | 10 | 10 | 100 % | +11.3 % | 56 % | 100 % | 0.69 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3340 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 281 | 1.0 % |
| Kaufpreis unter Minimum | 6092 | 21.7 % |
| ROI unter Minimum | 2131 | 7.6 % |
| ROI über Maximum (Ausreißer) | 9033 | 32.2 % |
| zu wenig Nachfrage im Orderbuch | 4289 | 15.3 % |
| zu wenig Angebot im Orderbuch | 1149 | 4.1 % |
| keine ausreichende Historie | 1175 | 4.2 % |
| Tagesvolumen unter Minimum | 281 | 1.0 % |
| Volatilität zu hoch | 152 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 105 | 0.4 % |
