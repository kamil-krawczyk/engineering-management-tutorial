---
id: "04"
title: "Zarządzanie długiem technicznym i utrzymaniem"
difficulty: "intermediate"
section: "02-dostarczanie"
prerequisites:
  - "02-dostarczanie/01-planowanie-kwartalne-capacity.md"
  - "02-dostarczanie/03-code-review-i-standardy.md"
---

# 4. Zarządzanie długiem technicznym i utrzymaniem

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [1. Planowanie kwartalne i *capacity planning*](01-planowanie-kwartalne-capacity.md), [3. Code review i standardy](03-code-review-i-standardy.md)
- **Cele nauki:**
  1. Klasyfikować dług techniczny według jego „oprocentowania” (wpływu na biznes i tempo zespołu), zamiast traktować cały stary kod jednakowo.
  2. Ustalić stały sposób spłaty długu (stały budżet 15–20% + *boy scout rule* + inicjatywy celowe) bez proszenia o „sprint refaktoringowy” raz na rok.
  3. Argumentować z Product Managerem za czasem na refaktoring i aktualizacje — językiem ryzyka i szybkości dostarczania.

---

Zespół od pół roku prosi o „dwa tygodnie na refaktoring” starego modułu importu danych w Go i aktualizację Angulara o trzy główne wersje. Product Manager za każdym razem odpowiada: *„Nie teraz, po tym ważnym wdrożeniu na pewno znajdziemy czas”*. Tymczasem dodanie prostego pola w formularzu zajmuje już 4 dni zamiast 4 godzin, a każde wydanie wywołuje regresje (psuje coś, co dotąd działało). Programiści są sfrustrowani, a PM nadal uważa, że „refaktoring to fanaberia deweloperów, z której klient nic nie ma”.

**Dług techniczny** to przyszły koszt, który bierzesz na siebie, wybierając rozwiązanie szybsze lub słabsze dzisiaj. Określenie zaproponował Ward Cunningham, porównując je do pożyczki: pozwala wyjść z produktem wcześniej, ale dopóki nie spłacisz, płacisz odsetki w postaci wolniejszej pracy. **Refaktoring** to poprawianie budowy kodu bez zmiany jego działania.

W tej historii PM słyszy prośbę o ładniejszy kod, a nie o krótszy czas zmian. **Dług trzeba opisać skutkiem („każda zmiana w tym module trwa dwa razy dłużej”), a nie wyglądem kodu.** Ten moduł pokazuje, jak wybrać dług wart spłaty i jak o nim rozmawiać.

## 1. Nie każdy stary kod trzeba naprawiać — klasyfikacja według „oprocentowania”

Dług bywa **świadomy** (np. szybkie MVP, czyli najprostsza działająca wersja, przygotowana przed przetargiem z planem posprzątania) albo **przypadkowy** (brak wiedzy sprzed 3 lat, zmiana wymagań, biblioteka, która się zestarzała). To pomaga zrozumieć, skąd się wziął, i nie szukać winnych. Przy wyborze, co naprawić, ważniejsze jest jednak inne pytanie: **ile ten dług kosztuje dzisiaj?** Ten bieżący koszt, czyli wolniejsze zmiany i awarie, nazywamy tu odsetkami.

| Kategoria długu | Przykład w dziale | Oprocentowanie | Co robimy? |
|-----------------|-------------------|----------------|------------|
| **Wysokie odsetki (krytyczny)** | Kruchy moduł rozliczeń SIP zmieniany w każdym sprincie; wersja Angulara lub PostgreSQL bez poprawek bezpieczeństwa (po EOL); brak testów w ścieżce płatności. | Bardzo wysokie — spowalnia każdy sprint lub grozi awarią albo luką bezpieczeństwa. | **Spłacamy priorytetowo** (w stałym budżecie 15–20% lub jako osobna inicjatywa kwartalna). |
| **Średnie odsetki** | Powielona logika walidacji w 3 serwisach Go; wolne pipeline'y CI (25 min). | Średnie — podjada czas zespołu codziennie po trochu. | Spłacamy przy okazji prac w tych miejscach (*boy scout rule*) i z puli utrzymaniowej. |
| **Zerowe odsetki (martwy kod)** | Brzydki, stary skrypt eksportu, którego nikt nie dotykał od 2 lat i działa. | Bliskie zera. | **Nie dotykamy.** Refaktoring kodu, który się nie zmienia i nie psuje, niczego nie przyspieszy. Wyjątkiem są znane luki bezpieczeństwa, wycofywane zależności i wiedza, którą ma tylko jedna osoba. |

**EOL** (*end of life*) to data, po której twórcy przestają wydawać poprawki. PostgreSQL utrzymuje każdą główną wersję przez 5 lat; Angular ma cykl wyraźnie krótszy, więc daty warto mieć w kalendarzu.

Jak znaleźć dług o wysokich odsetkach bez zgadywania? Zestaw dwie listy: pliki, które najczęściej się zmieniają (z historii Gita), oraz miejsca, z których pochodzą błędy produkcyjne. Tam, gdzie się pokrywają, płacisz najwięcej. Stary, brzydki kod spoza obu list może poczekać.

> **Ważne:** o architektonicznych technikach bezpiecznej spłaty dużego długu (wzorzec **Strangler Fig** zamiast kosztownego *Big Bang Rewrite* oraz *fitness functions*) przeczytasz w [module 7 części 3 System Design (Ewolucyjna architektura)](../../system-design-tutorial/03-architektura/07-ewolucyjna-architektura.md).

## 2. Trzy mechanizmy spłaty długu, które działają w praktyce

Pomysł „zatrzymajmy produkt na miesiąc i wszystko przepiszmy” rzadko dostaje zgodę, a ***Big Bang Rewrite*** (przepisanie całości od zera i podmiana naraz) jest ryzykowny: przez długi czas nie daje wartości i trzeba odtworzyć zachowania, których nikt nie opisał. Zamiast tego łącz trzy mechanizmy, z których każdy obsługuje dług innej wielkości.

**1. Zasada harcerza (*boy scout rule*) — na drobiazgi.** Zostawiaj kod minimalnie czystszy niż przed twoją zmianą: drobny test, uproszczenie funkcji w plikach, które i tak zmieniasz, bez osobnego ticketa. Sprzątanie dzieje się wtedy dokładnie tam, gdzie pracujecie, czyli tam, gdzie odsetki są płacone. Zmiany porządkowe trzymaj w osobnym commicie lub PR-ze, bo inaczej utrudnią recenzję.

**2. Stały budżet inżynierski (15–20% *capacity* w każdym kwartale) — na dług średni.** Jest wpisany w [kalkulator capacity](szablony/kalkulator-capacity.md). Ustalasz go raz z PM-em, a o jego podziale **decydujesz z Tech Leadem**. Służy do aktualizacji bibliotek, utrzymania PostgreSQL, skracania CI i spłaty średniego długu. Dzięki temu nie negocjujesz każdej aktualizacji osobno. Pilnuj tylko, żeby budżet nie był pierwszą rzeczą zabieraną przy każdym napiętym terminie.

**3. Dedykowane inicjatywy z uzasadnieniem biznesowym — na duży dług.** Migracja wersji bazy albo rozbicie wąskiego gardła nie zmieści się w drobnych kawałkach. Tworzysz krótką kartę wartości (problem, koszt dziś, koszt naprawy, czego się spodziewamy) i planujesz ją obok epików produktowych.

## 3. Jak rozmawiać z Produktem o długu technicznym — źle vs dobrze

### Źle (żargon techniczny i estetyka)
> **EM:** „Musimy poświęcić dwa sprinty na refaktoring serwisu `sip-importer` w Go, bo kod jest strasznie sprzężony, nie spełnia SOLID i programiści narzekają, że nie da się na to patrzeć.”

**Co słyszy PM?** *„Deweloperzy chcą się pobawić w upiększanie kodu zamiast dowozić funkcje dla klientów”*. „Sprzężenie” i **SOLID** (zestaw zasad projektowania obiektowego) nic mu nie mówią o tym, co zyska.

### Dobrze (czas, ryzyko i konkretny zysk dla roadmapy)
> **EM:** „W najbliższym kwartale macie na roadmapie trzy duże funkcje w module importu rozkładów. Sprawdziliśmy historię ostatnich 6 miesięcy: każda zmiana w tym module zajmuje nam średnio 2,5× dłużej niż w pozostałych serwisach i wygenerowała 4 z 6 naszych błędów produkcyjnych. Jeśli od razu zaczniemy dokładać nowe funkcje, te trzy epiki zajmą ok. **10 tygodni** z dużym ryzykiem regresji. Jeśli najpierw wydzielimy warstwę walidacji i dołożymy testy integracyjne (**2 tygodnie**), te same trzy funkcje dowieziemy w **6 tygodni** (razem 8 zamiast 10) i bez nocnych hotfixów. To nam się zwraca jeszcze w tym samym kwartale. Który wariant wybieramy?”

**Dlaczego to działa?** Pokazujesz **koszt, zysk i czas zwrotu** w odniesieniu do celów PM-a, nie swoich. Punktem wyjścia jest jego roadmapa, więc refaktoring staje się sposobem na dowiezienie jego funkcji. Pamiętaj, że „10 tygodni” i „8 tygodni” to szacunki. Podaj, na czym je opierasz, a po wdrożeniu sprawdź, czy zmiany rzeczywiście trwają krócej. Od tego zależy, czy PM uwierzy następnym razem.

## 4. Lekki rejestr długu technicznego (nie cmentarzysko 300 ticketów)

Nie twórz w Jirze 300 starych ticketów z etykietą `tech-debt`, których nikt nie przeczyta. Taka lista nie pomaga w wyborze, bo wszystko w niej wygląda tak samo. Zamiast tego utrzymuj krótką listę **Top 5 pozycji długu działu** (1 strona w Confluence lub Notion), aktualizowaną raz na kwartał razem z Tech Leadami:

- nazwa i moduł,
- jaki problem powoduje dzisiaj (liczby: ile godzin traci zespół, ile incydentów),
- koszt spłaty (S / M / L) i kwartał, w którym zamierzacie to zamknąć.

Pozycja, która przez trzy kwartały siedzi na liście bez działania, wymaga decyzji: albo ją planujecie, albo wykreślacie i przyznajecie, że z tym długiem żyjecie.

## Ćwiczenia

W obu dylematach policz odsetki, zanim wydasz wyrok. Intuicja „ten kod jest zły” i „to może poczekać” bywa równie zawodna.

### Dylemat 1: Zespół chce przepisać stary serwis od zera
Twoi programiści Go przekonują cię, że 4-letni serwis raportowy jest „nieutrzymywalny” i chcą go przepisać od zera w nowym repozytorium (szacunek: 2 miesiące). Tymczasem serwis działa stabilnie, a w najbliższym roku planowane są w nim tylko 2 drobne zmiany. Co odpowiadasz zespołowi?

### Dylemat 2: Krytyczna aktualizacja bezpieczeństwa (EOL) a presja wydania
Wersja Angulara w panelu klienta za 2 miesiące traci wsparcie bezpieczeństwa (EOL), a w dziale trwa wyścig przed ważnym wdrożeniem dla nowego klienta. PM mówi: *„Zaktualizujemy Angulara po wdrożeniu, na razie nikt się nie włamie”*. Jak prowadzisz tę rozmowę?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
To *Big Bang Rewrite* dla długu o **niskim oprocentowaniu**.
- **Twoja odpowiedź zespołowi:** doceniasz troskę o jakość, ale pokazujesz rachunek: *„Ten serwis wymaga w tym roku może 5 dni zmian. Przepisanie go od zera zajmie 2 miesiące (czyli 40+ osobodni) i niemal na pewno wprowadzi nowe błędy w przypadkach brzegowych, które obecny kod już obsługuje. Zainwestujmy ten budżet w moduł rozliczeń, w którym co tydzień tracimy godziny. W starym serwisie dopiszmy jedynie 5 testów integracyjnych wokół tych dwóch zmian (*boy scout rule*), żeby były bezpieczne”*.

Zapytaj też, co znaczy „nieutrzymywalny”. Jeśli serwis rozumie tylko jedna osoba, to jest osobne ryzyko, które rozwiązuje się przekazaniem wiedzy, a nie przepisaniem.

#### Dylemat 2 — analiza i działanie
Aktualizacje związane z EOL **nie są** opcjonalnym „refaktoringiem” — po tej dacie znane luki pozostaną bez poprawek, co może też naruszać umowę lub wymagania audytu klienta.
- **Jak rozmawiasz:** przenosisz temat z „preferencji IT” na **świadome zarządzanie ryzykiem biznesowym**. Pokazujesz, że aktualizacja zajmie np. 4–5 dni z puli 15% utrzymania (czyli nie blokuje wydania, jeśli zaplanujecie ją teraz), a odkładanie jej po EOL oznacza realne ryzyko nieprzejścia audytu bezpieczeństwa u nowego klienta. Jeśli PM nadal chce to opóźnić, poproś o pisemną akceptację ryzyka przez właściciela biznesowego lub dział bezpieczeństwa, z datą aktualizacji.

Szacunek „4–5 dni” sprawdź wcześniej próbną aktualizacją na osobnej gałęzi. Przy przeskoku o kilka głównych wersji aktualizuje się zwykle po jednej wersji naraz i łatwo o niedoszacowanie.

</details>

### Zadanie w terenie
Stwórz na jednej stronie **listę Top 5 pozycji długu technicznego** w twoim dziale, przypisując każdej z nich koszt w języku biznesu (czas opóźnień, liczba błędów, ryzyko bezpieczeństwa). Wybierz pozycję numer 1 i napisz 4-zdaniową propozycję jej spłaty w języku zrozumiałym dla PM-a.

## Ściągawka

| Zasada zarządzania długiem | W praktyce |
|----------------------------|------------|
| Klasyfikacja | Priorytet = wysokie „oprocentowanie” (często zmieniane + bolesne lub EOL) |
| Model spłaty | *Boy Scout Rule* + stałe 15–20% *capacity* + celowe inicjatywy z ROI (zwrotem z inwestycji) |
| Język rozmowy z PM | Nigdy „brzydki kod” — zawsze czas dostarczania, ryzyko błędów i bezpieczeństwo |
| Unikaj *Big Bang Rewrite* | Spłacaj inkrementalnie (*Strangler Fig*) tam, gdzie realnie pracujecie |

## Podsumowanie

1. Dług techniczny oceniaj według **oprocentowania** — naprawiaj to, co spowalnia bieżącą pracę lub zagraża bezpieczeństwu, a stabilny kod, którego nikt nie zmienia, zwykle zostaw.
2. Stały budżet 15–20% w [kalkulatorze capacity](szablony/kalkulator-capacity.md) zastępuje negocjacje o „sprint na refaktoring”.
3. Czy te zmiany przyspieszają dostarczanie, pokażą metryki DORA i *cycle time*, opisane w kolejnym module.

<!-- nawigacja -->

---

**Poprzedni moduł:** [3. Code review i standardy inżynierskie w skali działu](03-code-review-i-standardy.md) · **Następny moduł:** [5. Metryki zdrowia zespołu (DORA, *cycle time*, WIP)](05-metryki-dora-i-przeplyw.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
