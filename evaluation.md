# Auswertung – 2026-12-23

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 09.12.2026 bis 20.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 110 | 101 | 95 % | +15.2 % | 77 % | 93 % | 0.82 |
| Historien-Modus | 110 | 101 | 95 % | +15.2 % | 77 % | 93 % | 0.82 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 16 | 13 | 91 % | +23.8 % | 82 % | 100 % | 0.81 |
| gelb | 83 | 77 | 97 % | +15.1 % | 77 % | 91 % | 0.79 |
| rot | 11 | 11 | 78 % | +13.3 % | 67 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 66 | 65 | 93 % | +13.3 % | 72 % | 92 % | 0.83 |
| 20 % – 35 % | 32 | 25 | 96 % | +21.4 % | 78 % | 96 % | 0.87 |
| 35 % – 60 % | 4 | 3 | 100 % | +66.9 % | 100 % | 100 % | 0.75 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 13 | 10 | 86 % | +10.2 % | 57 % | 100 % | 1.64 |
| 4 % – 7 % | 92 | 88 | 95 % | +15.2 % | 78 % | 92 % | 0.82 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 42 | 37 | 94 % | +16.7 % | 79 % | 91 % | 0.79 |
| 200 – 1.000 | 58 | 54 | 94 % | +15.0 % | 76 % | 94 % | 0.83 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +10.2 % | 80 % | 86 % | 0.89 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.32 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3366 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 286 | 1.0 % |
| Kaufpreis unter Minimum | 6083 | 21.7 % |
| ROI unter Minimum | 2157 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9101 | 32.5 % |
| zu wenig Nachfrage im Orderbuch | 4197 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1135 | 4.0 % |
| keine ausreichende Historie | 1159 | 4.1 % |
| Tagesvolumen unter Minimum | 292 | 1.0 % |
| Volatilität zu hoch | 144 | 0.5 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 108 | 0.4 % |
