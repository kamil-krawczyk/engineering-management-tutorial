---
id: "04"
title: "Budżet działu, TCO i decyzje build vs buy"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "03-strategia/01-jezyk-biznesu-i-tradeoffy.md"
  - "03-strategia/03-zarzadzanie-w-gore-i-raportowanie.md"
---

# 4. Budżet działu, TCO i decyzje *build vs buy*

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1. Tłumaczenie technologii na biznes](01-jezyk-biznesu-i-tradeoffy.md), [3. Zarządzanie „w górę”](03-zarzadzanie-w-gore-i-raportowanie.md), a od strony kosztu infrastruktury i FinOps: [moduł 4 części 3 tutorialu System Design (Koszty, TCO, FinOps)](../../system-design-tutorial/03-architektura/04-koszty-tco-finops.md)
- **Cele nauki:**
  1. Zaplanować roczny budżet działu inżynierii (etaty, infrastruktura, licencje, rozwój, rezerwa) bez pominiętych pozycji.
  2. Podejmować decyzje ***build vs buy vs open source*** w oparciu o 3-letnie **TCO** i podział na *Core* vs *Supporting Domain*.
  3. Wybierać między rekrutacją wewnętrzną a kontraktorami/outsourcingiem.

---

W październiku dyrektor finansowy (CFO) prosi cię o plan budżetu działu inżynierii na przyszły rok. Jeśli wpiszesz tylko obecne pensje programistów i rachunek za serwery z ostatniego miesiąca, już w maju zabraknie ci pieniędzy na odnowienie licencji IDE, budżet podwyżkowy, nowe laptopy przy rekrutacji i rosnące koszty środowisk testowych dla nowych klientów SIP. O każdy z tych wydatków trzeba będzie prosić osobno.

**TCO (*Total Cost of Ownership*)** to pełny koszt posiadania rozwiązania: zakup lub budowa oraz utrzymanie przez cały okres używania. Myślenie w tych kategoriach dotyczy obu rzeczy, o które zapyta dyrektor finansowy: ile dział będzie kosztował w przyszłym roku i czy dane narzędzie taniej kupić, czy napisać.

Kierownik, który nie ma na to odpowiedzi, traci wpływ na decyzje: budżet powstaje bez niego, a cięcia spadają tam, gdzie łatwo je zapisać w arkuszu, zamiast tam, gdzie mniej bolą. Ten moduł pokazuje, z czego składa się budżet działu, jak porównać budowę z zakupem i kiedy sięgać po ludzi z zewnątrz. Kwoty w przykładach są założeniami, więc podstaw własne.

## 1. Anatomia rocznego budżetu działu inżynierii

**Budżet** to plan wydatków na dany rok, który po zatwierdzeniu daje ci prawo je ponieść. Największą częścią są zwykle **wynagrodzenia**, ale łatwiej przeoczyć pozostałe pozycje. Sześć grup do sprawdzenia:

| Koszyk budżetu | Co musi się tu znaleźć | Typowa pułapka przy planowaniu |
|----------------|------------------------|----------------------------------|
| **1. Wynagrodzenia obecnego zespołu** | Pełny koszt pracodawcy (UoP + narzuty lub faktury B2B) + **pula na podwyżki/awanse** (np. 6–10% rocznie). | Zapomnienie o budżecie podwyżkowym i awansach z matrycy kariery |
| **2. Nowe etaty i rekrutacja** | Koszt planowanych nowych osób (od realnego miesiąca startu) + koszty ogłoszeń, agencji, bonusów za polecenia. | Liczenie nowego etatu od stycznia, gdy realny start to czerwiec (albo pominięcie kosztów rekrutacji). |
| **3. Infrastruktura i produkcja** | Serwery, chmura, backupy, domeny, monitoring, środowiska dev/staging + **bufor na wzrost skali** (np. +30% przy nowych miastach SIP). | Kopiowanie rachunku z zeszłego roku bez uwzględnienia planowanego wzrostu klientów. |
| **4. Narzędzia i licencje SaaS** | IDE (JetBrains), GitHub/GitLab, Jira/Linear, CI, Sentry/monitoring, narzędzia AI, Figma/Miro (mnożone przez docelową liczbę osób). | Liczenie licencji dla 11 osób, gdy w budżecie planujesz wzrost do 15. |
| **5. Sprzęt i rozwój (szkolenia)** | Wymiana laptopów (cykl 3–4 lata) + sprzęt dla nowych osób + budżet szkoleniowy/książkowy (np. 3–5 tys. zł/os./rok). | Brak puli na nagłą awarię laptopa albo cięcie szkoleń do zera. |
| **6. Rezerwa (5–10% na nieprzewidziane)** | Pilny audyt bezpieczeństwa (*pentesty*), jednorazowa konsultacja ekspercka PostgreSQL, nagły skok ruchu. | Brak rezerwy — każde nieprzewidziane zdarzenie rozbija cały plan. |

**SaaS** (*Software as a Service*) to oprogramowanie, za które płacisz abonament i którego utrzymanie nie spada na ciebie.

Pod każdą kwotą zapisz założenie, z którego wynika: ile osób, od którego miesiąca, przy ilu klientach. Finanse będą pytać właśnie o to, a gdy w połowie roku coś się zmieni (np. nowe miasto ruszy kwartał później), przeliczysz jedną pozycję zamiast bronić całej sumy.

### Przykład: budżet 11-osobowego działu

Ten sam podział na sześć koszyków, policzony dla działu z 11 osobami, który planuje dwie rekrutacje. Stawki są założeniami, nie danymi o rynku.

| Koszyk | Z czego wynika | Kwota roczna |
|--------|----------------|--------------|
| 1. Obecny zespół | 271 tys. zł miesięcznie × 12 + podwyżki 7% od kwietnia | 3 422 730 zł |
| 2. Nowe etaty i rekrutacja | Senior Go od kwietnia, mid Angular od września, agencja, ogłoszenia, kontraktor w Q3–Q4 | 581 000 zł |
| 3. Infrastruktura | 38 tys. zł miesięcznie + 30% od lipca (nowe miasta) | 524 400 zł |
| 4. Narzędzia i licencje | 145 osobomiesięcy × 800 zł + monitoring 36 tys. zł | 152 000 zł |
| 5. Sprzęt i szkolenia | 5 laptopów + 13 osób × 4 tys. zł | 107 000 zł |
| **Razem przed rezerwą** | | **4 787 130 zł** |
| 6. Rezerwa 5% | | 239 000 zł |
| **Budżet** | | **5 026 130 zł** |

Zwróć uwagę na proporcje: ludzie z koszyków 1 i 2 to niemal 80% całości. Dlatego cięcie o 10% (ok. 503 tys. zł) rzadko da się zrobić na narzędziach: wszystkie licencje razem to 152 tys. zł. Pełne wyliczenie, założenia i wariant z cięciem są w [przykładzie budżetu działu](szablony/budzet-roczny-dzialu.md). Zapytaj też finanse, czy część pracy programistów jest rozliczana jako inwestycja (**CAPEX**), a nie koszt bieżący (**OPEX**). Zmienia to sposób, w jaki musisz ewidencjonować czas.

## 2. Decyzje *Build vs Buy* — pułapka „napiszemy to sami w 2 tygodnie!”

***Build vs buy*** to wybór, czy rozwiązanie piszecie sami, czy kupujecie gotowe. Skłonność do budowania własnych ma nawet nazwę: *Not Invented Here Syndrome*, czyli niechęć do tego, co powstało gdzie indziej. Typowe pytanie brzmi: *„Po co płacić 2000 zł miesięcznie za gotową usługę do generowania faktur/autoryzacji/monitoringu, skoro napiszemy własną w Go w 4 tygodnie?”*.

Odpowiedź daje **3-letnie TCO** (pełny arkusz porównawczy znajdziesz w [szablonie decyzji build vs buy](szablony/decyzja-build-vs-buy.md), a fundamenty TCO i FinOps w [module 4 części 3 tutorialu System Design](../../system-design-tutorial/03-architektura/04-koszty-tco-finops.md)):
- 2000 zł/mies. × 36 miesięcy = **72 000 zł**, a do tego kilka dni integracji.
- „Napiszemy sami w 4 tygodnie” to 20 osobodni budowy + minimum 10–15 osobodni rocznie utrzymania, poprawek bezpieczeństwa, aktualizacji i dyżurów = **50–65 osobodni × ~1500 zł = 75 000–97 500 zł** — **plus** koszt utraconych możliwości (przez te dni zespół nie tworzył funkcji SIP, za które płacą klienci).

Różnica w kosztach jest tu niewielka i mieści się w błędzie szacunku. Rozstrzyga więc to, co zespół mógłby zrobić w tym czasie, oraz ryzyko. Sprawdź też, jak cena usługi rośnie z liczbą użytkowników: przy trzykrotnym wzroście wynik może się odwrócić.

W szacunkach budowy najczęściej brakuje tego, co dzieje się po pierwszej działającej wersji: obsługi błędów, uprawnień, monitoringu, dokumentacji i przekazania wiedzy, gdy autor odejdzie. *Open source* też nie jest darmowy: nie płacisz za licencję, ale płacisz czasem za instalację, aktualizacje i dostępność.

### Prosta reguła decyzyjna
- **Buduj (*Build*)** to, co daje firmie **przewagę konkurencyjną (*Core Domain*)** — np. główną logikę biznesową SIP — albo to, czego na rynku nie ma.
- **Kupuj (*Buy*) lub bierz sprawdzone *Open Source*** dla obszarów wspierających (*Generic / Supporting* — autoryzacja OIDC, monitoring, kolejki, wysyłka maili, generowanie PDF), zamykając integrację za cienkim interfejsem (*Anti-Corruption Layer*), żeby zmniejszyć zależność od dostawcy (*vendor lock-in*). Interfejs ogranicza zmiany w kodzie, ale nie przeniesie za ciebie danych, więc przed podpisaniem umowy sprawdź, jak je wyeksportować.

Określenia *Core* i *Supporting Domain* pochodzą z *Domain-Driven Design*. Pytanie kontrolne: czy klient wybrałby was dlatego, że zrobiliście to lepiej niż inni? Ładniejszy system logowania raczej nie wygra przetargu.

## 3. Rekrutacja wewnętrzna vs kontraktorzy / outsourcing

Kiedy warto sięgnąć po zewnętrznych kontraktorów lub *software house*, a kiedy to się nie opłaca? **Kontraktor** dołącza do twojego zespołu na określony czas. ***Outsourcing*** oddaje firmie zewnętrznej cały kawałek pracy razem z jej organizacją.

| Sytuacja | Własny zespół (rekrutacja) | Zewnętrzni kontraktorzy / outsourcing |
|----------|----------------------------|---------------------------------------|
| **Rdzeń produktu (*Core*) rozwijany latami** | **Zdecydowanie TAK** — wiedza domenowa zostaje w firmie. | **Źle** — po zakończeniu kontraktu wiedza odchodzi, a zespół wewnętrzny dostaje kod do utrzymania. |
| **Jednorazowy, dobrze odgraniczony projekt lub rzadka kompetencja** (np. *pentesty*, jednorazowa migracja danych, audyt wydajności PostgreSQL) | **Nieopłacalne** — nie potrzebujesz tego etatu na stałe. | **Dobry wybór** — kupujesz eksperta na 2–8 tygodni z jasnym rezultatem i transferem wiedzy. |
| **Nagły szczyt prac z twardym terminem, gdy rekrutacja trwa 4 miesiące** | Za wolne na najbliższy kwartał. | **Rozsądne, pod warunkiem** jasnego podziału modułów i ścisłego *code review* przez twoich Tech Leadów. |

Stawka zewnętrzna jest zwykle wyższa niż koszt dnia własnego pracownika, ale nie płacisz za rekrutację i możesz zakończyć współpracę. Doliczaj jednak czas własnych ludzi na wdrażanie i recenzje.

> **Pułapka:** agencja pisze „na szybko” główny moduł SIP bez udziału twojego zespołu. Po odbiorze nikt u ciebie nie zna tego kodu, a zmiany i tak trzeba w nim robić. Ustal wcześniej, kto recenzuje, kto przejmuje utrzymanie i komu przysługują prawa autorskie.

Przy prawach autorskich nie zakładaj, że zapłata za kod daje do niego prawa. W Polsce prawa majątkowe do programu napisanego przez pracownika w ramach obowiązków należą co do zasady do pracodawcy, ale u kontraktora lub firmy zewnętrznej musi je przenieść umowa, i to na piśmie. Zapis sprawdź z prawnikiem.

## Ćwiczenia

W obu zadaniach wypisz najpierw założenia, a dopiero potem licz.

### Dylemat 1: CFO każe obciąć budżet działu o 10% w przyszłym roku
W listopadzie dyrektor finansowy mówi: *„Przychody rosną wolniej, musimy ściąć planowany budżet IT na przyszły rok o 10%”*. Gdzie szukasz oszczędności najpierw, a czego bronisz?

### Dylemat 2: „Kupmy gotowy SaaS vs postawmy Open Source”
Potrzebujecie centralnego logowania i zarządzania tożsamością (OIDC/SSO) dla 10 klientów miejskich SIP. Zespół waha się między chmurowym SaaS-em (3500 zł/mies., wdrożenie 1 tydzień) a samodzielnym utrzymaniem *Open Source* (Keycloak na własnym serwerze, 0 zł licencji, wdrożenie 3 tygodnie + stałe aktualizacje bezpieczeństwa i HA). Jaką analizę przeprowadzasz przed decyzją?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza priorytetów cięć
1. **Gdzie tniesz najpierw (najmniejszy skutek długofalowy):**
   - Optymalizacja infrastruktury i nieużywanych środowisk/licencji SaaS (nieużywane subskrypcje, zbyt duże maszyny). Przy budżecie złożonym głównie z wynagrodzeń samo to nie da 10%.
   - Przesunięcie w czasie 1 planowanego nowego etatu o 1–2 kwartały (z jawnym dopasowaniem roadmapy) albo ograniczenie kosztów zewnętrznych kontraktorów.
   - Rozsądne rozłożenie wymiany sprawnego sprzętu (np. z 3 na 4 lata).
2. **Czego bronisz (oszczędność szybko wraca jako większy koszt):**
   - Puli na podwyżki dla osób, których wiedzy nie da się szybko zastąpić. Odejście oznacza rekrutację, wdrożenie i kilka miesięcy wolniejszej pracy.
   - Podstawowych narzędzi pracy (IDE, CI, monitoring) i bezpieczeństwa (aktualizacje, backupy).

Oddaj CFO listę cięć z kwotą i skutkiem przy każdym, np. „przesunięcie etatu: oszczędność X, projekt Y rusza kwartał później”. Jeśli do 10% brakuje, powiedz, ile udało się znaleźć i z czego firma musiałaby zrezygnować, żeby znaleźć resztę. Wybór należy wtedy do osób, które widzą cały budżet firmy.

#### Dylemat 2 — analiza w oparciu o szablon TCO
Używasz [arkusza build vs buy](szablony/decyzja-build-vs-buy.md):
- **TCO 3-letnie:** SaaS = `36 × 3500 zł + 5 dni integracji ≈ 133 500 zł`. Self-hosted Keycloak = `15 dni wdrożenia + ok. 12 dni/rok utrzymania/patchy/HA × 3 lata + serwery ≈ 90 000 zł`.
- **Kryterium poza ceną (kontekst SIP):** czy klienci miejscy / przetargi wymagają instalacji **on-premise** lub pełnej suwerenności danych w kraju? Jeśli tak — SaaS może odpaść z przyczyn prawnych i wygrywa *Open Source* (pod warunkiem wpisania 12 dni/rok utrzymania do *capacity*). Jeśli klienci akceptują SaaS w UE, a twój mały zespół nie ma dedykowanego DevOpsa — dopłata ok. 40 tys. zł w 3 lata może być uzasadniona, bo za aktualizacje i dostępność systemu logowania odpowiada wtedy dostawca.

Kolejność ma znaczenie: najpierw wymagania, które wykluczają opcję (prawo, umowy, lokalizacja danych), a dopiero potem liczenie pozostałych. **On-premise** to instalacja na własnej infrastrukturze firmy lub klienta, a **HA** (*high availability*) to układ, który działa dalej po awarii pojedynczego serwera. Logowanie jest tu szczególne: gdy nie działa, nie działa nic, co z niego korzysta.

</details>

### Zadanie w terenie
Wybierz jedno narzędzie lub moduł, o którym zespół ostatnio dyskutował („kupmy vs napiszmy sami”). Wypełnij dla niego [szablon decyzji build vs buy](szablony/decyzja-build-vs-buy.md) w horyzoncie 3 lat, wliczając stawkę osobodnia i utrzymanie.

## Ściągawka

| Obszar finansowy EM | Zasada |
|---------------------|-----------------|
| Budżet roczny | 6 koszyków: ludzie (+ podwyżki), rekrutacja, infra (+ wzrost), narzędzia, sprzęt/szkolenia, rezerwa 5–10% ([przykład](szablony/budzet-roczny-dzialu.md)) |
| *Build vs Buy* | Buduj *Core Domain*, kupuj / bierz *Open Source* dla *Supporting*; licz **3-letnie TCO** ([szablon](szablony/decyzja-build-vs-buy.md)) |
| Ochrona przed *vendor lock-in* | Cienka warstwa ACL + sprawdzony eksport danych |
| Kontraktorzy vs etaty | Etaty dla rdzenia produktu; kontraktorzy dla jednorazowych, wąskich lub specjalistycznych prac |

## Podsumowanie

1. Budżet roczny uwzględnia nie tylko obecne pensje, ale też podwyżki, skalowanie licencji, wzrost infrastruktury, szkolenia i 5–10% rezerwy.
2. W decyzjach *build vs buy* policz 3-letnie TCO i koszt utraconych możliwości — własny kod też kosztuje, tylko nie wystawia faktury.
3. Kolejny moduł opisuje kierowanie kilkoma zespołami przez Tech Leadów.

<!-- nawigacja -->

---

**Poprzedni moduł:** [3. Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem](03-zarzadzanie-w-gore-i-raportowanie.md) · **Następny moduł:** [5. Skalowanie działu: praca przez Tech Leadów i liderów](05-praca-przez-tech-leadow.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
