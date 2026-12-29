---
id: "03"
title: "Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "03-strategia/01-jezyk-biznesu-i-tradeoffy.md"
  - "03-strategia/02-wspolpraca-z-produktem-i-dzialami.md"
---

# 3. Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1. Tłumaczenie technologii na biznes](01-jezyk-biznesu-i-tradeoffy.md), [2. Zarządzanie „w bok”](02-wspolpraca-z-produktem-i-dzialami.md)
- **Cele nauki:**
  1. Stosować zasadę **„żadnych niespodzianek”** — zgłaszać ryzyka wcześnie, w miarę możliwości z propozycją rozwiązania.
  2. Pisać zwięzłe, 1-stronicowe raporty kwartalne dla zarządu, z których zarząd dowie się tego, czego potrzebuje do decyzji.
  3. Uzasadniać nowe etaty (*headcount*) i inwestycje danymi oraz kosztem alternatywnym, czyli tym, z czego firma zrezygnuje bez nich.

---

Masz wrażenie, że twój przełożony (CTO / Dyrektor / Zarząd) ciągle wtrąca się w szczegóły pracy twoich zespołów, zadaje nerwowe pytania o pojedyncze tickety i odrzuca twoje prośby o nowy etat. Z jego strony wygląda to inaczej: przez cały kwartał nie dostaje informacji o postępach, a odzywasz się dopiero wtedy, gdy projekt ma 3 tygodnie opóźnienia albo gdy potrzebujesz 2 nowych seniorów „na już”.

**Zarządzanie „w górę” (*managing up*) polega na tym, że przełożony wie o postępach, ryzykach i potrzebnych decyzjach, zanim o nie zapyta.** Ma wtedy mniej powodów, by sprawdzać szczegóły. Nie chodzi o przypodobanie się ani o manipulację. Przełożony odpowiada przed kimś za twój dział i bez informacji od ciebie może albo zgadywać, albo dopytywać.

Na początku współpracy zapytaj go wprost, co chce wiedzieć, jak często i w jakiej formie, oraz które decyzje podejmujesz samodzielnie. Jedna taka rozmowa oszczędza miesiące dopasowywania się metodą prób.

Moduł pokazuje, jak zgłaszać ryzyko, zanim zamieni się w opóźnienie, jak zmieścić raport na jednej stronie i jak uzasadnić prośbę o nowy etat tak, żeby zarząd miał na czym oprzeć decyzję.

## 1. Zasada „żadnych niespodzianek” (wczesna eskalacja z opcjami)

Łatwo odłożyć złą wiadomość z nadzieją „jakoś to nadrobimy do piątku”. Jeśli się nie uda, przepada termin, a razem z nim czas, w którym można było coś zmienić.

**Eskalacja** to przekazanie sprawy wyżej, gdy potrzebna jest wiedza lub decyzja kogoś z większymi uprawnieniami. Nie jest skargą ani przyznaniem się do porażki. Zgłoszenie ryzyka ma trzy części:
1. **Nazwij fakt i wpływ w jednym zdaniu** (bez owijania w bawełnę).
2. **Podaj przyczynę** (krótko, bez szukania winnych).
3. **Podaj 2–3 opcje + swoją rekomendację.** Jeśli jeszcze ich nie masz, a sprawa jest pilna, zgłoś sam problem i powiedz, kiedy wrócisz z propozycją.

Status oznacza się zwykle kolorami. Umówcie się, co znaczą: np. **ZIELONY** to „idzie zgodnie z planem”, **ŻÓŁTY** „termin lub zakres jest zagrożony, mam plan”, **CZERWONY** „bez decyzji lub zmiany planu nie dowieziemy”. Jeśli żółty jest traktowany jak przyznanie się do winy, wszystko będzie zielone aż do dnia, w którym stanie się czerwone.

### Eskalacja opóźnienia do dyrektora — źle vs dobrze

#### Źle (zbyt późno, chaotycznie i bez propozycji)
> **EM (dzień przed wdrożeniem):** „Cześć, niestety nie damy rady wdrożyć jutro modułu OIDC, bo integracja z dostawcą okazała się trudniejsza, a Piotrek poszedł na L4. Nie wiem jeszcze dokładnie kiedy skończymy, odezwę się w przyszłym tygodniu.”

**Efekt:** Nie ma już czasu na reakcję, a dyrektor zaczyna codziennie pytać o status.

#### Dobrze (2 tygodnie wcześniej, zwięźle i z gotową rekomendacją)
> **EM (2 tygodnie przed planowaną datą):** „Sygnał wczesnego ryzyka (status: **ŻÓŁTY**) dla wdrożenia OIDC planowanego na 30 czerwca:
> - **Fakt:** środowisko testowe dostawcy miało 8 dni opóźnienia, a dodatkowo w tym tygodniu straciliśmy 4 osobodni przez L4.
> - **Opcja A (rekomendowana):** przesuwamy datę pełnego uruchomienia o 10 dni roboczych (na 14 lipca) przy zachowaniu pełnego zakresu i testów bezpieczeństwa; do 30 czerwca pokazujemy klientowi działające demo na stagingu.
> - **Opcja B:** utrzymujemy 30 czerwca, ale przenosimy 1 seniora z projektu raportów do OIDC (co przesunie raporty o tydzień).
>
> Z PM-em potwierdziliśmy już, że Opcja A nie koliduje z harmonogramem klienta. Jeśli akceptujesz, dzisiaj informujemy klienta o nowej dacie 14 lipca.”

**Dlaczego to działa?** Dyrektor zna przyczynę, opcje i skutki każdej z nich, a na decyzję są jeszcze dwa tygodnie. Kończy się jasnym pytaniem, na które wystarczy odpowiedzieć „tak”. Informacja o L4 może wskazywać konkretną osobę, więc podawaj liczbę utraconych dni, bez nazwiska.

## 2. Zwięzły raport kwartalny (i miesięczny) — 1 strona zamiast 20 slajdów

Zarząd dostaje raporty z wielu działów, więc długi dokument często zostaje bez odpowiedzi. Jednostronicowy raport (wzór znajdziesz w [szablonie raportu kwartalnego dla zarządu](szablony/raport-kwartalny-zarzad.md)) opiera się na strukturze **BLUF** (*Bottom Line Up Front* — najważniejszy wniosek w pierwszych 3 linijkach):
1. **Status ogólny** (`ZIELONY` / `ŻÓŁTY` / `CZERWONY`) + 3-zdaniowe podsumowanie.
2. **Realizacja celów biznesowych** (co dostarczyliśmy i jaki to ma efekt dla klientów).
3. **Zdrowie działu w trendzie** (SLA, DORA, rotacja, budżet — 4 wiersze).
4. **Top 2–3 ryzyka z planem mitygacji** (zasada „żadnych niespodzianek”).
5. **Konkretne decyzje potrzebne od zarządu** (z datą).

Kolejność wynika z tego, że czytelnik może przerwać w dowolnym miejscu i powinien już znać to, co najważniejsze. W punkcie 2 pisz o skutku, nie o czynności: „miesięczne rozliczenia trwają 15 minut zamiast 2 dni”, a nie „przepisaliśmy silnik rozliczeń”. Trend (poprzedni i obecny kwartał) mówi więcej niż pojedyncza liczba, a rzeczy, które się nie udały, wpisz tak samo czytelnie jak sukcesy. Raport, w którym wszystko zawsze się udaje, przestaje być informacją.

## 3. Jak skutecznie argumentować o nowy etat (*headcount*)

Prośba typu *„Zespół jest strasznie zarobiony, potrzebujemy jeszcze dwóch programistów Go”* nie daje zarządowi podstaw do decyzji. Zarządowi potrzebny jest **zwrot z inwestycji (ROI), czyli korzyść w stosunku do kosztu, albo ryzyko, które etat zmniejszy**.

Przygotuj 1-stronicowy wniosek o etat (*Business Case*) odpowiadający na 4 pytania:
1. **Czego NIE dowieziemy bez tego etatu?** (Konkretne projekty z roadmapy, kontrakty albo ryzyko SLA — oparte na twoim [kalkulatorze capacity](../02-dostarczanie/szablony/kalkulator-capacity.md)).
2. **Dlaczego nie możemy tego rozwiązać inaczej?** (np. już zautomatyzowaliśmy testy, ograniczyliśmy wrzutki i nadal mamy lukę 60 osobodni w kwartale).
3. **Jaki jest pełny koszt i korzyść?** (koszt etatu w roku + czas rekrutacji i onboardingu 4–6 miesięcy — dlatego wnioskujesz z wyprzedzeniem).
4. **Jakie będą rezultaty tej osoby po 6 i 12 miesiącach?** (bezpośrednie przełożenie na [scorecard rekrutacyjny](../01-ludzie/szablony/scorecard-rekrutacyjny.md)).

Zarząd porównuje twój wniosek z innymi sposobami wydania tych samych pieniędzy, np. na handlowca albo kampanię. Pierwsze pytanie pozwala mu to porównanie zrobić. Pamiętaj też, że nowa osoba w pierwszych miesiącach nie zamyka luki, tylko ją chwilowo powiększa, bo ktoś musi ją wdrażać. Pokaż to we wniosku, zanim zarząd odkryje to sam.

### Przykład: ten sam wniosek źle i dobrze

> **Źle:** „Zespół backendu jest przeciążony od miesięcy, wszyscy robią nadgodziny. Potrzebujemy pilnie seniora Go, inaczej ludzie zaczną odchodzić”.

> **Dobrze:** „Wnoszę o 1 etat Senior Go od kwietnia. Od trzeciego kwartału wdrożenie dwóch nowych miast wymaga ok. 230 osobodni backendu na kwartał, a mamy 170. Automatyzacja konfiguracji jest już w tej liczbie, a moduł raportów przesunęliśmy na przyszły rok. Po pełnym wdrożeniu nowa osoba da ok. 30 osobodni zobowiązań na kwartał, więc połowę luki; resztę w Q3 i Q4 pokryje kontraktor, a od kolejnego roku trzeba będzie zdecydować o drugim etacie albo mniejszym zakresie. Koszt w pierwszym roku: ok. 370 tys. zł, z rekrutacją i sprzętem. Umowy na oba miasta to 1,2 mln zł rocznie. Proszę o decyzję do 15 listopada, bo rekrutacja i wdrożenie zajmą pół roku”.

Druga wersja mówi też, czego etat **nie** załatwi. To wzmacnia wniosek: zarząd, który po roku odkryje, że jedna osoba nie zamknęła całej luki, następnemu wnioskowi już nie uwierzy. Cały dokument z liczbami i wariantami znajdziesz w [przykładzie wniosku o etat](szablony/wniosek-o-etat.md).

> **Pułapka:** wnioskowanie o nowy etat dopiero w momencie, gdy projekt jest już opóźniony. Rekrutacja, okres wypowiedzenia (w umowie o pracę nawet 3 miesiące) i onboarding trwają zwykle **4–6 miesięcy, a czasem dłużej**. Planuj zapotrzebowanie na ludzi z co najmniej dwukwartalnym wyprzedzeniem.

## Ćwiczenia

Zanim odpowiesz, zastanów się, czego druga strona obawia się lub potrzebuje, a czego nie powiedziała.

### Dylemat 1: Zarząd naciska na mikrozarządzanie
Nowy dyrektor operacyjny prosi cię o codzienne wysyłanie mu o 17:00 maila z listą wszystkich ticketów, nad którymi pracował każdy z 12 programistów w twoim dziale. Jak reagujesz, żeby go nie obrazić, a jednocześnie nie zamienić swojej pracy w ręczne kopiowanie Jiry?

### Dylemat 2: „Odrzucili mój wniosek o dodatkowy etat”
Zarząd dostał od ciebie *business case* na dodatkowego Seniora Go przed wejściem dwóch nowych miast do systemu SIP. Odpowiedź brzmi: *„W tym półroczu mamy zamrożenie nowych etatów ze względów finansowych — musicie sobie poradzić obecnym składem”*. Co robisz jako następny krok?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
Prośba o codzienne raportowanie ticketów często oznacza **brak informacji lub zaufania** (dyrektor nie wie, czy ważne tematy idą do przodu).
- **Dobra reakcja:** najpierw zapytaj, czemu ma służyć (*„Jakie ryzyko najbardziej cię teraz niepokoi, które ten codzienny raport ma wychwycić?”*), a potem zaproponuj coś lżejszego:
  *„Codzienne spisywanie 12 osób zajmie mi godzinę dziennie i da ci masę szumu technicznego bez informacji o ryzykach. Zaproponuję coś lepszego: w każdy piątek o 14:00 dostaniesz ode mnie 10-linijkowy status naszych 3 głównych celów kwartału (`ZIELONY/ŻÓŁTY/CZERWONY` + ewentualne blokery), a jeśli cokolwiek przejdzie na ŻÓŁTY w środku tygodnia — dzwonię do ciebie tego samego dnia. Przetestujmy to przez 3 tygodnie”*.

Nowy dyrektor może po prostu jeszcze nie wiedzieć, jak pracuje dział, a w poprzedniej firmie tak wyglądał nadzór. Propozycja działa, jeśli pierwsze piątkowe statusy przychodzą punktualnie i zawierają także złe wiadomości. Jedno spóźnienie w tym okresie wróci jako argument za raportem codziennym.

#### Dylemat 2 — analiza i działanie
Nie walcz z decyzją finansową zarządu i **nie obiecuj, że mimo braku etatu dowieziecie ten sam zakres.**
- **Następny krok (aktualizacja kompromisu):** wracasz do zarządu i PM-a z otwartym planem kwartalnym: *„Przyjmuję decyzję o zamrożeniu etatów w tym półroczu. Przy obecnym składzie (11 osób) nasze realne capacity pozwala bezpiecznie obsłużyć wdrożenie 2 nowych miast i utrzymanie SLA, ale **nie** zmieścimy jednocześnie projektu Z (wartego 60 osobodni). Proponuję oficjalnie przesunąć projekt Z na Q1 przyszłego roku — potwierdźmy to proszę, żeby sprzedaż i produkt miały spójny harmonogram”*.

Zapisz tę decyzję i warunek powrotu do wniosku (np. przegląd w przyszłym kwartale albo podpisanie kolejnego kontraktu). Nadgodziny jako ciche wypełnienie luki sprawią, że z perspektywy zarządu etat rzeczywiście nie był potrzebny, aż ktoś odejdzie.

</details>

### Zadanie w terenie
Skopiuj [szablon raportu kwartalnego](szablony/raport-kwartalny-zarzad.md) i napisz (na próbę lub realnie przed najbliższym końcem miesiąca/kwartału) 1-stronicowe podsumowanie swojego działu w formule BLUF. Zanim je wyślesz, usuń żargon techniczny i skróć tekst do 1 strony.

## Ściągawka

| Zasada zarządzania „w górę” | W praktyce |
|-----------------------------|------------|
| Żadnych niespodzianek | Zgłaszaj wcześnie w układzie: fakt → przyczyna → 2–3 opcje + rekomendacja |
| Raportowanie BLUF | 1 strona: status, wyniki biznesowe, trend zdrowia, Top 2–3 ryzyka, decyzje ([szablon](szablony/raport-kwartalny-zarzad.md)) |
| Argumentacja o etaty | [*Business case*](szablony/wniosek-o-etat.md) z kosztem alternatywnym (czego NIE dowieziemy) + 4–6 mies. wyprzedzenia |
| Zamrożenie etatów | Uzgodniona zmiana zakresu roadmapy zamiast nadgodzin |

## Podsumowanie

1. Regularna informacja o postępach i ryzykach zmniejsza potrzebę kontroli.
2. Razem z problemem przedstaw opcje z ceną i rekomendację, ale nie opóźniaj z ich powodu pilnej wiadomości.
3. Kolejny moduł dotyczy pieniędzy: budżetu działu, TCO i decyzji *build vs buy*.

<!-- nawigacja -->

---

**Poprzedni moduł:** [2. Zarządzanie „w bok”: Produkt, Sprzedaż, Operacje, Bezpieczeństwo](02-wspolpraca-z-produktem-i-dzialami.md) · **Następny moduł:** [4. Budżet działu, TCO i decyzje *build vs buy*](04-budzet-tco-build-vs-buy.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
