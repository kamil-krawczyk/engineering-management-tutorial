---
id: "05"
title: "Konflikty w zespole i trudne rozmowy"
difficulty: "intermediate"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/03-feedback-i-docenianie.md"
  - "01-ludzie/04-delegowanie-bez-mikrozarzadzania.md"
---

# 5. Konflikty w zespole i trudne rozmowy

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](03-feedback-i-docenianie.md), [4. Delegowanie odpowiedzialności](04-delegowanie-bez-mikrozarzadzania.md)
- **Cele nauki:**
  1. Odróżnić zdrowy konflikt merytoryczny od destrukcyjnego konfliktu personalnego.
  2. Moderować spory techniczne między silnymi seniorami i zamykać je zasadą *Disagree and Commit*.
  3. Rozpoznawać dwa trudne zjawiska i na nie reagować: „toksycznego geniusza” (*brilliant jerk*) oraz bierny opór.

---

W zespole backendu Go od tygodnia trwa spór pod jednym PR-em. Dwóch seniorów — Marek i Adam — zostawiło pod nim już 47 komentarzy o to, czy nowy moduł rozliczeń SIP powinien być osobnym mikroserwisem (samodzielnie wdrażaną usługą), czy modułem w istniejącym monolicie (jednej wspólnej aplikacji). Zaczęło się od argumentów o skalowaniu, ale przy 30. komentarzu pojawiły się złośliwości: *„Gdybyś przeczytał dokumentację, wiedziałbyś…”* oraz *„Jak zwykle komplikujesz proste rzeczy”*. Sprint stoi, młodsze osoby wolą się nie odzywać, a ty masz ochotę poczekać, aż sami się dogadają.

Czekanie rzadko pomaga w tej fazie. Im dłużej trwa wymiana, tym więcej każdy z nich straciłby, przyznając rację drugiemu na oczach całego zespołu. Celem nie jest jednak uciszenie sporu. **Zespół, w którym nikt nigdy się nie sprzeciwia, może po prostu bać się mówić.** Twoje zadanie to utrzymać rozmowę przy meritum i przerwać ją, gdy przechodzi na osoby.

Trudność polega na tym, że spór o rozwiązanie techniczne i spór między ludźmi wyglądają na początku tak samo, a wymagają czegoś innego. Moduł pokazuje, jak je rozróżnić, jak doprowadzić dyskusję seniorów do decyzji, co zrobić z osobą, która dowozi świetne wyniki kosztem innych, i jak rozpoznać sprzeciw, którego nikt nie wypowiada głośno.

## 1. Konflikt merytoryczny (zdrowy) vs personalny (destrukcyjny)

Badacze zespołów, m.in. Karen Jehn, rozróżniają spór o **zadanie** (co i jak zrobić) oraz spór o **relacje** (kto jest jaki i kto ma większe prawo głosu). Pierwszy potrafi poprawić decyzję, bo wyciąga na wierzch ryzyka, których jedna osoba nie widzi. Drugi niemal zawsze szkodzi.

| Cecha | Konflikt merytoryczny (pomaga) | Konflikt personalny (szkodzi) |
|-------|----------------------------------------|-------------------------------------|
| Przedmiot sporu | Opcje, dane, kompromisy (czas, koszt, ryzyko, wydajność) | Ego, status, „kto ma rację”, intencje drugiej osoby |
| Język | „W opcji A martwi mnie ryzyko blokad w PostgreSQL przy szczycie” | „Ty zawsze forsujesz przekombinowane rozwiązania” |
| Efekt dla zespołu | Lepsza decyzja, świadome kompromisy, wspólne uczenie się | Paraliż, wycofanie młodszych osób, podział na obozy |
| Rola EM | Zachęcać do zadawania trudnych pytań, pilnować ram czasowych | Natychmiast przerwać eskalację i przenieść rozmowę na fakty |

Granica między nimi nie jest ostra i z tego bierze się niebezpieczeństwo. Spór techniczny, który trwa zbyt długo, łatwo zmienia się w osobisty, i tak właśnie stało się pod tym PR-em. Metaanalizy badań pokazują zresztą, że również spory o zadanie nie zawsze pomagają wynikom zespołu. Nie chodzi więc o to, żeby podsycać dyskusję, tylko żeby sprzeciw był możliwy, miał określoną formę i kończył się decyzją. Sygnały, że spór właśnie zmienia charakter: słowa „zawsze”, „nigdy” i „jak zwykle”, pytania o to, czy ktoś coś czytał, oraz odpowiedzi, które nie odnoszą się już do argumentu, tylko do jego autora.

## 2. Jak moderować spór techniczny między seniorami

Gdy po 5–6 wymianach na Slacku lub w PR stanowiska się nie zbliżają, **przenieś rozmowę na krótkie spotkanie (20–30 minut)**. W tekście neutralne zdanie łatwo odczytać jako złośliwe, bo nie słychać tonu, a każdy ma czas dopracować ripostę. Na żywo można dopytać („co masz na myśli?”) zamiast odpowiadać na to, co się tylko wydaje, że druga strona napisała.

Spotkanie ma cztery kroki, a ich kolejność jest ważna.

**1. Wspólny cel i kryteria, zanim zaczniecie mówić o rozwiązaniach.** *„Zanim porównamy opcję A i B, ustalmy, co jest najważniejsze w tym kwartale: czas wdrożenia (3 tygodnie), łatwość utrzymania przez 4-osobowy zespół i brak przestoju”*. Bez tego Marek ocenia opcje pod kątem skalowania, Adam pod kątem prostoty, i obaj mają rację w swojej skali. Po ustaleniu kryteriów spór często sam się zawęża.

**2. Najmocniejsza wersja cudzego argumentu (*steel-manning*).** Poproś każdego seniora, by w dwóch zdaniach przedstawił **najmocniejszy argument drugiej strony**, tak żeby autor się pod nim podpisał. Często okazuje się, że spór dotyczy innego założenia (np. jak szybko będzie rósł ruch), a nie samego rozwiązania. O założeniu można rozmawiać na danych albo umówić się, że się je sprawdzi.

**3. Kompromisy i odwracalność decyzji.** Zapiszcie obok siebie, co każda opcja daje i ile kosztuje. Potem zapytaj, czy to decyzja trudna do cofnięcia (jak wybór formatu danych, który trafi do klientów), czy taka, którą da się zmienić za kwartał. Przy odwracalnej nie warto szukać ideału. Jeśli spór dotyczy architektury, zamknijcie go krótkim dokumentem ADR (*Architecture Decision Record*) — zob. [moduł 11 części 3 System Design (ADR i RFC)](../../system-design-tutorial/03-architektura/11-adr-rfc.md).

**4. Zasada *Disagree and Commit*** (nie zgadzam się, ale wykonuję). Jeśli po 30 minutach nadal nie ma konsensusu, jasno wskazujesz decydenta (np. Tech Leada lub siebie), zapisujecie decyzję i warunki, przy których do niej wrócicie (*„Zaczynamy w modularnym monolicie; jeśli opóźnienia tego modułu wpłyną na główny proces SIP lub zespół urośnie powyżej 8 osób, wracamy do wydzielenia”*). Od tej chwili **wszyscy** realizują wybraną opcję. Warunek powrotu pozwala przegranej stronie zgodzić się bez udawania, że zmieniła zdanie. Zasada działa tylko wtedy, gdy wcześniej każdy mógł powiedzieć, co myśli; użyta zamiast rozmowy zamyka usta.

Jeśli spór wraca po miesiącu mimo zapisanej decyzji i żaden z warunków nie został spełniony, rozmowa nie jest już o architekturze. Porozmawiaj z tą osobą na 1:1 o tym, co ją w tej decyzji uwiera.

## 3. Syndrom „toksycznego geniusza” (*brilliant jerk*)

To osoba o bardzo dobrych wynikach technicznych — zna cały system SIP, najszybciej naprawia awarie — ale jednocześnie poniża kolegów w *code review*, lekceważy ustalenia procesowe i sprawia, że nowi inżynierowie odchodzą po pół roku. Trudność polega na tym, że jej wkład widać w każdym sprincie, a szkody rozkładają się po trochu na wiele osób.

> **Pułapka:** „Nie możemy go stracić, bo tylko on zna ten krytyczny moduł.” Koszt takiej osoby widać gorzej niż jej wyniki: mniej pytań, gorsze *code review*, odejścia. Michael Housman i Dylan Minor w badaniu *Toxic Workers*, obejmującym ponad 50 tys. pracowników z 11 firm, oszacowali, że uniknięcie jednej toksycznej osoby daje firmie ponad dwa razy więcej niż zatrudnienie kogoś z najlepszego 1%. Trzeba znać ograniczenia: byli to pracownicy godzinowi na stanowiskach obsługowych, a nie inżynierowie, a za toksycznych uznano tylko skrajne przypadki, zakończone zwolnieniem. Kierunek wniosku jest użyteczny, konkretnej liczby nie przenoś na swój zespół.

### Jak reagować — źle vs dobrze

#### Źle (usprawiedliwianie i chowanie głowy w piasek)
> **EM (do zespołu):** „Wiecie, jaki jest Marek — ma ciężki charakter, ale ma świetną głowę, po prostu nie bierzcie jego komentarzy do siebie.”

**Skutek:** zespół widzi, że zasady nie dotyczą wszystkich, a przystosować mają się poniżani. Kto ma wybór, zacznie szukać innej pracy.

#### Dobrze (twarda granica w rozmowie 1:1 + równoległe obniżenie *bus factora*)
> **EM (1:1 z Markiem):** „Marek, bardzo cenię twoją wiedzę o systemie SIP i to, jak szybko diagnozujesz awarie. Jednocześnie muszę powiedzieć ci coś bardzo wprost: w ostatnich dwóch tygodniach w trzech PR-ach użyłeś wobec kolegów sformułowań, które poniżają rozmówcę [konkretne cytaty SBI]. Taki sposób komunikacji jest w naszym dziale nieakceptowalny — niezależnie od poziomu technicznego. Oczekuję, że na poziomie Seniora nie tylko dostarczasz świetny kod, ale też podnosisz skuteczność całego zespołu. Jeśli ta forma komunikacji nie zmieni się w ciągu najbliższego miesiąca, nie będziemy mogli kontynuować współpracy na tym stanowisku. Jakiego wsparcia potrzebujesz ode mnie, żeby to przepracować?”

To nie jest pierwsza rozmowa na ten temat, lecz kolejna, po zwykłym feedbacku. Zdanie o zakończeniu współpracy uzgodnij wcześniej z HR i swoim przełożonym. Jeśli nie możesz go dotrzymać, nie wypowiadaj go.

To także sprawa prawna, nie tylko kultury zespołu. Pracodawca ma w Kodeksie pracy obowiązek przeciwdziałać mobbingowi, a od 5 listopada 2026 obowiązuje nowa definicja mobbingu (uporczywe nękanie pracownika) i nowe obowiązki pracodawcy. Czy konkretne zachowanie spełnia tę definicję, nie rozstrzygaj w pojedynkę. O powtarzającym się poniżaniu powiadom HR.

Równolegle zacznij dokumentować ten moduł i włączać do pracy nad nim inne osoby, żeby decyzja nie zależała od tego, że tylko jedna z nich go zna. **Bus factor** to liczba osób, których nagłe zniknięcie zatrzymałoby pracę; tutaj wynosi jeden (więcej o jego audycie w [module 9 części Strategy](../03-strategia/09-ryzyko-bus-factor-i-kultura.md)).

## 4. Bierny opór — kiedy wszyscy kiwają głową, ale nic się nie zmienia

Czasem w zespole nie ma krzyku ani kłótni, ale na spotkaniu wszyscy mówią „tak, dobry pomysł”, po czym przez trzy tygodnie nikt nie wdraża ustalenia (np. pisania testów integracyjnych albo nowego szablonu PR), a na prywatnych kanałach krążą złośliwe komentarze. To spór, który nie odbył się tam, gdzie mógł coś zmienić.

Typowe powody są cztery i każdy wymaga czegoś innego:

1. **Nie wierzą, że sprzeciw jest bezpieczny** (boją się wyjść na marudę). Pomaga to, jak reagujesz na pierwszą osobę, która się sprzeciwi.
2. **Nie rozumieją, po co jest zmiana.** Nie widać, jaki problem rozwiązuje, więc wygląda na biurokrację.
3. **Czują, że decyzja została narzucona bez ich głosu.** Pomaga oddanie im wpływu na kształt rozwiązania, choćby na szczegóły.
4. **Zgadzają się, ale nie mają czasu.** To nie jest opór, tylko brak miejsca w sprincie. Żadna rozmowa o postawach tu nie pomoże; trzeba coś z planu zdjąć.

Nie zgaduj, który to powód. Zapytaj o zastrzeżenia, bez oskarżeń:

> *„Na planowaniu wszyscy zgodziliśmy się na nowy format checklisty PR, ale w ostatnich 10 PR-ach nikt jej nie użył. Zamiast udawać, że proces działa, powiedzcie mi szczerze: czy ta checklista jest źle zaprojektowana i marnuje czas, czy nie widzimy sensu, po co ją wprowadziliśmy? Wolę dziś usłyszeć twarde 'to nie ma sensu', niż żebyśmy mieli martwą zasadę”.*

Licz się z tym, że usłyszysz, że zasada jest zła i trzeba ją wycofać. Jeśli pytasz, a odpowiedź może być tylko jedna, następnym razem znów usłyszysz „tak”.

## Ćwiczenia

W obu dylematach napisz pierwsze zdanie, które wypowiesz. W konflikcie to ono najczęściej decyduje, czy napięcie spadnie, czy wzrośnie.

### Dylemat 1: Wojna pod PR-em tuż przed wydaniem
Dwóch seniorów (backend Go i frontend Angular) kłóci się na kanale publicznym zespołu o kontrakt JSON nowego endpointu (czyli o to, jakie pola i w jakim kształcie zwróci API). Zostały 3 dni do końca sprintu. Frontendowiec pisze: *„Zawsze projektujesz API tylko pod wygodę bazy, a my potem musimy robić cyrk w Angularze”*. Backendowiec odpisuje: *„A wy nigdy nie umiecie sprecyzować, jakich pól potrzebujecie, zanim napiszę kod”*. Jak przerywasz tę eskalację i zamykasz spór?

### Dylemat 2: Trudna rozmowa o wycofaniu się z decyzji
Na retrospektywie (spotkaniu, na którym zespół omawia, jak mu się pracuje) zespół zdecydował, że wprowadza cotygodniową rotację dyżuru *supportowego*. Jeden z seniorów (Krzysiek) nie odezwał się ani słowem na retro, ale dzień później na 1:1 mówi ci chłodno: *„To jest bez sensu, ja nie jestem od odbierania zgłoszeń od klientów, zatrudniłem się do pisania architektury w Go”*. Jak prowadzisz tę rozmowę?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i kroki
1. **Przerwanie na kanale (krótko, bez wskazywania winnego):** *„Stop — kończymy wątek na czacie, bo robi się personalny. Spotkajmy się na 15 minut na callu o 11:30 we trójkę, przynosimy konkretny przykład payloadu i zamykamy kontrakt przed południem”*.
2. **Na spotkaniu:** zaczynasz od wspólnego celu (*„Musimy dostarczyć działający widok w piątek i uniknąć podwójnego mapowania”*). Prosisz o porównanie 2 konkretnych JSON-ów (co kosztuje ile czasu po stronie Go i Angulara). Jeśli brak zgody po 10 minutach — rozstrzygasz (albo wskazujesz Tech Leada) i zapisujecie kontrakt w tickecie.
3. **Po spotkaniu (osobno, krótki SBI dla obu):** zwracasz uwagę, że po takich komentarzach na kanale zespołu inni rzadziej zabierają głos.

Obie zaczepki wskazują na brak procesu: nikt nie ustala kontraktu przed rozpoczęciem pracy. Gdy emocje opadną, zaproponuj, żeby nowe endpointy zaczynały się od uzgodnionego przykładu odpowiedzi.

#### Dylemat 2 — analiza i skrypt rozmowy
- **Błąd:** wycofanie się z decyzji zespołu tylko dlatego, że senior postawił ultimatum (albo agresywne „masz to robić, bo ja tak mówię”).
- **Dobre podejście (wyjaśnienie „dlaczego” + wysłuchanie obawy + utrzymanie granicy):**
  1. Dziękujesz, że o tym mówi (i zwracasz uwagę, że następnym razem potrzebujesz tego głosu **na retro**, przed decyzją).
  2. Wyjaśniasz cel biznesowy i sprawiedliwość: *„Rotacja dyżuru chroni 80% zespołu przed wrzutkami, żeby właśnie można było spokojnie projektować architekturę. Jeśli wyłączymy z niej seniorów, cały ciężar spadnie na młodsze osoby, które nie znają jeszcze systemu — i to seniorzy będą i tak wyrywani co godzinę z pytaniami”*.
  3. Sprawdzasz, z czego wynika sprzeciw (może obawia się, że zgłoszenia są słabo filtrowane przez 1. linię wsparcia?) — jeśli tak, umawiacie się, że Krzysiek pomoże ustawić lepsze kryteria przyjmowania zgłoszeń, ale sama rotacja zostaje (*Disagree and Commit*). Sprawdź przy tym zakres obowiązków w umowie: jeśli dyżur obejmuje czas po pracy, zasady i wynagrodzenie trzeba ustalić z HR.

</details>

### Zadanie w terenie
Pomyśl o jednym „cichym” tarciu w twoim dziale, o którym od tygodni nikt nie mówi (np. martwy proces, powtarzający się spór między dwoma osobami albo między zespołami). Przygotuj 3-zdaniowe otwarcie rozmowy oparte na faktach (bez oskarżeń) i przeprowadź ją w ciągu najbliższego tygodnia.

## Ściągawka

| Sytuacja | Właściwa reakcja EM |
|----------|---------------------|
| Długa kłótnia w tekście (PR / Slack) | Przerwij tekst, przenieś na 15–30 min rozmowy na żywo, sprowadź do kryteriów i opcji |
| Pat między dwoma seniorami | *Steel-manning* → sprawdzenie odwracalności → decyzja + *Disagree and Commit* |
| „Toksyczny geniusz” | Jasna granica zachowania (SBI + konsekwencje) + planowe obniżanie *bus factora* |
| Bierny opór („tak, tak” bez wdrożenia) | Nazwij rozbieżność bez oskarżeń i zapytaj o zastrzeżenia |

## Podsumowanie

1. Spór **o pomysły i architekturę** jest potrzebny; przerywaj go, gdy zaczyna dotyczyć osób.
2. Tolerowanie „toksycznego geniusza” ze strachu przed utratą jego wiedzy grozi odejściem pozostałych.
3. Bierny opór maleje, gdy zakwestionowanie pomysłu na spotkaniu nie ma złych skutków dla osoby, która to robi.
4. A co zrobić, gdy mimo dobrego feedbacku i rozmów problemem nie jest konflikt, lecz powtarzające się słabe wyniki konkretnej osoby? O tym jest kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [4. Delegowanie odpowiedzialności, nie tylko zadań](04-delegowanie-bez-mikrozarzadzania.md) · **Następny moduł:** [6. Słabe wyniki (*underperformance*), PIP i rozstania](06-underperformance-pip-rozstania.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
