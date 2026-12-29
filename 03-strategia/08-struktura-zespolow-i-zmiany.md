---
id: "08"
title: "Struktura zespołów i zmiany organizacyjne"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "03-strategia/05-praca-przez-tech-leadow.md"
  - "03-strategia/07-cele-zespolu-i-dzialu.md"
---

# 8. Struktura zespołów i zmiany organizacyjne

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [5. Skalowanie działu: praca przez Tech Leadów](05-praca-przez-tech-leadow.md), [7. Cele zespołu i działu](07-cele-zespolu-i-dzialu.md)
- **Cele nauki:**
  1. Rozpoznać, że wolne dostarczanie wynika ze struktury zespołów, a nie z pracy ludzi.
  2. Zaprojektować podział na zespoły wokół produktu, z jasną odpowiedzialnością za kod i produkcję.
  3. Przeprowadzić reorganizację tak, żeby ludzie dowiedzieli się o niej od ciebie, z powodami i datą przeglądu.

---

Rok temu twój dział liczył 7 osób i wszystko dało się uzgodnić na jednym daily. Dziś jest ich 14 i podzieliliście się tak, jak było najprościej: zespół backendu, zespół frontendu i dwie osoby od bazy. Dodanie jednego pola do raportu wymaga teraz trzech zadań w trzech kolejkach i dwóch spotkań uzgadniających. Każdy zespół ma swoje zadania „zrobione”, a klient nadal nie widzi pola.

Nikt tu nie pracuje źle. Kształt organizacji wymusza czekanie. Jako kierownik działu decydujesz o tym kształcie, a jest to decyzja, którą trudno cofnąć i która dotyka ludzi bardziej niż wybór technologii.

Moduł wyjaśnia, dlaczego podział na zespoły odbija się na tempie pracy i na budowie kodu, jak dzielić wokół produktu zamiast wokół warstw, po czym poznać, że zespół jest już za duży, i jak przeprowadzić zmianę, żeby ludzie nie musieli się domyślać, co ona dla nich znaczy.

## 1. Dlaczego struktura wpływa na tempo i na kod

### Liczba ścieżek komunikacji

W grupie *n* osób liczba par, które mogą potrzebować się uzgodnić, to *n(n−1)/2*. Dla 5 osób to 10 par, dla 9 osób 36, dla 14 osób 91. Ludzie przybywają liniowo, a koordynacja znacznie szybciej. Dlatego duży zespół spędza coraz więcej czasu na ustalaniu, kto co robi, i dlatego zespoły programistyczne utrzymuje się zwykle w przedziale od kilku do około 9 osób (*Scrum Guide* mówi o 10 lub mniej).

To samo tłumaczy **prawo Brooksa** z książki *The Mythical Man-Month*: dołożenie ludzi do spóźnionego projektu opóźnia go jeszcze bardziej. Nowe osoby trzeba wdrożyć, a ścieżek do uzgadniania przybywa.

### Prawo Conwaya

Melvin Conway zauważył w 1968 r., że organizacja projektuje systemy, których struktura odzwierciedla jej strukturę komunikacji. Zespoły backendu i frontendu zbudują wyraźną granicę między backendem a frontendem, ale granic między obszarami biznesowymi (rozliczeniami a rozkładami jazdy) w kodzie zabraknie, bo nikt za nie nie odpowiada.

Wniosek działa też w drugą stronę (*inverse Conway maneuver*): jeśli chcesz, żeby rozliczenia były osobnym, spójnym modułem, daj je jednemu zespołowi. Architektura, którą rysujesz w [strategii](06-strategia-techniczna-i-golden-paths.md), i schemat organizacyjny muszą do siebie pasować, inaczej wygra schemat.

### Obciążenie poznawcze

**Obciążenie poznawcze** (*cognitive load*) to ilość rzeczy, które zespół musi pamiętać i rozumieć, żeby bezpiecznie pracować: domeny biznesowe, usługi, technologie, procedury. Zespół, który odpowiada za rozliczenia, aplikację pasażera, integracje z dziesięcioma operatorami i klaster bazy, przełącza się między nimi i w żadnym nie jest dobry. Objaw: „tym zajmuje się tylko Marek”, choć zespół liczy 8 osób.

## 2. Jak dzielić: wokół produktu, nie wokół warstw

```mermaid
flowchart LR
    subgraph WARSTWY["Podział warstwowy"]
        direction TB
        B["Zespół backendu"]
        F["Zespół frontendu"]
        D["Zespół bazy"]
        B --- F
        B --- D
    end
    subgraph STRUMIEN["Podział wokół produktu"]
        direction TB
        R["Rozliczenia<br/>(Go + Angular + SQL)"]
        J["Rozkłady i pojazdy<br/>(Go + Angular + SQL)"]
    end
```

W układzie warstwowym każda funkcja przechodzi przez wszystkie zespoły. W układzie **wokół produktu** (strumienia wartości) jeden zespół ma ludzi potrzebnych, żeby doprowadzić zmianę od pomysłu do produkcji, i sam ją utrzymuje. Cena tego układu jest realna: specjaliści od frontendu są rozproszeni, więc o spójność komponentów i standardów trzeba zadbać osobno, np. przez comiesięczne spotkania osób o tej samej specjalizacji (często nazywane **gildią**) i [*golden paths*](06-strategia-techniczna-i-golden-paths.md).

### Cztery typy zespołów (*Team Topologies*)

Matthew Skelton i Manuel Pais w książce *Team Topologies* proponują słownik, który ułatwia te rozmowy:

| Typ zespołu | Do czego służy | Przykład w dziale SIP |
|-------------|----------------|-----------------------|
| **Strumieniowy** (*stream-aligned*) | Dostarcza wartość w jednym obszarze produktu, od początku do końca. To podstawowy i najliczniejszy typ. | Rozliczenia; rozkłady i pojazdy |
| **Platformowy** (*platform*) | Daje innym zespołom gotowe usługi do samodzielnego użycia. | Wspólne CI, wdrożenia, monitoring, szablony usług |
| **Wspierający** (*enabling*) | Przez pewien czas pomaga innym nabyć umiejętność, po czym się wycofuje. | Dwie osoby uczące zespoły testów kontraktowych przez kwartał |
| **Skomplikowanego podsystemu** (*complicated subsystem*) | Utrzymuje fragment wymagający rzadkiej wiedzy. | Silnik prognozowania czasu przyjazdu |

Autorzy opisują też trzy sposoby współpracy między zespołami: **ścisła współpraca** (przez określony czas pracujecie razem nad czymś nowym), **usługa** (jeden zespół korzysta z tego, co drugi udostępnia, bez spotkań) i **wspieranie** (jeden uczy drugi). Pożytek z tego jest praktyczny: kiedy dwa zespoły muszą się spotykać co drugi dzień, a miały korzystać ze swoich usług, to granica między nimi biegnie w złym miejscu.

Mały dział nie potrzebuje czterech typów. Przy 14 osobach typowy układ to dwa zespoły strumieniowe, a praca platformowa jako stała pozycja w planie jednego z nich. Osobny zespół platformowy zaczyna mieć sens, gdy trzeci lub czwarty zespół budują to samo po swojemu.

## 3. Kiedy i jak podzielić zespół

Liczba osób sama nie wystarcza jako powód. Szukaj sygnałów:

| Sygnał | Co widać na co dzień |
|--------|----------------------|
| Daily i planowanie ciągną się, a połowa osób nie słucha | Tematy nie dotyczą wszystkich |
| Zespół ma dwa niezależne backlogi | W praktyce działają już dwie grupy |
| Nikt nie ogarnia całości | „To wie tylko X” w kolejnych obszarach |
| Tech Lead nie nadąża z recenzjami i decyzjami | Kolejka do jednej osoby |
| Częste konflikty o priorytety w jednym sprincie | Dwa produkty walczą o tych samych ludzi |

Zanim przypiszesz nazwiska, spisz **mapę odpowiedzialności**: każdą usługę, repozytorium, integrację, zadanie cykliczne i dyżur, a przy nich jeden zespół właścicielski. Rzeczy, które nie pasują nigdzie, wychodzą właśnie wtedy, a nie podczas pierwszej nocnej awarii.

| Obszar | Zespół Rozliczenia | Zespół Rozkłady |
|--------|--------------------|-----------------|
| Usługa rozliczeń, eksporty | właściciel | |
| Import rozkładów od operatorów | | właściciel |
| Panel administracyjny (moduł użytkowników) | właściciel | zgłasza zmiany |
| Klaster PostgreSQL | dyżur rotacyjny | dyżur rotacyjny |

„Wspólne” bez wskazania, kto reaguje, oznacza „niczyje”. Dlatego także przy zasobie dzielonym zapisz, kto jest właścicielem w danym tygodniu.

Każdy zespół potrzebuje ponadto osoby prowadzącej technicznie, sensownego zestawu umiejętności (co najmniej dwie osoby w każdym krytycznym obszarze, zob. [*bus factor*](09-ryzyko-bus-factor-i-kultura.md)) i jasnego PM-a. Zespół bez PM-a będzie dostawał priorytety od każdego, kto do niego napisze.

## 4. Reorganizacja z perspektywy ludzi

Dla ciebie to nowy schemat. Dla programisty to pytania: z kim będę pracować, kto mnie oceni, czy przepadnie mój ulubiony projekt, czy to początek zwolnień. Dopóki nie ma odpowiedzi, ludzie dopowiadają je sobie sami.

Nowo złożony zespół przez pewien czas pracuje wolniej. Model Tuckmana opisuje to czterema etapami: **formowanie** (ostrożność), **ścieranie** (spory o sposób pracy), **normowanie** (ustalenie zasad) i **działanie**. Nie wszystkie zespoły przechodzą je po kolei, ale spadek tempa po zmianie składu warto wpisać do planu kwartału i powiedzieć o nim przełożonemu z góry. Z tego samego powodu nie przestawiaj ludzi co kwartał.

### Kolejność działań

1. **Zapisz problem i kryteria.** Co ma się poprawić i po czym to poznasz (np. czas od commitu do produkcji, liczba zadań czekających na inny zespół).
2. **Zaprojektuj 2–3 warianty z Tech Leadami.** Oni wiedzą, które obszary są ze sobą splątane. Uzgodnij, kto może o tym wiedzieć i do kiedy.
3. **Uzgodnij z przełożonym i HR.** Zmiana stanowiska, zakresu obowiązków lub wynagrodzenia może wymagać formalnej zmiany umowy, przy umowie o pracę nawet wypowiedzenia zmieniającego (art. 42 Kodeksu pracy).
4. **Porozmawiaj osobno z osobami, dla których zmiana jest największa** (nowa rola, utrata roli, nowy przełożony), zanim dowie się reszta.
5. **Ogłoś całość jednego dnia** na spotkaniu i na piśmie, z czasem na pytania.
6. **Ustal datę przeglądu**, np. po 3 miesiącach, z tymi samymi kryteriami co w punkcie 1.

### Ogłoszenie zmiany — źle vs dobrze

#### Źle
> **EM (piątek, 16:50, na kanale działu):** „Od poniedziałku pracujemy w dwóch zespołach, skład w załączniku. Szczegóły dogadamy. Miłego weekendu!”

**Skutek:** dwa dni domysłów, a w poniedziałek rozmowy o tym, kto trafił do „gorszego” zespołu.

#### Dobrze
> **EM (wtorek przed południem, na spotkaniu całego działu):** „Przez ostatni kwartał połowa naszych zadań czekała na inny zespół, a średni czas wdrożenia zmiany urósł z 3 do 9 dni. Dlatego od 1 czerwca dzielimy się nie na backend i frontend, tylko na zespół Rozliczeń i zespół Rozkładów. Skład i mapę odpowiedzialności macie w dokumencie. Nie zmieniają się: umowy, wynagrodzenia i to, że 1:1 ze mną zostają do końca czerwca. Nie wiem jeszcze, jak ułożymy dyżur nocny — propozycję pokażę do 20 maja. Po trzech miesiącach sprawdzimy, czy czas wdrożenia spadł, i poprawimy, co nie działa. Od jutra mam w kalendarzu wolne okienka na rozmowy we dwoje”.

**Dlaczego to działa?** Jest powód oparty na liczbach, data, lista rzeczy bez zmian, przyznanie, czego jeszcze nie wiadomo, i moment, w którym można będzie coś poprawić.

> **Pułapka:** reorganizacja jako sposób na ominięcie rozmowy o jednej osobie. Przesunięcie kogoś, kto słabo pracuje albo rani innych, do nowego zespołu przenosi problem, a nie rozwiązuje go. Najpierw [rozmowa o wynikach](../01-ludzie/06-underperformance-pip-rozstania.md) albo o zachowaniu.

## Ćwiczenia

Zanim odpowiesz, wypisz, kto na tej zmianie traci, choćby tylko w swoim odczuciu.

### Dylemat 1: Dwóch seniorów, jedna rola Tech Leada
Dzielisz 12-osobowy zespół na dwa. Do pierwszego Tech Lead jest oczywisty. Do drugiego chętne są dwie osoby: Marek, najlepszy technicznie, i Kasia, która od roku faktycznie koordynuje pracę i wdraża nowych. Jak wybierasz i co mówisz osobie, która roli nie dostanie?

### Dylemat 2: „Zróbmy zespół platformowy z najlepszych ludzi”
CTO proponuje wyciąć z dwóch zespołów po najlepszej osobie i stworzyć zespół platformowy, który „uporządkuje infrastrukturę”. Zespoły produktowe mają w tym kwartale zobowiązania wobec klientów. Co rekomendujesz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i rozmowa
Spisz, czego wymaga rola (porządkowanie decyzji, rozmowy z PM-em, rozwijanie ludzi, ocena ryzyka), i porównaj obie osoby na przykładach, tak jak przy [wyborze Tech Leada](05-praca-przez-tech-leadow.md). Sama biegłość techniczna nie przesądza. Zapytaj też obie, co je w tej roli pociąga.
> Do Marka: *„Tech Leadem zespołu Rozkładów zostanie Kasia i to jest moja decyzja. Zdecydowało to, co ta rola ma robić na co dzień: uzgadnianie i rozwijanie ludzi, a tu widzę więcej przykładów u Kasi. Twoja wiedza o systemie jest dla mnie kluczowa. Chcę ci zaproponować prowadzenie decyzji architektonicznych obu zespołów. Jeśli kiedyś chcesz prowadzić zespół, ustalmy, nad czym popracować i na jakim zadaniu to sprawdzić”*.

Nie obiecuj roli architekta, jeśli w firmie nie ma dla niej miejsca i widełek. Licz się z tym, że rozczarowanie potrwa dłużej niż jedną rozmowę, i wróć do niego na kolejnych 1:1.

#### Dylemat 2 — analiza i rekomendacja
Zacznij od pytania, co konkretnie ma być „uporządkowane” i czyj to ból. Zabranie najlepszych osób z obu zespołów w kwartale ze zobowiązaniami osłabi oba i da platformę budowaną bez kontaktu z jej użytkownikami.
> *„Zgadzam się, że wdrożenia i monitoring wymagają właściciela. Proponuję na ten kwartał 20% czasu jednej osoby z każdego zespołu na dwa konkretne problemy: wspólny szablon CI i alerty. Po kwartale sprawdzimy, ile pracy platformowej jest naprawdę. Jeśli wyjdzie na pełne etaty dla dwóch osób i pojawi się trzeci zespół, wrócę z wnioskiem o zespół platformowy, najpewniej z jedną nową osobą”*.

Zespół platformowy ma klientów, którymi są inne zespoły. Bez ich udziału powstaje narzędzie, którego nikt nie używa, jak w [dylemacie o *golden path*](06-strategia-techniczna-i-golden-paths.md).

</details>

### Zadanie w terenie
Wybierz ostatnie 10 ukończonych funkcji i przy każdej zapisz, ile zespołów (lub osób spoza zespołu) było potrzebnych, żeby trafiła na produkcję. Jeśli większość wymagała więcej niż jednego, sprawdź, czy granice zespołów nie biegną w poprzek produktu. Osobno spisz mapę odpowiedzialności i policz pozycje bez właściciela.

## Ściągawka

| Temat | Zasada |
|-------|--------|
| Rozmiar | Od kilku do około 9 osób; pary do uzgodnienia rosną jak *n(n−1)/2* |
| Kierunek podziału | Wokół obszarów produktu, nie warstw technicznych |
| Conway | Granice zespołów staną się granicami w kodzie |
| Własność | Każda usługa, integracja i dyżur mają jeden zespół |
| Platforma | Dopiero gdy kilka zespołów buduje to samo; z użytkownikami od pierwszego dnia |
| Zmiana | Powód i kryteria, rozmowy indywidualne, ogłoszenie, data przeglądu |

## Podsumowanie

1. Czekanie między zespołami zwykle wynika z przebiegu granic, a nie z tempa pracy ludzi.
2. Zespół ma mieć to, czego potrzebuje, żeby dowieźć i utrzymać swój obszar, oraz tyle odpowiedzialności, ile jest w stanie zrozumieć.
3. Reorganizacja kosztuje tempo i zaufanie, więc rób ją rzadko, z jasnym powodem i datą przeglądu.
4. Ostatni moduł dotyczy tego, co zostaje ryzykowne niezależnie od struktury: wiedzy skupionej w jednej osobie i kultury działu.

<!-- nawigacja -->

---

**Poprzedni moduł:** [7. Cele zespołu i działu (OKR i cele kwartalne)](07-cele-zespolu-i-dzialu.md) · **Następny moduł:** [9. Zarządzanie ryzykiem organizacyjnym i kulturą działu](09-ryzyko-bus-factor-i-kultura.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
