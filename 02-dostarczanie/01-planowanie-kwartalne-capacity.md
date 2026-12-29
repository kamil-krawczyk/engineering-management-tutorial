---
id: "01"
title: "Planowanie kwartalne i capacity planning"
difficulty: "intermediate"
section: "02-dostarczanie"
prerequisites:
  - "01-ludzie/04-delegowanie-bez-mikrozarzadzania.md"
---

# 1. Planowanie kwartalne i *capacity planning*

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** podstawy delegowania z [części 1: People](../01-ludzie/04-delegowanie-bez-mikrozarzadzania.md)
- **Cele nauki:**
  1. Policzyć moce przerobowe (*capacity*) zespołu w kwartale, czyli dni, które można przeznaczyć na zaplanowaną pracę, z uwzględnieniem urlopów, utrzymania, spotkań i buforów.
  2. Rozbijać duże inicjatywy produktowe na weryfikowalne kamienie milowe (*milestones*) zamiast pojedynczego „odbioru za 3 miesiące”.
  3. Identyfikować i ograniczać ryzyko zależności między zespołami przed startem kwartału.

---

Koniec marca. Zarząd i Product Manager chcą planu na drugi kwartał (Q2) dla twojego 5-osobowego zespołu SIP (3× Go/PostgreSQL, 2× Angular). PM otwiera arkusz: *„Mamy 5 programistów × 63 dni robocze = 315 osobodni. Zmieścimy wszystkie cztery duże epiki, które szacowaliście na 200 dni, i jeszcze zostanie zapas!”*. Jeśli przyjmiesz ten plan, w maju będziesz tłumaczyć zarządowi opóźnienie, choć zespół cały czas pracował.

**Osobodzień** to jeden dzień pracy jednej osoby. **Epik** to duży temat produktowy, który rozpada się na wiele mniejszych zadań. Rachunek PM-a jest poprawny arytmetycznie i fałszywy w treści: zakłada, że nikt nie choruje i nie bierze urlopu, produkcja się nie psuje, nie ma spotkań ani *code review*, a każde oszacowanie się sprawdza. **Zanim zaczniesz wybierać funkcje, policz, ile czasu zespół rzeczywiście ma.** Ta liczba to właśnie ***capacity***.

Plan kwartalny to obietnica, z której rozliczy się cały zespół. Gdy jest nierealny od początku, kończy się nadgodzinami, obcinaniem testów i utratą zaufania zarządu do kolejnych terminów. Moduł pokazuje, jak policzyć dostępny czas, jak na tej podstawie rozmawiać o priorytetach, jak dzielić duże tematy, żeby opóźnienie było widać wcześnie, i jak pilnować zależności od innych zespołów.

## 1. Realistyczne liczenie mocy przerobowych (*capacity planning*)

Zanim wpiszesz choćby jedną funkcję z **roadmapy** (planu rozwoju produktu), odejmij z kalendarza czas, który i tak zostanie zużyty. Gotowy wzór do skopiowania znajdziesz w [kalkulatorze capacity](szablony/kalkulator-capacity.md). Odejmuje się warstwami, a każdy krok dotyczy innego rodzaju czasu:

```mermaid
flowchart LR
    NOM["100% nominalne<br/>(5 os. × 63 dni = 315 d)"] --> NET["Po urlopach, L4<br/>i onboardingu<br/>(~250 d)"]
    NET --> ENG["Po narzucie spotkań,<br/>CR i rekrutacji (−15%)<br/>(~212 d)"]
    ENG --> SPLIT["Alokacja budżetu:<br/>20% KTLO/wsparcie<br/>15% dług techniczny<br/>65% Roadmap (~138 d)"]
    SPLIT --> COMMIT["Zobowiązanie (85%)<br/>~118 d Commit<br/>+ ~20 d bufor / Stretch"]
```

1. **Nieobecności i wdrażanie nowych osób.** Urlopy masz w kalendarzu. Na choroby dolicz średnią z poprzednich kwartałów, bo nikt ich nie zapowie. Nowa osoba przez pierwsze miesiące pracuje z częścią mocy, a jej *buddy* (opiekun) oddaje jej część swojej.
2. **Stały narzut organizacyjny.** Spotkania, 1:1, rekrutacja, *code review*, demo i retrospektywy. 15% to przykład; w wielu działach jest to więcej.
3. **Praca, która nie jest nową funkcją.** **KTLO** (*keep the lights on*) to utrzymanie działającego systemu: dyżury, pilne błędy, poprawki produkcyjne. Osobno zarezerwowany jest czas na **dług techniczny** (aktualizacje, testy, refaktoring), o którym mówi [moduł 4](04-dlug-techniczny-w-praktyce.md).
4. **Bufor w puli produktowej.** Z pozostałych dni obiecujesz tylko część (*commit*). Reszta chroni przed niedoszacowaniem albo idzie na cel opcjonalny (*stretch*), który dowieziecie, jeśli starczy czasu.

Z **315 nominalnych osobodni** na zobowiązania produktowe zostaje w tym przykładzie ok. **118**, niecałe 40%. To zwykle zaskakuje, a nie jest skutkiem lenistwa, tylko sumą rzeczy, które i tak się wydarzą. Procenty są przykładowe: po jednym lub dwóch kwartałach zastąp je danymi swojego zespołu (np. ile dni rzeczywiście poszło na dyżury). Wynik jest też tylko tak dokładny jak szacunki zadań, dlatego przy dużych pozycjach podawaj przedział, np. „45–65 osobodni”.

Osobodni nie da się też dowolnie przenosić między osobami. Jeśli cała praca przypada na Go, czas dwóch osób od Angulara nie pomoże. Policz *capacity* osobno dla specjalizacji, gdy plan jest nierówny. Uważaj też na odwrotne nadużycie: *capacity* to narzędzie do planowania zespołu, nie do rozliczania, ile „dni” dowiozła konkretna osoba.

> **Pułapka:** planowanie na 100% „na styk”, bez bufora. Z teorii kolejek (tak samo jak przy procesorze czy puli połączeń PostgreSQL) wiadomo, że czas oczekiwania rośnie nieliniowo wraz z obciążeniem: w najprostszym modelu przy 90% obciążenia czeka się w kolejce ponad dwa razy dłużej niż przy 80%, a przy zbliżaniu się do 100% czas rośnie bez ograniczeń. Bez zapasu jedno L4 albo awaria u klienta przesuwa wszystkie kolejne zadania.

## 2. Negocjowanie planu z PM-em — źle vs dobrze

### Źle (uległość albo gołe „nie damy rady”)
> **EM:** „No nie wiem, te 4 epiki wyglądają na bardzo ciasne, raczej się nie wyrobimy… Ale spróbujemy, może jak wszyscy się zepną, to się uda.”

**Skutek:** PM słyszy „spróbujemy” i zapisuje wszystkie 4 epiki jako obiecane zarządowi. Gdy w czerwcu dowieziecie 2,5 epiku, wygląda to na porażkę zespołu, choć plan od początku był nierealny. Ogólna obawa nie daje PM-owi niczego, na czym mógłby podjąć decyzję.

### Dobrze (twarda matematyka *capacity* + opcje dla biznesu)
> **EM:** „Policzyliśmy razem z Tech Leadem *capacity* na Q2 — tu jest cały arkusz. Po odjęciu zaplanowanych urlopów, spotkań, 20% na utrzymanie i dyżury SIP oraz 15% na pilne aktualizacje PostgreSQL i dług techniczny, mamy **138 osobodni na roadmapę**, z czego **118 osobodni** możemy wziąć jako twarde zobowiązanie (*Commit*), a 20 zostawiamy jako bufor lub cel opcjonalny (*Stretch*). Twoje 4 epiki to ok. 200 osobodni. Zmieścimy dwa pełne (Rozliczenia v2 + Eksport) i pierwszy etap logowania przez OIDC. Który z tematów jest dla biznesu priorytetem numer jeden, a co świadomie przenosimy na Q3?”

(**OIDC**, *OpenID Connect*, to standard logowania przez zewnętrznego dostawcę tożsamości.)

**Dlaczego to działa?** Zamiast opinii (*„wydaje mi się, że za dużo”*) pokazujesz obliczenia, które można sprawdzić i z którymi można dyskutować pozycja po pozycji. Rozmowa przestaje dotyczyć tego, czy zespół się stara, a zaczyna dotyczyć priorytetów, o których decyduje PM. Zapiszcie też, co wypadło z planu: rzecz, która nie ma wpisu „przeniesione na Q3”, wróci w czerwcu jako obiecana.

## 3. Rozbijanie dużych inicjatyw na kamienie milowe (*milestones*)

Projekt bywa „na zielono” przez 10 tygodni, a w 11. okazuje się, że jest 4 tygodnie opóźniony. Dzieje się tak, gdy zespół buduje osobno backend, osobno frontend i dopiero pod koniec próbuje to zintegrować. Przez cały ten czas „80% gotowe” opiera się na ocenie autorów, bo niczego nie da się uruchomić w całości. Nieporozumienia co do kontraktu, problemy z wydajnością i błędne założenia wychodzą na końcu, kiedy nie ma już czasu.

Zamiast tego rozbij każdą inicjatywę dłuższą niż 3 tygodnie na **pionowe kamienie milowe co 2–3 tygodnie**. **Kamień milowy** to punkt, w którym coś da się sprawdzić, a „pionowy” (*vertical slice*) znaczy, że obejmuje cienki kawałek przez wszystkie warstwy naraz (zob. też [moduł 9 części 3 System Design](../../system-design-tutorial/03-architektura/09-bff-vertical-slices.md)):

- **Kamień milowy 1 (tydzień 2):** działający szkielet od końca do końca na stagingu (1 prosty endpoint Go + tabela PostgreSQL + surowy widok Angulara). Sprawdza integrację i kontrakt, zanim zbudujecie na nich resztę.
- **Kamień milowy 2 (tydzień 5):** pełna logika biznesowa i obsługa błędów (gotowe do testów wewnętrznych i wczesnego demo z klientem).
- **Kamień milowy 3 (tydzień 7):** testy wydajnościowe, migracja danych, wdrożenie produkcyjne za ***feature flagą*** (przełącznikiem w konfiguracji, który pozwala włączyć funkcję dla wybranych użytkowników bez nowego wdrożenia).

Dobry kamień milowy ma kryterium, które może sprawdzić ktoś z zewnątrz: „dyspozytor widzi na stagingu listę rozliczeń z bazy”, a nie „backend w większości gotowy”. Jeśli pierwszy kamień się spóźni, wiesz to w trzecim tygodniu i masz czas na decyzję o zakresie.

## 4. Zarządzanie zależnościami między zespołami

**Zależność** to coś, na co czekasz i czego nie możesz zrobić we własnym zakresie. Jeśli zespół Angulara czeka na API od zespołu Go, a zespół Go czeka na dostęp do testowego serwera od działu operacji, **opóźnienia się sumują, a nikt nie widzi ich na własnej tablicy**.

- Spisz wszystkie zależności zewnętrzne w tabeli planu kwartalnego z **konkretną datą potrzebną do odblokowania** (np. *„kontrakt OpenAPI zamrożony do 10.04”*).
- Uzgodnij te daty bezpośrednio z EM-em drugiego zespołu **przed** ogłoszeniem planu. Nie zakładaj, że „jakoś zdążą”: ich plan ma własne priorytety i twoja prośba może w nim w ogóle nie istnieć.
- Gdzie tylko się da, rozdzielaj pracę zespołów. **OpenAPI** to opis API zapisany w pliku; uzgodniony kontrakt i **mock serwera** (atrapa, która odpowiada zgodnie z opisem) pozwalają zespołowi Angulara pracować równolegle z backendem Go. Kontrakt i tak może się zmienić, więc integrację sprawdźcie wcześnie.

## Ćwiczenia

Policz, zanim odpowiesz. W obu sytuacjach argument bez liczb przegra z datą, którą ktoś już komuś obiecał.

### Dylemat 1: „Obiecaliśmy już klientowi”
Na planowaniu Q3 PM mówi: *„Rozumiem twój arkusz capacity, ale zarząd już podpisał aneks z miastem X — wszystkie trzy duże moduły muszą być na produkcji do 30 września. Zdejmij na jeden kwartał ten budżet na dług techniczny i bufor, to się zmieścimy”*. Jak reagujesz?

### Dylemat 2: Zależność od zewnętrznego dostawcy
Twój zespół musi zintegrować nowy system płatności. Dostawca nie podał jeszcze terminu udostępnienia środowiska testowego, ale PM chce wpisać datę wdrożenia na 15 sierpnia. Jak zabezpieczasz plan?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Błąd:** zgoda bez słowa („dobra, najwyżej ludzie zostaną po godzinach”) albo twarde „nie, bo mam 15% w tabelce”.
- **Dobre podejście (świadomy, jednorazowy dług i *trade-off* zakresu):**
  1. Nie oddajesz rezerwy na urlopy i KTLO (ludzie i tak pójdą na urlop, a produkcja nadal będzie wymagać wsparcia).
  2. Pokazujesz trzy opcje:
     - **Opcja A (redukcja zakresu):** dostarczamy wszystkie 3 moduły do 30.09 w węższym zakresie (bez eksportu PDF i zaawansowanych filtrów, które dołożymy w październiku). Trzeba sprawdzić, czy aneks na to pozwala.
     - **Opcja B (świadoma pożyczka z długu technicznego):** na ten jeden kwartał schodzimy z długu technicznego z 15% do 5%, ale **ustalamy z zarządem na piśmie**, że w Q4 odzyskujemy te 10% na spłatę długu. Sam ten ruch daje w przykładzie ok. 21 osobodni.
     - **Opcja C (przesunięcie mocy):** czasowe przesunięcie 1 osoby z mniej pilnego projektu. Taka osoba potrzebuje czasu na wdrożenie, więc nie licz jej pełnej mocy.
  3. Zapisujesz wybraną decyzję i jej konsekwencje na piśmie.

Porównaj te 21 osobodni z brakującym zakresem. Jeśli brakuje 60, sama opcja B nie wystarczy i musisz to powiedzieć od razu, zamiast pozwolić, by ktoś uznał ją za rozwiązanie.

#### Dylemat 2 — analiza i działanie
Nie obiecuj konkretnej daty, jeśli zależy od terminu, na który nie masz wpływu.
- Zapisujesz termin jako **warunkowy (*T + X tygodni*)**: *„Wdrożenie nastąpi 4 tygodnie od dnia dostarczenia działającego środowiska sandbox i dokumentacji przez dostawcę. Aby utrzymać datę 15 sierpnia, sandbox musi być gotowy najpóźniej 18 lipca — każdy dzień opóźnienia dostawcy przesuwa wdrożenie co najmniej o dzień”*.
- Dodatkowo ustalasz z PM-em „plan B” na wypadek opóźnienia sandboxa, żeby zespół nie stał bezczynnie.

***Sandbox*** to środowisko testowe dostawcy, w którym płatności są udawane. Zapisz też, kto po waszej stronie pilnuje kontaktu z dostawcą i kiedy sprawdza status, żeby opóźnienie nie wyszło dopiero 18 lipca.

</details>

### Zadanie w terenie
Skopiuj [kalkulator capacity](szablony/kalkulator-capacity.md) i policz *capacity* jednego ze swoich zespołów na najbliższy kwartał (lub najbliższe 4 sprinty). Porównaj otrzymaną liczbę osobodni z liczbą zadań, które obecnie macie zaplanowane.

## Ściągawka

| Zasada planowania | Konkret |
|-------------------|---------|
| Nominalne dni ≠ *capacity* | Odejmij urlopy/L4, onboarding, 15% narzutu, KTLO (20%) i dług techniczny (15%) |
| Reguła 85% | 85% puli roadmapy = *Commit*; 15% = bufor / *Stretch* |
| Kamienie milowe | Pionowe przyrosty (*vertical slices*) weryfikowane co 2–3 tygodnie |
| Zależności | Spisane z datą odblokowania i uzgodnione z drugim zespołem przed startem |

## Podsumowanie

1. Policzone *capacity* ([kalkulator-capacity.md](szablony/kalkulator-capacity.md)) pozwala rozmawiać o priorytetach przed kwartałem, a nie o opóźnieniach po nim.
2. Rezerwuj czas na utrzymanie, dług techniczny i bufor — plan na 100% nie wytrzymuje pierwszego nieprzewidzianego zdarzenia.
3. Plan nie przetrwa też codziennych próśb „na wczoraj” — o nich jest kolejny moduł.

<!-- nawigacja -->

---

**Poprzednia część:** [1. Ludzie, rekrutacja i budowanie zespołu (People)](../01-ludzie/09-onboarding-30-60-90.md) · **Następny moduł:** [2. Praca nieplanowana, wsparcie i ochrona skupienia zespołu](02-praca-nieplanowana-i-priorytety.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
