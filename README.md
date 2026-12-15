# Incanto Fuzja — specyfikacja systemu (etap 1 R&D)

**Status:** CONCEPT ONLY — Kein physischer EEG-Prototyp. Nie istnieje fizyczny prototyp, nie ma patentów, pomiarów ani certyfikacji.

Specyfikacja systemu asystującego BCI (dry EEG, 8 elektrod, zmywalna opaska + zegarek + fuzja sensorów) dla osób z ograniczeniami ruchu i mowy. Etap 1 R&D — dokument, na podstawie którego można ocenić wykonalność, ryzyka i koszt etapów 2–4.

## Co to jest

System zamienia wykrywalną intencję użytkownika (uwaga, wyobrażenie ruchu, potwierdzenie) w bezpieczną, odwracalną akcję w otoczeniu — głos, światło, muzyka — z potwierdzeniem przed wykonaniem i możliwością wycofania zgody w każdej chwili. Katalog akcji jest zamknięty i bezpieczny. System nie czyta myśli, nie diagnozuje, nie monitoruje stanu zdrowia.

Pełna specyfikacja: [`SPEC.md`](SPEC.md) (wersja 0.1, 2026-12-15). Publiczne zbiory EEG do etapu 2: [`DATASETS.md`](DATASETS.md).

## Status

| Etap | Zakres | Status |
|---|---|---|
| 1. Specyfikacja | problem, architektura, bezpieczeństwo, zgodność, ryzyka, budżet | **zamknięty** (2026-12-15) — finansowany z własnych środków |
| 2. Symulacja dekodera | dekoder intencji na publicznych zbiorach EEG; mapowanie AI Act/GDPR | planowany |
| 3. Prototyp elektroniki | opaska + zegarek z gotowych modułów + decyzja MDR | planowany |
| 4. Testy bezpieczeństwa i wygody | noszenie, kalibracja, fałszywe propozycje, awarie | planowany |

Soczewka z kamerą nie wchodzi w etapy 1–4 (faza 2, poza zakresem tego R&D).

## Czego szukam

Grant R&D / technologia asystująca na etapy 2–4. Szacunkowy rząd wielkości: **15 000–40 000 EUR** (szczegóły w [`SPEC.md`](SPEC.md), sekcja 8). Bez badań klinicznych, bez soczewki.

Decyzja regulacyjna: etap 1–2 **non-medical** (technologia asystująca, bez twierdzeń medycznych). Decyzja o ścieżce MDR (Medical Device Regulation) zapada na etapie 3, po wynikach symulacji i prototypu, z opinią zewnętrzną.

Nie szukam: inwestora na wyłączność, partnera biznesowego, „pomocy w grancie" za opłatą z góry.

## Czego ten projekt nie robi

- Nie czyta myśli ani treści wewnętrznego monologu.
- Nie diagnozuje chorób, nie wykrywa napadów, nie ocenia stanu zdrowia.
- Nie podejmuje działań nieodwracalnych ani niebezpiecznych (drzwi, ogrzewanie, płatności).
- Nie wysyła surowych danych EEG do chmury jako domyślnego trybu.
- Nie zastępuje opiekuna ani komunikacji z ludźmi.

## Zasady komunikacji

- Zawsze: CONCEPT ONLY — Kein physischer EEG-Prototyp (do czasu prototypu etapu 3).
- Nigdy: „czytanie myśli", liczby skuteczności bez pomiarów, twierdzenia medyczne na etapie non-medical, certyfikacje, których nie ma.
- Zawsze: użytkownik potwierdza akcję; system ma prawo się mylić i obowiązek o tym mówić.

## Kontakt

Paulina Jakubowska · INCANTO / Perceptio Neuro Labs · Monheim am Rhein, Niemcy
ojjja@ojjja.de · [ojjja.online](https://ojjja.online)

## Licencja

Dokument: [CC BY 4.0](LICENSE) — cytowanie i udostępnianie dozwolone z atrybucją.
