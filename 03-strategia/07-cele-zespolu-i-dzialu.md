---
id: "07"
title: "Cele zespołu i działu (OKR i cele kwartalne)"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "02-dostarczanie/01-planowanie-kwartalne-capacity.md"
  - "03-strategia/06-strategia-techniczna-i-golden-paths.md"
---

# 7. Cele zespołu i działu (OKR i cele kwartalne)

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Planowanie kwartalne i *capacity planning* (część 2, moduł 1)](../02-dostarczanie/01-planowanie-kwartalne-capacity.md), [6. Strategia techniczna działu](06-strategia-techniczna-i-golden-paths.md)
- **Cele nauki:**
  1. Odróżnić cel (zmianę, którą chcesz osiągnąć) od listy zadań do wykonania.
  2. Zapisać cele kwartalne działu w formacie **OKR** z mierzalnymi wynikami i znaną wartością początkową.
  3. Prowadzić cele przez kwartał: przeglądać je, korygować i rozliczać bez zachęcania ludzi do zaniżania poprzeczki.

---

Ostatni tydzień marca. Dyrektor pyta: *„Co twój dział osiągnął w tym kwartale?”*. Otwierasz Jirę i widzisz 140 zamkniętych zadań, trzy wdrożone moduły i migrację bazy. Dyrektor słucha i pyta dalej: *„Dobrze. A czy miesięczne rozliczenia u klientów trwają teraz krócej? Po to je zaczynaliście”*. Nie wiesz. Nikt nie zapisał, ile trwały w styczniu, i nikt nie sprawdził, ile trwają dziś.

Zespół pracował, tylko nikt nie powiedział mu, po czym poznać, że praca dała skutek. Bez tego każde zadanie jest równie ważne, spór o priorytety wygrywa ten, kto głośniej prosi, a na koniec kwartału zostaje lista czynności. Ten moduł opisuje, jak zapisać cele, z których da się rozliczyć i które pomagają wybierać, czego nie robić.

Najpierw jest różnica między zadaniem a zmianą, którą ma ono wywołać, potem format OKR, droga od celów firmy do celów zespołu i to, co robić z celami w trakcie kwartału, żeby nie wrócić do nich dopiero na końcu.

## 1. Cel to zmiana, a nie lista zadań

Dwa słowa, które warto rozróżniać od początku:

- **Produkt pracy** (*output*) to to, co zespół wytworzył: ekran, endpoint, migracja, raport.
- **Efekt** (*outcome*) to zmiana, która dzięki temu zaszła: użytkownik robi coś szybciej, błędów jest mniej, klient przedłużył umowę.

„Wdrożyć nowy silnik rozliczeń” opisuje produkt pracy. „Skrócić miesięczne rozliczenie u klienta z 2 dni do 1 godziny” opisuje efekt. Różnica ma praktyczne skutki. Przy pierwszym zapisie zespół odniósł sukces w dniu wdrożenia, nawet jeśli rozliczenia nadal trwają 2 dni, bo wąskim gardłem okazał się ręczny import plików. Przy drugim zespół ma powód, żeby to sprawdzić w pierwszym tygodniu i być może zacząć od importu.

Cel zapisany jako efekt zostawia też zespołowi wybór drogi. Kierownik mówi, co ma się zmienić i dlaczego, a Tech Lead i programiści proponują, jak to zrobić. To ta sama zasada co przy [delegowaniu](../01-ludzie/04-delegowanie-bez-mikrozarzadzania.md): oddajesz wynik, a nie listę kroków.

Nie wszystko da się tak zapisać. Aktualizacja PostgreSQL przed końcem wsparcia czy dostosowanie do nowego przepisu to praca, którą po prostu trzeba wykonać. Wpisz ją do planu kwartalnego jako zobowiązanie i nie dorabiaj jej sztucznego celu o wpływie na klienta.

## 2. OKR: cel i mierzalne wyniki

**OKR** (*Objectives and Key Results*) to popularny format zapisu celów. Powstał w Intelu za czasów Andy'ego Grove'a, a rozpowszechnił go John Doerr, m.in. wprowadzając go w Google. Składa się z dwóch części:

- **Objective (cel)** to jedno zdanie o kierunku, zrozumiałe dla kogoś spoza zespołu. Bez liczb.
- **Key Result (kluczowy wynik)** to mierzalny dowód, że cel został osiągnięty. Zwykle 2–4 na cel, każdy z wartością początkową i docelową.

```text
Objective:     Klienci miejscy rozliczają miesiąc bez naszej pomocy.

Key Result 1:  Czas generowania rozliczenia miesięcznego: z 40 min do 5 min.
Key Result 2:  Zgłoszenia do wsparcia o rozliczeniach: z 22 do 8 miesięcznie.
Key Result 3:  Klienci korzystający z eksportu bez ręcznych poprawek: z 3 z 10 do 8 z 10.
```

Przeczytaj te trzy wyniki razem. Sam czas generowania można poprawić, obcinając dane w raporcie, ale wtedy wzrosłyby zgłoszenia i ręczne poprawki. Wyniki powinny się nawzajem pilnować, tak jak [metryki DORA](../02-dostarczanie/05-metryki-dora-i-przeplyw.md).

### Kluczowy wynik — źle vs dobrze

| Źle | Co jest nie tak | Dobrze |
|-----|-----------------|--------|
| „Poprawić jakość kodu” | Nie wiadomo, kiedy jest spełnione. | „Odsetek nieudanych wdrożeń: z 18% do 8%”. |
| „Wdrożyć monitoring” | To zadanie; wykonane nie znaczy użyteczne. | „Awarie wykryte przez alert, zanim zgłosi je klient: z 3 na 10 do 8 na 10”. |
| „Zwiększyć pokrycie testami do 80%” | Łatwo spełnić testami, które niczego nie sprawdzają. | „Błędy w rozliczeniach znalezione na produkcji: z 6 do 2 na kwartał”. |
| „Być szybszym” | Brak punktu startu i celu. | „Mediana czasu od commitu do produkcji: z 6 dni do 2”. |

**Wartość początkowa** to warunek, bez którego wynik jest życzeniem. Jeśli jej nie znasz, pierwszym wynikiem może być sam pomiar: „do 15 kwietnia mierzymy czas rozliczenia u 10 klientów i ustalamy cel”. To uczciwsze niż liczba wzięta z powietrza.

### Cele a wskaźniki zdrowia

**KPI** (*Key Performance Indicator*, kluczowy wskaźnik) to liczba, którą pilnujesz stale: dostępność systemu, czas odpowiedzi, koszt infrastruktury, rotacja. Cel opisuje to, co chcesz **zmienić**, a KPI to, czego nie chcesz **popsuć**. Dostępność na poziomie 99,9% nie musi być celem kwartału, dopóki jest utrzymana. Trafia do celów wtedy, gdy spadła i trzeba ją odzyskać.

Zapisz obok celów 3–5 takich wskaźników z dopuszczalnym progiem. Dzięki temu pogoń za celem nie odbywa się po cichu kosztem stabilności.

### Cel zobowiązany i ambitny

Google w swoich materiałach o OKR rozróżnia dwa rodzaje celów i warto to przejąć:

- **Zobowiązany** (*committed*): musi być osiągnięty w całości, bo ktoś na to liczy (termin z umowy, wymóg prawny, uruchomienie nowego miasta).
- **Ambitny** (*aspirational*): celowo wysoki, a wynik na poziomie 60–70% jest dobry. Służy do szukania rozwiązań, których nie znajdziesz przy celu „o 5% lepiej”.

Oznacz każdy cel jednym z tych słów. Bez etykiety 70% realizacji jeden człowiek w zarządzie odczyta jako sukces, a drugi jako zawalony termin.

## 3. Od strategii firmy do celów zespołu

Cele działu nie powstają w próżni. Mają przenosić cele firmy i [strategię techniczną](06-strategia-techniczna-i-golden-paths.md) na najbliższe trzy miesiące.

```mermaid
flowchart TD
    FIRMA["Cel firmy na rok<br/>(np. 15 miast zamiast 6)"] --> DZIAL["Cele działu na kwartał<br/>(2–3)"]
    STRAT["Strategia techniczna<br/>(diagnoza i inicjatywy)"] --> DZIAL
    DZIAL --> ZESP["Cele zespołów<br/>(1–3 każdy)"]
    ZESP -.->|"propozycje i zastrzeżenia"| DZIAL
```

Strzałka przerywana jest tu najważniejsza. Jeśli cele zespołu są przepisanym w dół fragmentem celu działu, zespół nie ma w nich nic swojego, a nikt nie sprawdził, czy są wykonalne. Sprawdzony układ: ty proponujesz cele działu i uzasadnienie, Tech Leadzi z zespołami piszą własne, a potem spotykacie się i uzgadniacie braki i konflikty. Nie każdy cel zespołu musi wynikać z celu działu. Zespół utrzymujący stary moduł może mieć własny cel o zmniejszeniu liczby nocnych alertów.

**Ile celów?** Dla działu 2–3, dla zespołu najwyżej 3. Przy siedmiu celach każda prośba pasuje do któregoś z nich i cele przestają pomagać w odmawianiu.

**Cele a capacity.** Cele ustalasz razem z [planem mocy przerobowych](../02-dostarczanie/01-planowanie-kwartalne-capacity.md), nie przed nim. Jeśli na roadmapę masz 138 osobodni, a cele wymagają 250, to nie są ambitne, tylko nierealne.

## 4. Cele w trakcie kwartału

Cele zapisane w styczniu i otwarte ponownie w marcu nie wpływają na żadną decyzję. Potrzebują stałego rytmu, który nie dokłada osobnych spotkań:

1. **Co dwa tygodnie, 15 minut na planowaniu:** przy każdym kluczowym wyniku obecna wartość i ocena: na dobrej drodze, zagrożony, poza zasięgiem. Przy zagrożonym: co zmieniamy.
2. **W połowie kwartału:** pytanie, czy cele są nadal aktualne. Utrata klienta albo nowy przepis mogą sprawić, że cel przestał mieć sens. Wtedy zapisz zmianę i jej powód, zamiast udawać, że nic się nie stało.
3. **Na koniec kwartału:** wynik każdego celu i dwa zdania wniosków. Czego się dowiedzieliście, także o samym celu? Wynik trafia do [raportu dla zarządu](03-zarzadzanie-w-gore-i-raportowanie.md).

Gotowy dokument do skopiowania, z wypełnionym przykładem, znajdziesz w [szablonie celów kwartalnych](szablony/cele-kwartalne.md).

> **Pułapka:** premia powiązana z procentem realizacji OKR. Od tej chwili rozsądny człowiek proponuje cele, które na pewno spełni, i spiera się o definicję wskaźnika zamiast o to, co poprawić. To [prawo Goodharta](../02-dostarczanie/05-metryki-dora-i-przeplyw.md) w praktyce. Premię, jeśli już musi od czegoś zależeć, oprzyj na ocenie całego wkładu, a cele traktuj jako jeden z jej argumentów.

**Kiedy nie potrzebujesz OKR.** W jednym zespole 4–6 osób z jednym produktem często wystarcza lista trzech zdań: co chcemy zmienić w tym kwartale i po czym poznamy, że się udało. Zasady są te same, format jest lżejszy. Pełne OKR zaczynają się zwracać, gdy kilka zespołów musi uzgadniać, co jest ważniejsze.

## Ćwiczenia

W obu sytuacjach ktoś chce użyć celów do czegoś innego niż wybieranie, nad czym pracować.

### Dylemat 1: „Rozpiszmy cele na każdego programistę”
Dyrektor HR proponuje, żeby od nowego kwartału każda z 12 osób w dziale miała własne OKR z trzema kluczowymi wynikami, a procent ich realizacji decydował o premii. Co odpowiadasz?

### Dylemat 2: Cel nie do osiągnięcia w połowie kwartału
Zobowiązany cel brzmiał: „do 30 czerwca trzy nowe miasta działają na produkcji”. 15 maja jedno z miast wciąż nie dostarczyło danych o rozkładach i bez nich nie da się go uruchomić. Zespół proponuje po cichu zmienić cel na „dwa miasta i przygotowane trzecie”. Co robisz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
Cele indywidualne z premią uderzają w to, czego potrzebuje zespół: pomaganie innym, *code review* i trudne zadania o niepewnym wyniku. Nic z tego nie mieści się w czyimś prywatnym kluczowym wyniku.
> *„Zgadzam się, że każda osoba powinna wiedzieć, czego się od niej oczekuje. Mamy do tego matrycę poziomów i ocenę okresową. OKR chcę zostawić na poziomie zespołów, bo wynik rozliczeń czy czas wdrożenia to efekt wspólnej pracy. W ocenie każdej osoby opiszemy jej wkład w te cele faktami. Osobisty cel rozwojowy, np. poprowadzenie pierwszego RFC, ustalamy na 1:1 i nie wiążemy go z procentem premii”*.

Zapytaj też, jaki problem HR chce rozwiązać. Jeśli chodzi o to, że podwyżki wyglądają na uznaniowe, odpowiedzią są jasne kryteria z [modułu o rozwoju](../01-ludzie/07-rozwoj-kariera-retencja.md), a nie dodatkowe liczby.

#### Dylemat 2 — analiza i działanie
Cel zobowiązany to obietnica, więc jego zmiany nie robi się po cichu.
1. **Od razu (15 maja, nie 30 czerwca)** idziesz do przełożonego w układzie z [modułu o zarządzaniu „w górę”](03-zarzadzanie-w-gore-i-raportowanie.md): fakt (brak danych z miasta C), skutek (bez nich nie ma uruchomienia 30 czerwca), opcje (uruchomienie C 3 tygodnie po dostarczeniu danych; start C z danymi testowymi tylko dla dyspozytorów; przesunięcie na Q3), rekomendacja.
2. **Równolegle** ktoś z nazwiskiem pilnuje kontaktu z miastem i ma datę, po której decyzja zapada bez czekania.
3. **W dokumencie celów** zostaje pierwotny zapis, a obok zmiana z datą, powodem i osobą, która ją zatwierdziła.

Wniosek na kolejny kwartał: cel zależny od danych z zewnątrz potrzebuje daty, do której te dane muszą przyjść, zapisanej w samym celu.

</details>

### Zadanie w terenie
Weź trzy największe tematy, nad którymi dział pracuje teraz, i przy każdym dopisz jedno zdanie: „skończone da się uznać za sukces, jeśli ___ zmieni się z ___ na ___”. Tam, gdzie nie potrafisz wypełnić którejś luki, zapytaj PM-a, po co temat powstał, i zaplanuj pomiar wartości początkowej.

## Ściągawka

| Zasada | W praktyce |
|--------|------------|
| Cel to zmiana | Efekt (*outcome*), nie lista zadań |
| OKR | Cel jednym zdaniem + 2–4 wyniki z wartością „z … do …” |
| Wskaźniki zdrowia | 3–5 KPI z progiem, żeby cel nie psuł reszty |
| Rodzaj celu | Zobowiązany (100%) albo ambitny (60–70% to dobrze) |
| Liczba | 2–3 cele działu, najwyżej 3 na zespół |
| Rytm | Co 2 tygodnie stan, w połowie aktualność, na koniec wynik i wnioski |
| Premie | Nie od procentu realizacji OKR |

## Podsumowanie

1. Cel opisuje zmianę, którą da się sprawdzić, i zostawia zespołowi wybór drogi.
2. Każdy kluczowy wynik potrzebuje wartości początkowej; jeśli jej nie ma, najpierw ją zmierz.
3. Cele powstają razem z planem *capacity* i przy udziale zespołów, a w trakcie kwartału są regularnie przeglądane ([szablon](szablony/cele-kwartalne.md)).
4. To, czy zespoły w ogóle mogą dowieźć swoje cele bez czekania na siebie, zależy od tego, jak są zbudowane — o tym jest kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [6. Strategia techniczna działu i *golden paths*](06-strategia-techniczna-i-golden-paths.md) · **Następny moduł:** [8. Struktura zespołów i zmiany organizacyjne](08-struktura-zespolow-i-zmiany.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
