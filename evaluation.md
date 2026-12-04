# Auswertung – 2026-12-04

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 13 Listen vom 20.11.2026 bis 02.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 111 | 111 | 96 % | +16.2 % | 81 % | 88 % | 0.77 |
| Historien-Modus | 111 | 111 | 96 % | +16.2 % | 81 % | 88 % | 0.77 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 27 | 27 | 96 % | +20.5 % | 89 % | 85 % | 0.60 |
| gelb | 73 | 73 | 96 % | +15.2 % | 79 % | 90 % | 0.79 |
| rot | 11 | 11 | 100 % | +15.6 % | 70 % | 82 % | 0.71 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 75 | 75 | 96 % | +14.5 % | 85 % | 91 % | 0.84 |
| 20 % – 35 % | 24 | 24 | 95 % | +21.0 % | 64 % | 96 % | 0.66 |
| 35 % – 60 % | 5 | 5 | 100 % | +42.6 % | 100 % | 80 % | 0.77 |
| 60 % – 100 % | 1 | 1 | 100 % | +70.4 % | 100 % | 100 % | 0.00 |
| ≥ 100 % | 6 | 6 | 100 % | +161.0 % | 83 % | 33 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 20 | 20 | 95 % | +15.6 % | 95 % | 80 % | 0.67 |
| 4 % – 7 % | 88 | 88 | 96 % | +16.4 % | 77 % | 92 % | 0.78 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 70 | 70 | 97 % | +17.7 % | 90 % | 86 % | 0.70 |
| 200 – 1.000 | 27 | 27 | 96 % | +13.3 % | 71 % | 93 % | 0.82 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3303 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 251 | 0.9 % |
| Kaufpreis unter Minimum | 6087 | 21.7 % |
| ROI unter Minimum | 2178 | 7.8 % |
| ROI über Maximum (Ausreißer) | 6345 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5937 | 21.2 % |
| zu wenig Angebot im Orderbuch | 1711 | 6.1 % |
| keine ausreichende Historie | 1544 | 5.5 % |
| Tagesvolumen unter Minimum | 398 | 1.4 % |
| Volatilität zu hoch | 152 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 103 | 0.4 % |
