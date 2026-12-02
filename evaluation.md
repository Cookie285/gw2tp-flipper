# Auswertung – 2026-12-02

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 18.11.2026 bis 29.11.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 105 | 104 | 97 % | +16.2 % | 81 % | 88 % | 0.69 |
| Historien-Modus | 105 | 104 | 97 % | +16.2 % | 81 % | 88 % | 0.69 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 20 | 20 | 95 % | +17.7 % | 85 % | 80 % | 0.41 |
| gelb | 70 | 69 | 97 % | +15.3 % | 80 % | 91 % | 0.75 |
| rot | 15 | 15 | 100 % | +16.0 % | 79 % | 80 % | 0.65 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 75 | 74 | 97 % | +14.4 % | 83 % | 89 % | 0.80 |
| 20 % – 35 % | 17 | 17 | 93 % | +22.1 % | 60 % | 94 % | 0.49 |
| 35 % – 60 % | 5 | 5 | 100 % | +36.4 % | 100 % | 80 % | 0.68 |
| 60 % – 100 % | 3 | 3 | 100 % | +71.6 % | 100 % | 100 % | 0.26 |
| ≥ 100 % | 5 | 5 | 100 % | +159.2 % | 80 % | 40 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 5 | 100 % | +15.1 % | 100 % | 60 % | 0.18 |
| 2 % – 4 % | 17 | 17 | 94 % | +14.2 % | 94 % | 76 % | 0.46 |
| 4 % – 7 % | 83 | 82 | 97 % | +17.1 % | 76 % | 91 % | 0.72 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 70 | 70 | 99 % | +17.7 % | 88 % | 86 % | 0.65 |
| 200 – 1.000 | 24 | 23 | 95 % | +13.3 % | 70 % | 91 % | 0.77 |
| 1.000 – 5.000 | 9 | 9 | 86 % | +6.1 % | 43 % | 89 % | 0.75 |
| 5.000 – 20.000 | 1 | 1 | 100 % | +8.0 % | 0 % | 100 % | 0.80 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3301 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 253 | 0.9 % |
| Kaufpreis unter Minimum | 6119 | 21.8 % |
| ROI unter Minimum | 2287 | 8.2 % |
| ROI über Maximum (Ausreißer) | 6296 | 22.5 % |
| zu wenig Nachfrage im Orderbuch | 5945 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1652 | 5.9 % |
| keine ausreichende Historie | 1482 | 5.3 % |
| Tagesvolumen unter Minimum | 404 | 1.4 % |
| Volatilität zu hoch | 148 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 121 | 0.4 % |
