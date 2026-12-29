---
id: "02"
title: "Spotkania 1:1, które naprawdę działają"
difficulty: "beginner"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/01-pierwsze-90-dni-zmiana-roli.md"
---

# 2. Spotkania 1:1, które naprawdę działają

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [1. Od programisty / Tech Leada do kierownika: pierwsze 90 dni](01-pierwsze-90-dni-zmiana-roli.md)
- **Cele nauki:**
  1. Odróżnić spotkanie 1:1 od odpytywania ze statusu zadań w Jirze.
  2. Zaprojektować powtarzalny rytm, współdzieloną agendę i system notatek 1:1.
  3. Dopasować sposób prowadzenia rozmowy do osoby (małomównej, dominującej, niechętnej spotkaniom).

---

W kalendarzu masz zaplanowane 30-minutowe 1:1 z Anią, mid backend developerką w zespole SIP. Siadacie, otwierasz tablicę w Jirze i pytasz: *„Jak idzie ticket SIP-412? Zdążysz do czwartku? A co z migracją tabeli rozkładów?”*. Ania odpowiada krótko, zamyka temat po 12 minutach, a ty myślisz: *„Świetnie, szybko poszło, mam 18 minut wolnego”*. Dwa miesiące później Ania kładzie wypowiedzenie, bo od pół roku frustrował ją brak rozwoju i konflikt z kolegą z frontendu — a na 1:1 „nigdy nie było na to przestrzeni”.

**Spotkanie 1:1** (czytaj „jeden na jeden”) to regularna, umówiona rozmowa kierownika z jedną osobą z zespołu. Jest po to, żeby o takich sprawach dowiedzieć się wcześniej. Status zadań można przeczytać na tablicy. O tym, że ktoś się nudzi, jest przeciążony albo nie może się z kimś porozumieć, dowiesz się tylko z rozmowy.

Dlaczego potrzebne jest do tego osobne spotkanie? Przecież siedzicie w jednym biurze albo na jednym komunikatorze. Kłopot w tym, że o sprawach trudnych, ale niepilnych, prawie nikt nie zaczyna sam. Żeby powiedzieć „chyba stoję w miejscu”, trzeba by poprosić szefa o spotkanie, a taka prośba brzmi poważnie, więc się ją odkłada. Cykliczny termin usuwa ten próg: rozmowa i tak się odbędzie, wystarczy dorzucić temat.

## 1. Czemu 1:1 to NIE jest status z Jiry

Status zadań należy do tablicy, do **daily** (krótkiej codziennej synchronizacji zespołu) albo do komentarza w tickecie. Na 1:1 rozmawiacie o rzeczach, których **nie widać** na tablicy zadań:

- **Rozwój i kierunek:** czego osoba chce się nauczyć, co ją nudzi, jakie ambicje ma na kolejne 6–12 miesięcy.
- **Blokery systemowe i relacje:** co spowalnia pracę (złe wymagania, ciężka współpraca z innym zespołem, wolne CI, czyli automatyczne budowanie i testowanie kodu po każdej zmianie), o czym trudno powiedzieć na forum.
- **Nastrój, energia i obciążenie:** wczesne oznaki przeciążenia lub wypalenia.
- **Dwustronny feedback:** konkretne docenienie, korekta kursu oraz informacja zwrotna **dla ciebie** jako kierownika.

Status sam się wciska do rozmowy, bo jest wygodny dla obu stron. Tobie daje poczucie, że panujesz nad projektem, a tej drugiej osobie pozwala mówić o kodzie zamiast o sobie. Jeśli zauważysz, że rozmowa zjechała na tickety, nie musisz tego ucinać. Zapytaj o to, co stoi za zadaniem: *„Ten ticket ciągnie się trzeci tydzień. Co w nim jest najbardziej męczące?”*. Od tego pytania łatwo przejść do niejasnych wymagań, braku pomocy albo znużenia.

> **Zasada własności:** większość czasu na 1:1 należy do pracownika, orientacyjnie 70–80%. Jeśli przez połowę spotkania mówisz ty, zadaj pytanie i poczekaj na odpowiedź.

Z tej zasady wynika coś praktycznego: to nie jest twoje spotkanie, na które zapraszasz pracownika. To jego czas z tobą. Powiedz to wprost na pierwszym 1:1, bo większość ludzi przyjdzie z założeniem, że szef będzie o coś pytał albo z czegoś rozliczał.

## 2. Rytm, żelazna zasada nieodwoływania i współdzielona agenda

**Częstotliwość.** Dwa sprawdzone warianty to co tydzień po 30 minut albo co dwa tygodnie po 45 minut. Częstszy rytm sprawdza się przy nowych osobach, w trudnym projekcie i w zespole do około 8 osób. Rzadszy wystarcza przy samodzielnych seniorach i w większym dziale. Przy spotkaniach rzadszych niż co dwa tygodnie trudno utrzymać ciągłość, bo każde zaczyna się od przypominania sobie, o czym mówiliście. Policz też własny czas: 11 osób po 30 minut to 5,5 godziny tygodniowo, bez przygotowania i notatek. Jeśli masz pod sobą 20 osób, cotygodniowe 1:1 ze wszystkimi nie jest realne i to jeden z powodów, dla których w większym dziale część rozmów przejmują Team Leadzi lub kolejni EM-owie (zob. [część o skalowaniu działu](../03-strategia/05-praca-przez-tech-leadow.md)).

**Przekładaj, nie kasuj.** Spotkanie odwołane raz z powodu awarii nic nie znaczy. Odwoływane regularnie mówi: *„wszystko inne jest ważniejsze niż ty”*, i ludzie przestają przynosić na nie cokolwiek, co wymaga przygotowania. Jeśli wypadnie pilny incydent na produkcji, od razu proponuj nowy termin w tym samym tygodniu.

**Współdzielony dokument.** Trzymajcie jeden wspólny plik (Notion, Google Docs, Confluence), w którym najnowsze spotkanie jest zawsze na górze. Obie strony dopisują punkty przed rozmową, a na końcu zapisujecie krótkie **action items**, czyli ustalone działania, każde z osobą odpowiedzialną i terminem. Dokument rozwiązuje dwa problemy: tematy, które przychodzą do głowy we wtorek, nie giną do piątku, a ustalenia sprzed miesiąca da się sprawdzić, zamiast spierać się o to, kto co obiecał. Gotowy plik do skopiowania znajdziesz w [szablonie agendy 1:1](szablony/agenda-1-na-1.md).

Nie zapisuj w tym dokumencie informacji o zdrowiu ani życiu prywatnym. Plik w firmowym narzędziu mogą zobaczyć także inne osoby, np. administratorzy, a dane o zdrowiu RODO traktuje jako szczególnie chronione. Jeśli ktoś mówi ci, że jest w trakcie leczenia, do notatek trafia najwyżej „ustaliliśmy mniejsze obciążenie do końca miesiąca”, bez powodu.

**Miejsce i forma.** Przy pracy zdalnej włącz kamerę, jeśli obie strony na to przystają, i zamknij komunikator. Zerkanie na powiadomienia widać nawet przez ekran. Część osób otwiera się łatwiej na spacerze niż przy stole, warto to zaproponować.

## 3. Rozmowa 1:1 — źle vs dobrze

### Źle (odpytywanie ze statusu i pytania zamknięte)

> **EM:** „Cześć, wszystko okej u ciebie?”
> **Programista:** „Tak, w porządku.”
> **EM:** „Super. A jak tam ten endpoint do raportów w Go? Wyrobisz się do piątku?”
> **Programista:** „Tak, myślę, że tak.”
> **EM:** „Świetnie, to jak nie masz pytań, kończymy wcześniej.”

**Dlaczego to nie działa?** Na pytanie *„Wszystko okej?”* zwyczajowo odpowiada się *„Tak”*. To formuła powitalna, a nie zaproszenie do rozmowy. Pytanie o termin z Jiry ustawia resztę spotkania na poziomie operacyjnym, a propozycja wcześniejszego zakończenia mówi, że nie spodziewasz się niczego więcej.

### Dobrze (pytania otwarte, drążenie i realna pomoc)

> **EM:** „Widzę, że w dokumencie nie ma jeszcze tematów — zacznijmy od szybkiego pulsu. W skali 1 do 5, ile było w tobie energii do pracy w tym tygodniu?”
> **Programista:** „Hmm, chyba 3.”
> **EM:** „Co najbardziej zjadało ci tę energię, że to nie jest 4 albo 5?”
> **Programista:** „Szczerze mówiąc, trzeci raz w tym tygodniu zmieniliśmy wymagania do formularza w Angularze kiedy testy były już napisane. Trochę mam wrażenie, że robimy pracę na śmietnik.”
> **EM:** „Rozumiem, to jest mega frustrujące. Który moment w tych zmianach bolał najbardziej — brak makiety przed startem czy brak uzgodnienia z backendem? Zobaczmy, co możemy zmienić przed kolejnym sprintem i jak ja mogę to poruszyć z PM-em.”

**Dlaczego to działa?** Odpowiedź w skali 1–5 daje punkt zaczepienia: można zapytać, dlaczego nie więcej, a to pytanie jest łatwiejsze niż „co ci przeszkadza?”. Zauważ, że kierownik nie tłumaczy, skąd biorą się zmiany wymagań, i nie broni PM-a. Najpierw dopytuje, a dopiero potem proponuje, co sam może zrobić. Z rozmowy wyszedł problem z procesem, który dotyczy całego zespołu, więc jego naprawienie pomoże także innym. Gdy co tydzień słyszysz tę samą liczbę, zmień pytanie, bo odpowiedź stała się odruchem.

Umiejętność, która robi tu największą różnicę, to wytrzymanie ciszy. Po pytaniu otwartym rozmówca potrzebuje kilku sekund na zastanowienie. Jeśli zapełnisz tę przerwę drugim pytaniem albo własną odpowiedzią, dostaniesz potwierdzenie swojego domysłu zamiast tego, co ta osoba myśli.

## 4. Jak prowadzić 1:1 z różnymi osobami

Jeden scenariusz nie zadziała u wszystkich, bo ludzie różnie mówią o trudnych sprawach. Tabela opisuje trzy sytuacje, które zdarzają się najczęściej i wymagają innego podejścia:

| Typ rozmówcy | Typowy problem | Jak prowadzić rozmowę |
|--------------|----------------|------------------------|
| **Osoba zamknięta / małomówna** | Przychodzi z pustą agendą, odpowiada „wszystko ok”, unika narzekania. | Wysyłaj 2 konkretne pytania dzień wcześniej (część osób woli pomyśleć przed rozmową). Pytaj o konkretne zdarzenia, nie ogóły (*„Co w ostatnim sprincie zajęło ci nieproporcjonalnie dużo czasu?”*). Wytrzymaj 5–7 sekund ciszy po pytaniu i nie zagłuszaj jej kolejnym pytaniem. |
| **Osoba dominująca / narzekająca** | Wygłasza 25-minutowy monolog o wszystkim, co w firmie jest zepsute, nie zostawiając czasu na rozwiązania ani twoje tematy. | Ustal na starcie podział czasu (*„Mamy 30 minut: pierwsze 20 na twoje tematy, ostatnie 10 na mój feedback i plan na kwartał”*). Przekierowuj narzekanie na sprawczość: *„Słyszę, że ten proces cię frustruje. Gdyby dało się jutro zmienić w nim jedną konkretną rzecz, co by to było?”* |
| **Senior, który „nie potrzebuje 1:1”** | Mówi: *„U mnie wszystko działa, szkoda naszego czasu”*. | Przenieś rozmowę na poziom strategiczny: poproś go o opinię o kondycji architektury, ryzykach długu technicznego, mentoringu juniorów lub planach na kolejne 2 kwartały. Jeśli to nie pomoże, zaproponuj rzadszy rytm. |

Te typy opisują zachowanie w danym momencie, a nie charakter człowieka. Ktoś małomówny w pierwszym miesiącu może po pół roku mówić bez przerwy, gdy przekona się, że nic złego z tego nie wynikło. A nagłe zamilknięcie osoby, która dotąd chętnie rozmawiała, to sygnał ważniejszy niż którykolwiek z tej tabeli. Powiedz wtedy, co widzisz: *„Od paru tygodni mam wrażenie, że mówisz mniej niż zwykle. Coś się zmieniło?”*.

Przy narzekaniu uważaj na przeciwny błąd. Czasem człowiek chce się po prostu wygadać i nie oczekuje planu naprawczego. Możesz zapytać wprost: *„Mam coś z tym zrobić, czy wystarczy, że o tym wiem?”*.

## 5. Zamykanie pętli — zaufanie buduje się między spotkaniami

Jeśli po rozmowie nic się nie dzieje, następnym razem ludzie powiedzą mniej. To działa jak zgłaszanie błędów do projektu, w którym nikt nie odpowiada na zgłoszenia: po trzecim razie przestajesz pisać. Gdy obiecujesz, że wyjaśnisz sprawę dostępów albo porozmawiasz z PM-em o wymaganiach:

1. Zapisz to od razu w sekcji *action items* we współdzielonym dokumencie.
2. Na początku kolejnego 1:1 poświęć 2 minuty na odhaczenie poprzednich ustaleń.
3. Jeśli czegoś nie udało ci się załatwić, powiedz to pierwszy i wyjaśnij dlaczego.

Obiecuj tyle, ile możesz spełnić. „Załatwię ci podwyżkę” to obietnica, na którą zwykle nie masz wyłącznego wpływu. „Sprawdzę, kiedy są decyzje o wynagrodzeniach i czego trzeba, i powiem ci to do piątku” jest w całości po twojej stronie. Czasem najlepsze, co możesz zrobić, to powiedzieć „nie da się i dlatego”. To lepsze niż temat, który przez pół roku wisi jako „pracuję nad tym”.

## Ćwiczenia

Obie sytuacje wyglądają na drobne, a w obu łatwo stracić zaufanie jednym zdaniem. Zapisz swoją odpowiedź, zanim otworzysz analizę.

### Dylemat 1: „Nie potrzebuję 1:1”
Marek, najbardziej doświadczony Senior Go w dziale (7 lat w firmie), pisze ci przed trzecim z kolei 1:1: *„Hej, u mnie wszystko gra, nie mam żadnych tematów, może odwołamy? Szkoda twojego i mojego czasu”*. Wiesz, że Marek ostatnio coraz ostrzej komentuje PR-y juniorów i zdarza mu się omijać ustalenia z planowania. Co odpisujesz?

### Dylemat 2: Plotka i skarga na kolegę na 1:1
Podczas 1:1 Kasia (Angular) mówi: *„Muszę ci coś powiedzieć w zaufaniu: Piotrek z backendu w ogóle nie testuje swoich endpointów. Przez niego drugi sprint z rzędu tracę pół dnia na szukanie błędów, ale proszę, nie mów mu, że to ode mnie, bo nie chcę dramy”*. Jak reagujesz podczas rozmowy i co robisz dalej?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Opcja A (zgoda na odwołanie):** „Spoko, w razie czego daj znać”. -> **Skutek:** nie masz kiedy porozmawiać o tonie w PR-ach, a problem rośnie.
- **Opcja B (zatrzymanie spotkania z konkretną wartością dla Marka — zalecana):**
  *„Rozumiem, że bieżąca praca idzie gładko — nie musimy robić statusu. Zostańmy przy 20 minutach, bo mam dwa konkretne tematy: chcę poznać twoje zdanie o kierunku architektury modułu SIP na przyszły kwartał oraz porozmawiać o tym, jak układamy code review z młodszymi osobami w zespole”*.
  **Dlaczego to działa?** Podajesz konkretne tematy, więc spotkanie ma sens, a rozmowa o *code review* nie jest zaskoczeniem.

  Ostrzejsze komentarze i omijanie ustaleń mogą być objawem, a nie przyczyną. Po siedmiu latach w jednej firmie źródłem bywa znużenie, poczucie pominięcia albo przeciążenie tym, że wszyscy przychodzą po pomoc. Sam ton w recenzjach trzeba poruszyć (o tym, jak to zrobić, mówi [następny moduł](03-feedback-i-docenianie.md)), ale warto też sprawdzić, co za nim stoi.

#### Dylemat 2 — analiza opcji
- **Opcja A (obietnica pełnej tajemnicy i brak działania):** „Jasne, nikomu nie powiem” i nic z tym nie robisz. -> **Skutek:** problem dalej psuje jakość i buduje cichą frustrację w zespole.
- **Opcja B (złamanie zaufania):** idziesz do Piotrka i mówisz „Kasia się skarżyła, że nie testujesz endpointów”. -> **Skutek:** Kasia i wszyscy, którzy się o tym dowiedzą, przestaną mówić ci o problemach.
- **Opcja C (zalecana — granica poufności + zachęta do rozmowy + weryfikacja faktów):**
  1. Dziękujesz Kasi za sygnał i dopytujesz o konkretne fakty (które PR-y, które endpointy).
  2. Wyjaśniasz granicę: *„Nie pójdę do Piotrka z tekstem 'Kasia na ciebie doniosła'. Jeśli jednak problem powtarza się w kolejnych sprintach, muszę go rozwiązać systemowo albo porozmawiać z nim na bazie konkretnych faktów z naszych zgłoszeń”*.
  3. Pytasz, czy Kasia rozmawiała z Piotrkiem bezpośrednio i czy potrzebuje pomocy w ułożeniu tej rozmowy.
  4. Równolegle weryfikujesz fakty w Jirze i Git (np. czy brakuje testów kontraktowych, sprawdzających zgodność API między backendem a frontendem, albo testów API w CI). Wtedy temat możesz podnieść na bazie danych i jakości procesu, nie plotki.

  Pełnej tajemnicy nie obiecuj nigdy z góry: przy sygnale o mobbingu, dyskryminacji albo zagrożeniu bezpieczeństwa masz obowiązek zareagować. Powiedz to, zanim usłyszysz szczegóły.

</details>

### Zadanie w terenie
Skopiuj [szablon agendy 1:1](szablony/agenda-1-na-1.md) i wdróż go z co najmniej dwiema osobami z zespołu przed najbliższym spotkaniem. Poproś je dzień wcześniej o dopisanie 1–2 punktów. Na spotkaniu świadomie **nie otwieraj Jiry** i sprawdź, jakie tematy wypłyną, gdy zostawisz 5 sekund ciszy po pytaniu otwartym.

## Ściągawka

| Element 1:1 | Standard, który działa | Antywzorzec |
|-------------|------------------------|-------------|
| Cel | Rozwój, blokery, nastrój, relacje, dwustronny feedback | Odpytywanie ze statusu zadań w Jirze |
| Proporcja mówienia | 70–80% pracownik, 20–30% EM | Monolog kierownika |
| Rytm | Co tydzień 30 min lub co 2 tyg. 45 min; przekładane, nie kasowane | „W razie czego przyjdź” |
| Agenda i pamięć | Współdzielony dokument + sprawdzanie *action items* na kolejnym spotkaniu | Brak notatek i zapominanie obietnic |

## Podsumowanie

1. Spotkanie 1:1 służy do wykrywania problemów, których nie widać na tablicy zadań.
2. Współdzielona agenda ([agenda-1-na-1.md](szablony/agenda-1-na-1.md)) i pytania otwarte pozwalają przejść od pustego „wszystko okej” do realnych problemów i ambicji.
3. To, czy ludzie będą ci ufać na 1:1, zależy nie tylko od tego, jak słuchasz, ale też od tego, czy realizujesz obiecane *action items* między spotkaniami.
4. Na 1:1 będziesz też przekazywać pochwały i uwagi — jak je formułować, pokazuje kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [1. Od programisty / Tech Leada do kierownika: pierwsze 90 dni](01-pierwsze-90-dni-zmiana-roli.md) · **Następny moduł:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](03-feedback-i-docenianie.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
