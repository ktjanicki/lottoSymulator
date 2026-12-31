# Changelog

Sekcje wydania: Dodane, Zmienione, Poprawione, Usunięte, Znane ograniczenia.

## [1.20.5] — 2026-12-31

### Zmienione

- semver (zależność Parcela) 7.8.6 — poprawka bezpieczeństwa parsowania
  zakresów wersji; nie trafia do strony.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik losowania kuponu nie trafia do historii.

## [1.20.4] — 2026-12-31

### Zmienione

- minimatch (zależność ESLinta) 11.0.31, a z nim brace-expansion 5.1.6
  i @isaacs/nonrecursive-glob-match 1.1.14; nie trafia do strony.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik losowania kuponu nie trafia do historii.

## [1.20.3] — 2026-12-07

### Zmienione

- minimatch (zależność ESLinta) 11.0.10 — poprawka bezpieczeństwa
  pamięci podręcznej wzorców; nie trafia do strony.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik losowania kuponu nie trafia do historii.

## [1.20.2] — 2026-12-01

### Zmienione

- cross-spawn (zależność ESLinta) 7.1.2 — poprawki bezpieczeństwa
  na Windowsie; nie trafia do strony.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik losowania kuponu nie trafia do historii.

## [1.20.1] — 2026-12-01

### Zmienione

- Generator: przycisk „Wykonaj symulację liczb” nazywa się „Wylosuj kupon”;
  pasek postępu, komunikaty dla czytnika ekranu i komunikat awarii mówią
  o losowaniu kuponu.
- Losowanie kuponu przeprowadza 5 mld losowań zamiast 3 mld; pod przyciskiem
  podpowiedź z liczbą losowań.
- Nagłówek karty w generatorze: „Lista kuponów”.
- Mocniejsza zieleń podświetlenia kuponu, który padł najczęściej.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik losowania kuponu nie trafia do historii.

## [1.20.0] — 2026-11-28

### Dodane

- Generator: przycisk „Wykonaj symulację liczb” pod wygenerowanymi
  zestawami przeprowadza kolejne 3 mld losowań i podświetla na zielono ten
  z sześciu zestawów, który padł w nich najczęściej (przy remisie — ten,
  który pierwszy doszedł do największej liczby trafień).
- W trakcie symulacji liczb przycisk zamienia się w pasek postępu, obok
  przycisk „Przerwij”.
- Zdanie o symulacji liczb w opisie działania generatora.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Wynik symulacji liczb nie trafia do historii.

## [1.19.0] — 2026-11-17

### Zmienione

- Nowe logo w nagłówku, wyśrodkowane, w wariancie dla jasnego i ciemnego
  motywu; podtytuł wyśrodkowany pod nim.
- Nowa ikona karty i aplikacji: kula z „6” z logo.
- Obrazek podglądu linku (`og-image.png`) z nowym nagłówkiem.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.18.2] — 2026-11-17

### Poprawione

- Na desktopie (dwie kolumny, od 900 px) strona nie przewija się do wyniku
  po zakończeniu symulacji albo generowania.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.18.1] — 2026-11-17

### Poprawione

- Generator: przyciski liczby losowań podpisane „1 mld”, „2 mld”, „3 mld”
  zamiast „1 000 mln”, „2 000 mln”, „3 000 mln”.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.18.0] — 2026-11-17

### Dodane

- Mini Lotto (pięć liczb z 42, do „piątki”) w symulatorze i generatorze;
  adresy `#minilotto` i `#generator-minilotto`.
- Generator: 2000 i 3000 mln losowań.

### Zmienione

- Generator zaczyna od 100 mln losowań (zaznaczone przy wejściu).
- Tytuł i opis strony wymieniają Mini Lotto.
- Komunikat w trakcie liczenia: „nawet kilkanaście minut”.
- Generator Lotto od 2000 mln losowań potrzebuje ok. 28 MB pamięci.

### Usunięte

- Generator: 10 i 50 mln losowań.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#minilotto`, `#eurojackpot` albo `#generator` raz
  przesuwa układ strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota; karta sprzed
  1.18.0 — wpisy Mini Lotto.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.
- Symulacja Mini Lotto trwa zwykle ułamek sekundy; wynik podaje wtedy czas
  „0,0 s”.

## [1.17.4] — 2026-11-16

### Poprawione

- Kontrola tagów w testach sprawdza tylko tagi z historii sprawdzanego
  commitu; CI starszego wydania, wypchniętego razem z nowszym, nie pada.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.17.3] — 2026-11-16

### Zmienione

- Po zakończeniu symulacji albo generowania strona przewija się do wyniku,
  gdy nie mieści się on w oknie.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.17.2] — 2026-11-16

### Zmienione

- Na telefonie generator pokazuje wybór liczby losowań i przycisk startu
  nad zestawami.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.17.1] — 2026-11-15

### Zmienione

- Szóstka w ikonie strony jest cieńsza.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.17.0] — 2026-11-15

### Zmienione

- Historia jest wspólna dla Lotto i Eurojackpota, osobna dla symulatora
  i generatora; każdy wpis podaje nazwę gry przy dacie.
- Zmiana gry nie chowa wpisów doczytanych przyciskiem „więcej”.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.16.1] — 2026-11-15

### Zmienione

- W ciemnym motywie przyciski, aktywne przełączniki i obrys fokusu są żółte
  zamiast fioletowych; przyciski ciemniejsze od złotych kul.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.16.0] — 2026-11-15

### Dodane

- Generator: przeprowadza wybraną liczbę losowań (10, 50, 100, 300, 500 albo
  1000 mln) i pokazuje sześć zestawów, które padły najczęściej, z liczbą
  trafień; dla Lotto i Eurojackpota.
- Przełącznik trybu Symulator / Generator w nagłówku; generator pod adresem
  `lottosymulator.pl/#generator` (Eurojackpot: `#generator-eurojackpot`).
- Przycisk „Do symulatora” przy każdym wygenerowanym zestawie przenosi go na
  kupon symulatora tej samej gry.
- Historia generowań, osobno dla każdej gry, do 500 wpisów na grę.
- Opis działania generatora pod stroną.

### Zmienione

- Baner zgody wraca po co piątej ukończonej symulacji albo generowaniu.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` albo `#generator` raz przesuwa układ
  strony: zanim ruszy skrypt, stoi plansza symulatora Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.
- Generator Eurojackpota potrzebuje ok. 140 MB pamięci; gdy przeglądarka jej
  nie da (słabszy telefon), generowanie kończy się komunikatem o niepowodzeniu.
- Tytuł i opis strony nie wspominają o generatorze.

## [1.15.2] — 2026-11-14

### Poprawione

- `npm run test:e2e` nie zostawia w katalogu tymczasowym systemu kopii
  zbudowanej strony.
- Komentarz w `format.js` z polskimi literami zamiast sekwencji `\uXXXX`.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` raz przesuwa układ strony: zanim ruszy
  skrypt, stoi plansza Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.

## [1.15.1] — 2026-11-14

### Zmienione

- Plansza Eurojackpota tej samej szerokości co plansza Lotto (mniejsze kule).
- ESLint 10.15.0 i minimatch 11.0.8 (narzędzia deweloperskie, poza stroną).

### Poprawione

- Przy wejściu wprost na `#eurojackpot` przycisk „Lotto” nie wygląda przez
  chwilę na wybrany.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` raz przesuwa układ strony: zanim ruszy
  skrypt, stoi plansza Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.

## [1.15.0] — 2026-11-14

### Dodane

- Eurojackpot: pięć liczb z 50 i dwie z 12, symulacja do „5 + 2”, w wyniku
  jedenaście niższych stopni wygranych.
- Przełącznik gry Lotto / Eurojackpot w nagłówku; Eurojackpot pod adresem
  `lottosymulator.pl/#eurojackpot`.
- Opis gry Eurojackpot pod symulatorem.

### Zmienione

- Historia wygranych osobno dla każdej gry, do 500 wpisów na grę;
  dotychczasowa historia jest w Lotto.
- Każda gra pamięta wybrane liczby do końca wizyty.
- Tytuł i opis strony wymieniają Eurojackpot.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.
- Wejście wprost na `#eurojackpot` raz przesuwa układ strony: zanim ruszy
  skrypt, stoi plansza Lotto.
- Karta ze stroną w wersji sprzed 1.15.0, otwarta w czasie aktualizacji,
  przy zapisie wygranej usuwa z historii wpisy Eurojackpota.

## [1.14.2] — 2026-10-19

### Poprawione

- Zbudowana strona ma sekcję `<head>`: Search Console znajduje znacznik
  weryfikacji.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.14.1] — 2026-10-19

### Dodane

- Znacznik weryfikacji własności witryny w Google Search Console.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.14.0] — 2026-10-19

### Zmienione

- Google Analytics w trybie zgody (Consent Mode v2): tag wczytuje się przy
  każdym wejściu; bez zgody statystyki bez plików cookie, po zgodzie
  z plikami cookie.
- Baner zgody mówi, co trafia do Google bez zgody.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.13.0] — 2026-10-19

### Dodane

- Statystyki odwiedzin w Google Analytics — wyłącznie po zgodzie z banera.

### Zmienione

- Baner zgody obejmuje historię losowań i statystyki.

### Znane ograniczenia

- Zgody nie da się wycofać na stronie (historia i statystyki); ciasteczka
  `_ga` trzeba usunąć w przeglądarce.
- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.12.1] — 2026-10-18

### Poprawione

- Szóstka w ikonie strony: krój jak w nagłówku zamiast wąskiej, wyciągniętej
  cyfry.

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.12.0] — 2026-10-15

### Dodane

- Manifest aplikacji (`manifest.json`): stronę można zainstalować na
  telefonie i komputerze; ikony 512 px, w tym wersja dla Androida
  (`maskable`).

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.
- Bez trybu offline: zainstalowana aplikacja wymaga sieci.

## [1.11.0] — 2026-10-15

### Dodane

- Ikona PNG 192×192 i `apple-touch-icon` (ekran początkowy iOS), liczone
  z `favicon.svg` (`scripts/icons.mjs`).

### Zmienione

- Obrazek podglądu linku (`og-image.png`) w ciemnym motywie.

### Poprawione

- `favicon.svg` jest poprawnym XML-em — bez buildu przeglądarka go odrzucała.

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.10.0] — 2026-10-15

### Dodane

- Logo i tytuł w nagłówku prowadzą na stronę główną.

### Zmienione

- Nowa ikona karty: złota kula z „6”, jak logo w nagłówku.

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.9.1] — 2026-10-10

### Zmienione

- Akapit o szansach pod symulatorem zastąpiony opisem gry („Na czym polega
  Lotto?”).

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.9.0] — 2026-10-10

### Dodane

- Akapit o szansach na trójkę, czwórkę, piątkę i szóstkę pod symulatorem.
- Adres kanoniczny, dane strukturalne `WebSite`, `robots.txt` i `sitemap.xml`
  liczone w buildzie z `og:url` i `og:title`.

### Zmienione

- Tytuł strony: „Lotto Symulator — ile losowań do szóstki?”; nowy opis
  (`meta description`).

### Znane ograniczenia

- `www.lottosymulator.pl` podaje stronę zamiast przekierowania na
  `lottosymulator.pl` (wskazuje go adres kanoniczny); serwer nie kompresuje
  odpowiedzi.

## [1.8.3] — 2026-10-10

### Zmienione

- Adres strony: `lottosymulator.pl` (`og:url`, `og:image`, `check:prod`).
- Nagłówek i tytuł strony (`<title>`, `og:title`): „Lotto Symulator”; obrazek
  podglądu linku odświeżony.

## [1.8.2] — 2026-09-29

### Dodane

- Podgląd linku (Open Graph): tytuł, opis i obrazek 1200×630.

### Zmienione

- Wynik symulacji bez form męskich: „Szóstka!” i „Po drodze padły też:”.

## [1.8.1] — 2026-09-29

### Dodane

- ESLint i Prettier (`npm run lint`, `npm run format`); CI przesuwa
  `production` dopiero po ich przejściu.

### Zmienione

- Kod przeformatowany Prettierem.

## [1.8.0] — 2026-09-29

### Dodane

- Polityka Content-Security-Policy w zbudowanej stronie: skrypty, style,
  czcionki i połączenia tylko z własnego źródła, skrypty inline tylko ze
  skrótem z buildu.

### Znane ograniczenia

- Polityka jest znacznikiem `<meta>`, nie nagłówkiem: nie raportuje
  naruszeń; ramkowanie nadal blokuje `X-Frame-Options` serwera.
- `npm start` (serwer deweloperski) działa bez polityki.

## [1.7.3] — 2026-09-29

### Poprawione

- Test „Przerwij” w przeglądarce nie jest już zależny od tego, czy
  symulacja wygra przed kliknięciem (losowo czerwone CI).

## [1.7.2] — 2026-09-29

### Dodane

- Testy strony w przeglądarce (Chromium, Firefox) na wyniku buildu:
  pełna symulacja, przerwanie, niewczytany worker, baner zgody, dwie karty.
  CI przesuwa `production` dopiero po ich przejściu.
- `npm run check:prod`: sprawdzenie produkcji po wdrożeniu.

## [1.7.1] — 2026-09-29

### Zmienione

- CI testuje także na Node 24.21.0, którym serwer buduje produkcję,
  i instaluje zależności bez skryptów, jak serwer.
- README po polsku.

### Poprawione

- Wygrana i zgoda z innej karty od razu widoczne w pozostałych kartach.
- Brak sieci przy pobieraniu numeru wersji nie zostawia błędu w konsoli.

### Usunięte

- Znacznik `meta robots` o wartości domyślnej.

## [1.7.0] — 2026-09-29

### Dodane

- Przycisk „Nie zgadzam się” na banerze zgody; Esc też oznacza odmowę.
- Bez zgody baner wraca przy każdym wejściu i po co piątej ukończonej
  symulacji; zgoda wyrażona wtedy zapisuje właśnie pokazaną wygraną.

### Zmienione

- Produkcja publikuje gałąź `production`, którą CI przesuwa dopiero po
  zielonych testach i buildzie na `master`.

## [1.6.7] — 2026-09-29

### Zmienione

- Licencja kodu: Apache 2.0 (wcześniej MIT).

### Poprawione

- Awaria symulacji (np. niewczytany plik wątku losowania) kończy ją
  komunikatem zamiast zostawiać stronę w stanie „Symulacja w toku”.

## [1.6.6] — 2026-09-28

### Poprawione

- Strona nie przesuwa się przy ładowaniu: plansza, kupon i podpowiedź mają
  miejsce zarezerwowane, zanim wypełni je skrypt (Lighthouse mobile:
  CLS 0,36 → 0, wynik 80 → 98).

## [1.6.5] — 2026-09-28

### Zmienione

- Przewijanie historii trwa zawsze 1 s.
- Aktywny przycisk „Rozpocznij symulację” jest zielony.

## [1.6.4] — 2026-09-28

### Poprawione

- Liczby z odstępami („3 000 000”) nie łamią się w środku wiersza.

## [1.6.3] — 2026-09-28

### Zmienione

- Baner zgody wyszarza i blokuje stronę do kliknięcia „Akceptuję”.
- Przycisk „więcej” w stylu przełącznika historii.
- Przewijanie historii nieco szybsze.
- Większe logo w nagłówku.

### Poprawione

- Od 900 px plansza nie zmienia wysokości, gdy wynik znika na czas
  losowania, po wybraniu szóstej liczby ani gdy licznik postępu zawija się.

## [1.6.2] — 2026-09-28

### Zmienione

- Nagłówek planszy: „Maszyna losująca”.
- Historia: większe odstępy między wpisami a separatorami, wolniejsze
  pojawianie się wpisów jeden po drugim.
- Po rozwinięciu historii i po „więcej” strona przewija się w tempie
  pojawiania się wpisów, aż pierwszy nowy stanie tuż pod górną krawędzią
  okna — gdy nowe wpisy nie mieszczą się w oknie.

## [1.6.1] — 2026-09-28

### Zmienione

- Historia bez karty: przełącznik „Pokaż historię” / „Ukryj historię” jako
  linia z napisem pośrodku, wiersze rozdzielone wygaszanymi separatorami.
- Wpisy historii pojawiają się po kolei przy rozwinięciu, po „więcej”
  i po nowej wygranej.
- Data i godzina wyśrodkowane między liczbami a liczbą losowań.

## [1.6.0] — 2026-09-28

### Dodane

- Historia losowań pod planszą: kupon, data z godziną i liczba losowań
  każdej wygranej; domyślnie zwinięta, „więcej” dokłada po 15 wpisów.
- Historia w pamięci przeglądarki (localStorage), do 500 najnowszych
  wygranych.
- Baner zgody z przyciskiem „Akceptuję”; historia zapisuje się dopiero
  po akceptacji.

### Poprawione

- Podwójny odstęp pod kuponem na wąskich ekranach.

### Znane ograniczenia

- Historii nie da się wyczyścić ani wycofać zgody ze strony — tylko
  przez usunięcie danych witryny w przeglądarce.
- Przerwane symulacje nie trafiają do historii.

## [1.5.3] — 2026-09-28

### Zmienione

- Stopka: imię bez podkreślenia, lata ze spacjami wokół myślnika
  („2020 – 2026”).

## [1.5.2] — 2026-09-28

### Dodane

- W stopce: „© Krzysztof Janicki 2020–<bieżący rok>”, imię z odnośnikiem
  `mailto:`.

### Poprawione

- Pusta karta wyniku przed pierwszą symulacją i w jej trakcie; karta
  pojawia się dopiero z wynikiem albo komunikatem o przerwaniu.

## [1.5.1] — 2026-09-28

### Poprawione

- Od 900 px dolna krawędź planszy i karty wyniku w jednej linii; kule
  wyśrodkowane w pionie na planszy.

### Usunięte

- Przyklejanie bocznego panelu przy przewijaniu.

## [1.5.0] — 2026-09-28

### Dodane

- Ciemny motyw, wybierany według ustawień systemu.
- Kupon z sześcioma miejscami i licznikiem wybranych liczb („3/6”).
- Podpowiedź pod przyciskiem startu, ile liczb jeszcze brakuje.

### Zmienione

- Nowy wygląd strony: plansza 7×7, kule z połyskiem, karty; od 900 px
  plansza i panel kuponu obok siebie, węższe ekrany w jednej kolumnie.
- Przycisk startu widoczny od początku, zablokowany do wybrania sześciu liczb.
- Wynik: liczba losowań wyróżniona, trójki, czwórki i piątki w kafelkach.
- Czcionka Inter zamiast Roboto i Poiret One.
- Fokus klawiatury po starcie przechodzi na „Przerwij”, po wygranej wraca
  na przycisk startu.
- Bez animacji przy systemowym ograniczeniu ruchu.

## [1.4.0] — 2026-09-27

### Dodane

- Postęp w trakcie symulacji: liczba losowań i czas, odświeżane co milion
  losowań.
- Przycisk „Przerwij”: zatrzymuje symulację i podaje, po ilu losowaniach
  została przerwana.

## [1.3.0] — 2026-09-27

### Dodane

- Wybór liczb klawiaturą i czytnikiem ekranu: liczby są przyciskami, wynik
  symulacji ogłaszany jest jako komunikat stanu.
- Ponowne kliknięcie wybranej liczby zdejmuje ją z kuponu.
- Ikona strony (favicon).

### Zmienione

- Czcionki (Roboto, Poiret One) podawane z serwera strony zamiast Google Fonts.
- Przy szerokości ekranu 801–1024 px ramka ma 800 px i jest wyśrodkowana.

### Poprawione

- Czas symulacji z przecinkiem dziesiętnym („2,3 s”).
- Przewijanie strony w poziomie na wąskich ekranach.
- Opis strony i literówki w tekstach („przeglądarki”, „symulację”, „nr”).

## [1.2.0] — 2026-09-27

### Zmienione

- Symulacja szybsza (w Firefoksie ok. 2–3×): losowanie częściowym tasowaniem
  Fishera-Yatesa.
- Rdzeń symulacji w module `simulation.js`, formatowanie liczb w `format.js`;
  worker jest modułem ES.
- Podsumowanie symulacji podaje tylko czas trwania.

### Usunięte

- Licznik operacji w podsumowaniu symulacji.
- Symulator konsolowy (`lottoSymulatorConsole.js`).

## [1.1.2] — 2026-09-27

### Poprawione

- Dokumentacja: produkcja podaje build Parcela; wymóg działania strony
  bez buildu zostaje.

## [1.1.1] — 2026-09-26

### Poprawione

- Strona podana bez buildu (tak publikuje ją produkcja) znowu działa:
  w 1.1.0 nie działały wybór liczb ani symulacja, a stopka nie miała numeru.
- Numer w stopce pobierany z pliku `VERSION` w czasie działania strony.

## [1.1.0] — 2026-09-26

### Dodane

- Stopka z numerem wersji („wersja X.Y.Z”), wyrównana do prawej.
- Build produkcyjny (`npm run build`) w CI.

## [1.0.4] — 2026-09-26

### Dodane

- CI na GitHub Actions: `npm ci` i `npm test` przy pushu do `master`,
  tagach `v*` i pull requestach.
- Plik `.node-version` z przypiętą wersją Node.js (26.8.2).

## [1.0.3] — 2026-09-26

### Zmienione

- Symulator konsolowy: `lottoSymulatorConsole.txt` → `lottoSymulatorConsole.js`.

### Poprawione

- Symulator konsolowy wypisuje każde losowanie z flagą `full`, zgodnie
  z opisem (wcześniej działała tylko nieopisana `-dev`).
- Literówka w komunikacie o wygranej („WYGRAŁEŚ”).

### Usunięte

- Flaga `-dev` symulatora konsolowego.

## [1.0.2] — 2026-09-26

### Poprawione

- Symulator konsolowy losuje liczby z zakresu 1–49 (wcześniej 1–48).

### Usunięte

- Google Analytics (Universal Analytics) z `index.html`.

## [1.0.1] — 2026-09-26

### Zmienione

- `parcel-bundler` 1.12.5 zastąpiony przez `parcel` 2.16.4, przypięty co do
  numeru, w `devDependencies`.
- Uruchamianie: `npm start` (serwer deweloperski) i `npm run build`
  (paczka w `dist/`) zamiast globalnego `parcel index.html`.

### Usunięte

- Nieużywana zależność `build-image`.
- Pole `main` z `package.json`.

## [1.0.0] — 2026-09-26

### Dodane

- Wybór sześciu liczb z 49 na planszy, usuwanie wybranej liczby kliknięciem.
- Symulacja losowań w Web Workerze aż do trafienia „szóstki”.
- Podsumowanie symulacji: numer losowania z „szóstką”, liczba trafionych
  trójek, czwórek i piątek, liczba operacji i czas trwania.
- Plik `VERSION` jako jedyne źródło numeru wydania.
- Test zgodności wersji (`npm test`): `VERSION`, `package.json`,
  `package-lock.json`, `CHANGELOG.md` i tagi `v*`.

### Znane ograniczenia

- Brak testów zachowania aplikacji; `npm test` sprawdza wyłącznie
  wersjonowanie.
