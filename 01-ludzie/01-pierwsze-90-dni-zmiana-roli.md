---
id: "01"
title: "Od programisty / Tech Leada do kierownika: pierwsze 90 dni"
difficulty: "beginner"
section: "01-ludzie"
prerequisites: []
---

# 1. Od programisty / Tech Leada do kierownika: pierwsze 90 dni

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** brak (punkt startowy tutorialu)
- **Cele nauki:**
  1. Zrozumieć, jak zmienia się miara sukcesu przy przejściu z roli programisty lub Tech Leada na kierownika działu (Engineering Managera).
  2. Rozpoznać i uniknąć pułapki „super-programisty” oraz mikrozarządzania.
  3. Ułożyć realistyczny plan pierwszych 30/60/90 dni obejmujący relacje z zespołem, przełożonym i działami partnerskimi.
  4. Zaplanować własny tydzień tak, żeby ważne sprawy nie przegrywały z pilnymi.

---

Pierwszy poniedziałek w roli kierownika działu. Jeszcze w piątek twoją pracą były najtrudniejsze zadania w systemie SIP (Systemie Informacji Pasażerskiej, który rozwija twój dział), zapytania w PostgreSQL i połowa recenzji pull requestów (PR-ów). Dziś w kalendarzu masz sześć spotkań, dwa pytania od Product Managera o terminy, prośbę o zgodę na urlop i wiadomość od juniora z Angulara, że „chyba utknął”. O 17:00 nie masz ani jednego commita, masz za to poczucie, że dzień poszedł na nic.

To poczucie jest mylące, ale trudno się go pozbyć. Przez lata sygnał, że dzień był dobry, był czytelny: coś działało, czego rano jeszcze nie było. W nowej roli ten sygnał znika, a nic go od razu nie zastępuje. Kto nadal mierzy dzień własnym kodem, zaczyna pisać go wieczorami, a decyzje, na które czeka zespół, odkłada. Ten moduł opisuje, czym zastąpić starą miarę i jak zaplanować pierwsze trzy miesiące.

Przyda się kilka nazw, które wracają w całym tutorialu. **Engineering Manager** (EM) odpowiada za ludzi i za wyniki zespołu lub kilku zespołów: kto w nich pracuje, czy się rozwija, czy dział dowozi to, co obiecał. **Tech Lead** (TL) odpowiada za stronę techniczną jednego zespołu i zwykle sam nadal programuje. **Product Manager** (PM) decyduje, co i w jakiej kolejności produkt ma dawać użytkownikom. W małych firmach te role się nakładają, a nazwy bywają używane zamiennie, dlatego w nowym miejscu warto na początku ustalić, za co konkretnie odpowiada każda z tych osób.

## 1. Zmiana miary sukcesu: od własnego kodu do dźwigni całego działu

Przy pisaniu kodu wynik widać od razu: testy przeszły, PR jest zmergowany. W roli kierownika na efekt decyzji czeka się tygodnie albo kwartały. Zatrudniona dziś osoba zacznie samodzielnie pracować za kilka miesięcy. Rozmowa, w której pomagasz komuś zrozumieć, czemu jego zmiany utykają w recenzjach, da efekt dopiero po wielu kolejnych PR-ach, i to nie zawsze da się jej przypisać.

Dlatego zmienia się to, co uznajesz za swój produkt. Nie jest nim już twój własny kod, lecz **zdolność całego działu (np. 2–3 zespołów Go/Angular/PostgreSQL) do przewidywalnego dostarczania wartości**. Andy Grove w książce *High Output Management* ujął to tak: wynik kierownika to wynik jego organizacji i tych sąsiednich, na które ma wpływ. Z tej definicji wynika pojęcie **dźwigni** (*leverage*): ta sama godzina twojej pracy może dać bardzo różny efekt. Godzina spędzona na naprawie błędu daje jedną naprawę. Godzina spędzona na ustaleniu z zespołem, jak wygląda dobra recenzja kodu, poprawia każdy kolejny PR u kilku osób przez wiele miesięcy. Godzina odkładania decyzji, na którą czekają cztery osoby, ma dźwignię ujemną.

```mermaid
flowchart LR
    IC["Programista / Senior<br/>Miara: własne PR-y,<br/>jakość mojego modułu"] --> TL["Tech Lead<br/>Miara: spójność techniczna<br/>jednego zespołu"]
    TL --> EM["Engineering Manager<br/>Miara: wyniki działu,<br/>zdrowie ludzi, przewidywalność"]
```

Diagram pokazuje, że przy każdym kroku zakres odpowiedzialności rośnie, a wpływ staje się bardziej pośredni. „Przewidywalność” oznacza tu coś konkretnego: gdy zespół mówi, że funkcja będzie gotowa w maju, to jest gotowa w maju, a jeśli nie będzie, wiadomo o tym już w marcu. „Zdrowie ludzi” to nie miły dodatek. Osoba przeciążona lub zniechęcona pracuje gorzej, a jeśli odejdzie, znalezienie i wdrożenie następcy zajmuje miesiące.

Stary nawyk („zrobię to w 2 godziny, zamiast tłumaczyć przez godzinę”) za każdym razem wygląda rozsądnie, bo w pojedynczym przypadku rachunek się zgadza. Koszt pojawia się później i nie widać go przy żadnej konkretnej decyzji. Zespół nie uczy się rozwiązywać trudnych problemów, bo zawsze przychodzisz z ratunkiem, więc następnym razem ta sama osoba znów potrzebuje twoich dwóch godzin. Ty stajesz się wąskim gardłem każdej ważnej decyzji, bo ludzie przestają je podejmować sami. Wreszcie brakuje ci czasu na rekrutację, usuwanie blokerów między zespołami i rozmowy o priorytetach z biznesem, a tego **nikt inny** za ciebie nie zrobi.

> **Pułapka:** „Będę kodować 50% czasu i zarządzać 50% czasu”. Przy jednym małym zespole (3–4 osoby) hybryda Tech Lead/EM czasem działa, ale przy 8–15 osobach i 2–3 zespołach zwykle kończy się tym, że w dzień masz spotkania, a kod piszesz wieczorem, albo bierzesz zadania ze ścieżki krytycznej sprintu i opóźniasz resztę zespołu. Jeśli chcesz dotykać kodu, rób to poza ścieżką krytyczną (małe narzędzia, prototypy, przeglądy incydentów). Szerzej o tym mówi [moduł 13 części 3 tutorialu System Design (*Architect Elevator*)](../../system-design-tutorial/03-architektura/13-team-lead-do-architekta.md).

**Ścieżka krytyczna** to łańcuch zadań, od którego zależy termin: jeśli któreś się spóźni, spóźni się całość. **Sprint** to stały, krótki okres (często dwa tygodnie), na który zespół planuje pracę. Kierownik, którego w środku sprintu wciąga pożar kadrowy, porzuca swoje zadanie na trzy dni. Jeśli to zadanie blokowało inne, cały zespół płaci za to, że szef chciał sobie poprogramować.

Nie znaczy to, że wiedza techniczna przestaje być potrzebna. Bez niej nie ocenisz, czy estymacja jest realna, czy ryzyko zgłaszane przez seniora jest poważne i czy kandydat na rozmowie wie, o czym mówi. Zmienia się sposób jej używania: częściej zadajesz pytania, rzadziej piszesz rozwiązanie.

## 2. Pułapka „super-programisty” — źle vs dobrze

Wtorek przed wydaniem nowej wersji panelu SIP. Mid developer walczy od rana z wydajnością zapytania w PostgreSQL do widoku historii zdarzeń. Zostały dwa dni do końca sprintu. Umiesz rozwiązać ten problem w kwadrans i właśnie dlatego sytuacja jest trudna: pokusa jest silna, a argument za nią prawdziwy.

### Źle (ratownik / mikrozarządzanie)

> **EM (na komunikatorze):** „Daj, podeślij mi brancha, zaraz dopiszę ten indeks i przepiszę zapytanie w Go, bo nie zdążymy na demo. Weź w tym czasie jakiegoś drobnego buga z CSS-a”.

**Co się właśnie stało?** Zadanie będzie gotowe o kilka godzin szybciej, ale zespół dostał sygnał: *„kiedy robi się poważnie, szef zabiera klawiaturę”*. Mid developer nie nauczył się czytać wyniku `EXPLAIN (ANALYZE, BUFFERS)`, czyli polecenia, którym PostgreSQL pokazuje, jak faktycznie wykonał zapytanie, ile to trwało i ile danych przeczytał. Za miesiąc przy podobnym problemie znowu przyjdzie do ciebie. Do tego twoje własne zadania kierownicze, na przykład przygotowanie rozmowy z PM-em o kolejnym kwartale, spadły na jutro. Jest jeszcze koszt, o którym łatwo zapomnieć: ta osoba rano była właścicielem zadania, a po południu poprawia CSS, bo okazała się „za słaba”. Nikt tego nie powiedział, ale tak to wygląda z jej strony.

### Dobrze (dźwignia i wsparcie bez przejmowania)

> **EM:** „Widzę, że to zapytanie stawia opór. Poświęćmy mu 20 minut — pokaż mi plan wykonania (`EXPLAIN`) i powiedz, jaka hipoteza jest już sprawdzona. Jeśli po 20 minutach nadal nie będzie jasnego tropu, sparujemy cię na godzinę z Markiem (Senior Backend), a ja w tym czasie uprzedzę PM-a, że w razie ryzyka wydamy widok bez sortowania po kolumnie X”.

**Dlaczego to działa?** Programista zachowuje własność zadania (*ownership*) i uczy się diagnozy, bo to on opisuje hipotezę, a ty pytasz. Dwadzieścia minut to limit, który chroni oba cele: daje czas na naukę, ale nie pozwala przepalić całego dnia. Łączysz go z odpowiednim seniorem, więc wiedza rozchodzi się po zespole i następnym razem jest drugi adres poza tobą. I robisz to, co należy do EM: zarządzasz ryzykiem terminu oraz oczekiwaniami biznesu. Plan awaryjny (widok bez jednego sortowania) przygotowujesz we wtorek, kiedy jest jeszcze czas na rozmowę, a nie w czwartek wieczorem.

Czasem trzeba jednak przejąć zadanie, np. podczas awarii na produkcji, gdy każda minuta kosztuje, a nauka może poczekać. Powiedz wtedy otwarcie, że to wyjątek i dlaczego, a po wszystkim wróć z tą osobą do rozwiązania i przejdźcie przez nie razem. Kłopot zaczyna się wtedy, gdy „sytuacja wyjątkowa” zdarza się co drugi tydzień. To znak, że problem leży gdzie indziej: w planowaniu, w zbyt ciasnych terminach albo w tym, że w zespole tylko ty coś umiesz.

## 3. Plan pierwszych 30 / 60 / 90 dni

W pierwszym tygodniu łatwo zauważyć rzeczy, które wyglądają źle, i od razu je zmieniać. Część z nich ma jednak powód, którego jeszcze nie znasz. Dwutygodniowy cykl wydań może wynikać z umowy z klientem, a ręczny krok we wdrożeniu z incydentu sprzed roku. Zanim coś zmienisz, dowiedz się, **dlaczego** wygląda właśnie tak. Przy zmianie wprowadzonej bez tej wiedzy ryzykujesz dwa razy: możesz zepsuć coś, co działało, i pokazać ludziom, że ich wcześniejszych decyzji nie uważasz za warte pytania.

Podział na trzy okresy po 30 dni to popularna rama (szeroko opisał ją Michael Watkins w książce *The First 90 Days*), a nie harmonogram do odhaczania. Jej sens polega na kolejności: najpierw rozumiesz, potem poprawiasz, na końcu planujesz dalej. W małym, spokojnym zespole przejdziesz ją szybciej, w dziale po reorganizacji wolniej.

| Okres | Główny cel | Konkretne działania | Czego świadomie NIE robić |
|-------|------------|---------------------|---------------------------|
| **Dni 1–30: Słuchanie i mapa terenu** | Zbudować zaufanie i zebrać rzetelny obraz sytuacji. | Odbyć pierwsze 1:1 z każdym członkiem działu (pytać o to, co działa, co boli i czego oczekują od kierownika). Porozmawiać z przełożonym o jego definicji sukcesu dla działu na najbliższe 6 miesięcy. Poznać kluczowych partnerów (PM, QA, Wsparcie, Sprzedaż). Zmapować architekturę, dług techniczny i otwarte ryzyka. | Nie robić wielkich reorganizacji. Nie obiecywać podwyżek ani zmian procesów przed zebraniem pełnego obrazu. |
| **Dni 31–60: Stabilizacja i szybkie zwycięstwa** | Usunąć 2–3 największe utrudnienia i ustalić rytm pracy. | Wprowadzić regularne 1:1 i jasny rytm komunikacji. Rozwiązać 1–2 konkretne problemy zgłoszone przez zespół (np. zbyt długie czekanie na *code review*, brak stabilnego środowiska staging, wrzutki z zewnątrz). Uporządkować priorytety z PM-em. | Nie naprawiać wszystkiego naraz. Wybierz maksymalnie 2–3 usprawnienia, które zespół realnie odczuje. |
| **Dni 61–90: Przewidywalność i kierunek** | Przejść z trybu gaszenia pożarów do planowania. | Ułożyć plan na kolejny kwartał (cele, *capacity*, ryzyka). Ustalić cele rozwojowe z kluczowymi osobami. Przedstawić przełożonemu krótki raport po 90 dniach: jaki był stan na początku, co się poprawiło, jakie są główne priorytety na kolejne pół roku. | Nie chować problemów pod dywan. Raport po 90 dniach ma pokazać realny stan działu, także słabe strony. |

Kilka słów z tabeli wymaga rozwinięcia. **1:1** to regularne spotkanie we dwoje z każdą osobą z twojego zespołu, któremu poświęcony jest cały [następny moduł](02-spotkania-1-na-1.md). **Dług techniczny** to skróty i zaległości w kodzie, które dziś spowalniają pracę (więcej w [części o dostarczaniu](../02-dostarczanie/04-dlug-techniczny-w-praktyce.md)). **Staging** to środowisko próbne, możliwie podobne do produkcyjnego. **Capacity** to realna liczba osobodni, którą zespół ma na zaplanowaną pracę po odjęciu urlopów, dyżurów i spotkań.

„Szybkie zwycięstwa” z drugiego miesiąca mają określoną funkcję. Po 30 dniach słuchania ludzie sprawdzają, czy coś z tego wynikło. Jeśli usłyszeli tylko „dzięki, notuję”, w kolejnej rozmowie powiedzą mniej. Wybierz więc problem, który boli często, da się usunąć w kilka tygodni i nie wymaga niczyjej zgody poza twoją i zespołu. Przebudowa architektury tu się nie kwalifikuje. Zasada, że każdy PR dostaje pierwszą recenzję w ciągu dnia roboczego, już tak.

Zapisz sobie też w pierwszym tygodniu to, co cię dziwi. Po trzech miesiącach przyzwyczaisz się i przestaniesz to widzieć, a notatki z pierwszych dni będą dobrym materiałem do raportu po 90 dniach.

## 4. Cztery kluczowe relacje na start

W pierwszych dwóch tygodniach porozmawiaj z czterema grupami. Każda widzi inny fragment sytuacji i żadna nie widzi całości, dlatego rozmowa z jedną da ci przekrzywiony obraz. Przy każdej grupie masz pytania na początek. Są otwarte celowo: nie da się na nie odpowiedzieć „tak” lub „nie”.

1. **Twój przełożony (VP Engineering / CTO / Dyrektor):**
   - *„Po czym za 6 miesięcy poznasz, że dobrze wykonuję swoją rolę?”*
   - *„Jakie są dzisiaj trzy największe ryzyka dla firmy ze strony naszego działu?”*
   - *„Jaką częstotliwość i formę raportowania preferujesz? O czym chcesz wiedzieć od razu, a co mam rozstrzygać samodzielnie?”*
2. **Byli koledzy, teraz podwładni (przy awansie wewnętrznym):**
   - Zamiast udawać, że nic się nie zmieniło, nazwij zmianę na pierwszym 1:1: *„Do wczoraj siedzieliśmy ramię w ramię przy kodzie, od dziś odpowiadam za to, żebyście mieli dobre warunki do pracy, jasne priorytety i rozwój. Możesz też liczyć na szczery feedback, również trudny. Co dla ciebie jest teraz najważniejsze w naszej współpracy?”*
3. **Partnerzy w bok (Product Manager, QA, Operacje/Wsparcie):**
   - *„Co w dotychczasowej współpracy z deweloperami działało najlepiej, a co najczęściej powodowało frustrację?”*
4. **Twój własny zespół liderów (Tech Leadzi / Seniorzy):**
   - *„Które decyzje techniczne chcesz prowadzić samodzielnie, a gdzie potrzebujesz mojej osłony lub wsparcia?”*

Rozmowę z przełożonym zrób jako jedną z pierwszych, bo od odpowiedzi na pytanie o sukces zależy, czego w ogóle szukać u pozostałych. Zdarza się, że zarząd oczekuje szybszego dostarczania, a zespół czeka, aż nowy szef wreszcie ograniczy liczbę wrzutek. Te cele mogą się zgadzać albo nie, a lepiej wiedzieć to w drugim tygodniu niż przy ocenie po roku. Pytanie o raportowanie chroni przed dwiema przeciwnymi wpadkami: zasypywaniem dyrektora drobiazgami i sytuacją, w której o poważnym problemie dowiaduje się od klienta.

Przy awansie wewnętrznym dochodzi jeszcze jedna sprawa. Dawni koledzy znają twoje opinie o ludziach i procesach, bo padały przy kawie. Teraz te same słowa mają inną wagę, bo wpływasz na oceny i podwyżki. Narzekanie „w górę” razem z zespołem przestaje być niewinne, a faworyzowanie dawnego towarzysza od lunchu szybko ktoś zauważy.

## 5. Twój kalendarz i twoja energia

Po kilku tygodniach kalendarz kierownika zapełnia się sam: cudze zaproszenia, pytania na czacie, pożary. Przygotowanie do 1:1, ocena okresowa czy przemyślenie planu na kwartał nie mają nadawcy, który by się o nie upomniał, więc spadają na wieczór albo wcale się nie dzieją.

Pomaga rozróżnienie znane jako **macierz Eisenhowera**: sprawy dzieli się według dwóch cech, **pilne** (ktoś czeka teraz) i **ważne** (ma znaczenie za kwartał). Pożary są pilne i ważne, więc i tak je załatwisz. Kłopot dotyczy rzeczy ważnych i niepilnych: rozwoju ludzi, rekrutacji z wyprzedzeniem, usuwania przyczyn powtarzających się problemów. Dostają czas tylko wtedy, gdy zarezerwujesz go wcześniej.

Zacznij od stałych bloków w kalendarzu i traktuj je jak spotkania z innymi:

| Blok | Ile | Na co |
|------|-----|-------|
| Praca koncepcyjna | 2 × 90 min w tygodniu | Plany, dokumenty, decyzje, które wymagają myślenia |
| Przygotowanie do 1:1 | 10 min przed każdym | Przeczytanie notatek i ustaleń z poprzedniego spotkania |
| Przegląd tygodnia | 30 min, np. w piątek | Twoje otwarte obietnice, decyzje, na które ktoś czeka, co w przyszłym tygodniu oddać komuś innemu |
| Bufor | co najmniej godzina dziennie | Sprawy, których nie da się zaplanować |

Prowadź **jedną listę otwartych zobowiązań**: co, komu i na kiedy jest przez ciebie obiecane. Obietnice rozsypane po czacie, notatkach i pamięci to najprostszy sposób na utratę zaufania, a nowy kierownik składa ich dużo.

Przy każdym nowym temacie zadaj po kolei trzy pytania: czy to w ogóle trzeba zrobić, czy muszę to zrobić ja i czy musi być teraz. Spotkanie bez celu odrzuć albo poproś o notatkę, zadanie techniczne [oddeleguj](04-delegowanie-bez-mikrozarzadzania.md), a sprawę niepilną zapisz z datą.

Zadbaj też o wsparcie dla siebie. Twój przełożony powinien mieć z tobą regularne 1:1, a jeśli ich nie proponuje, poproś o nie. Poza linią służbową przydaje się ktoś, z kim możesz omówić trudny przypadek bez nazwisk: inny kierownik z firmy, mentor, grupa praktyków. Część spraw, które niesiesz, jest poufna i nie możesz ich rozładować w zespole, z którego się właśnie wyszło. Ustal wreszcie godziny, po których nie czytasz czatu, i numer, pod którym można cię złapać przy prawdziwej awarii. Jedno bez drugiego nie zadziała.

## Ćwiczenia

Zanim otworzysz analizę, napisz własną odpowiedź, najlepiej dokładnie tymi słowami, które padłyby w rozmowie. Różnica między „porozmawiam z nim” a gotowym zdaniem jest duża i właśnie ją te ćwiczenia mają pokazać.

### Dylemat 1: Awans wewnętrzny i „dawny kumpel”
Obejmujesz rolę EM-a w zespole, w którym jeszcze wczoraj twoim stanowiskiem był Senior. Twój najbliższy kolega z zespołu, Tomek, na pierwszym planowaniu sprintu rzuca przy wszystkich z uśmiechem: *„O, nasz nowy dyrektor przyszedł pilnować tabelek w Jirze — zobaczymy, czy jeszcze pamiętasz, jak się pisze w Go”*. Kilka osób się zaśmiało, ale atmosfera zrobiła się napięta. Jak reagujesz na spotkaniu i co robisz po nim?

### Dylemat 2: Prośba zarządu w drugim tygodniu
W 10. dniu na stanowisku dyrektor handlowy pisze do ciebie bezpośrednio na komunikatorze: *„Klient z dużego miasta chce w piątek demo nowej funkcji eksportu raportów SIP. Wiem, że masz świetnych ludzi w Go i Angularze, wrzuć to proszę na górę kolejki — to zamknie nam umowę”*. Nie było jeszcze nawet rozmowy z Product Managerem. Co odpisujesz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Opcja A (agresywna obrona autorytetu):** „Tomek, takie komentarze zostaw dla siebie, teraz ja tu prowadzę sprint”. -> **Skutek:** żart zamieniasz w konflikt, a zespół widzi, że nowa rola zmieniła twój ton.
- **Opcja B (zignorowanie na stałe):** śmiejesz się nerwowo i nigdy nie wracasz do tematu. -> **Skutek:** docinki mogą się powtarzać, a ty nie wiesz, co za nimi stoi.
- **Opcja C (zalecana — lekki dystans na forum + spokojna rozmowa 1:1):**
  - Na spotkaniu odpowiadasz krótko, bez napięcia: *„Spokojnie, w Go wciąż pamiętam, gdzie stawiać średniki: nigdzie. A dziś jestem tu po to, żebyście nie dostali w połowie sprintu pięciu wrzutek z zewnątrz. Wróćmy do zakresu sprintu”*.
  - Po spotkaniu (na 1:1) rozmawiasz z Tomkiem szczerze i po ludzku: *„Wiem, że ta zmiana roli jest dla nas obu trochę dziwna, bo dotąd byliśmy na równi. Zależy mi na tym, żebyśmy zachowali dobrą relację, ale docinki przy zespole utrudniają mi wejście w rolę. Jeśli coś cię w moim podejściu gryzie, powiedz mi to proszę wprost tutaj”*.

  Za takim żartem często stoi coś konkretnego: obawa, że kolega zmieni się w kontrolera, albo żal, że to nie Tomek dostał tę rolę. Drugie zdarza się przy awansach wewnętrznych częściej, niż się o tym mówi. Jeśli tak jest, nie przepraszaj za swój awans, tylko porozmawiaj o tym, czego Tomek chce dla siebie i jak możesz w tym pomóc.

#### Dylemat 2 — analiza opcji
- **Opcja A (zgoda od razu):** „Jasne, ogarniemy na piątek!”. -> **Skutek:** łamiesz plan sprintu, omijasz PM-a, obciążasz zespół i uczysz sprzedaż, że można sterować działem przez prywatną wiadomość.
- **Opcja B (sztywne „nie”):** „Nie da się, mamy zamknięty sprint”. -> **Skutek:** rozmowa się kończy, choć być może dało się zrobić coś mniejszego.
- **Opcja C (zalecana — przyjęcie kontekstu + włączenie PM + opcje):**
  *„Dzięki za szybki sygnał — rozumiem, że to ważny temat pod umowę. Nie mogę podjąć decyzji jednostronnie bez sprawdzenia wpływu na obecny sprint i rozmowy z [imię PM]. Za godzinę siądę z [PM] i Tech Leadem, ocenimy, czy da się zrobić bezpieczną makietę / okrojony eksport na piątek i co w zamian musiałoby się przesunąć. Wrócę do ciebie z konkretnymi opcjami najpóźniej o 14:00”*.

  Ta odpowiedź nie obiecuje wyniku, ale obiecuje godzinę, o której będzie znany. Dzięki temu dyrektor handlowy nie musi dopytywać ani szukać innej drogi. Dotrzymaj tej godziny, nawet jeśli odpowiedź brzmi „jeszcze nie wiemy”.

</details>

### Zadanie w terenie
W najbliższym tygodniu zapisz przez 3 kolejne dni, ile czasu zajęło ci: (a) pisanie kodu / naprawianie bieżących błędów za innych, (b) spotkania statusowe, (c) rozmowy o ludziach i priorytetach oraz usuwanie blokerów. Jeśli kategoria (a) + (b) przekracza 70% czasu, wybierz jedno konkretne zadanie z kategorii (a) lub (b), które w przyszłym tygodniu przekażesz zespołowi lub zamienisz na aktualizację asynchroniczną (czyli pisemną, którą każdy czyta, kiedy mu wygodnie). Próg 70% jest umowny: ma skłonić do spojrzenia na liczby, a nie zastąpić twoją ocenę.

## Ściągawka

| Stary nawyk (Programista / TL) | Nowy nawyk (Engineering Manager) |
|-------------------------------|----------------------------------|
| Mierzę swój dzień liczbą zmergowanych PR-ów | Mierzę tydzień wynikami, tempem i zdrowiem całego działu |
| „Szybko to naprawię, tak będzie pewniej” | „Pomogę zespołowi zdiagnozować problem i osłonię ryzyko biznesowe” |
| Zmieniam procesy w pierwszym tygodniu | Pierwsze 30 dni słucham, mapuję i pytam „dlaczego tak jest?” |
| Przyjmuję każdą prośbę z zewnątrz | Ustawiam jasny kanał priorytetów wspólnie z Product Managerem |
| Kalendarz wypełniają inni | Rezerwuję bloki na rzeczy ważne i niepilne, raz w tygodniu przeglądam zobowiązania |

## Podsumowanie

1. Przejście na kierownika działu to zmiana zawodu: zamiast pisać kod, tworzysz warunki, w których inni mogą go dobrze pisać.
2. Unikaj pułapki „super-programisty”: każde przejęcie zadania od zespołu rozwiązuje problem na dziś, ale utrwala zależność od ciebie.
3. Pierwsze 90 dni podziel świadomie na trzy etapy: **słuchanie i mapa terenu (30)** → **stabilizacja i szybkie zwycięstwa (60)** → **przewidywalność i plan kwartalny (90)**.
4. Na rzeczy ważne i niepilne zarezerwuj czas w kalendarzu, a obietnice trzymaj na jednej liście.
5. Relację z każdą osobą budują przede wszystkim regularne spotkania 1:1 — o nich jest kolejny moduł.

<!-- nawigacja -->

---

**Następny moduł:** [2. Spotkania 1:1, które naprawdę działają](02-spotkania-1-na-1.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
