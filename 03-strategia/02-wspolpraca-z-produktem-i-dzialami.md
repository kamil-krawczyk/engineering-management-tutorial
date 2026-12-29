---
id: "02"
title: "Zarządzanie „w bok”: Produkt, Sprzedaż, Operacje, Bezpieczeństwo"
difficulty: "intermediate"
section: "03-strategia"
prerequisites:
  - "03-strategia/01-jezyk-biznesu-i-tradeoffy.md"
---

# 2. Zarządzanie „w bok”: Produkt, Sprzedaż, Operacje, Bezpieczeństwo

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [1. Tłumaczenie technologii na biznes i mówienie „nie”](01-jezyk-biznesu-i-tradeoffy.md)
- **Cele nauki:**
  1. Ułożyć relację **EM ↔ Product Manager** z jasnym podziałem odpowiedzialności bez wchodzenia sobie w kompetencje.
  2. Układać współpracę ze Sprzedażą (obietnice kontraktowe), Operacjami/Wsparciem oraz Bezpieczeństwem/Działem Prawnym.
  3. Rozwiązywać typowe konflikty międzydziałowe zanim działy przestaną ze sobą rozmawiać.

---

Programiści narzekają, że „Sprzedaż znowu sprzedała funkcję, która nie istnieje”, Product Manager denerwuje się, że „EM wciąż kręci nosem na terminy”, a Dział Bezpieczeństwa zgłasza się dzień przed wdrożeniem z 40-punktowym audytem blokującym release.

We wszystkich trzech przypadkach ktoś dowiedział się o czymś za późno. Zarządzanie „w bok” (*peer relationships*) to **ustalenie z innymi działami, kto o czym decyduje i kiedy się o tym informujecie**. Nie masz nad nimi władzy, więc zasady muszą być korzystne także dla nich.

To ostatnie łatwo przeoczyć. Każdy z tych działów ma własny cel, z którego jest rozliczany: sprzedaż z podpisanych umów, wsparcie z obsłużonych zgłoszeń, bezpieczeństwo z braku incydentów. Prośba „informujcie nas wcześniej” zadziała, jeśli pokażesz, co wcześniejsza informacja da im samym.

Jeśli tych ustaleń brakuje, skutki spadają na programistów: dostają sprzeczne priorytety, terminy obiecane bez ich wiedzy i wymagania, które pojawiają się w ostatnim tygodniu. Moduł zaczyna od relacji z Product Managerem, potem przechodzi do obietnic sprzedażowych i współpracy ze wsparciem, bezpieczeństwem oraz działem prawnym.

## 1. Najważniejsze partnerstwo w firmie: EM ↔ Product Manager

**Product Manager (PM)** odpowiada za to, jaki problem klientów zespół rozwiązuje i w jakiej kolejności. EM i PM wspólnie prowadzą zespół produktowy (często z Tech Leadem i projektantem). Jeśli nie są zgodni, zespół dostaje sprzeczne polecenia.

```mermaid
flowchart LR
    PM["Product Manager<br/>Własność: CO i DLACZEGO<br/>• wizja i priorytety roadmapy<br/>• potrzeby klientów i rynek<br/>• miara sukcesu biznesowego"]
    EM["Engineering Manager<br/>Własność: KTO, JAK i JAK NIEZAWODNIE<br/>• ludzie, rekrutacja, rozwój<br/>• proces, capacity, dług techniczny<br/>• architektura, jakość, SLA"]
    JOINT["Wspólny obszar (decyzje razem)<br/>• plan kwartalny i kompromisy zakresu<br/>• dzielenie epików na MVP<br/>• komunikacja ryzyk do zarządu"]
    PM <--> JOINT <--> EM
```

**Roadmapa** to plan, co i mniej więcej kiedy powstanie. ***Capacity*** to czas, który zespół ma realnie do dyspozycji, a **epik** to duży temat rozbijany na mniejsze zadania.

### Cztery zasady zdrowej relacji z PM-em
1. **Cotygodniowe 1:1 EM ↔ PM (30 min):** zanim wejdziecie na planowanie z zespołem, uzgadniacie priorytety, ryzyka i tarcia między sobą. **Nie podważajcie wzajemnie swoich decyzji przy zespole ani przed zarządem** — różnice zdań wyjaśniacie między sobą. Nie oznacza to ukrywania ryzyka: jeśli się nie zgadzacie co do terminu, przedstawcie zarządowi oba stanowiska razem.
2. **Włączaj inżynierów wcześnie (problem, nie gotowe rozwiązanie):** zamiast pozwalać, by PM przynosił gotową specyfikację „zrób przycisk tu i tabelę tam”, umawiajcie się, że PM przynosi **problem klienta**, a Tech Lead z zespołem szukają najprostszego rozwiązania. Kto zna tylko polecenie, nie zaproponuje tańszej drogi do tego samego celu.
3. **Szanuj domenę PM-a, ale broń *capacity* i jakości:** PM decyduje, czy ważniejszy jest eksport CSV czy nowy raport; ty decydujesz, ile zespół może wziąć i ile czasu potrzeba na stabilność i dług techniczny.
4. **Wspólne „my” zamiast „wy i my”:** mów zespołowi *„Ustaliliśmy z [imię PM], że przesuwamy X”*, a nie *„PM znowu wymyślił bzdurę, ale musimy to zrobić”*.

W mniejszych firmach PM-a może nie być albo jego rolę pełni ktoś przy okazji. Obowiązki z lewej strony diagramu wtedy nie znikają. Ustal jawnie, kto je przejmuje, bo inaczej priorytety będzie wyznaczał ten, kto ostatnio napisał do programisty.

## 2. Obsługa obietnic sprzedażowych (*Sales*) — źle vs dobrze

Handlowiec rozmawia z dużym klientem i wraca z radosną wiadomością: *„Prawie podpisali. Obiecałem im tylko, że w cenie dostaną integrację z ich systemem SAP i raportowanie w czasie rzeczywistym w 6 tygodni”*.

### Źle (wojna po fakcie)
> **EM (na ogólnym mailu z prezesem w DW):** „Sprzedaż znowu obiecuje klientom rzeczy bez konsultacji z IT. To jest kompletnie nierealne, nie zrobimy tego w 6 tygodni.”

**Skutek:** Szef sprzedaży musi się bronić przed prezesem, a następna oferta powstanie w ten sam sposób.

### Dobrze (wczesny *presales check* + ratowanie sytuacji opcjami)
> **EM (bezpośrednio do szefa sprzedaży i PM-a):** „Super, że ten klient jest blisko podpisania. Zanim wyślecie ostateczny załącznik techniczny do umowy, przejrzyjmy wspólnie punkt o integracji SAP — realnie pełna integracja zajmuje 10–12 tygodni, więc wpisanie 6 tygodni grozi nam karami umownymi. Zaproponujmy klientowi w umowie dwuetapowe wdrożenie: w 6 tygodni działający import/eksport plików (start operacyjny), a w kolejnym kwartale automatyczne API. A żebyśmy w przyszłości nie tracili czasu na poprawianie ofert — ustalmy prostą zasadę: przy każdej niestandardowej funkcji w ofercie wrzucacie mi 15-minutowego *presales checka* przed wysłaniem wyceny. Odpowiadam w ciągu 24 godzin.”

***Presales check*** to krótka techniczna ocena obietnicy, zanim trafi ona do klienta.

**Dlaczego to działa?** **Sprzedaż dostaje szybką odpowiedź (*presales check* w 24 godziny)**, a firma nie podpisuje terminu, za który grożą kary. To działa tylko wtedy, gdy rzeczywiście odpowiadasz w terminie. Wyznacz zastępstwo na czas urlopu i zaznaczaj, że to wstępna ocena, a nie wycena. Raportowanie w czasie rzeczywistym z obietnicy handlowca też trzeba wyjaśnić, bo dla klienta może oznaczać „co sekundę” albo „jeszcze tego samego dnia”, a to zupełnie inne koszty.

## 3. Współpraca z Operacjami/Wsparciem oraz Bezpieczeństwem/Działem Prawnym

Z tymi działami kontakt jest rzadszy niż z produktem i sprzedażą, więc łatwo przypomnieć sobie o nich dopiero przy problemie. Każdy widzi coś, czego zespół programistyczny nie widzi, i każdy potrzebuje czego innego, żeby nie stać się przeszkodą tuż przed wydaniem.

| Dział partnerski | Ich problem / cel | Co może zrobić EM |
|------------------|----------------------|--------------------------------------|
| **Wsparcie / Operacje** | Dostają telefony od zdenerwowanych klientów po niespodziewanych zmianach; nie mają narzędzi do diagnozy. | Informuj ich **przed** większym wdrożeniem (krótki *changelog* językiem użytkownika, nie lista commitów); utrzymuj kanał `#triage` i dyżurnego; raz w miesiącu zapytaj szefa wsparcia o „Top 3 najczęstsze zgłoszenia klientów” i wrzuć je na listę usprawnień. |
| **Bezpieczeństwo / Dział Prawny (*Security & Legal*)** | Boją się, że dowiedzą się o nowej integracji lub danych osobowych dzień przed premierą i będą musieli zablokować wydanie. | Włączaj ich **na etapie RFC** (tydzień 1, nie tydzień 8). Gdy dostają 1-stronicowy opis przepływu danych z wyprzedzeniem, mogą wskazać wymagania, gdy zmiana projektu jest jeszcze tania. |

***Changelog*** to lista zmian, ***triage*** to wstępna ocena i rozdzielanie zgłoszeń, a **RFC** (*Request for Comments*) to krótki dokument z propozycją rozwiązania do skomentowania.

Wsparcie jest przy tym dobrym źródłem informacji o produkcie: słyszy od klientów o problemach, których nie pokazują żadne metryki. Z działem prawnym i bezpieczeństwa opłaca się też ustalić, które zmiany w ogóle wymagają ich przeglądu (np. nowe dane osobowe, nowy dostawca, zmiana uprawnień). Bez tej listy albo dostaną wszystko i utoną, albo nie dostaną nic.

## Ćwiczenia

W obu sytuacjach druga strona chce czegoś sensownego. Zacznij od nazwania, czego.

### Dylemat 1: PM omija cię i zleca zadania bezpośrednio programistom
Nowy Product Manager w jednym z twoich zespołów codziennie pisze na priv do programistów Angulara i Go: *„Hej, dorzuć proszę jeszcze tę małą poprawkę, to zajmie 30 minut”*. Programiści robią to z grzeczności, a potem nie dowożą celu sprintu. Jak rozmawiasz z PM-em na waszym 1:1?

### Dylemat 2: Dział Bezpieczeństwa blokuje wdrożenie 2 dni przed premierą
Dwa dni przed premierą nowego modułu SIP dział bezpieczeństwa przesyła listę 12 uwag (w tym 2 krytyczne braki w uprawnieniach RBAC i 10 średnich/niskich rekomendacji) i żąda wstrzymania wydania do zamknięcia wszystkich 12 punktów. Co robisz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i skrypt rozmowy
Nie atakuj PM-a i nie zakazuj mu rozmawiać z programistami (bliska współpraca PM ↔ Dev jest zdrowa). Ustal **jasną granicę między rozmową o wymaganiach a zmianą priorytetów w toku**:
> *„Bardzo doceniam, jak blisko pracujesz z zespołem — to mega przyspiesza doprecyzowywanie szczegółów. Widzę jednak jedną rzecz, która rozbija nam cel sprintu: w tym tygodniu wpadło 5 drobnych próśb przez prywatne wiadomości, które razem zabrały zespołowi ponad 2 dni i opóźniły główny moduł rozliczeń. Ustalmy proszę prostą zasadę: dyskusje o szczegółach obecnych zadań — śmiało bezpośrednio z zespołem; natomiast każda **nowa** prośba spoza sprintu przechodzi przez tablicę i naszą wspólną decyzję o zamianie priorytetu (albo trafia do dyżurnego tygodnia). Dzięki temu dowieziemy cel sprintu na piątek. Pasuje?”*

Powiedz też programistom, że mogą odpowiedzieć „dodaj to na tablicę” i że masz ich po swojej stronie. Bez tego zasada ustalona między tobą a PM-em przegra z ludzką grzecznością.

#### Dylemat 2 — analiza i kroki
1. **Nie walcz o puszczenie błędów krytycznych:** 2 krytyczne luki RBAC naprawiacie przed wydaniem. Jeśli się nie da, przesuwacie premierę albo wydajecie moduł bez tej części.
2. **Negocjuj pozostałe 10 punktów średnich/niskich na bazie ryzyka:** spotykasz się na 20 minut z przedstawicielem bezpieczeństwa i PM-em. Proponujesz: *„2 krytyczne zamykamy przed wydaniem (do jutra 14:00) i dajemy wam do ponownej weryfikacji. Pozostałe 10 punktów średnich/niskich wpisujemy jako zobowiązanie w Jirze z terminem zamknięcia w ciągu 14 dni po wdrożeniu (w kolejnym sprincie) — czy przy tym planie możecie warunkowo zatwierdzić release?”*. Sprawdźcie przy tym, czy kilka „średnich” uwag razem nie daje poważnej luki.
3. **Zmiana systemowa (na przyszłość):** od kolejnego epiku zapraszasz osobę z bezpieczeństwa na 15-minutowy przegląd RFC na starcie prac, żeby uwagi pojawiały się na początku.

**RBAC** (*Role-Based Access Control*) to nadawanie uprawnień przez role, więc błąd w nim oznacza, że ktoś może zobaczyć lub zmienić więcej, niż powinien. Jeśli nie dojdziecie do porozumienia, ryzyka nie akceptujesz w pojedynkę. Robi to na piśmie osoba w firmie, która ma do tego mandat (ustal zawczasu, kto to jest), po wysłuchaniu obu stron.

</details>

### Zadanie w terenie
Wybierz jednego partnera „w bok” (PM, szef Wsparcia, Sprzedaży lub Bezpieczeństwa), z którym w ostatnim miesiącu było najwięcej tarć. Umów krótką 20-minutową kawę / call z jednym pytaniem: **„Co jest jedną rzeczą, którą mój dział mógłby robić wcześniej lub inaczej, żeby ułatwić wam pracę w najbliższym kwartale?”**.

## Ściągawka

| Relacja „w bok” | Zasada |
|-----------------|-----------------|
| **EM ↔ PM** | Cotygodniowe 1:1; PM = *co i dlaczego*, EM = *kto, jak i jak niezawodnie*; uzgodnione stanowisko na zewnątrz |
| **EM ↔ Sprzedaż** | Szybki *presales check* (24 h) przed obietnicą kontraktową + dostawa w dwóch etapach |
| **EM ↔ Wsparcie / Ops** | Wczesny *changelog* językiem użytkownika + kanał `#triage` + wspólna lista Top 3 zgłoszeń klientów |
| **EM ↔ Security / Legal** | Włączaj na etapie RFC (tydzień 1), nie dwa dni przed wdrożeniem |

## Podsumowanie

1. **EM i PM** powinni rozmawiać co tydzień i uzgadniać decyzje, zanim usłyszy je zespół.
2. Z innymi działami (Sprzedaż, Wsparcie, Bezpieczeństwo) pomaga **wczesne włączanie i ustalony sposób kontaktu**.
3. Kolejny moduł dotyczy relacji „w górę”: raportowania do zarządu i wniosków o etaty.

<!-- nawigacja -->

---

**Poprzedni moduł:** [1. Tłumaczenie technologii na biznes i mówienie „nie”](01-jezyk-biznesu-i-tradeoffy.md) · **Następny moduł:** [3. Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem](03-zarzadzanie-w-gore-i-raportowanie.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
