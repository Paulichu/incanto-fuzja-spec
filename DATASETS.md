# Incanto Fuzja etap 2 — publiczne zbiory EEG do symulacji dekodera

Research 2026-12-15. Licencje zweryfikowane w sieci (źródła przy każdym zbiorze);
przed pobraniem i publikacją wyników potwierdzić licencję na stronie źródłowej.
Zasada etapu 2: nie redystrybuujemy danych — publikujemy kod, metody i metryki,
dane pobiera każdy sam ze źródła.

**Kryteria wyboru zbiorów:** (a) publiczna licencja zezwalająca na użycie
badawcze, (b) motor imagery lub intencja vs. spoczynek, (c) co najmniej
10 osób dla testu generalizacji (wyjątek: benchmark BCI IV 2a, 9 osób,
klasyczny punkt odniesienia), (d) dostępność bez opłat.

**Redukcja kanałów:** opaska Incanto ma 8 elektrod. W etapie 2 każdy zbiór
jest analizowany w dwóch wariantach: pełny układ kanałów oraz zredukowany
do 8 pozycji najbliższych układowi opaski (wybór pozycji 10–20 nad korą
ruchową; dokładny zestaw do decyzji w etapie 2 na podstawie wyników).
Różnica wyników między wariantami jest jedną z metryk raportu.

**Koszt obliczeń (szacunek):** trening i walidacja dekodera na jednym zbiorze
to rząd 1–10 h CPU (klasyczne metody: CSP + LDA / Riemannian geometry,
bez GPU); cały etap 2 (5 zbiorów, warianty kanałów, walidacja krzyżowa)
szacunkowo 50–200 h CPU na zwykłym komputerze. Koszt etapu 2 to czas
i obliczenia, nie dane.

## 1. BCI Competition IV, data set 2a (BNCI Horizon 001-2014)
- **Co zawiera:** wyobrażenie ruchu (motor imagery) 4 klasy — lewa ręka, prawa
  ręka, obie stopy, język; 9 osób, 2 sesje, 288 prób/sesję; 22 kanały EEG
  + 3 EOG, 250 Hz. Klasyczny benchmark dekoderów intencji.
- **Licencja:** CC BY-ND 4.0 (licencjodawca: Institute for Knowledge Discovery,
  Graz University of Technology). Użycie i udostępnianie oryginału z atrybucją
  dozwolone; **nie wolno dystrybuować kopii zmodyfikowanych/przetworzonych**
  (filtrowanych, epokowanych) — w raporcie etapu 2 publikujemy więc tylko kod
  i wyniki, nie przetworzone dane.
- **Model a ND:** model wytrenowany na BCI IV 2a nie będzie publikowany jako
  plik wag — publikujemy kod treningu i metryki, model odtwarza każdy sam
  z danych pobranych ze źródła.
- **Link:** https://bnci-horizon-2020.eu/database/data-sets (pozycja
  „1. Four class motor imagery (001-2014)"); dostęp przez MOABB jako
  BNCI2014_001: https://moabb.neurotechx.com/docs/generated/moabb.datasets.BNCI2014_001.html
- **Przydatność dla Incanto:** bezpośrednia — 4 klasy intencji.
- **Redukcja do 8 kanałów:** wybór 8 pozycji 10–20 z 22 (okolice C3/Cz/C4),
  porównanie pełny vs. 8 kanałów.

## 2. PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB) v1.0.0
- **Co zawiera:** ponad 1500 nagrań 1–2 min, 109 ochotników, ruch rzeczywisty
  i wyobrażony (ręce, stopy), 64 kanały, 160 Hz, system BCI2000.
- **Licencja:** Open Data Commons Attribution License v1.0 (ODC-By 1.0) —
  wolne użycie, modyfikacja i redystrybucja z atrybucją (Schalk i in.).
  DOI: 10.13026/C28G6P.
- **Link:** https://physionet.org/content/eegmmidb/1.0.0/
- **Przydatność:** duża liczba osób = test generalizacji dekodera między
  użytkownikami.
- **Redukcja do 8 kanałów:** z 64 kanałów wybór 8 pozycji opaski; pomiar,
  ile traci się względem pełnego układu.

## 3. OpenNeuro ds004362 — ta sama baza w formacie BIDS
- **Co zawiera:** EEGMMIDB przepakowane do formatu BIDS, 109 osób,
  1526 nagrań, 64 kanały.
- **Licencja:** CC0 — zweryfikowana 2026-12-15 w metadanych zbioru
  (EEGDash/OpenNeuro, DOI: 10.18112/openneuro.ds004362.v1.0.0); mimo to
  cytujemy oryginalnych autorów.
- **Link:** https://openneuro.org/datasets/ds004362
- **Przydatność:** format BIDS ułatwia odtwarzalność raportu etapu 2
  (standardowe narzędzia MNE-Python).
- **Redukcja do 8 kanałów:** jak w zbiorze 2 (ten sam materiał, format BIDS).

## 4. OpenNeuro ds003810 — Motor Imagery vs Rest, tani system EEG
- **Co zawiera:** wyobrażenie ruchu vs spoczynek, nagrane niskokosztowym
  systemem EEG; 10 osób, 50 nagrań.
- **Licencja:** CC0 — zweryfikowana 2026-12-15 w metadanych zbioru
  (EEGDash/OpenNeuro, DOI: 10.18112/openneuro.ds003810.v2.0.2).
- **Link:** https://openneuro.org/datasets/ds003810
- **Przydatność:** najbliższy realiom domowej, taniej opaski dry-EEG —
  pokazuje jakość sygnału poza laboratorium; scenariusz „intencja vs brak
  intencji" odpowiada maszynie stanów propozycja→potwierdzenie.
- **Redukcja do 8 kanałów:** układ niskokosztowego systemu jest już bliski
  opasce; w etapie 2 porównanie dostępnych kanałów z docelowymi 8 pozycjami.

## 5. OpenNeuro ds005342 — motor imagery offline/online, siedzenie i stanie
- **Co zawiera:** EEG podczas wyobrażenia ruchu w warunkach offline i online,
  pozycja siedząca i stojąca; 32 osoby, 32 nagrania.
- **Licencja:** CC0 — zweryfikowana 2026-12-15 w metadanych zbioru
  (EEGDash/OpenNeuro, DOI: 10.18112/openneuro.ds005342.v1.0.3).
- **Link:** https://openneuro.org/datasets/ds005342
- **Przydatność:** warunek online i zmiana pozycji ciała = artefakty ruchu,
  które w Incanto ma wykrywać zegarek; dobry test odporności dekodera.
- **Redukcja do 8 kanałów:** wybór 8 pozycji 10–20 z dostępnego układu,
  porównanie pełny vs. 8 kanałów osobno dla siedzenia i stania.

## Wniosek do etapu 2
Start od zbiorów 2/3 (ODC-By/CC0, dużo osób) i 1 (benchmark 4 klas,
uwaga na ND — bez dystrybucji przetworzonych kopii i bez publikacji wag
modelu), potem 4 i 5 jako test realiów domowych. Wszystkie dostępne
bez opłat; koszt etapu 2 to czas i obliczenia (szacunkowo 50–200 h CPU),
nie dane.
