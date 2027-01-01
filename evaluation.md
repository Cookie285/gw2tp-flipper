# Auswertung – 2027-01-01

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 18.12.2026 bis 29.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 114 | 113 | 94 % | +16.0 % | 82 % | 97 % | 0.79 |
| Historien-Modus | 114 | 113 | 94 % | +16.0 % | 82 % | 97 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 23 | 23 | 100 % | +23.8 % | 96 % | 100 % | 0.66 |
| gelb | 85 | 84 | 93 % | +14.0 % | 77 % | 96 % | 0.80 |
| rot | 6 | 6 | 80 % | +17.5 % | 80 % | 100 % | 0.99 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 74 | 73 | 92 % | +13.0 % | 82 % | 97 % | 0.88 |
| 20 % – 35 % | 30 | 30 | 96 % | +26.1 % | 79 % | 97 % | 0.67 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 7 | 7 | 100 % | +81.2 % | 86 % | 100 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +31.4 % | 60 % | 80 % | 0.67 |
| 2 % – 4 % | 19 | 19 | 100 % | +16.0 % | 88 % | 100 % | 0.67 |
| 4 % – 7 % | 90 | 89 | 93 % | +15.7 % | 81 % | 98 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 37 | 36 | 94 % | +24.7 % | 69 % | 94 % | 0.75 |
| 200 – 1.000 | 52 | 52 | 96 % | +14.9 % | 92 % | 100 % | 0.79 |
| 1.000 – 5.000 | 10 | 10 | 75 % | +8.2 % | 50 % | 90 % | 0.37 |
| 5.000 – 20.000 | 15 | 15 | 100 % | +17.6 % | 91 % | 100 % | 1.10 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3381 | 12.1 % |
| kein Spread nach Über-/Unterbieten | 298 | 1.1 % |
| Kaufpreis unter Minimum | 6067 | 21.6 % |
| ROI unter Minimum | 2188 | 7.8 % |
| ROI über Maximum (Ausreißer) | 9139 | 32.6 % |
| zu wenig Nachfrage im Orderbuch | 4116 | 14.7 % |
| zu wenig Angebot im Orderbuch | 1136 | 4.1 % |
| keine ausreichende Historie | 1136 | 4.1 % |
| Tagesvolumen unter Minimum | 304 | 1.1 % |
| Volatilität zu hoch | 151 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 112 | 0.4 % |
