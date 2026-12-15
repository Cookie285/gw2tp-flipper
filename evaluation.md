# Auswertung – 2026-12-15

Rückblick auf frühere Einkaufslisten anhand der stündlichen Snapshots. Grundlage für das Feintuning der Schwellwerte in `config.yaml` (Phase 5).

Ausgewertet: 12 Listen vom 01.12.2026 bis 12.12.2026.

## Gesamt

| | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| alle | 116 | 107 | 97 % | +16.4 % | 79 % | 95 % | 0.81 |
| Historien-Modus | 116 | 107 | 97 % | +16.4 % | 79 % | 95 % | 0.81 |

## Nach Ampel

| Ampel | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| grün | 31 | 28 | 96 % | +20.3 % | 80 % | 100 % | 0.74 |
| gelb | 83 | 77 | 97 % | +14.6 % | 77 % | 93 % | 0.84 |
| rot | 2 | 2 | 100 % | +21.7 % | 100 % | 100 % | 0.70 |

## Nach geplanter ROI

| geplanter ROI | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 % – 20 % | 62 | 59 | 98 % | +13.5 % | 81 % | 95 % | 0.82 |
| 20 % – 35 % | 40 | 35 | 94 % | +20.5 % | 76 % | 97 % | 0.84 |
| 35 % – 60 % | 8 | 7 | 100 % | +39.1 % | 50 % | 100 % | 0.74 |
| 60 % – 100 % | 3 | 3 | 100 % | +84.3 % | 100 % | 100 % | 0.50 |
| ≥ 100 % | 3 | 3 | 100 % | +129.3 % | 100 % | 67 % | 0.73 |

## Nach Volatilität (CV)

| Volatilität (CV) | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 % – 2 % | 2 | 1 | 100 % | +9.7 % | 100 % | 100 % | 0.67 |
| 2 % – 4 % | 18 | 16 | 92 % | +18.9 % | 77 % | 100 % | 0.51 |
| 4 % – 7 % | 96 | 90 | 98 % | +15.6 % | 79 % | 94 % | 0.84 |

## Nach Tagesvolumen

| Tagesvolumen | Positionen | mit Daten | profitabel nach 48 h | Median-ROI 48 h | Preis gehalten | Gebot überholt (24 h) | Volumen beobachtet/geschätzt |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 – 200 | 37 | 34 | 94 % | +20.2 % | 94 % | 97 % | 0.76 |
| 200 – 1.000 | 65 | 59 | 98 % | +15.0 % | 74 % | 93 % | 0.83 |
| 1.000 – 5.000 | 9 | 9 | 100 % | +11.3 % | 57 % | 100 % | 0.64 |
| 5.000 – 20.000 | 5 | 5 | 100 % | +15.3 % | 60 % | 100 % | 1.02 |

**Lesehilfe:** *profitabel nach 48 h* = Kauf zum geplanten Gebot und Verkauf zum dann günstigsten Angebot − 1 wäre nach Gebühren im Plus gewesen. *Preis gehalten* = günstigstes Angebot höchstens 5 % unter dem geplanten Verkaufspreis. *Gebot überholt* = jemand bot binnen 24 h mehr. *Volumen* < 1 heißt: Die Schätzung war zu optimistisch.

## Filter-Trichter der heutigen Analyse

| Filter | Items | Anteil |
|---|---:|---:|
| kein Kaufgebot oder kein Verkaufsangebot | 3344 | 11.9 % |
| kein Spread nach Über-/Unterbieten | 304 | 1.1 % |
| Kaufpreis unter Minimum | 6066 | 21.6 % |
| ROI unter Minimum | 2219 | 7.9 % |
| ROI über Maximum (Ausreißer) | 9048 | 32.3 % |
| zu wenig Nachfrage im Orderbuch | 4254 | 15.2 % |
| zu wenig Angebot im Orderbuch | 1106 | 3.9 % |
| keine ausreichende Historie | 1156 | 4.1 % |
| Tagesvolumen unter Minimum | 263 | 0.9 % |
| Volatilität zu hoch | 157 | 0.6 % |
| Abwärtstrend | 1 | 0.0 % |
| besteht alle budgetunabhängigen Filter | 111 | 0.4 % |
