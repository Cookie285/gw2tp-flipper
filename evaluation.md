# Auswertung – 2026-12-14

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 30.11.2026 bis 11.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 113 | 105 | 97 % | +16.4 % | 80 % | 95 % | 0.79 |
| Historien-Modus | 113 | 105 | 97 % | +16.4 % | 80 % | 95 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 33 | 31 | 97 % | +20.5 % | 83 % | 100 % | 0.74 |
| gelb | 78 | 72 | 97 % | +14.6 % | 78 % | 93 % | 0.82 |
| rot | 2 | 2 | 100 % | +21.7 % | 100 % | 100 % | 0.70 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 62 | 59 | 98 % | +13.6 % | 83 % | 95 % | 0.79 |
| 20 % – 35 % | 37 | 33 | 94 % | +20.3 % | 76 % | 97 % | 0.85 |
| 35 % – 60 % | 9 | 8 | 100 % | +42.6 % | 57 % | 100 % | 0.75 |
| 60 % – 100 % | 2 | 2 | 100 % | +75.0 % | 100 % | 100 % | 1.13 |
| ≥ 100 % | 3 | 3 | 100 % | +129.3 % | 100 % | 67 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 20 | 18 | 94 % | +20.3 % | 81 % | 100 % | 0.61 |
| 4 % – 7 % | 91 | 86 | 98 % | +15.4 % | 79 % | 94 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 40 | 37 | 94 % | +20.3 % | 94 % | 97 % | 0.78 |
| 200 – 1.000 | 59 | 54 | 98 % | +15.0 % | 73 % | 92 % | 0.81 |
| 1.000 – 5.000 | 9 | 9 | 100 % | +12.8 % | 62 % | 100 % | 0.64 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3346 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 261 | 0.9 % |
| Kaufpreis unter Minimum | 6098 | 21.8 % |
| ROI unter Minimum | 2111 | 7.5 % |
| ROI über Maximum (Ausreißer) | 9043 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4281 | 15.3 % |
| zu wenig Angebot im Orderbuch | 1142 | 4.1 % |
| keine ausreichende Historie | 1183 | 4.2 % |
| Tagesvolumen unter Minimum | 279 | 1.0 % |
| Volatilität zu hoch | 175 | 0.6 % |
| Abwärtstrend | 2 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
