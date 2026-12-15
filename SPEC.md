# Incanto Fuzja — specyfikacja systemu, etap 1 R&D

**Autor:** Paulina Jakubowska, INCANTO / Perceptio Neuro Labs (Monheim am Rhein, Niemcy)
**Data:** 15 grudnia 2026 · **Wersja:** szkic 0.1, etap 1
**Status:** CONCEPT ONLY — Kein physischer EEG-Prototyp.
Nie istnieje fizyczny prototyp, nie ma patentów, pomiarów ani certyfikacji.
Ten dokument jest deliverable etapu 1: specyfikacją, na podstawie której
można ocenić wykonalność, ryzyka i koszt etapów 2–4. Nie jest obietnicą,
że system zadziała — jest planem sprawdzenia tego uczciwie, krok po kroku.

**Decyzja regulacyjna (2026-12-15):** etap 1 jest **non-medical** —
technologia asystująca, nie wyrób medyczny. Bez twierdzeń diagnostycznych,
terapeutycznych ani monitorujących stan zdrowia. Decyzja o ścieżce MDR
(Medical Device Regulation) zapada **na etapie 3**, po wynikach symulacji
dekodera i prototypu elektroniki.

---

## 1. Problem i użytkownik

### 1.1 Problem
Osoby z ciężkimi ograniczeniami ruchowymi — po urazach rdzenia, w chorobach
neurodegeneracyjnych, po udarach — tracą najprostsze kanały sprawczości:
powiedzieć zdanie, zgasić światło, włączyć muzykę. Istniejące rozwiązania
dzielą się na dwie skrajności. Z jednej strony kliniczne interfejsy
mózg–komputer (BCI): drogie, laboratoryjne, wymagające żelu, kabli
i specjalisty przy każdym użyciu. Z drugiej — gadżety konsumenckie
„czytające myśli", które obiecują za dużo i nie dowodzą niczego.

Brakuje środka: **domowego, suchego (dry EEG), zmywalnego** urządzenia
asystującego, które robi niewiele rzeczy, ale robi je niezawodnie
i bezpiecznie — i które od pierwszego dnia projektuje zgodność z prawem UE,
bo dane z mózgu to najwrażliwsze dane, jakie istnieją.

### 1.2 Użytkownik docelowy (etap 1: persona, nie pacjent)
- Osoba dorosła z ograniczeniem ruchu rąk i/lub mowy, mieszkająca w domu,
  z opiekunem lub rodziną w pobliżu.
- Potrzebuje 3–5 niezawodnych akcji dziennie, nie pełnej klawiatury myślowej.
- Nie jest „pacjentem" w sensie MDR na etapie 1: system nie diagnozuje,
  nie leczy, nie monitoruje stanu zdrowia. Wspomaga komunikację i sterowanie
  otoczeniem — jak pilot, tylko obsługiwany intencją zamiast palcem.
- Użytkownik drugorzędny: opiekun, który zakłada opaskę, ładuje ją
  i widzi prosty status („gotowa / słaby sygnał / ładowanie").

### 1.3 Cel systemu w jednym zdaniu
Zamienić wykrywalną intencję użytkownika (uwaga, wyobrażenie ruchu,
potwierdzenie/odrzucenie) w bezpieczną, odwracalną akcję w otoczeniu —
głos, światło, muzyka — z potwierdzeniem przed wykonaniem i z pełną
możliwością wycofania zgody w każdej chwili.

### 1.4 Czego system świadomie NIE robi
- Nie czyta myśli ani treści wewnętrznego monologu.
- Nie diagnozuje chorób, nie wykrywa napadów, nie ocenia stanu zdrowia.
- Nie podejmuje działań nieodwracalnych ani niebezpiecznych (drzwi,
  urządzenia grzewcze, płatności) — katalog akcji jest zamknięty i bezpieczny.
- Nie wysyła surowych danych EEG do chmury jako domyślnego trybu.
- Nie zastępuje opiekuna ani komunikacji z ludźmi.

## 2. Architektura systemu

### 2.1 Elementy
System „fuzji" łączy trzy źródła sygnału, bo żaden pojedynczy sensor
nie jest wystarczająco niezawodny:

1. **Opaska EEG (element główny).** Zmywalna opaska tekstylna (kobaltowa —
   kolor rozpoznawczy projektu) z **8 suchymi elektrodami** (dry EEG, bez
   żelu). Hologram świadomie usunięty z koncepcji na rzecz lepszych elektrod.
   Elektrody rozmieszczone symetrycznie nad korą ruchową i czołową
   (okolice F3/F4, C3/C4, P3/P4, O1/O2 wg układu 10–20 — do potwierdzenia
   w etapie 3 na gotowych modułach). Elektronika w wymiennym module:
   wzmacniacz, przetwornik, mikrokontroler, Bluetooth Low Energy, bateria.
   Część tekstylna zmywalna po odpięciu modułu.
2. **Zegarek (element wspierający).** Gotowy smartwatch lub opaska z czujnikami
   ruchu (akcelerometr/żyroskop) i przyciskiem fizycznym. Role: (a) wykrywanie
   artefaktów ruchu, które psują EEG; (b) fizyczny przycisk STOP/potwierdzenia
   dla opiekuna i — jeśli to możliwe — użytkownika; (c) wibracyjne potwierdzenie
   akcji; (d) kontekst aktywności (sen/czuwanie jako kontekst, nie pomiar zdrowia).
3. **Soczewka kontaktowa z kamerą (faza 2, poza etapem 1–3).** Wizja docelowa:
   kontekst wzrokowy (na co użytkownik patrzy) jako dodatkowy sygnał intencji.
   Na etapach 1–3 soczewka **nie powstaje** — jest tylko opisana jako kierunek,
   bo łączy najtrudniejsze problemy (optyka, energia, bezpieczeństwo oka,
   regulacje). Wniosek grantowy etapów 2–4 jej nie obejmuje.

### 2.2 Przepływ danych
```
[Opaska EEG 8ch] --BLE--> [Telefon / hub domowy: dekoder intencji]
[Zegarek: ruch, STOP] --BLE-->        |
                                      v
                          [Maszyna stanów akcji]
                          propozycja -> potwierdzenie -> wykonanie
                                      |
              +-----------------------+-----------------------+
              v                       v                       v
        [Synteza głosu]      [Światło smart-home]     [Muzyka]
```
- Sygnał EEG jest przetwarzany **lokalnie** (telefon/hub w domu użytkownika).
  Do chmury nie trafiają surowe zapisy EEG; ewentualna telemetria techniczna
  (jakość sygnału, błędy) tylko za osobną zgodą i bez treści.
- Dekoder intencji działa w oknach czasowych (np. 1–2 s) i zwraca nie
  „myśl", tylko rozkład prawdopodobieństwa klas intencji + pewność.
  Poniżej progu pewności system **nic nie robi** — cisza jest bezpieczniejsza
  niż fałszywa akcja.
- Każda akcja przechodzi przez maszynę stanów: wykryta intencja →
  propozycja (głos/ekran: „Zgasić światło?") → potwierdzenie użytkownika
  (intencja „tak", przycisk zegarka lub opiekun) → wykonanie → zapis w logu.
  To jest praktyczna realizacja idei „rozpoznawania fałszywych intencji":
  system ma wątpić i pytać, zamiast zgadywać i działać.

### 2.3 On-device vs cloud
| Warstwa | Gdzie | Dlaczego |
|---|---|---|
| Filtrowanie i cechy EEG | opaska/telefon | prywatność, opóźnienie |
| Dekoder intencji (model) | telefon/hub (on-device) | dane biometryczne nie opuszczają domu |
| Synteza głosu | lokalnie lub chmura za zgodą | głos to dane osobowe; lokalnie preferowane |
| Sterowanie światłem/muzyką | sieć domowa | akcje lokalne, odwracalne |
| Aktualizacje modelu | chmura → urządzenie, podpisane | bez wysyłki danych użytkownika w górę |
| Log akcji | lokalnie, eksport na życzenie | audytowalność bez nadzoru |

Zasada: **chmura służy systemowi, nie odwrotnie.** Jeśli internet zniknie,
podstawowe akcje działają dalej.

### 2.4 Fuzja sensorów — po co trzy źródła
- EEG mówi „coś się dzieje w intencji", ale jest zaszumione.
- Zegarek mówi „użytkownik się poruszył / śpi / nacisnął STOP" — odrzuca
  artefakty i daje kanał bezpieczeństwa niezależny od EEG.
- (Faza 2) kamera soczewki mówiłaby „użytkownik patrzy na lampę" —
  kontekst, który zawęża interpretację intencji.
Fuzja na etapie 1–3 oznacza więc EEG + ruch + potwierdzenie, a nie magię:
każdy sensor ogranicza błędy pozostałych.

## 3. Wymagania funkcjonalne i scenariusze

Katalog akcji etapu 1 jest zamknięty, odwracalny i bezpieczny:
**głos, światło, muzyka.** Nic więcej.

### 3.1 Scenariusz A — głos
Użytkownik wybiera jedną z kilku gotowych fraz („Tak", „Nie", „Boli mnie",
„Zawołaj opiekuna", „Chcę pić") przez sekwencję intencji (np. uwaga +
potwierdzenie), system wypowiada frazę syntezatorem. Fraza alarmowa
(„Zawołaj opiekuna") wymaga podwójnego potwierdzenia, ale jest zawsze
dostępna jako pierwsza opcja. System nie generuje swobodnych wypowiedzi
w imieniu użytkownika bez jego wyboru — głos należy do użytkownika,
nie do modelu.

### 3.2 Scenariusz B — światło
„Zgaś światło w sypialni" / „Zapal światło". Propozycja → potwierdzenie →
wykonanie przez lokalne API smart-home. Akcja odwracalna w każdej chwili,
logowana, z limitem częstości (ochrona przed pętlą fałszywych wykryć).

### 3.3 Scenariusz C — muzyka
Włącz/wyłącz, głośniej/ciszej, następny utwór. Najniższe ryzyko, najlepszy
poligon do nauki systemu i użytkownika — od muzyki zaczyna się kalibracja,
bo błąd kosztuje najmniej.

### 3.4 Kalibracja i uczenie
- Kalibracja krótka (minuty), powtarzalna, z przerwami; system raportuje
  jakość sygnału wprost („słaby kontakt elektrody 3"), zamiast udawać.
- Model personalizowany lokalnie; dane kalibracyjne nie opuszczają domu.
- „Empatia" w tym projekcie znaczy konkretnie: system uczy się rytmu
  użytkownika (kiedy nie przeszkadzać, które propozycje są odrzucane),
  a nie że „rozumie emocje". Żadnych twierdzeń o wykrywaniu emocji
  jako faktu — to hipoteza do zbadania, nie funkcja.

### 3.5 Wymagania niefunkcjonalne (cele etapów 2–4, nie pomiary)
- Opóźnienie propozycji po intencji: rząd sekund, nie milisekund —
  bezpieczeństwo ważniejsze niż szybkość.
- Fałszywe akcje: cel projektowy „zero akcji bez potwierdzenia";
  fałszywe propozycje mierzone i raportowane w etapie 2/4.
- Czas pracy opaski: cel — wieczór użytkowania na jednym ładowaniu.
- Zakładanie: opiekun bez szkolenia technicznego, instrukcja obrazkowa.
- Dostępność: interfejs opiekuna PL/EN/DE, duże kontrasty, obsługa
  jedną ręką.

## 4. Bezpieczeństwo danych zdrowotnych i biometrycznych

Dane EEG traktujemy od dnia pierwszego jak dane szczególnej kategorii,
nawet jeśli etap 1 jest non-medical — bo takimi są w istocie.

- **Minimalizacja:** zbieramy tylko to, co potrzebne do dekodowania intencji;
  surowe EEG przetwarzane lokalnie i domyślnie niearchiwizowane.
- **Szyfrowanie:** w tranzycie (BLE z parowaniem, TLS dla ewentualnej chmury),
  w spoczynku (szyfrowany magazyn na hubie/telefonie).
- **Dostęp:** role — użytkownik, opiekun, (opcjonalnie) serwisant bez dostępu
  do treści; każdy dostęp logowany.
- **Retencja:** log akcji z terminem kasowania; eksport i usunięcie danych
  na życzenie użytkownika/opiekuna (prawo do usunięcia w praktyce, nie na papierze).
- **Zgoda i wycofanie:** zgoda świadoma, odwoływalna jednym działaniem
  (przycisk STOP na zegarku / zdjęcie opaski = koniec przetwarzania).
- **Brak sprzedaży danych, brak reklam, brak profilowania.**
- **Bezpieczeństwo fizyczne:** suche elektrody, limity prądowe elektroniki
  z gotowych modułów, bateria z certyfikowanymi ogniwami (etap 3: wybór
  modułów z dokumentacją bezpieczeństwa, żadnych samoróbek przy ciele).
- **Incydenty:** plan postępowania przy naruszeniu danych (kto, kogo,
  w jakim czasie informuje) jako element dokumentacji etapu 2.

## 5. Zgodność: EU AI Act, GDPR, MDR

Warstwa zgodności projektu to **Compliance Twin** — agent AI automatyzujący
zgodność z EU AI Act i GDPR. Uczciwie: „75% is unmeasured thesis, 0 clients"
— to teza i narzędzie w budowie, nie certyfikat. W tym projekcie pełni rolę
praktyczną: checklisty i audyt projektowane razem z systemem.

### 5.1 GDPR
- Podstawa przetwarzania: wyraźna zgoda (dane szczególnej kategorii, art. 9).
- Ocena skutków (DPIA) przed testami z ludźmi — etap 2/4, przed jakimkolwiek
  pilotażem domowym.
- Prawa użytkownika: dostęp, eksport, usunięcie, sprzeciw — zaimplementowane
  jako funkcje, nie obietnice.
- Procesorzy (chmura, synteza głosu) tylko z umowami i minimalnym zakresem;
  preferencja: przetwarzanie lokalne.

### 5.2 EU AI Act
- W etapie 1 (non-medical, sterowanie otoczeniem, brak biometrycznej
  identyfikacji, brak wnioskowania o emocjach) system nie wpada w kategorię
  wysokiego ryzyka wg Załącznika III AI Act — klasyfikacja do formalnego
  potwierdzenia w etapie 2 przez Compliance Twin. Zmiana zastosowania lub
  twierdzeń (np. medycznych) wymaga ponownej klasyfikacji przed wdrożeniem.
- Obowiązki projektowane od początku: dokumentacja techniczna, logowanie,
  nadzór człowieka (potwierdzanie akcji), przejrzystość wobec użytkownika
  („system zaproponował, ty potwierdziłeś"), zarządzanie ryzykiem.
- Zakazane praktyki: system nie służy do manipulacji ani wnioskowania
  o emocjach w kontekstach zakazanych; „empatia" = adaptacja rytmu,
  nie scoring emocji.

### 5.3 MDR — decyzja odroczona świadomie
- **Etap 1 (i 2): non-medical.** Technologia asystująca: komunikacja
  i sterowanie otoczeniem, bez celu medycznego w rozumieniu MDR.
  Konsekwencja: lżejsza ścieżka, ale też zakaz twierdzeń medycznych
  w komunikacji i dokumentacji.
- **Etap 3: decyzja MDR.** Po symulacji dekodera (etap 2) i prototypie
  elektroniki (etap 3) zapada decyzja: zostajemy przy non-medical,
  czy wchodzimy w klasyfikację wyrobu medycznego (klasa, jednostka
  notyfikowana, badania kliniczne, koszty rzędu znacznie wyższego niż
  grant R&D). Decyzja wymaga opinii regulacyjnej z zewnątrz — budżet
  etapu 3 powinien ją uwzględniać.
- Ta kolejność jest celowa: najpierw dowód, że sygnał da się dekodować
  bezpiecznie, potem decyzja, czyja to kategoria prawna.

## 6. Etapy R&D, deliverables i kryteria akceptacji

| Etap | Zakres | Deliverable | Kryterium akceptacji |
|---|---|---|---|
| 1. Specyfikacja (ten dokument) | problem, architektura, bezpieczeństwo, zgodność, ryzyka, budżet | specyfikacja systemu v1.0 + lista ryzyk | dokument kompletny wg spisu treści; decyzja non-medical/MDR zapisana; finansowany z własnych środków |
| 2. Symulacja dekodera | dekoder intencji na publicznych zbiorach EEG; mapowanie AI Act/GDPR (Compliance Twin); DPIA szkic | raport z symulacji (metody, wyniki, ograniczenia) + mapowanie zgodności | raport odtwarzalny (kod + dane publiczne); uczciwe metryki, w tym porażki; brak twierdzeń poza danymi |
| 3. Prototyp elektroniki | opaska + zegarek z gotowych modułów; hub lokalny; akcje: muzyka, światło, frazy głosowe | działający prototyp stołowy + dokumentacja bezpieczeństwa modułów + decyzja MDR | akcje wyłącznie po potwierdzeniu; STOP działa zawsze; testy na autorce/opiekunie, nie na pacjentach |
| 4. Testy bezpieczeństwa i wygody | noszenie, kalibracja, fałszywe propozycje, awarie, instrukcja opiekuna | raport testów + instrukcja + wnioski do kolejnego etapu | kryteria z raportu etapu 2 zweryfikowane; lista znanych ograniczeń opublikowana w dokumentacji |

Zasady etapów: transza po deliverable, nie przed; każdy etap może
uczciwie zakończyć się wnioskiem „to nie działa wystarczająco dobrze"
i to też jest wynik R&D, raportowany wprost. Soczewka z kamerą nie wchodzi
w etapy 1–4.

## 7. Ryzyka — co może pójść nie tak

1. **Sygnał za słaby.** Suche elektrody w warunkach domowych mogą nie dać
   dekodowalnej intencji u części użytkowników. Mitygacja: etap 2 na danych
   publicznych przed wydaniem pieniędzy na elektronikę; katalog akcji mały.
2. **Fałszywe intencje.** System proponuje akcje, których użytkownik nie chciał.
   Mitygacja: potwierdzenie każdej akcji, progi pewności, limity częstości,
   STOP niezależny od EEG.
3. **Zmęczenie i frustracja użytkownika.** Kalibracja i błędy męczą.
   Mitygacja: krótkie sesje, muzyka jako bezpieczny start, prawo do przerwy
   wpisane w UX, nie w regulamin.
4. **Regulacje.** Klasyfikacja AI Act/MDR może podnieść koszt i czas.
   Mitygacja: non-medical etap 1, decyzja MDR etap 3 z opinią zewnętrzną,
   warstwa Compliance Twin od początku.
5. **Prywatność.** Wyciek danych EEG byłby katastrofą zaufania.
   Mitygacja: lokalne przetwarzanie, minimalizacja, szyfrowanie, brak
   archiwum surowego EEG.
6. **Solo founder.** Jedna osoba, bez zespołu i finansowania — ryzyko
   ciągłości. Mitygacja: dokumentacja jako deliverable każdego etapu,
   otwarte formaty, etapy zamykane raportami, nie „wiedzą w głowie".
7. **Nadobietnice rynku.** BCI przyciąga hype. Mitygacja: CONCEPT ONLY
   w każdej komunikacji do czasu prototypu; żadne liczby skuteczności
   bez pomiarów; ten dokument jako wzorzec uczciwości.

## 8. Budżet etapu 1

Etap 1 finansowany z własnych środków (czas autorki) — to celowy dowód
dowożenia przed wnioskiem o etapy 2–4.

| Pozycja | Zakres | Koszt |
|---|---|---|
| Czas autorki | specyfikacja, research publicznych zbiorów EEG, mapowanie zgodności wstępne: ok. 40–60 h w 2–3 tygodnie | czas własny, bez wynagrodzenia grantowego |
| Narzędzia | komputer/telefon już posiadane; oprogramowanie open-source (Python, biblioteki EEG) | 0 € (open-source) |
| Publiczne zbiory EEG | zbiory badawcze udostępniane do badań (licencje do weryfikacji per zbiór w etapie 2) | 0 € przy licencjach badawczych; weryfikacja prawna w etapie 2 |
| Konsultacje | ewentualna konsultacja regulacyjna przed etapem 3 (poza etapem 1) | poza budżetem etapu 1, pozycja etapu 3 |
| Sprzęt | brak zakupów w etapie 1 (elektronika dopiero etap 3, gotowe moduły) | 0 € |

Szacunkowy rząd wielkości etapów 2–4: **15 000–40 000 EUR** (szacunek
wstępny, mały grant R&D: czas pracy przy symulacji i prototypie, gotowe
moduły elektroniki, konsultacja regulacyjna przed decyzją MDR; bez badań
klinicznych i bez soczewki). Szczegółowy budżet etapów 2–4 zostanie
policzony po akceptacji tej specyfikacji, osobno dla ścieżki Incanto R&D
i osobno dla AI be My ekosystem — dwie ścieżki, dwa budżety, dwa komitety.

---

## Załącznik: zasady komunikacji projektu
- Zawsze: CONCEPT ONLY — Kein physischer EEG-Prototyp (do czasu prototypu etapu 3).
- Nigdy: „czytanie myśli", liczby skuteczności bez pomiarów, twierdzenia
  medyczne na etapie non-medical, certyfikacje, których nie ma.
- Zawsze: użytkownik potwierdza akcję; system ma prawo się mylić i obowiązek
  o tym mówić.

*Koniec szkicu specyfikacji etapu 1 (v0.1, 2026-12-15). Następny krok:
przegląd Pauliny, poprawki, wersja 1.0 jako zamknięcie etapu 1.*
