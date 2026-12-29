---
id: "05"
title: "Skalowanie działu: praca przez Tech Leadów i liderów"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "01-ludzie/04-delegowanie-bez-mikrozarzadzania.md"
  - "03-strategia/02-wspolpraca-z-produktem-i-dzialami.md"
---

# 5. Skalowanie działu: praca przez Tech Leadów i liderów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [4. Delegowanie odpowiedzialności](../01-ludzie/04-delegowanie-bez-mikrozarzadzania.md), [2. Zarządzanie „w bok”](02-wspolpraca-z-produktem-i-dzialami.md)
- **Cele nauki:**
  1. Zrozumieć, jak skalować dział z 1 zespołu do 2–3 zespołów (10–20 osób) poprzez **Tech Leadów**, bez wyręczania ich w decyzjach.
  2. Jasno rozdzielić odpowiedzialności między rolami **Engineering Manager**, **Tech Lead** i **Architekt / Staff Engineer**.
  3. Wybierać Tech Leadów i pomagać im wejść w rolę.

---

Twój dział urósł z jednego 5-osobowego zespołu do trzech zespołów produktowych (łącznie 15 programistów: backend SIP w Go, panel operatora w Angularze, integracje i dane w PostgreSQL). Jeśli nadal próbujesz uczestniczyć we wszystkich trzech daily, planowaniach, refinementach i dyskusjach technicznych każdego zespołu — spotkania zajmą ci większość tygodnia, a żaden zespół i tak nie dostanie od ciebie wystarczająco dużo uwagi.

Przy tej wielkości **decyzje techniczne w zespołach muszą podejmować Tech Leadzi**, a ty pracujesz przede wszystkim z nimi. **Tech Lead** to programista, który odpowiada za kierunek techniczny jednego zespołu i za to, żeby ten zespół dostarczał. Twój wpływ na kod staje się pośredni: zależy od tego, kogo wybierzesz do tej roli i jak mu w niej pomożesz.

To przejście bywa trudniejsze niż pierwsze, z programisty na kierownika, bo teraz trzeba oddać także bezpośredni kontakt z pracą zespołów. Kto tego nie zrobi, staje się wąskim gardłem trzy razy większym niż wcześniej, a liderzy nie mają gdzie urosnąć. Moduł obejmuje podział ról, wybór i wspieranie Tech Leada oraz sposoby na to, żeby nadal wiedzieć, co dzieje się u ludzi, którymi nie zajmujesz się na co dzień.

## 1. Jasny podział ról: EM vs Tech Lead vs Architekt

Gdy granice między EM-em a Tech Leadem nie są ustalone, dzieje się jedno z dwojga: albo EM wtrąca się w każdy szczegół kodu (odbierając TL-owi autorytet), albo zrzuca na Tech Leada sprawy kadrowe i podwyżki (na które TL nie ma ani czasu, ani mandatu).

```mermaid
flowchart TB
    EM["Engineering Manager (EM)<br/>Zarządza działem i ludźmi:<br/>• 1:1, rozwój, wynagrodzenia, PIP<br/>• rekrutacja i budżet działu<br/>• cele kwartalne, relacje z PM i zarządem<br/>• mentoring Tech Leadów"]
    TL1["Tech Lead — Zespół A (SIP Core)<br/>• kierunek techniczny zespołu<br/>• rozbijanie epików, RFC, CR<br/>• wsparcie młodszych i jakość sprintu"]
    TL2["Tech Lead — Zespół B (Panel Angular)<br/>• kierunek techniczny zespołu<br/>• standardy frontendu, API z Go<br/>• jakość dostarczania w zespole"]
    ARCH["Architekt / Staff (opcjonalnie przy 3+ zespołach)<br/>• spójność między zespołami<br/>• Golden Paths, kluczowe ADR<br/>• doradztwo (bez władzy liniowej)"]
    EM --> TL1
    EM --> TL2
    EM <--> ARCH
    ARCH -.->|"Współpraca / RFC"| TL1
    ARCH -.->|"Współpraca / RFC"| TL2
```

**Staff Engineer** to doświadczony inżynier, którego zakres obejmuje więcej niż jeden zespół, bez roli przełożonego. **Władza liniowa** oznacza formalną zwierzchność: oceny, pieniądze, zatrudnienie. **ADR** (*Architecture Decision Record*) to krótki zapis decyzji architektonicznej z uzasadnieniem, a ***Golden Paths*** opisuje następny moduł.

| Obszar odpowiedzialności | Engineering Manager | Tech Lead | Architekt / Staff |
|--------------------------|---------------------|-----------|-------------------|
| 1:1, oceny, podwyżki, urlopy, PIP, rekrutacja końcowa | **Właściciel** | Konsultowany (feedback techniczny) | Konsultowany (panel techniczny) |
| Jakość techniczna, dekompozycja epików, CR i codzienny rytm 1 zespołu | Wspiera i usuwa blokery | **Właściciel** | Recenzuje duże RFC |
| Spójność techniczna między 3 zespołami (*Golden Paths*, kluczowe ADR) | Współtworzy strategię | Wdraża i daje feedback | **Właściciel** (lub wspólnie z TL-ami) |
| Budżet działu, priorytety między zespołami, raportowanie do zarządu | **Właściciel** | Dostarcza dane i ryzyka | Dostarcza opcje architektoniczne |

> **Zasada przyjęta w tym tutorialu:** Tech Lead **nie jest** liniowym przełożonym członków zespołu (nie prowadzi ich ocen płacowych ani zwolnień). Dzięki temu pozostaje blisko kodu (zazwyczaj 50–70% czasu), a zespół może z nim otwarcie rozmawiać o problemach technicznych. W części firm Tech Lead (zwykle pod nazwą Team Lead) jest też przełożonym. To działa w małym zespole, ale zostawia mniej czasu na pracę techniczną.

Koszt przyjętego podziału: feedback o człowieku widzi z bliska Tech Lead, a ocenę pisze EM. Dlatego pierwszy wiersz tabeli ma „konsultowany”, i te konsultacje muszą się faktycznie odbywać.

## 2. Wybór i mentoring Tech Leada — najczęstszy błąd

Częsty błąd to mianowanie na Tech Leada **najszybszego programisty („samotnego wilka”)**, który nie lubi rozmawiać z PM-em, nie chce tłumaczyć kodu juniorom i woli pracować w pojedynkę. Zapytaj najpierw, czy ta osoba w ogóle chce tej roli.

**Czego szukasz u kandydata na Tech Leada:**
- dobre umiejętności techniczne (nie muszą być najlepsze w zespole, ale zespół musi ufać tym ocenom),
- umiejętność słuchania, jasnego tłumaczenia *trade-offów* i rozstrzygania sporów,
- poczucie odpowiedzialności za wynik **całego zespołu**, a nie tylko własnego ticketa.

Nie musisz zgadywać. Daj kandydatowi wcześniej fragment roli (prowadzenie jednego RFC, koordynację epiku) i zobacz, jak sobie radzi i czy mu się to podoba. Umówcie się też, że powrót do roli programisty nie jest porażką. Bez takiej furtki ktoś, komu rola nie pasuje, prędzej odejdzie z firmy, niż to przyzna.

### Praca z Tech Leadem — źle vs dobrze

#### Źle (omijanie Tech Leada i ręczne sterowanie zespołem)
> **EM (na spotkaniu Zespołu A):** „Słuchajcie, patrzę na waszą tablicę i uważam, że powinniście użyć tu osobnej tabeli i zamienić kolejność tych dwóch zadań. Tomek, weź od jutra ticket SIP-510.”

**Skutek:** Podważasz publicznie decyzje Tech Leada. Zespół zacznie go omijać i przychodzić z pytaniami do ciebie.

#### Dobrze (praca **przez** Tech Leada + 1:1 liderskie)
> **EM (na cotygodniowym 1:1 z Tech Leadem):** „Marek, patrząc na postęp epiku SIP v2 w tym tygodniu, widzę, że temat migracji tabeli jeszcze nie ruszył, a za tydzień mamy integrację z frontendem. Jak oceniasz ryzyko? Jaki masz plan, żeby to odblokować w zespole? Czy potrzebujesz ode mnie rozmowy z PM-em o okrojeniu zakresu, czy ogarniasz to sam z Tomkiem?”

**Dlaczego to działa?** Pytasz o diagnozę i plan zamiast wydawać polecenia. Decyzja zostaje u Tech Leada, a ty wiesz, jakie jest ryzyko i czy potrzebna jest twoja pomoc.

Zdarzy się, że Tech Lead wybierze inaczej, niż byłoby po twojej myśli. Jeśli skutki są odwracalne i nie grożą klientom, pozwól mu spróbować. Wtrącasz się, gdy w grę wchodzi bezpieczeństwo, dane albo zobowiązanie wobec klienta, i wtedy też rozmawiasz najpierw z nim, a nie z zespołem. Od poziomu doświadczenia w danym zadaniu zależy, ile swobody mu dajesz (tak jak przy delegowaniu z części People).

## 3. Jak nie stracić kontaktu z „ziemią” (skip-level i *pulse*)

Praca przez Tech Leadów nie oznacza utraty kontaktu z pozostałymi osobami. Informacje od Tech Leadów są też niepełne, choćby dlatego, że nie powiedzą o problemach, które sami powodują. ***Skip-level*** to rozmowa z pominięciem jednego szczebla, czyli z osobami, którymi kierują podlegli ci liderzy, a ***pulse*** to krótka, regularna ankieta o nastrojach. Jeśli masz 12–16 osób:
- **Regularne 1:1 z Tech Leadami** (co tydzień 45 min — skupione na zdrowiu ich zespołu, ryzykach dostarczania i ich własnym rozwoju liderskim).
- **Własne 1:1 z programistami** (co 2 tygodnie 30 min, jeśli raportują bezpośrednio do ciebie) albo **spotkania *skip-level*** (raz na 1–2 miesiące, jeśli masz pod sobą już osobnych Team Leadów / EM-ów) — pytasz wtedy o kulturę, jasność kierunku i wsparcie, ale nie zmieniasz na nich decyzji lidera.
- **Tygodniowy sync liderów działu (30 min):** ty + wszyscy Tech Leadzi + (opcjonalnie) Architekt — wyłącznie zależności między zespołami, wspólne standardy i ryzyka.

Przed wprowadzeniem rozmów *skip-level* powiedz liderom, po co one są i że to nie kontrola ich pracy. Ankieta ma sens tylko wtedy, gdy pokazujesz wyniki i coś z nimi robisz, a w małym zespole trzeba dodatkowo uważać, żeby z odpowiedzi nie dało się odgadnąć autora.

## Ćwiczenia

W obu dylematach celem jest, żeby po rozmowie odpowiedzialność została tam, gdzie powinna, a nie przeszła na ciebie.

### Dylemat 1: Świeży Tech Lead wciąż próbuje kodować 95% czasu
Senior (Piotrek) został Tech Leadem nowego zespołu Angular+Go. Po miesiącu widzisz, że Piotrek bierze na siebie najtrudniejsze tickety ze ścieżki krytycznej, koduje po 9 godzin dziennie, ale nie ma czasu na doprecyzowanie wymagań z PM-em, przegląd PR-ów młodszych osób ani przygotowanie RFC — w efekcie reszta zespołu stoi zablokowana. Jak prowadzisz z nim rozmowę?

### Dylemat 2: Spór między dwoma Tech Leadami o wspólny interfejs
Tech Lead zespołu backendu (Go) i Tech Lead zespołu frontendu (Angular) nie potrafią się dogadać co do formatu wspólnego API i odpowiedzialności za walidację. Obaj przychodzą do ciebie osobno, prosząc o „ustawienie tego drugiego”. Jak reagujesz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i skrypt rozmowy
Piotrek mierzy swoją pracę własnym kodem, tak jak początkujący kierownik w [module 1 części People](../01-ludzie/01-pierwsze-90-dni-zmiana-roli.md).
- **Twoja rozmowa 1:1 (mentoring, nie reprymenda):**
  *„Piotrek, świetnie dowiozłeś moduł X, ale spójrzmy razem na wyniki całego zespołu w tym sprincie: trzy osoby czekały po 2 dni na doprecyzowanie API i na review, bo ty byłeś zakopany w największym tickecie. W roli Tech Leada twoją miarą sukcesu nie jest to, ile sam zakodujesz, tylko czy cały 5-osobowy zespół idzie płynnie do przodu. Na najbliższy sprint umówmy się na eksperyment: rezerwujesz 30–40% czasu na CR, odblokowywanie ludzi i przygotowanie kolejnych zadań z PM-em, a sam bierzesz tylko mniejsze zadania poza ścieżką krytyczną. Sprawdzimy za 2 tygodnie, jak to wpłynęło na tempo całego zespołu”*.

**Ścieżka krytyczna** to ciąg zadań, od którego zależy termin całości: opóźnienie któregokolwiek opóźnia projekt. Sprawdź też swój udział w problemie. Czy przy mianowaniu padło jasno, czego oczekujesz, i czy termin projektu w ogóle pozwala mu robić cokolwiek poza kodowaniem?

#### Dylemat 2 — analiza i kroki
- **Błąd:** rozsądzanie za ich plecami po wysłuchaniu tylko jednej strony (uczy, że opłaca się przyjść pierwszemu).
- **Dobre podejście:**
  1. Mówisz każdemu z osobna: *„Słyszę twoją perspektywę — nie chcę tego rozstrzygać bez drugiej strony. Siadamy jutro we trójkę na 25 minut i zamykamy to razem”*.
  2. Na spotkaniu pilnujesz kryteriów działu (prostota utrzymania, czas wdrożenia, bezpieczeństwo walidacji po stronie backendu) i pytasz ich najpierw o wspólną propozycję.
  3. Dopiero jeśli po 20 minutach nadal jest pat — podejmujesz decyzję (albo wskazujesz regułę z działowej strategii technicznej) i zapisujecie krótki ADR, żeby nie wracać do tego bez nowych argumentów.

Jedna rzecz nie podlega tu negocjacji: backend musi walidować dane, bo żądanie można wysłać z pominięciem przeglądarki. Walidacja w Angularze służy wygodzie użytkownika. Spór zwykle da się więc zawęzić do formatu błędów i tego, gdzie jest zapisany kontrakt (np. w OpenAPI).

</details>

### Zadanie w terenie
Spisz na pół strony (w tabeli 3 kolumn: *EM / Tech Lead / Zespół*) podział odpowiedzialności dla twojego działu. Przejdź go razem ze swoim Tech Leadem (lub osobą, którą przygotowujesz do tej roli) na najbliższym 1:1 i ustalcie, którą jedną odpowiedzialność techniczną świadomie mu przekazujesz w tym miesiącu.

## Ściągawka

| Zasada skalowania przez liderów | W praktyce |
|---------------------------------|------------|
| Jasne granice ról | EM = ludzie, budżet, proces, biznes; TL = kierunek techniczny i tempo 1 zespołu |
| Nie omijaj Tech Leada | Decyzje techniczne przekazuje zespołowi TL, a nie ty |
| Mentoring TL-a | Pomóż mu wyjść z kodowania 95% czasu na 50–70% + odblokowywanie zespołu |
| Sync liderów działu | Krótkie cotygodniowe 30 min (EM + TL-owie) na zależności między zespołami |

## Podsumowanie

1. Przy kilku zespołach nie da się śledzić każdego ticketa — decyzje techniczne w zespołach należą do **Tech Leadów**.
2. Oddzielenie odpowiedzialności liniowej (EM) od technicznego przywództwa w zespole (TL) ustala, kto o czym decyduje, i zostawia Tech Leadowi czas na pracę techniczną.
3. Samodzielne zespoły łatwo wybierają różne technologie. Jak zachować spójność bez zakazów, opisuje kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [4. Budżet działu, TCO i decyzje *build vs buy*](04-budzet-tco-build-vs-buy.md) · **Następny moduł:** [6. Strategia techniczna działu i *golden paths*](06-strategia-techniczna-i-golden-paths.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
