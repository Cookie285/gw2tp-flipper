# Auswertung – 2026-12-14

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 30.11.2026 bis 12.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 123 | 114 | 97 % | +16.6 % | 80 % | 96 % | 0.81 |
| Historien-Modus | 123 | 114 | 97 % | +16.6 % | 80 % | 96 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 35 | 32 | 97 % | +20.5 % | 83 % | 100 % | 0.74 |
| gelb | 86 | 80 | 97 % | +14.8 % | 78 % | 94 % | 0.84 |
| rot | 2 | 2 | 100 % | +21.7 % | 100 % | 100 % | 0.70 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 66 | 63 | 98 % | +13.6 % | 82 % | 95 % | 0.81 |
| 20 % – 35 % | 42 | 37 | 94 % | +20.5 % | 78 % | 97 % | 0.85 |
| 35 % – 60 % | 9 | 8 | 100 % | +42.6 % | 57 % | 100 % | 0.75 |
| 60 % – 100 % | 3 | 3 | 100 % | +84.3 % | 100 % | 100 % | 0.50 |
| ≥ 100 % | 3 | 3 | 100 % | +129.3 % | 100 % | 67 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 21 | 19 | 94 % | +20.3 % | 81 % | 100 % | 0.61 |
| 4 % – 7 % | 100 | 94 | 98 % | +15.6 % | 80 % | 95 % | 0.83 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 42 | 39 | 95 % | +20.3 % | 95 % | 97 % | 0.78 |
| 200 – 1.000 | 66 | 60 | 98 % | +15.0 % | 74 % | 93 % | 0.82 |
| 1.000 – 5.000 | 10 | 10 | 100 % | +12.8 % | 62 % | 100 % | 0.72 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3352 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 278 | 1.0 % |
| Kaufpreis unter Minimum | 6084 | 21.7 % |
| ROI unter Minimum | 2146 | 7.7 % |
| ROI über Maximum (Ausreißer) | 9048 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4270 | 15.2 % |
| zu wenig Angebot im Orderbuch | 1127 | 4.0 % |
| keine ausreichende Historie | 1178 | 4.2 % |
| Tagesvolumen unter Minimum | 278 | 1.0 % |
| Volatilität zu hoch | 163 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 104 | 0.4 % |
