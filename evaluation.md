# Auswertung – 2026-12-21

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 07.12.2026 bis 19.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 120 | 108 | 96 % | +15.3 % | 80 % | 92 % | 0.79 |
| Historien-Modus | 120 | 108 | 96 % | +15.3 % | 80 % | 92 % | 0.79 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 24 | 20 | 94 % | +20.3 % | 78 % | 100 % | 0.65 |
| gelb | 87 | 79 | 99 % | +15.1 % | 83 % | 90 % | 0.78 |
| rot | 9 | 9 | 75 % | +14.2 % | 62 % | 100 % | 1.07 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 68 | 95 % | +13.4 % | 77 % | 91 % | 0.80 |
| 20 % – 35 % | 35 | 27 | 96 % | +21.7 % | 88 % | 96 % | 0.85 |
| 35 % – 60 % | 6 | 5 | 100 % | +42.6 % | 50 % | 100 % | 0.74 |
| 60 % – 100 % | 8 | 8 | 100 % | +91.2 % | 100 % | 88 % | 0.40 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 5 | 3 | 100 % | +93.7 % | 100 % | 100 % | 0.24 |
| 2 % – 4 % | 13 | 9 | 86 % | +14.9 % | 57 % | 100 % | 0.26 |
| 4 % – 7 % | 102 | 96 | 97 % | +15.3 % | 82 % | 92 % | 0.80 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 43 | 37 | 94 % | +19.1 % | 88 % | 91 % | 0.79 |
| 200 – 1.000 | 67 | 61 | 96 % | +15.0 % | 75 % | 92 % | 0.78 |
| 1.000 – 5.000 | 7 | 7 | 100 % | +14.6 % | 100 % | 100 % | 1.09 |
| 5.000 – 20.000 | 3 | 3 | 100 % | +15.1 % | 67 % | 100 % | 1.32 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3365 | 12.0 % |
| kein Spread nach Über-/Unterbieten | 271 | 1.0 % |
| Kaufpreis unter Minimum | 6087 | 21.7 % |
| ROI unter Minimum | 2278 | 8.1 % |
| ROI über Maximum (Ausreißer) | 9062 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4199 | 15.0 % |
| zu wenig Angebot im Orderbuch | 1086 | 3.9 % |
| keine ausreichende Historie | 1114 | 4.0 % |
| Tagesvolumen unter Minimum | 310 | 1.1 % |
| Volatilität zu hoch | 156 | 0.6 % |
| besteht alle budgetunabhängigen Filter | 101 | 0.4 % |
