# Auswertung – 2027-01-02

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 19.12.2026 bis 30.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 117 | 116 | 94 % | +15.9 % | 82 % | 98 % | 0.79 |
| Historien-Modus | 117 | 116 | 94 % | +15.9 % | 82 % | 98 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 21 | 21 | 95 % | +18.4 % | 90 % | 100 % | 0.67 |
| gelb | 89 | 88 | 95 % | +14.7 % | 80 % | 98 % | 0.80 |
| rot | 7 | 7 | 83 % | +16.4 % | 83 % | 100 % | 1.05 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 76 | 75 | 94 % | +13.2 % | 85 % | 99 % | 0.88 |
| 20 % – 35 % | 33 | 33 | 94 % | +24.8 % | 74 % | 97 % | 0.67 |
| 35 % – 60 % | 3 | 3 | 100 % | +44.3 % | 100 % | 100 % | 2.03 |
| 60 % – 100 % | 5 | 5 | 100 % | +78.1 % | 80 % | 100 % | 1.14 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 4 | 4 | 100 % | +24.1 % | 50 % | 75 % | 0.72 |
| 2 % – 4 % | 20 | 20 | 100 % | +15.9 % | 89 % | 100 % | 0.67 |
| 4 % – 7 % | 93 | 92 | 93 % | +15.8 % | 82 % | 99 % | 0.81 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 33 | 32 | 96 % | +24.7 % | 71 % | 97 % | 0.71 |
| 200 – 1.000 | 57 | 57 | 95 % | +15.3 % | 89 % | 100 % | 0.79 |
| 1.000 – 5.000 | 11 | 11 | 78 % | +8.7 % | 56 % | 91 % | 0.37 |
| 5.000 – 20.000 | 16 | 16 | 100 % | +18.9 % | 92 % | 100 % | 1.06 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3370 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 322 | 1.1 % |
| Kaufpreis unter Minimum | 6045 | 21.6 % |
| ROI unter Minimum | 2230 | 8.0 % |
| ROI über Maximum (Ausreißer) | 9115 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4145 | 14.8 % |
| zu wenig Angebot im Orderbuch | 1117 | 4.0 % |
| keine ausreichende Historie | 1122 | 4.0 % |
| Tagesvolumen unter Minimum | 296 | 1.1 % |
| Volatilität zu hoch | 155 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 111 | 0.4 % |
