---
id: "08"
title: "Rekrutacja inżynierów: profil, scorecard i rozmowa"
difficulty: "intermediate"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/07-rozwoj-kariera-retencja.md"
---

# 8. Rekrutacja inżynierów: profil, *scorecard* i rozmowa

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [7. Rozwój, ścieżki kariery, wynagrodzenia i wypalenie](07-rozwoj-kariera-retencja.md)
- **Cele nauki:**
  1. Zdefiniować realne potrzeby roli i stworzyć **scorecard rekrutacyjny** przed przeczytaniem pierwszego CV.
  2. Zaprojektować sensowne, praktyczne zadania techniczne (live debugging, *code review*, System Design) zamiast zagadek algorytmicznych.
  3. Ograniczać błędy poznawcze (*biases*) w zespole rekrutacyjnym i prowadzić *debrief*, czyli wspólną rozmowę po etapach.

---

Jest zgoda na nowy etat w zespole SIP. W pośpiechu kopiujesz stare ogłoszenie sprzed dwóch lat, wrzucasz listę 15 technologii („Go, Angular, Kubernetes, Kafka, GraphQL, Rust mile widziany…”), a na rozmowach każdy senior pyta kandydata o co innego — jeden każe odwracać drzewo binarne na tablicy, drugi pyta o detale składni sprzed pięciu lat, a po rozmowie zapada decyzja: *„Fajny gość, dobrze się z nim gadało, bierzemy!”*. Po czterech miesiącach okazuje się, że „fajny gość” nie potrafi zdiagnozować prostego błędu w produkcji i unika trudnych rozmów z produktem.

Każda z rozmów sprawdzała co innego, więc nie dało się ich ze sobą zestawić i decyzję podjęto na podstawie sympatii. Nietrafione zatrudnienie kosztuje miesiące pracy całego zespołu i jest trudne także dla osoby zatrudnionej. Ryzyko zmniejsza **proces, w którym każdy kandydat odpowiada na te same pytania, a ocena opiera się na zapisanych faktach**. Badania nad doborem pracowników, m.in. metaanaliza Sacketta i współautorów z 2022 r., wskazują, że wywiad ustrukturyzowany (te same pytania, ustalone kryteria oceny) przewiduje późniejsze wyniki w pracy wyraźnie lepiej niż swobodna rozmowa.

## 1. Zanim napiszesz ogłoszenie: realny profil i *scorecard*

**Scorecard** to karta oceny: lista kryteriów, które rola naprawdę wymaga, sposób ich sprawdzenia i opis, co uznajesz za dowód. Powstaje, zanim zobaczysz pierwsze CV, bo potem kryteria zaczynają się naginać pod konkretnego, sympatycznego kandydata. Odpowiedz razem z zespołem na trzy pytania:

1. **Jakiego konkretnego rezultatu potrzebujemy w pierwszych 6–12 miesiącach?** Np. ustabilizowanie usług Go/PostgreSQL i wsparcie młodszych programistów, a nie „wszystkiego po trochu”. Z rezultatu wynikają kompetencje, nie odwrotnie.
2. **Co jest *must-have* (bez tego nie zatrudnimy), a czego można się nauczyć w miesiąc?** Solidny SQL i myślenie o błędach w produkcji to *must-have*; znajomość konkretnej biblioteki do logowania to *nice-to-have* (mile widziane). Każde dodatkowe „must” zawęża grono kandydatów.
3. **Kto w procesie sprawdza które kryterium?** Jeśli trzy osoby pytają o to samo, część kompetencji pozostaje niesprawdzona.

Ustal też **widełki**, czyli przedział wynagrodzenia. Od 24 grudnia 2025 r. Kodeks pracy (art. 18³ᶜᵃ) wymaga poinformowania kandydata o wynagrodzeniu lub jego przedziale: w ogłoszeniu, a jeśli go tam nie ma, przed rozmową kwalifikacyjną, najpóźniej przed nawiązaniem stosunku pracy. Zabronione jest też pytanie o zarobki z obecnej i poprzednich prac. Ogłoszenie i nazwa stanowiska muszą być neutralne płciowo. Aktualny zakres obowiązków sprawdź z HR.

Wszystko to spisujesz w jednym dokumencie — gotowy wzór znajdziesz w [szablonie scorecardu rekrutacyjnego](szablony/scorecard-rekrutacyjny.md).

## 2. Lekki, skuteczny lejek rekrutacyjny (4 etapy)

**Lejek** to kolejne etapy, po których zostaje coraz mniej kandydatów. Tańsze i krótsze etapy stoją na początku, żeby nie angażować seniorów w rozmowy z kimś, czyje oczekiwania finansowe i tak nie spotkają się z waszymi.

```mermaid
flowchart LR
    S1["1. Screening EM / HR<br/>(20–30 min)<br/>Oczekiwania, widełki,<br/>motywacja, rola"] --> S2["2. Zadanie praktyczne<br/>(60–75 min)<br/>Live debugging / CR<br/>lub mały problem z domeny"]
    S2 --> S3["3. Architektura i współpraca<br/>(60 min)<br/>System Design + STAR<br/>(EM + Tech Lead)"]
    S3 --> S4["4. Debrief i decyzja<br/>(20 min)<br/>Niezależne scorecardy<br/>→ Oferta / Feedback"]
```

*Screening* to krótka rozmowa wstępna, *live debugging* to szukanie błędu na żywo, a *CR* to *code review*. *System Design* polega na zaprojektowaniu fragmentu systemu i omówieniu kompromisów. Metodę STAR wyjaśnia sekcja 3.

Dlaczego **maksymalnie 3 spotkania** dla kandydata (poza wewnętrznym *debriefem*)? Kandydaci często biorą udział w kilku procesach naraz. Przy 6 rundach rozłożonych na 6 tygodni część z nich przyjmie w tym czasie inną ofertę, i zwykle będą to ci, którzy mieli wybór. Z tego samego powodu ustal z góry terminy, w których kandydat dostanie odpowiedź, i dotrzymaj ich także przy odmowie.

## 3. Jak sprawdzać umiejętności — źle vs dobrze

### Zadanie techniczne

Dobre zadanie to **próbka pracy**: coś, co przypomina codzienne obowiązki na tym stanowisku. Na co dzień programista znacznie częściej czyta i poprawia istniejący kod, niż wymyśla algorytm na pustej kartce.

| Podejście | Przykład | Dlaczego działa / nie działa |
|-----------|----------|------------------------------|
| **Źle (zagadki i darmowa praca)** | 12-godzinne zadanie domowe do napisania od zera albo algorytm dynamicznego programowania na tablicy bez IDE. | Odpadają osoby, które nie mają wolnego weekendu, a wynik niewiele mówi o codziennej pracy z kodem SIP. |
| **Dobrze (realistyczna próbka pracy)** | **60-minutowy Live Code Review + Debugging:** kandydat dostaje mały, realistyczny PR w Go lub Angularze (ok. 80–120 linii) z 3–4 typowymi błędami (np. brak `context` / timeoutu, problem N+1 w SQL, wyciek pamięci lub błąd brzegowy) i omawia go jak z kolegą z zespołu, a potem dopisuje małą poprawkę z testem. | Sprawdza jednocześnie warsztat, czytanie cudzego kodu, diagnozę, komunikację w *code review* i pracę pod lekką presją, czyli to, co będzie robił w pracy. Część osób w stresie wypada gorzej, więc na początku wyjaśnij, jak wygląda zadanie i co oceniasz. |

**Problem N+1** to sytuacja, w której kod wykonuje jedno zapytanie po listę, a potem po jednym zapytaniu dla każdego jej elementu, zamiast pobrać wszystko naraz. Przygotuj to samo zadanie dla wszystkich kandydatów na dane stanowisko i spisz, jakie znaleziska i zachowania odpowiadają której ocenie. Inaczej próg będzie zależał od tego, który senior prowadzi rozmowę i w jakim jest nastroju. Przed pierwszym użyciem daj zadanie komuś z zespołu i zmierz czas.

### Narzędzia AI u kandydata i u ciebie

Kandydat ma w pracy asystenta AI, więc zdecyduj przed rozmową, czy może go używać w zadaniu, i powiedz to z góry. Zakaz bez zapowiedzi karze tych, którzy tak pracują na co dzień, a milczenie premiuje tych, którzy użyją go po cichu. W obu wariantach sprawdzaj rozumienie: poproś o wyjaśnienie, dlaczego rozwiązanie działa, co się w nim zepsuje przy stukrotnie większej liczbie danych, i o drobną zmianę na żywo.

Ostrożniej z narzędziami po twojej stronie. Systemy AI używane do selekcji i oceny kandydatów albo pracowników unijny **AI Act** zalicza do systemów wysokiego ryzyka; po zmianie przyjętej w 2026 r. obowiązki z tym związane mają obowiązywać od 2 grudnia 2027 r. Już od lutego 2025 r. zakazane jest rozpoznawanie emocji w miejscu pracy (poza celami medycznymi i bezpieczeństwa), a art. 22 RODO ogranicza decyzje oparte wyłącznie na automatycznym przetwarzaniu. Zanim wrzucisz CV do jakiegokolwiek narzędzia, zapytaj HR i osobę od ochrony danych, czy wolno i na jakich zasadach.

### Pytania behawioralne (współpraca i *ownership*)

Pytania behawioralne dotyczą tego, jak ktoś faktycznie się zachował, a nie co sądzi, że by zrobił. **Ownership** to poczucie odpowiedzialności za wynik, a nie tylko za wykonanie polecenia.

#### Źle (pytania hipotetyczne i naprowadzające)
> **EM:** „Czy umiesz grać zespołowo? Co by było, gdyby kolega podjął decyzję architektoniczną, z którą się nie zgadzasz?”

**Skutek:** pytanie podpowiada odpowiedź: *„Oczywiście, zawsze słucham argumentów i szukam kompromisu”*. Nie dowiesz się niczego o tej osobie.

#### Dobrze (metoda STAR — pytania o przeszłe, konkretne sytuacje)

**STAR** to cztery elementy, o które dopytujesz: sytuacja (*Situation*), zadanie (*Task*), działanie (*Action*) i rezultat (*Result*).

> **EM:** „Opowiedz mi o konkretnej sytuacji z ostatnich 12 miesięcy, w której twoje zdanie o decyzji technicznej mocno różniło się od zdania zespołu. Jaki był kontekst **(S)**, jaka była twoja rola **(T)**, jakie dokładnie były twoje działania i słowa **(A)** i jak to się skończyło **(R)**? Co dzisiaj warto byłoby zrobić inaczej?”

**Dlaczego to działa?** O konkretnej sytuacji trudniej opowiadać ogólnikami, a odpowiedzi różnych osób da się porównać. Najwięcej mówi część „A”: jeśli słyszysz tylko „my zrobiliśmy”, dopytaj, co zrobił sam kandydat. Jeśli mówi tylko „oni nie rozumieli” albo „góra zepsuła”, zapytaj o jego udział. Gdy po dopytaniu nadal nie ma odpowiedzi, to sygnał ostrzegawczy. Osoby z krótkim stażem mogą nie mieć przykładu z pracy; pozwól im wtedy sięgnąć po projekt ze studiów albo otwartego oprogramowania.

## 4. Ograniczanie błędów poznawczych (*biases*) i *debrief*

Błąd poznawczy to systematyczne odchylenie w ocenie, którego nie widać od środka. Doświadczenie przed nim nie chroni. Przy rekrutacji szczególnie groźne są trzy:

- **Efekt aureoli (*halo effect*):** kandydat pracował w znanej firmie albo świetnie odpowiedział na pierwsze pytanie, więc nieświadomie przymykasz oko na braki w pozostałych obszarach.
- **Efekt podobieństwa (*affinity bias*):** „też lubi Go i chodzi po górach — świetnie się dogadamy!”. Podobieństwo nie mówi nic o kompetencjach, a zespół podobnych osób łatwiej przeocza te same rzeczy.
- **Zakotwiczenie na *debriefie*:** jeśli jako EM powiesz na starcie *„Dla mnie to super kandydat”*, pozostali rzadziej zgłoszą wątpliwości.

Przed tymi błędami chronią nie dobre chęci, tylko kolejność działań:

1. Każdy rekruter wpisuje swoją ocenę (skala 1–4 bez środkowego „może”) i **konkretne cytaty i dowody** do [scorecardu](szablony/scorecard-rekrutacyjny.md) w ciągu 24 h — **zanim** przeczyta oceny innych.
2. Na *debriefie* **zaczynają osoby o najkrótszym stażu**, a EM wypowiada się na końcu.
3. Stosujecie zasadę ***bar raising*** (podnoszenia poprzeczki, spopularyzowaną przez Amazona): zatrudniacie osoby, które w przynajmniej jednym kluczowym wymiarze **podnoszą średni poziom działu**, a nie tylko „wypełniają dziurę na już”.

Kandydat może poprosić o wgląd w swoje dane, więc zapisuj fakty związane z rolą, a nie wrażenia ani informacje prywatne.

> **Pułapka:** „Potrzebujemy rąk do pracy na wczoraj, obniżmy poprzeczkę na ten jeden raz”. Zatrudnienie słabej osoby ze względu na presję czasu zwykle *spowalnia* zespół: inni poświęcają czas na wsparcie i poprawki, a po kilku miesiącach rekrutacja zaczyna się od nowa.

## Ćwiczenia

Zdecyduj i zapisz, jakich dowodów ci brakuje. Sama decyzja „tak” lub „nie” bez uzasadnienia to dokładnie to, czego ten moduł każe unikać.

### Dylemat 1: Świetny technicznie, ale „niejasne przeczucie”
Po wszystkich etapach kandydat na Senior Backend (Go) dostał od dwóch seniorów oceny `4/4` z live debuggingu i architektury. Na *debriefie* jeden z rekruterów mówi jednak: *„Nie wiem, technicznie jest genialny, ale miałem jakieś dziwne przeczucie — kiedy zapytałem o błąd w jego rozwiązaniu, przez chwilę się zirytował i rzucił 'no przecież to oczywiste, w produkcji tak się nie pisze'”*. Zespół pilnie potrzebuje seniora. Co robisz?

### Dylemat 2: Kandydat ma „dziury” w jednej technologii
Rekrutujesz Fullstacka (Go + Angular). Kandydat bardzo dobrze zna Go i PostgreSQL (ocena `4`), dobrze się komunikuje i bierze odpowiedzialność za wynik (`4`), ale Angulara używał ostatnio 3 lata temu i w zadaniu frontendowym wypadł słabo (`2`). Zespół ma już dwóch mocnych frontendowców i jednego backendowca. Zatrudniasz czy odrzucasz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Błąd:** zignorowanie sygnału, bo „ma 4/4 z techniki i potrzebujemy rąk” (tak do zespołu trafia „toksyczny geniusz” z [modułu 5](05-konflikty-i-trudne-rozmowy.md)).
- **Dobre podejście:** nie odrzucaj ani nie zatrudniaj na podstawie „przeczucia”, tylko **zweryfikuj dowód**. Przeanalizuj dokładny cytat z rozmowy: czy to był jednorazowy stres, czy powtarzający się wzorzec defensywności? Jeśli nie macie wystarczających dowodów z rozmowy behawioralnej o tym, jak przyjmuje krytykę w PR i pracuje z juniorami, zrób krótką, 25-minutową dogrywkę (albo rzetelne sprawdzenie referencji za zgodą kandydata) celowaną w ten jeden obszar. Jeśli wzorzec arogancji się potwierdzi: **odrzucasz mimo 4/4 z techniki**.

Zauważ, że rekruter podał jednak coś więcej niż przeczucie: pytanie, reakcję i cytat. To jest dowód, który da się ocenić. Poproś o takie właśnie zapisy od wszystkich.

#### Dylemat 2 — analiza opcji
Wróć do **misji roli** ze *scorecardu*.
- Jeśli zespół ma już 2 mocnych frontendowców i tylko 1 backendowca, to zespołowi brakuje **backendu**. Angulara, którego kandydat już kiedyś używał, może sobie przypomnieć przy wsparciu zespołu.
- **Decyzja:** **TAK** (z jawnym wpisaniem w [plan onboardingu 30/60/90](szablony/onboarding-30-60-90.md), że pierwsze 2 miesiące kładą nacisk na Go/PostgreSQL, a Angulara kandydat douczy się przez parowanie z zespołem). Gdyby jednak rola od pierwszego dnia wymagała samodzielnej pracy w Angularze, odpowiedź byłaby inna — dlatego misję spisuje się przed rozmowami.

Powiedz też kandydatowi w ofercie, jak widzisz pierwsze miesiące. Ktoś, kto spodziewa się pracy głównie w Angularze, powinien to usłyszeć przed podpisaniem umowy.

</details>

### Zadanie w terenie
Wybierz jedną rolę, na którą rekrutujesz teraz lub będziesz rekrutować w najbliższym kwartale. Skopiuj [scorecard rekrutacyjny](szablony/scorecard-rekrutacyjny.md) i wypełnij sekcje 1–3 razem z Tech Leadem. Następnie zaprojektuj (lub odchudź obecne) 60-minutowe zadanie praktyczne oparte na prawdziwym kawałku pracy twojego działu.

## Ściągawka

| Element procesu | Dobra praktyka | Antywzorzec |
|-----------------|----------------|-------------|
| Profil roli | Misja + rezultaty 3/6/12 mies. + *scorecard* przed pierwszym CV | Lista 20 technologii skopiowana sprzed lat |
| Sprawdzian techniczny | Realistyczny live CR / debugging / System Design (60–75 min) | Zagadki algorytmiczne lub wielodniowe zadania domowe |
| Sprawdzian współpracy | Pytania behawioralne STAR o przeszłe konkretne zdarzenia | „Czy umiesz grać zespołowo?” |
| Decyzja (*debrief*) | Niezależne oceny 1–4 z dowodami, EM mówi na końcu | „Fajny gość, bierzemy” pod presją czasu |

## Podsumowanie

1. Dobry proces rekrutacyjny zaczyna się **przed** publikacją ogłoszenia — od jasnej misji roli i [scorecardu rekrutacyjnego](szablony/scorecard-rekrutacyjny.md).
2. Sprawdzaj kandydatów na próbkach prawdziwej pracy (*live debugging*, *code review*, kompromisy architektoniczne) i pytaniach STAR o konkretne przeszłe sytuacje.
3. Niezależne zapisywanie ocen przed *debriefem* i zasada *bar raising* zmniejszają ryzyko decyzji pod presją czasu.
4. Ostatni moduł tej części opisuje, co zrobić między podpisaniem umowy a końcem okresu próbnego.

<!-- nawigacja -->

---

**Poprzedni moduł:** [7. Rozwój, ścieżki kariery, wynagrodzenia i wypalenie](07-rozwoj-kariera-retencja.md) · **Następny moduł:** [9. Onboarding 30/60/90 — jak nie zmarnować dobrej rekrutacji](09-onboarding-30-60-90.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
