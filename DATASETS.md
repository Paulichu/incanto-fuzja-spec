# Incanto Fuzja etap 2 — publiczne zbiory EEG do symulacji dekodera

Research 2026-12-15. Licencje zweryfikowane w sieci (źródła przy każdym zbiorze);
przed pobraniem i publikacją wyników potwierdzić licencję na stronie źródłowej.
Zasada etapu 2: nie redystrybuujemy danych — publikujemy kod, metody i metryki,
dane pobiera każdy sam ze źródła.

## 1. BCI Competition IV, data set 2a (BNCI Horizon 001-2014)
- **Co zawiera:** wyobrażenie ruchu (motor imagery) 4 klasy — lewa ręka, prawa
  ręka, obie stopy, język; 9 osób, 2 sesje, 288 prób/sesję; 22 kanały EEG
  + 3 EOG, 250 Hz. Klasyczny benchmark dekoderów intencji.
- **Licencja:** CC BY-ND 4.0 (licencjodawca: Institute for Knowledge Discovery,
  Graz University of Technology). Użycie i udostępnianie oryginału z atrybucją
  dozwolone; **nie wolno dystrybuować kopii zmodyfikowanych/przetworzonych**
  (filtrowanych, epokowanych) — w raporcie etapu 2 publikujemy więc tylko kod
  i wyniki, nie przetworzone dane.
- **Link:** https://bnci-horizon-2020.eu/database/data-sets (pozycja
  „1. Four class motor imagery (001-2014)"); dostęp przez MOABB jako
  BNCI2014_001: https://moabb.neurotechx.com/docs/generated/moabb.datasets.BNCI2014_001.html
- **Przydatność dla Incanto:** bezpośrednia — 4 klasy intencji, układ kanałów
  pozwala symulować redukcję do 8 elektrod opaski.

## 2. PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB) v1.0.0
- **Co zawiera:** ponad 1500 nagrań 1–2 min, 109 ochotników, ruch rzeczywisty
  i wyobrażony (ręce, stopy), 64 kanały, 160 Hz, system BCI2000.
- **Licencja:** Open Data Commons Attribution License v1.0 (ODC-By 1.0) —
  wolne użycie, modyfikacja i redystrybucja z atrybucją (Schalk i in.).
  DOI: 10.13026/C28G6P.
- **Link:** https://physionet.org/content/eegmmidb/1.0.0/
- **Przydatność:** duża liczba osób = test generalizacji dekodera między
  użytkownikami; 64 kanały pozwalają badać, ile traci się przy 8 kanałach.

## 3. OpenNeuro ds004362 — ta sama baza w formacie BIDS
- **Co zawiera:** EEGMMIDB przepakowane do formatu BIDS, 109 osób,
  1526 nagrań.
- **Licencja:** CC0 (wg metadanych OpenNeuro/EEGDash) — najswobodniejsza;
  mimo to cytujemy oryginalnych autorów.
- **Link:** https://openneuro.org/datasets/ds004362
  (DOI: 10.18112/openneuro.ds004362.v1.0.0)
- **Przydatność:** format BIDS ułatwia odtwarzalność raportu etapu 2
  (standardowe narzędzia MNE-Python).

## 4. OpenNeuro ds003810 — Motor Imagery vs Rest, tani system EEG
- **Co zawiera:** wyobrażenie ruchu vs spoczynek, nagrane niskokosztowym
  systemem EEG; 10 osób, 50 nagrań.
- **Licencja:** CC0 (wg metadanych OpenNeuro/EEGDash).
  DOI: 10.18112/openneuro.ds003810.v2.0.2.
- **Link:** https://openneuro.org/datasets/ds003810
- **Przydatność:** najbliższy realiom domowej, taniej opaski dry-EEG —
  pokazuje jakość sygnału poza laboratorium; scenariusz „intencja vs brak
  intencji" odpowiada maszynie stanów propozycja→potwierdzenie.

## 5. OpenNeuro ds005342 — motor imagery offline/online, siedzenie i stanie
- **Co zawiera:** EEG podczas wyobrażenia ruchu w warunkach offline i online,
  pozycja siedząca i stojąca; 32 osoby, 32 nagrania.
- **Licencja:** CC0 (wg metadanych OpenNeuro/EEGDash).
  DOI: 10.18112/openneuro.ds005342.v1.0.3.
- **Link:** https://openneuro.org/datasets/ds005342
- **Przydatność:** warunek online i zmiana pozycji ciała = artefakty ruchu,
  które w Incanto ma wykrywać zegarek; dobry test odporności dekodera.

## Wniosek do etapu 2
Start od zbiorów 2/3 (ODC-By/CC0, dużo osób) i 1 (benchmark 4 klas,
uwaga na ND — bez dystrybucji przetworzonych kopii), potem 4 i 5 jako test
realiów domowych. Wszystkie dostępne bez opłat; koszt etapu 2 to czas
i obliczenia, nie dane.
