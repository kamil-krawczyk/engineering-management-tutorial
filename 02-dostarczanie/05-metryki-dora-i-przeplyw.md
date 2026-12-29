---
id: "05"
title: "Metryki zdrowia zespołu (DORA, cycle time, WIP)"
difficulty: "intermediate"
section: "02-dostarczanie"
prerequisites:
  - "02-dostarczanie/03-code-review-i-standardy.md"
  - "02-dostarczanie/04-dlug-techniczny-w-praktyce.md"
---

# 5. Metryki zdrowia zespołu (DORA, *cycle time*, WIP)

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [3. Code review i standardy](03-code-review-i-standardy.md), [4. Zarządzanie długiem technicznym](04-dlug-techniczny-w-praktyce.md)
- **Cele nauki:**
  1. Wdrożyć i poprawnie interpretować 4 metryki **DORA** oraz metryki przepływu (*cycle time*, **WIP**).
  2. Zrozumieć **prawo Goodharta** i dlaczego ocenianie programistów na podstawie linii kodu, commitów lub *story pointów* szkodzi zespołowi.
  3. Używać metryk do diagnozy procesu, a nie do oceny osób.

---

Dyrektor operacyjny pyta cię na spotkaniu: *„Jak właściwie mierzysz wydajność swoich programistów? Może włączymy raport z Gita i Jiry, kto zamyka najwięcej story pointów i robi najwięcej commitów miesięcznie, żebyśmy wiedzieli, kto pracuje, a kto się obija?”*.

***Story point*** to umowna jednostka wielkości zadania, którą zespół nadaje przy wycenie. Raport, o który prosi dyrektor, szybko zmieni zachowania: seniorzy będą mniej pomagać juniorom i robić mniej *code review* (bo to „nie daje commitów”), a wyceny zadań wzrosną z 2 do 8 punktów. Pytanie dyrektora jest jednak zasadne: płaci za dział i chce wiedzieć, czy on działa. Odpowiedź dają metryki **całego procesu dostarczania na poziomie zespołu**, a nie pojedynczych osób.

Bez żadnych liczb rozmowa o sprawności działu opiera się na wrażeniach: jednym wydaje się, że wszystko trwa za długo, innym, że zespół pracuje na granicy możliwości, i nie ma jak tego rozstrzygnąć ani sprawdzić, czy zmiana w procesie pomogła. Moduł opisuje cztery metryki DORA, dwie metryki przepływu pokazujące, gdzie praca utyka, powody, dla których rankingi osób szkodzą, i sposób używania liczb bez robienia z nich narzędzia nacisku.

## 1. Cztery metryki DORA (prędkość i stabilność razem)

**DORA** (*DevOps Research and Assessment*) to zespół badawczy, dziś w Google, który od lat bada, co odróżnia sprawnie dostarczające organizacje. Jedno z jego głównych ustaleń brzmi wbrew intuicji: prędkość i stabilność **zwykle idą w parze**. Zespoły, które wdrażają często, na ogół rzadziej psują produkcję, bo mała zmiana jest łatwiejsza do sprawdzenia i łatwiejsza do cofnięcia niż miesiąc pracy wypuszczony naraz. Dlatego na metryki patrzy się razem. Klasyczny zestaw to cztery:

| Metryka DORA | Co mierzy | O czym cię informuje w dziale (Go / Angular / PostgreSQL) |
|--------------|-----------|-----------------------------------------------------------|
| **1. Deployment Frequency** *(częstotliwość wdrożeń)* | Jak często kod trafia na produkcję. | Czy potrafimy wdrażać małe, bezpieczne paczki (np. kilka razy w tygodniu), czy robimy stresujący „wielki release” raz na miesiąc? |
| **2. Lead Time for Changes** *(czas od commitu do produkcji)* | Ile czasu mija od zapisania zmiany w repozytorium do jej działania u użytkowników. | Gdzie są tarcia w naszym procesie: wolne CI, 3-dniowe czekanie na *code review*, ręczne zatwierdzanie wdrożeń? |
| **3. Change Failure Rate (CFR)** *(odsetek nieudanych wdrożeń)* | Jaki procent wdrożeń wywołuje incydent, hotfix (pilną poprawkę) lub rollback (cofnięcie wersji). | Czy przyspieszając wdrożenia, nie psujemy jakości (brak testów, złe migracje SQL)? |
| **4. MTTR** *(Mean Time to Recovery, średni czas przywrócenia)* | Jak szybko przywracamy działanie systemu po awarii. | Jak dobre mamy logi, alerty, rollback i procedurę incydentu (zob. [moduł 7](07-incydenty-i-blameless-postmortem.md))? |

Pierwsze dwie mówią o prędkości, dwie pozostałe o stabilności. DORA zmieniła ten zestaw: w 2023 roku MTTR zastąpił **failed deployment recovery time**, czyli czas przywrócenia działania po *nieudanym wdrożeniu*, bez awarii o innych przyczynach. Później doszła piąta metryka, **deployment rework rate**, czyli odsetek nieplanowanych wdrożeń naprawiających błędy na produkcji. W obecnym modelu DORA czas przywrócenia po nieudanym wdrożeniu liczy się już do prędkości (*throughput*), a o niestabilności mówią *change failure rate* i *rework rate*. Nazwa MTTR nadal występuje w wielu narzędziach, więc przy porównaniach sprawdź, co dokładnie liczą. W tym tutorialu MTTR oznacza czas przywrócenia usługi po każdym incydencie.

Zanim zaczniesz mierzyć, ustal definicje i zapisz je: co uznajesz za wdrożenie, co za wdrożenie nieudane, od kiedy liczysz czas awarii. Bez tego liczby z dwóch kwartałów mogą się różnić tylko dlatego, że ktoś inaczej je liczył.

> **Dlaczego te metryki równoważą się nawzajem?** Jeśli ktoś podniesie częstotliwość wdrożeń, wypychając nieprzetestowany kod 5 razy dziennie, wzrośnie odsetek nieudanych wdrożeń. Zabezpieczenie nie jest pełne: puste wdrożenia podniosą pierwszą metrykę i obniżą trzecią.

## 2. Metryki przepływu: *Cycle Time* i **WIP** (*Work In Progress*)

Poza DORA zatory w codziennej pracy pokazują dwie metryki.

**Cycle time (czas przejścia zadania)** to liczba dni od chwili, gdy programista zaczyna pracę nad ticketem (*In Progress*), do jego wdrożenia (*Done*). Sama liczba mało mówi, dopiero po rozbiciu na etapy widać, gdzie czas ucieka: czas kodowania, **czas czekania na *code review*** oraz **czas czekania na testy i wdrożenie**. Często to czekanie, a nie kodowanie, zajmuje większość *cycle time*.

**WIP (liczba zadań w toku jednocześnie).** Jeśli 5-osobowy zespół ma otwartych 14 ticketów w kolumnie *In Progress*, zadania czekają na siebie nawzajem, a ludzie przełączają się między nimi. Pomaga limit **WIP ≤ liczba osób w zespole** (albo `N − 1`, żeby zachęcać do parowania i szybkich recenzji). Stoi za tym prawo Little'a: średni czas przejścia to średnia liczba zadań w toku podzielona przez liczbę zadań kończonych w jednostce czasu. Jeśli zespół kończy 5 zadań tygodniowo i ma ich otwartych 15, przeciętne zadanie jest w toku 3 tygodnie. Przy tym samym tempie i 5 otwartych byłby to tydzień.

Limit WIP boli na początku, bo ktoś kończy kodowanie i nie może wziąć nowego ticketa. O to chodzi: zamiast tego recenzuje, testuje albo pomaga domknąć to, co już otwarte.

## 3. Prawo Goodharta i toksyczne metryki indywidualne

> **Prawo Goodharta:** *„Kiedy miara staje się celem, przestaje być dobrą miarą.”* (popularne sformułowanie Marilyn Strathern).

Liczba commitów jako obserwacja coś mówi. Liczba commitów jako podstawa premii mówi tylko tyle, jak dobrze ludzie nauczyli się dzielić pracę na drobne commity. Każda metryka, która zastępuje to, na czym naprawdę ci zależy, da się poprawić bez poprawy tej rzeczy.

### Jak reagować na pomysł metryk indywidualnych — źle vs dobrze

#### Źle (zgoda na rankingi jednostkowe)
> **EM:** „Okej, wygeneruję co miesiąc tabelkę w Jirze z liczbą zamkniętych story pointów i commitów na każdego programistę.”

**Skutek:** *story pointy* tracą sens jako narzędzie wyceny (inflacja), seniorzy unikają trudnych analiz i mentoringu (bo „nie widać ich w commitach”), a zespół zaczyna rywalizować zamiast współpracować.

#### Dobrze (przekierowanie na metryki systemu i wartości biznesowej)
> **EM:** „Rozumiem, że chcesz mieć jasny obraz tego, czy nasz dział działa sprawnie i przewidywalnie — też tego potrzebuję. Liczba commitów czy *story pointów* na osobę daje jednak fałszywy obraz: senior, który w 3 linijkach naprawił krytyczny wyciek pamięci i przez 2 godziny pomógł dwóm osobom w *code review*, wypadnie w takim raporcie gorzej niż ktoś, kto wygenerował 2000 linii zbędnego kodu. Zamiast tego co miesiąc dostaniesz ode mnie obraz **zdrowia dostarczania całego działu**: cztery metryki DORA (jak szybko zmiany trafiają na produkcję, jak często wdrażamy, jaki procent wdrożeń powoduje błędy i jak szybko usuwamy awarie), *cycle time* oraz realizację celów kwartalnych. A za indywidualną jakość pracy każdej osoby odpowiadam osobiście przez 1:1 i przeglądy wyników.”

**Dlaczego to działa?** Dyrektor dostaje liczby o pracy działu, a zespół nie ma powodu, by poprawiać własne statystyki. Odpowiadasz też na drugą, niewypowiedzianą część pytania: słabe wyniki pojedynczych osób to sprawa 1:1 (zob. [moduł o underperformance](../01-ludzie/06-underperformance-pip-rozstania.md)) i nie potrzeba do tego rankingu.

## 4. Jak używać metryk mądrze (zasada latarki, nie młotka)

Latarka pomaga zobaczyć, gdzie jest problem. Młotkiem uderza się w kogoś, kto wypadł źle. W praktyce różnica sprowadza się do trzech nawyków:

- **Trend zamiast jednej liczby.** Pojedynczy gorszy tydzień (urlopy, trudny epik) niewiele znaczy, patrz na trend z 6–12 tygodni. Obok średniej podawaj medianę (wartość środkową) lub 85. percentyl (czas, w którym mieści się 85% zadań), bo jedno zadanie otwarte przez miesiąc mocno zawyża średnią.
- **Metryka otwiera rozmowę na retrospektywie, a jej nie kończy:** *„Nasz czas czekania na code review wzrósł z 6 godzin do 26 godzin w ostatnim miesiącu. Co się zmieniło i co z tym robimy?”*. Liczba mówi, gdzie patrzeć; przyczynę zna zespół.
- **Nie porównuj *velocity* (liczby story pointów na sprint) między dwoma różnymi zespołami.** Każdy zespół ma własną skalę, więc porównanie nic nie mówi, a zachęca do zawyżania wycen.

## Ćwiczenia

Zanim zaproponujesz rozwiązanie, policz, jaką część całości stanowi każdy etap.

### Dylemat 1: „Nasz *cycle time* wynosi 9 dni — czemu tak długo?”
Metryki zespołu SIP z ostatnich 2 miesięcy:
- średni czas kodowania zadania: **1,5 dnia**,
- średni czas czekania w *Code Review*: **2,5 dnia**,
- średni czas czekania w kolejce QA / na okno wdrożeniowe (wdrażacie raz na 2 tygodnie w czwartek): **5 dni**.

Programiści proszą o zakup szybszych laptopów, żeby „szybciej kodować i kompilować”. Gdzie jest wąskie gardło i jakie 2 zmiany dadzą największy efekt?

### Dylemat 2: Team Lead chce powiązać premię z *Change Failure Rate = 0%*
Jeden z liderów proponuje, by wpisać w cele kwartalne zespołu *Change Failure Rate = 0%* jako warunek premii. Co się stanie w praktyce, jeśli zatwierdzisz taki cel?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i kroki
Szybsze laptopy poprawią może 10% z 1,5 dnia (czyli ok. 1 godzinę), podczas gdy **7,5 dnia z 9 (83% czasu)** zadanie **czeka**.
1. **Największy zysk:** przejście z ręcznego release'u co 2 tygodnie na mniejsze, częstsze wdrożenia (np. 2 razy w tygodniu albo po każdym zmergowanym i przetestowanym zadaniu) i bliższa współpraca z QA w trakcie prac (zob. [moduł 8](08-jakosc-testy-i-odpowiedzialnosc.md)). Przy wdrożeniu co dwa tygodnie samo czekanie na termin wynosi średnio około tygodnia kalendarzowego.
2. **Drugi zysk:** SLA *code review* ≤ 4 h robocze i limit WIP ([moduł 3](03-code-review-i-standardy.md)) — może skrócić czekanie na recenzję z 2,5 dnia do około jednego. Same 4 godziny to czas pierwszej reakcji, a PR zwykle wraca jeszcze do poprawek.

#### Dylemat 2 — analiza (Prawo Goodharta w akcji!)
Jeśli uzależnisz premię od `CFR = 0%`:
- Zespół zacznie **bać się wdrażać** (rzadsze wdrożenia, większe PR-y, dłuższe czekanie).
- Zespół zacznie **ukrywać błędy** (np. nazywać hotfixy „drobnymi usprawnieniami”, żeby nie psuły statystyki).

**Zdrowa alternatywa:** nie wiąż pojedynczej metryki technicznej z premią. Ustal próg, który jest sygnałem do rozmowy (np. `CFR < 10%` przy jednoczesnym utrzymaniu co najmniej 2 wdrożeń w tygodniu i `MTTR < 1 h`) oraz kulturę otwartego uczenia się z błędów (*blameless post-mortem*, [moduł 7](07-incydenty-i-blameless-postmortem.md)).

</details>

### Zadanie w terenie
Wybierz 10 ostatnich zamkniętych zadań ze swojego zespołu i policz ręcznie (w 15 minut w arkuszu) trzy liczby: średni czas kodowania, średni czas czekania na *code review* i średni czas od merge'a do produkcji. Zobacz, jaki procent całkowitego czasu to praca, a jaki to czekanie w kolejce, i pokaż ten wynik zespołowi na najbliższej retrospektywie.

## Ściągawka

| Mierz (zdrowe metryki zespołu) | Nie mierz (toksyczne metryki jednostkowe) |
|--------------------------------|-------------------------------------------|
| 4 metryki **DORA** (Deployment Frequency, Lead Time, CFR, MTTR) | Liczba linii kodu / liczba commitów na osobę |
| *Cycle Time* z podziałem na kodowanie i czekanie | *Story pointy* per programista lub porównywanie *velocity* zespołów |
| **WIP** (liczba zadań otwartych jednocześnie) | Liczba komentarzy w PR lub godzin „na zielono” na komunikatorze |
| Trendy 6–12-tygodniowe jako temat na retro | Jednorazowe liczby powiązane bezpośrednio z premią |

## Podsumowanie

1. Mierz **system dostarczania na poziomie zespołu** (metryki DORA + *cycle time* + WIP), a nie produkcję kodu pojedynczych osób.
2. Pamiętaj o **prawie Goodharta**: gdy metryka staje się celem premiowym lub narzędziem rozliczania jednostek, ludzie zaczną optymalizować liczbę kosztem wartości.
3. Szukaj przyspieszenia najpierw w usuwaniu **czasu czekania** (kolejki do recenzji, QA i wdrożeń) oraz w ograniczaniu WIP, a nie w szybszym pisaniu kodu.
4. Kolejny moduł dotyczy czasu, który zajmują spotkania.

<!-- nawigacja -->

---

**Poprzedni moduł:** [4. Zarządzanie długiem technicznym i utrzymaniem](04-dlug-techniczny-w-praktyce.md) · **Następny moduł:** [6. Rytm operacyjny i spotkania bez marnowania czasu](06-procesy-i-spotkania-bez-biurokracji.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
