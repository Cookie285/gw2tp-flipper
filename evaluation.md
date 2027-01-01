# Auswertung – 2027-01-01

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 18.12.2026 bis 30.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 124 | 123 | 94 % | +15.8 % | 81 % | 98 % | 0.79 |
| Historien-Modus | 124 | 123 | 94 % | +15.8 % | 81 % | 98 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 24 | 96 % | +21.1 % | 92 % | 100 % | 0.66 |
| gelb | 93 | 92 | 94 % | +14.1 % | 78 % | 97 % | 0.80 |
| rot | 7 | 7 | 83 % | +16.4 % | 83 % | 100 % | 1.05 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 80 | 79 | 93 % | +13.0 % | 83 % | 97 % | 0.88 |
| 20 % – 35 % | 34 | 34 | 94 % | +24.8 % | 75 % | 97 % | 0.68 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 7 | 7 | 100 % | +81.2 % | 86 % | 100 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +31.4 % | 60 % | 80 % | 0.67 |
| 2 % – 4 % | 20 | 20 | 100 % | +15.9 % | 89 % | 100 % | 0.67 |
| 4 % – 7 % | 99 | 98 | 92 % | +15.3 % | 81 % | 98 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 39 | 38 | 94 % | +24.2 % | 71 % | 95 % | 0.71 |
| 200 – 1.000 | 58 | 58 | 95 % | +15.2 % | 89 % | 100 % | 0.79 |
| 1.000 – 5.000 | 11 | 11 | 78 % | +8.7 % | 56 % | 91 % | 0.37 |
| 5.000 – 20.000 | 16 | 16 | 100 % | +18.9 % | 92 % | 100 % | 1.06 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3365 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 304 | 1.1 % |
| Kaufpreis unter Minimum | 6063 | 21.6 % |
| ROI unter Minimum | 2197 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9142 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4136 | 14.8 % |
| zu wenig Angebot im Orderbuch | 1136 | 4.1 % |
| keine ausreichende Historie | 1135 | 4.0 % |
| Tagesvolumen unter Minimum | 296 | 1.1 % |
| Volatilität zu hoch | 142 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 112 | 0.4 % |
