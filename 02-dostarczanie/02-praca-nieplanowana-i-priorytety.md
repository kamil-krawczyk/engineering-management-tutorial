---
id: "02"
title: "Praca nieplanowana, wsparcie i ochrona skupienia zespołu"
difficulty: "intermediate"
section: "02-dostarczanie"
prerequisites:
  - "02-dostarczanie/01-planowanie-kwartalne-capacity.md"
---

# 2. Praca nieplanowana, wsparcie i ochrona skupienia zespołu

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [1. Planowanie kwartalne i *capacity planning*](01-planowanie-kwartalne-capacity.md)
- **Cele nauki:**
  1. Zrozumieć koszt „wrzutek na wczoraj” i przełączania kontekstu (*context switching*).
  2. Wdrożyć rotację dyżuru *supportowego* (*Firefighter*), która chroni resztę zespołu.
  3. Zdefiniować klasy pilności (SLA) i chronić bloki głębokiej pracy (*maker's schedule*).
  4. Zorganizować dyżur po godzinach (*on-call*) zgodnie z przepisami i tak, żeby nie wypalał ludzi.

---

Środa, 10:15. Cały 5-osobowy zespół pracuje nad modułem rozliczeń SIP. Na Slacku wpada wiadomość od działu wsparcia: *„Klient z miasta Y pyta, czemu raport za wtorek ma o 2 grosze inne zaokrąglenie — czy ktoś może zerknąć na szybko?”*. Pół godziny później handlowiec pisze bezpośrednio do seniora Angulara: *„Potrzebuję na 14:00 zrzut ekranu z nową nazwą klienta na testach”*. O 13:00 dyrektor prosi o wyeksportowanie jednorazowej tabelki SQL z PostgreSQL. Wieczorem wszyscy są zmęczeni, a główne zadanie sprintu stoi w miejscu.

Każda z tych próśb z osobna jest drobna i rozsądna. Kłopot w tym, że trafiają do przypadkowych ludzi w przypadkowych chwilach i nikt nie decyduje, czy są ważniejsze niż to, co zespół obiecał. **Praca nieplanowana** jest częścią utrzymywania działającego systemu i całkiem nie zniknie. **Można jednak sprawić, żeby trafiała do jednej osoby, a nie do wszystkich naraz**, i żeby o jej priorytecie ktoś decydował.

Bez takiego ustalenia plan z poprzedniego modułu nie ma szans: czas zarezerwowany na nowe funkcje rozchodzi się na sprawy, których nikt nie zapisał, a po kwartale nie da się nawet powiedzieć, dokąd poszedł. Moduł pokazuje, dlaczego przerwania kosztują więcej, niż się wydaje, jak zorganizować dyżur w godzinach pracy i po nich, jak ustalić klasy pilności i jak odpowiadać na prośby „na wczoraj”.

## 1. *Maker's Schedule* vs *Manager's Schedule*

Paul Graham w eseju *Maker's Schedule, Manager's Schedule* opisał różnicę między kalendarzem kierownika a kalendarzem programisty:

- **Kalendarz menedżera** dzieli się na 30-minutowe bloki. Jedno dodatkowe spotkanie między 11:00 a 11:30 prawie nic nie zmienia.
- **Kalendarz twórcy (programisty)** wymaga nieprzerwanych bloków 2–4 godzin głębokiej pracy (*deep work*). Spotkanie o 11:00, nawet 15-minutowe, **dzieli przedpołudnie na dwa kawałki, w których trudno zacząć coś większego**.

Skąd to się bierze? Żeby zdiagnozować trudny błąd albo zaprojektować zmianę, trzeba najpierw zbudować w głowie obraz problemu: które funkcje się wywołują, jaki jest stan bazy, które hipotezy już odpadły. Przerwanie (*context switching*, przełączenie kontekstu) rozsypuje ten obraz i po powrocie buduje się go od nowa. Dlatego pięciominutowe pytanie kosztuje wyraźnie więcej niż pięć minut, a sama świadomość, że zaraz ktoś przerwie, zniechęca do zaczynania trudnych rzeczy.

To tłumaczy, dlaczego kierownik, który sam ma kalendarz pocięty spotkaniami, łatwo tego nie zauważa. Dlatego jako EM pilnuj, żeby prośby nie trafiały bezpośrednio do przypadkowych programistów.

## 2. Rotacja dyżuru *supportowego* (rola „Strażaka” / *Support Rotation*)

Zamiast odrywać pięć osób przy każdym zgłoszeniu, wprowadź **tygodniową rotację dyżuru**:

- W danym tygodniu **jedna wyznaczona osoba** (na zmianę każdy członek zespołu) pełni rolę dyżurnego (*support*, *firefighter*).
- Ta osoba **nie bierze zadań ze ścieżki krytycznej sprintu**. Obsługuje zgłoszenia z pierwszej linii wsparcia, drobne błędy, pytania o dane w SQL, poprawki dokumentacji i małe zadania z długu technicznego.
- Pozostałe osoby **nie realizują próśb spoza tablicy**, tylko kierują je do dyżurnego lub na kanał ***triage***, czyli jedno wspólne miejsce, w którym zgłoszenia są wstępnie oceniane (nazwa pochodzi od selekcji pacjentów na izbie przyjęć).

W zespole 5-osobowym dyżur kosztuje jedną piątą czasu, więc uwzględnij go w *capacity* (pozycja KTLO z [poprzedniego modułu](01-planowanie-kwartalne-capacity.md)). W zespole 2–3 osób rozważ krótsze dyżury albo jeden wspólny dla kilku zespołów. Opisana rotacja dotyczy godzin pracy. Dyżur nocny i weekendowy to osobna sprawa z własnymi zasadami (sekcja 3).

```mermaid
flowchart LR
    REQ["Zgłoszenia: Wsparcie,<br/>Sprzedaż, Bugi, Pytania"] --> TRIAGE["Jeden kanał wejścia<br/>(#sip-triage / Jira Service)"]
    TRIAGE -->|"P1 / P2 (wg SLA)"| FIRE["Dyżurny tygodnia<br/>(1 osoba w rotacji)"]
    TRIAGE -->|"P3 / P4 (niepilne)"| BACKLOG["Backlog → priorytetyzacja<br/>PM + EM na kolejny sprint"]
    FIRE -.->|"Chroni przed przerwaniami"| TEAM["Pozostałe 80% zespołu<br/>(głęboka praca nad Roadmapą)"]
```

**Backlog** to lista rzeczy do zrobienia, które nie mają jeszcze terminu. Diagram pokazuje najważniejszą właściwość tego układu: zgłoszenie niepilne w ogóle nie dociera do programisty w tym tygodniu, tylko czeka na decyzję o priorytecie.

Żeby dyżurny nie pracował w próżni, dopilnuj dwóch rzeczy. Po pierwsze, przekazania zmiany: krótka notatka na koniec tygodnia (co otwarte, co obiecane i komu) sprawia, że zgłoszenia nie giną przy zmianie osoby. Po drugie, możliwości eskalacji: dyżurny ma prawo poprosić o pomoc eksperta od danego modułu i nie powinien przez dwa dni walczyć sam z czymś, czego nie zna.

> **Pułapka:** stałym dyżurnym zostaje jedna „uczynna” osoba albo junior. Stosuj **rotację całego zespołu**, bo wtedy seniorzy też widzą powtarzające się zgłoszenia i mają powód, żeby usuwać ich przyczyny. Nowa osoba może najpierw dyżurować w parze.

## 3. Dyżur po godzinach (*on-call*)

Jeśli system ma działać w nocy, ktoś musi w nocy reagować. Gdy nie ma ustalonego dyżuru, dzwoni się do tego, kto zwykle odbiera, i po roku jest to jedna zmęczona osoba. **On-call** to zapisana gotowość: kto i kiedy dyżuruje, w jakim czasie ma zareagować i co za to dostaje.

### Jak go ułożyć

- **Tylko dla tego, co tego wymaga.** Ustal, które usługi i jakie awarie (zwykle P1) uzasadniają obudzenie człowieka. Reszta czeka do rana.
- **Wystarczająco dużo osób.** Przy trzech osobach każda dyżuruje co trzeci tydzień i po kilku miesiącach zaczyna mieć dość. Celuj w co najmniej pięć albo połącz rotację dwóch zespołów.
- **Dyżurny główny i zapasowy**, żeby jedno nieodebrane połączenie nie zatrzymało reakcji.
- **Runbook dla każdego alertu**: co sprawdzić, jak cofnąć wdrożenie, kogo obudzić dalej. Alert, przy którym nic nie da się zrobić, usuń.
- **Przegląd po każdym tygodniu:** ile było wezwań, ile niepotrzebnych, co poprawić. Kto budował system, ten powinien mieć czas w planie, żeby przestał budzić ludzi.

### Co mówi prawo (umowa o pracę)

Kodeks pracy nazywa taką gotowość **dyżurem** (art. 151⁵). Najważniejsze zasady:

| Zasada | Skutek dla ciebie |
|--------|-------------------|
| Czasu dyżuru bez pracy nie wlicza się do czasu pracy | Liczy się to, co ktoś faktycznie zrobił po wezwaniu; taki czas rozlicza się jak pracę, często jako nadgodziny |
| Za dyżur poza domem należy się czas wolny, a gdy to niemożliwe, wynagrodzenie; za dyżur w domu przepisy nie przyznają nic | Wiele firm i tak płaci ryczałt za dyżur domowy, bo gotowość ogranicza życie prywatne |
| Dyżur nie może naruszać prawa do odpoczynku | Co najmniej 11 godzin nieprzerwanie w każdej dobie i 35 godzin w tygodniu (art. 132 i 133) |
| Usuwanie awarii jest wyjątkiem od odpoczynku | Po nocnej akcji należy się równoważny odpoczynek; zaplanuj, kto przejmuje poranne zadania |

Przy współpracy **B2B** Kodeks pracy nie działa: dyżur, czas reakcji i stawka muszą być zapisane w umowie. Zanim uruchomisz rotację, przejdź te punkty z HR lub prawnikiem, bo szczegóły (okres rozliczeniowy, stawki, regulamin) zależą od firmy.

> **Pułapka:** „dyżur” nieformalny, bez grafiku i zapłaty, bo „przecież to się zdarza rzadko”. Ludzie zaczynają wyłączać telefony, a ty dowiadujesz się, że nie masz dyżuru, w noc awarii.

## 4. Jasne klasy pilności (SLA) — koniec z „wszystko jest na wczoraj”

Kiedy nie ma definicji pilności, każdy interesariusz (osoba zainteresowana wynikiem: klient, sprzedaż, operacje) oznacza swój ticket jako *Urgent / Bloker*, bo to jedyny sposób, żeby ktoś się nim zajął. **SLA** (*Service Level Agreement*) to tutaj umowa o tym, jak szybko reagujecie na dany rodzaj zgłoszenia. Ustal z biznesem cztery poziomy:

| Klasa | Definicja | Czas reakcji | Kto i kiedy realizuje |
|-------|-----------|--------------|-----------------------|
| **P1 — Krytyczny** | System nie działa, brak kluczowej funkcji biznesowej lub ryzyko utraty danych. | Natychmiast | Przerywamy pracę, uruchamiamy procedurę incydentu ([moduł 7](07-incydenty-i-blameless-postmortem.md)). |
| **P2 — Pilny** | Poważny błąd biznesowy dla klienta, istnieje obejście lub dotknięty jeden moduł. | Do 4 h roboczych | Dyżurny tygodnia (eskaluje do EM/TL, jeśli wymaga > 1 dnia pracy). |
| **P3 — Normalny** | Błąd niekrytyczny, prośba o jednorazowy raport, drobna poprawka. | Kolejny sprint | Trafia do backlogu, priorytetyzuje PM. |
| **P4 — Pomysł / Niski** | Usprawnienie, zmiana kosmetyczna. | Backlog kwartalny | PM ocenia w ramach roadmapy. |

Definicje muszą pozwalać na klasyfikację bez dyskusji, dlatego opisują skutek („system nie działa”, „istnieje obejście”), a nie to, jak bardzo komuś zależy. Czas reakcji oznacza, kiedy ktoś zajmie się zgłoszeniem, a nie kiedy je rozwiąże. Powiedz to wyraźnie, bo zgłaszający często rozumieją go inaczej. Gdy dwie strony nie zgadzają się co do klasy, ktoś z góry ustalony (zwykle EM razem z PM-em) rozstrzyga.

## 5. Jak odmawiać wrzutkom „na wczoraj” — źle vs dobrze

Handlowiec wpada na czat prywatny do ciebie: *„Hej, potrzebuję na jutro rano dorobić nową kolumnę w eksporcie CSV dla ważnego klienta, to pewnie 2 godziny roboty!”*.

### Źle (uległość albo zderzenie czołowe)
- **Uległość:** *„Dobra, wrzucę to Tomkowi, jakoś się wyrobi”*. → Zmieniasz sprint bez decyzji PM-a i uczysz sprzedaż omijania procesu.
- **Zderzenie czołowe:** *„Mamy zamknięty sprint, nie ma mowy, wpisz sobie w Jirę za miesiąc”*. → Handlowiec nie wie, co ma zrobić, jeśli sprawa jest rzeczywiście pilna, i następnym razem pójdzie prosto do programisty albo do dyrektora.

### Dobrze (zasada „Jeden wchodzi, jeden wychodzi” + ochrona procesu)
> **EM:** „Rozumiem, że ten klient jest ważny. Żeby zespół mógł dowozić terminy, nie wrzucamy nowych zadań w środku sprintu bez decyzji o priorytetach. Mamy dwie opcje:
> 1. **Standardowo:** dodajemy to z PM-em na górę kolejnego sprintu (start w poniedziałek, na produkcji w środę) — wtedy obecne zobowiązania na piątek nie są zagrożone.
> 2. **Tryb awaryjny:** jeśli to realnie blokuje podpisanie umowy jutro, możemy zrobić to teraz, ale musimy razem z PM-em zdecydować, **które obecne zadanie ze sprintu wyrzucamy lub przesuwamy na przyszły tydzień**. Daj znać, czy chcesz, żebym na 10 minut połączył nas z [imię PM], żeby zamienić priorytety.”

**Dlaczego to działa?** Nie odmawiasz, tylko pokazujesz cenę. Gdy trzeba wskazać, z czego się rezygnuje, część „pilnych” próśb może jednak poczekać do poniedziałku. Pozostałe są naprawdę ważne i dostają miejsce kosztem czegoś innego. Nie spieraj się przy tym o „2 godziny”: nawet jeśli to prawda, dochodzi recenzja, test i wdrożenie, a ktoś przerywa swoją pracę.

## 6. Ochrona bloków głębokiej pracy w kalendarzu

Rotacja dyżuru chroni przed przerwaniami z zewnątrz, ale zostają te, które organizacja sama sobie robi. Zmiany, które można wprowadzić bez budżetu:

- **Dzień bez spotkań (*No-Meeting Day*):** np. środa (lub przedpołudnia we wtorek i czwartek) całkowicie wolne od cyklicznych spotkań.
- **Grupowanie spotkań:** jeśli zespół ma planowanie, demo i retrospektywę, układaj je w blokach na początku lub końcu dnia, zamiast „po godzinie o 11:00 i 14:00”.
- **Zasada „jeden kanał wejścia”:** proś inne działy, żeby nie pisały z zadaniami w prywatnych wiadomościach do programistów. Wszystkie prośby wchodzą na `#sip-triage` lub przez formularz Jiry.

Ustal też z zespołem, że nie oczekujesz natychmiastowej odpowiedzi na czacie w trakcie bloku skupienia. Bez tego dzień bez spotkań zamienia się w dzień ciągłego zerkania na komunikator.

## Ćwiczenia

W każdym przypadku odpowiedz, co robisz dziś i co zmienisz, żeby problem nie wracał.

### Dylemat 1: Dyżurny jest zawalony po uszy
Rotacja dyżuru *supportowego* działa od 3 tygodni, ale widzisz, że dyżurny dostaje 15 powtarzalnych zgłoszeń dziennie (głównie prośby o ręczne poprawki danych w bazie i pytania „czemu ten raport tak liczy”), przez co kończy tydzień wyczerpany. Co robisz jako EM?

### Dylemat 2: Dyrektor omija kanał *triage*
Mimo ustalonej zasady, że zadania wchodzą przez PM-a i kanał `#sip-triage`, dyrektor operacyjny regularnie dzwoni bezpośrednio do twojego najlepszego seniora Go i prosi o „szybkie sprawdzenie paru rzeczy w bazie”. Senior czuje, że nie może odmówić dyrektorowi. Jak to rozwiązujesz?

### Dylemat 3: Telefon o trzeciej w nocy
Senior z dyżuru domowego od 3:00 do 5:30 przywracał bazę po awarii. O 9:00 masz z nim warsztat z klientem, a on pisze, że „da radę, tylko się napije kawy”. Co robisz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i kroki
Dyżur *supportowy* pokazuje też, **które problemy produktu wracają**. Przeciążony dyżurny to informacja, nie tylko kłopot kadrowy.
1. Zbierz przez 2 tygodnie proste tagi zgłoszeń (np. *ręczna poprawka danych*, *brak walidacji*, *pytanie o logikę*).
2. Pokaż liczby (np. *„30% czasu dyżurnego idzie na ręczne poprawianie 1 typu błędu po stronie operatora”*) PM-owi i przełożonemu.
3. Wydziel konkretne zadanie do backlogu: **automatyzacja, walidacja lub panel samoobsługowy** usuwający 2 najczęstsze kategorie zgłoszeń. Do tego czasu ręczne poprawki danych na produkcji wykonujcie przejrzanym skryptem, z zapisem, kto i co zmienił.

Pytania „czemu ten raport tak liczy” często da się zamknąć jedną stroną dokumentacji dla wsparcia albo krótkim opisem na samym ekranie raportu.

#### Dylemat 2 — analiza i działanie
To zadanie dla **ciebie (EM)**, nie dla seniora — seniorowi trudno odmówić dyrektorowi.
1. **Najpierw wspierasz seniora:** dajesz mu gotową odpowiedź: *„Chętnie pomogę, ale pracuję teraz nad priorytetem sprintu — wrzuć proszę krótko na `#sip-triage` albo daj znać [imię EM], żebyśmy przełączyli priorytety”*.
2. **Potem rozmawiasz 1:1 z dyrektorem operacyjnym** (partnersko, bez pretensji): *„Widzę, że ostatnio często potrzebujecie szybkich sprawdzeń w bazie od Marka. Bardzo chcę, żebyście dostawali te odpowiedzi szybko, ale bezpośrednie telefony wybijają Marka z kluczowego projektu dla miasta X. Uruchomiliśmy dedykowanego dyżurnego na `#sip-triage` z reakcją do 4 godzin — jeśli wrzucicie tam pytanie, zajmie się nim ktoś, kto ma na to czas, a projekt nie złapie opóźnienia. Czy możemy przetestować ten kanał przez najbliższe dwa tygodnie?”*

Propozycja testu na dwa tygodnie łatwiej przechodzi niż „nowa zasada”. Kanał musi wtedy naprawdę działać: jeśli pierwsze pytanie dyrektora poleży dwa dni, telefony wrócą i będą uzasadnione.

#### Dylemat 3 — analiza i działanie
Po 2,5 godziny pracy w nocy należy mu się odpoczynek, a „dam radę” od lojalnej osoby nie zwalnia cię z obowiązku.
1. **Od razu:** *„Dzięki za noc. Śpij, warsztat przejmujemy z Piotrkiem, a jeśli będzie potrzebny szczegół z awarii, zapytam po 13:00”*. Jeśli bez tej osoby warsztat nie ma sensu, przełóż go i powiedz klientowi dlaczego, bez nazwisk.
2. **Rozliczenie:** czas przepracowany w nocy zapisujesz jako czas pracy zgodnie z zasadami ustalonymi z HR.
3. **Systemowo:** skoro jedna osoba jest jednocześnie dyżurnym i jedynym prowadzącym warsztat, to masz problem z [*bus factorem*](../03-strategia/09-ryzyko-bus-factor-i-kultura.md). Zapisz zasadę: po nocnym wezwaniu poranne zobowiązania przejmuje dyżurny zapasowy.

</details>

### Zadanie w terenie
Przez najbliższy tydzień policz wszystkie nieplanowane wrzutki i prośby spoza sprintu, które wpadły do twojego zespołu (ile ich było i ile łącznie godzin zabrały). Jeśli przekraczają 15% czasu zespołu, zaprojektuj prostą tygodniową rotację dyżuru i jedną zasadę wejścia (`#triage`).

## Ściągawka

| Problem | Systemowe rozwiązanie |
|---------|-----------------------|
| Przerwania rozbijają pracę całego zespołu | Tygodniowa rotacja dyżuru (*Firefighter*) dla 1 osoby + ochrona reszty |
| „Wszystko jest pilne na wczoraj” | Jawne SLA (P1–P4) + zasada „jeden wchodzi, jeden wychodzi” z udziałem PM |
| Poszatkowany kalendarz programistów | *No-Meeting Day* / blokowanie 3-godzinnych okien głębokiej pracy |
| Omijanie procesu przez inne działy | Jeden kanał wejścia + rozmowa EM z liderami innych działów |
| Awarie w nocy | Zapisany *on-call* (główny i zapasowy), runbooki, 11 h odpoczynku, ustalona zapłata |

## Podsumowanie

1. Jedno nieplanowane przerwanie kosztuje programistę więcej niż czas samej rozmowy, bo dzieli blok głębokiej pracy (*maker's schedule*).
2. Tygodniowa rotacja dyżuru *supportowego*, jasne klasy pilności (P1–P4) i zasada „jeden wchodzi, jeden wychodzi” pozwalają przyjmować pilne sprawy bez psucia planu.
3. Mierz źródła pracy nieplanowanej, żeby usuwać jej przyczyny, a nie tylko szybciej je obsługiwać.
4. Dyżur po godzinach wymaga grafiku, zapasowej osoby, runbooków, odpoczynku po nocnej pracy i ustalonej zapłaty.
5. Kolejnym miejscem, w którym praca często czeka, jest *code review* — o nim jest następny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [1. Planowanie kwartalne i *capacity planning*](01-planowanie-kwartalne-capacity.md) · **Następny moduł:** [3. Code review i standardy inżynierskie w skali działu](03-code-review-i-standardy.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
