# Auswertung – 2026-12-05

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 21.11.2026 bis 02.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 104 | 104 | 96 % | +16.1 % | 80 % | 89 % | 0.77 |
| Historien-Modus | 104 | 104 | 96 % | +16.1 % | 80 % | 89 % | 0.77 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 26 | 26 | 96 % | +20.5 % | 88 % | 85 % | 0.63 |
| gelb | 69 | 69 | 95 % | +15.1 % | 78 % | 91 % | 0.77 |
| rot | 9 | 9 | 100 % | +13.5 % | 62 % | 89 % | 0.79 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 71 | 71 | 96 % | +14.4 % | 84 % | 92 % | 0.81 |
| 20 % – 35 % | 23 | 23 | 95 % | +20.5 % | 62 % | 96 % | 0.67 |
| 35 % – 60 % | 4 | 4 | 100 % | +43.3 % | 100 % | 100 % | 0.83 |
| ≥ 100 % | 6 | 6 | 100 % | +161.0 % | 83 % | 33 % | 0.01 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 3 | 3 | 100 % | +101.6 % | 100 % | 33 % | 0.09 |
| 2 % – 4 % | 18 | 18 | 94 % | +15.6 % | 94 % | 89 % | 0.67 |
| 4 % – 7 % | 83 | 83 | 96 % | +16.1 % | 76 % | 92 % | 0.78 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 63 | 63 | 97 % | +17.6 % | 89 % | 87 % | 0.68 |
| 200 – 1.000 | 27 | 27 | 96 % | +13.3 % | 71 % | 93 % | 0.82 |
| 1.000 – 5.000 | 11 | 11 | 89 % | +6.4 % | 44 % | 91 % | 0.75 |
| 5.000 – 20.000 | 2 | 2 | 100 % | +21.8 % | 50 % | 100 % | 0.93 |
| ≥ 20.000 | 1 | 1 | 100 % | +10.7 % | 100 % | 100 % | 0.94 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3310 | 11.8 % |
| kein Spread nach Über-/Unterbieten | 235 | 0.8 % |
| Kaufpreis unter Minimum | 6118 | 21.8 % |
| ROI unter Minimum | 2224 | 7.9 % |
| ROI über Maximum (Ausreißer) | 6360 | 22.7 % |
| zu wenig Nachfrage im Orderbuch | 5922 | 21.1 % |
| zu wenig Angebot im Orderbuch | 1682 | 6.0 % |
| keine ausreichende Historie | 1495 | 5.3 % |
| Tagesvolumen unter Minimum | 393 | 1.4 % |
| Volatilität zu hoch | 148 | 0.5 % |
| besteht alle budgetunabhängigen Filter | 122 | 0.4 % |
