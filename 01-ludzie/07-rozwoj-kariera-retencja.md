---
id: "07"
title: "Rozwój, ścieżki kariery, wynagrodzenia i wypalenie"
difficulty: "intermediate"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/02-spotkania-1-na-1.md"
  - "01-ludzie/03-feedback-i-docenianie.md"
---

# 7. Rozwój, ścieżki kariery, wynagrodzenia i wypalenie

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [2. Spotkania 1:1](02-spotkania-1-na-1.md), [3. Dawanie i przyjmowanie feedbacku](03-feedback-i-docenianie.md)
- **Cele nauki:**
  1. Budować przejrzystą ścieżkę rozwoju z rozdzieleniem toru eksperckiego (**IC**) od toru liderskiego (**EM**).
  2. Przygotowywać rzeczowe oceny okresowe i rozmowy o podwyżkach (w tym uczciwie komunikować „nie” lub „jeszcze nie”).
  3. Rozpoznawać wczesne sygnały wypalenia zawodowego i reagować, zanim ludzie zaczną odchodzić.

---

Ania, mid developerka z twojego zespołu (Angular + podstawy Go), przychodzi na 1:1 i mówi: *„Jestem w firmie już dwa i pół roku, dowożę wszystko na czas — chciałabym awansować na Seniora i dostać podwyżkę o 20%”*. Jeśli nie masz w dziale jasnej matrycy oczekiwań, zostają dwie złe odpowiedzi: wymijające *„zobaczę, co da się zrobić z zarządem”* albo subiektywne *„jeszcze nie czuję, że jesteś seniorem”*. Po żadnej z nich Ania nie wie, co ma zrobić, więc zaczyna przeglądać oferty.

**Retencja**, czyli zatrzymywanie ludzi w firmie, to w dużej mierze takie właśnie rozmowy. Pieniądze bywają głównym powodem odejścia, ale często nie jedynym. Na pozostałe masz większy wpływ: **brak perspektywy rozwoju, niejasne oceny i długotrwałe przeciążenie**.

Dla kierownika to praca z dużym opóźnieniem: skutki zaniedbania widać dopiero po wypowiedzeniu, kiedy rozmowa niewiele już zmienia. Odejście to miesiące rekrutacji i wdrażania, a razem z człowiekiem wychodzi z firmy wiedza, której nie ma w dokumentacji. Moduł obejmuje ścieżki rozwoju i matrycę oczekiwań, oceny okresowe i rozmowy o pieniądzach, a na końcu sygnały wypalenia i to, co przy nim realnie pomaga.

## 1. Dwie równorzędne ścieżki kariery: IC (*Individual Contributor*) vs EM

**IC**, *Individual Contributor*, to specjalista, który wpływa na wyniki przede wszystkim własną pracą i wiedzą, a nie zarządzaniem ludźmi. Jeśli jedyną drogą do wyższej pensji jest zostanie kierownikiem, na to stanowisko trafiają też osoby, które wolałyby projektować systemy. Firma traci wtedy dobrego specjalistę, a zespół dostaje kierownika, który nie lubi tej pracy.

Dwie ścieżki rozwiązują to tylko wtedy, gdy są naprawdę równorzędne: porównywalne widełki płacowe, porównywalny wpływ na decyzje i ludzie, którzy na tych stanowiskach faktycznie pracują. Sama rubryka „Staff Engineer” w tabeli, na którą nikt nigdy nie awansował, niczego nie zmienia.

**Matryca kompetencji** to spisane oczekiwania dla każdego poziomu. W dziale rozdziela ona tory na poziomie Senior+:

| Poziom | Zakres wpływu | Ścieżka ekspercka (IC) | Ścieżka zarządcza (EM) |
|--------|---------------|------------------------|------------------------|
| **Junior** | Własne, dobrze opisane zadania | Uczy się stosu (Go/Angular/SQL), dowozi ze wsparciem, pyta i uczy się z *code review*. | — |
| **Mid** | Własne zadania i małe funkcje od początku do końca | Samodzielnie implementuje, testuje, wdraża, bierze udział w dyżurach i *code review*. | — |
| **Senior** | Cały zespół i złożone moduły | Projektuje rozwiązania (RFC/ADR), obniża ryzyko techniczne, mentoruje młodszych, rozmawia z PM-em o *trade-offach*. | — |
| **Staff / Principal** *(IC)* lub **EM** *(Management)* | Wiele zespołów / cały dział | Architektura całego działu (np. SIP), *golden paths*, kluczowe decyzje techniczne. | Ludzie, rekrutacja, rozwój, dostarczanie, budżet i organizacja działu. |

***Golden paths*** to zalecane, dobrze przygotowane sposoby rozwiązywania powtarzalnych problemów (np. szablon nowej usługi), omawiane w [części o strategii](../03-strategia/06-strategia-techniczna-i-golden-paths.md). ***Trade-off*** to kompromis, w którym zyskujesz coś kosztem czegoś innego.

Między poziomami rośnie przede wszystkim nie trudność kodu, tylko **zakres**: ile osób i jak długo odczuwa skutki twoich decyzji. Dlatego ktoś, kto pisze świetny, skomplikowany kod wyłącznie we własnym zakresie, nie jest jeszcze Seniorem w rozumieniu tej tabeli. Matryca nie zastąpi oceny, bo zdania typu „obniża ryzyko techniczne” trzeba interpretować. Daje jednak wspólny język i pozwala pytać: „pokaż przykład”.

> **Zasada awansu:** staż pracy nie jest kryterium awansu. Na kolejny poziom awansujesz osobę, która **już przez 1–2 kwartały konsekwentnie działa z wpływem na poziomie kolejnego szczebla** (nie jako obietnica „na kredyt”, ale z planem, jak dać jej takie zadania). Wadą tej zasady jest to, że ktoś przez pewien czas pracuje powyżej swojej pensji. Dlatego ustal z góry, ile to potrwa, i dotrzymaj terminu.

Z zasady wynika twój obowiązek: jeśli Ania ma pokazać wpływ Seniora, musi dostać zadanie, na którym da się go pokazać. Jeśli wszystkie projekty prowadzone od początku do końca trafiają do tych samych dwóch osób, reszta nigdy nie spełni kryterium, nie ze swojej winy.

## 2. Oceny okresowe i rozmowy o podwyżkach — źle vs dobrze

Dobra ocena okresowa nie zawiera **nowych zarzutów**. Jest podsumowaniem tego, o czym rozmawialiście na 1:1, połączonym z planem na kolejne 6 miesięcy. Jeśli pracownik dowiaduje się na niej czegoś zaskakującego, zawiódł rytm feedbacku w ciągu półrocza.

Zbieraj na bieżąco konkretne przykłady osiągnięć każdej osoby (tzw. *brag doc*, dosłownie „dokument chwalenia się”; zachęć zespół, by każdy prowadził też własny). Bez notatek działa **efekt świeżości** (*recency bias*): oceniasz pół roku na podstawie ostatnich dwóch tygodni, więc udany marzec przegrywa ze słabszym czerwcem. Notatki pomagają też osobom, które pracują cicho i nie opowiadają o tym, co zrobiły.

W sprawach płacowych coraz więcej reguluje prawo. Od 24 grudnia 2025 kandydat do pracy musi dostać informację o wynagrodzeniu lub jego przedziale (zob. [moduł o rekrutacji](08-rekrutacja-od-a-do-z.md)). Unijna dyrektywa 2023/970 o przejrzystości płac, z terminem wdrożenia 7 czerwca 2026, przewiduje także prawa dla już zatrudnionych, m.in. do informacji o kryteriach ustalania i podnoszenia wynagrodzeń. Stan polskich przepisów w tej części sprawdź z HR. Matryca z jasnymi kryteriami przyda się w obu przypadkach.

### Jak spisać ocenę okresową

Ocena zostaje w dokumentach dłużej niż rozmowa. Sięga po nią kolejny przełożony, komisja płacowa i sama oceniana osoba za pół roku. Pisz więc tak, żeby ktoś, kto nie zna projektu, zrozumiał, co się wydarzyło i z czego wynika wniosek. Ta sama zasada co przy [modelu SBI](03-feedback-i-docenianie.md): sytuacja, zachowanie, skutek.

| Źle (opinia) | Dobrze (fakt i skutek) |
|--------------|------------------------|
| „Ania jest bardzo zaangażowana.” | „W marcu Ania z własnej inicjatywy dodała testy kontraktowe do eksportu; od tego czasu nie było błędu zgodności z frontendem.” |
| „Musi popracować nad komunikacją.” | „Dwa razy (sprinty 7 i 9) o opóźnieniu dowiedzieliśmy się w dniu terminu. Oczekuję sygnału, gdy tylko termin staje się zagrożony.” |
| „Dobry poziom techniczny.” | „Samodzielnie dostarcza funkcje w Angularze na poziomie Seniora; w Go potrzebuje jeszcze przeglądu podejścia przed implementacją.” |

Dobra ocena ma stały układ: czego oczekuje poziom stanowiska, co zostało dowiezione, mocne strony z przykładami, najwyżej 2–3 obszary rozwoju, jedno zdanie podsumowania względem poziomu, plan na kolejne pół roku i miejsce na komentarz osoby ocenianej. Decyzję o pieniądzach trzymaj osobno albo na końcu: kiedy kwota stoi na początku, reszty nikt nie czyta uważnie. Cały wypełniony przykład znajdziesz w [szablonie oceny okresowej](szablony/ocena-okresowa.md).

Projekt oceny możesz zacząć od notatki samooceny: poproś tę osobę o wypisanie trzech rzeczy, z których jest zadowolona, i jednej, którą zrobiłaby inaczej. Zobaczysz, gdzie wasze obrazy się rozjeżdżają, zanim usiądziecie do rozmowy.

### Rozmowa o podwyżce, na którą nie masz obecnie budżetu lub brakuje spełnionych kryteriów

#### Źle (obietnice bez pokrycia lub zrzucanie winy na „górę”)
> **EM:** „Wiesz Aniu, ja uważam, że zasługujesz na Seniora, ale zarząd zamroził budżety, nic na to nie poradzę. Przypomnij się za pół roku, może coś się uda wywalczyć.”

**Skutek:** podważasz własny autorytet („nic ode mnie nie zależy”), nie dajesz pracownikowi jasnych kryteriów i nie mówisz, co może zrobić. Pierwsze zdanie jest przy tym szczególnie szkodliwe: Ania słyszy, że spełnia wymagania, a firma jej nie docenia. To najkrótsza droga na rynek.

#### Dobrze (przejrzyste kryteria + konkretna mapa drogowa)
> **EM:** „Aniu, cenię to, że mówisz wprost o swoich ambicjach — spójrzmy wspólnie na naszą matrycę poziomu Seniora. W obszarze samodzielności w Angularze i jakości testów już pracujesz na poziomie Seniora. Dwa obszary, których potrzebujemy do pełnego awansu, to: (1) samodzielne poprowadzenie projektu od RFC do wdrożenia we współpracy z backendem i PM-em oraz (2) aktywny mentoring młodszych osób w *code review*. Na najbliższy kwartał mogę dać ci prowadzenie modułu raportów SIP, żebyś mogła to pokazać w praktyce. Umówmy przegląd postępów za 3 miesiące — jeśli oba obszary będą dowiezione, składam formalny wniosek o awans i wyrównanie do widełek Seniora w kolejnym oknie przeglądowym (w październiku). Decyzję podejmuje zarząd, więc nie mogę jej obiecać, ale powiem ci od razu, jeśli budżet będzie przeszkodą. Czy taki plan ma dla ciebie sens?”

**Dlaczego to działa?** Ania widzi, co już jest na poziomie, czego brakuje, na jakim zadaniu to pokazać i kiedy nastąpi weryfikacja. Wie też, co jest pewne (wniosek), a co nie (decyzja zarządu). „Widełki” to przedział płacowy przypisany do poziomu. Zauważ, że kierownik nie odnosi się do 20%: najpierw ustala, co z awansem, a kwota wynika z widełek. Ania ma prawo uznać, że to za mało, i tę rozmowę też trzeba umieć przyjąć.

## 3. Wczesne sygnały wypalenia i „ciche odchodzenie”

**Wypalenie zawodowe** to stan wywołany długotrwałym, nieopanowanym stresem w pracy. Klasyfikacja WHO (ICD-11) opisuje je trzema wymiarami: wyczerpaniem, narastającym dystansem lub cynizmem wobec pracy oraz poczuciem mniejszej skuteczności. „Ciche odchodzenie” (*quiet quitting*) to sytuacja, w której ktoś jeszcze jest w zespole, ale w myślach już odszedł: robi dokładnie tyle, ile musi.

Wypalenie narasta miesiącami. Łatwo je przeoczyć u **osób najbardziej zaangażowanych**, które zawsze mówią „tak” i ratują produkcję w weekend, bo ich wyniki długo pozostają dobre. Rozpoznanie należy do lekarza lub psychologa. Ty możesz zauważyć zmianę, zapytać i zmniejszyć obciążenie.

### Sygnały ostrzegawcze (wczesne wykrywanie)
- **Cynizm i wycofanie:** osoba, która kiedyś zgłaszała usprawnienia na retro, milczy i robi minimum („wszystko mi jedno”).
- **Spadek jakości u kogoś, kto pracował solidnie:** proste błędy w kodzie, drażliwość w *code review*, kłopoty z koncentracją.
- **Stała praca po godzinach:** commity o 22:00 i odpowiedzi na czacie na urlopie.
- **Coraz częstsza nieobecność na spotkaniach** i odkładanie rozmów, które wcześniej nie sprawiały kłopotu.

Każdy z tych sygnałów może mieć inną przyczynę (ktoś pracuje wieczorami, bo tak mu wygodnie ułożyć dzień). Traktuj je jako powód do pytania na 1:1, a nie do wniosków. Liczy się zmiana względem tego, jak ta osoba zwykle pracuje. Nie śledź też urlopów ani godzin commitów poszczególnych osób.

### Co realnie pomaga (a co NIE pomaga)

Nie pomaga jednorazowa pizza ani rada *„weź sobie długi weekend”*, gdy po powrocie czeka ta sama liczba nieplanowanych zadań. Odpoczynek łagodzi objawy, ale jeśli przyczyna zostaje, wracają po kilku tygodniach. Pomaga:

1. **Usunięcie źródła przeciążenia:** ograniczenie **WIP** (*work in progress*, czyli liczby rzeczy rozpoczętych naraz), zdjęcie osoby z dyżurów na miesiąc, uporządkowanie nieplanowanych zadań (zob. [część 2: Delivery](../02-dostarczanie/02-praca-nieplanowana-i-priorytety.md)).
2. **Zmiana bodźca lub projektu:** przerzucenie inżyniera zmęczonego rocznym utrzymaniem starego modułu na inny problem, jeśli tego chce.
3. **Rozmowa i odpoczynek:** zachęcenie do 2-tygodniowego urlopu z **całkowitym** wyłączeniem powiadomień (i pilnowanie, żeby nikt z zespołu do niego nie pisał). Jeśli objawy nie mijają, zachęć do kontaktu z lekarzem lub psychologiem.

Pamiętaj o własnym przykładzie. Jeśli odpisujesz w sobotę i nie wyłączasz się na urlopie, zespół uzna to za oczekiwanie, cokolwiek powiesz. I uważaj na siebie: nowi kierownicy, którzy biorą na siebie wszystkie pożary, należą do tej samej grupy ryzyka.

## Ćwiczenia

Oba dylematy kuszą szybką odpowiedzią. Zacznij od pytań, które musisz zadać, zanim cokolwiek zaproponujesz.

### Dylemat 1: Kontroferta z rynku
Senior Go (Krzysiek), na którym opiera się duża część systemu, przychodzi na 1:1 i mówi: *„Dostałem ofertę z innej firmy za +25% więcej. Lubię nasz zespół, ale różnica jest spora. Czy firma może to wyrównać?”*. Wiesz, że budżet działu pozwala maksymalnie na +10% w tym roku, a poza tym Krzysiek ma już pensję w górnej części widełek. Co robisz?

### Dylemat 2: „Chcę zostać Tech Leadem, bo nie widzę innej drogi podwyżki”
Dobry Senior Backendowiec zgłasza chęć zostania kierownikiem zespołu. Z rozmów 1:1 wiesz jednak, że nie lubi spotkań z biznesem, irytują go konflikty w zespole i najbardziej kocha głęboką pracę nad optymalizacją PostgreSQL i Go. Jak prowadzisz tę rozmowę?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Błąd 1:** emocjonalna obietnica „załatwię ci +25%” bez zgody budżetowej albo wywalczenie podwyżki poza widełkami. Inni uznają, że o podwyżkę trzeba prosić z ofertą konkurencji w ręku.
- **Błąd 2:** obrażenie się („skoro trwają rozmowy z innymi, to droga wolna”).
- **Zalecane podejście:**
  1. Najpierw zapytaj o powody (*„Gdyby stawki były równe, co przemawia za zostaniem u nas, a co ciągnie cię do tamtej firmy?”* — za ofertą może stać też znudzenie albo frustracja procesem).
  2. Sprawdź uczciwie z przełożonym i HR, co jest możliwe w ramach widełek (np. +10% teraz, jeśli się w nich mieści, i jasna ścieżka do roli Staff Engineera z nowym zakresem i widełkami za 6 miesięcy).
  3. Jeśli oferta rynkowa jest poza możliwościami firmy — powiedz to jasno, podziękuj i zaplanujcie przekazanie wiedzy. Dobre rozstanie zostawia możliwość powrotu.

To, że duża część systemu opiera się na jednej osobie, jest osobnym problemem. Zajmij się nim niezależnie od tego, czy Krzysiek zostanie.

#### Dylemat 2 — analiza i skrypt rozmowy
Zamiast mówić „nie nadajesz się na kierownika”, pokaż, jak wygląda **dzień pracy** EM-a, a jak ścieżka Staff lub architekta:
> *„Zanim podejmiemy decyzję, sprawdźmy, co dokładnie cię w tej roli przyciąga — czy praca z ludźmi, rekrutacja, rozwiązywanie sporów i rozmowy o budżecie, czy większy wpływ na architekturę i wyższe widełki? Rola EM-a to głównie spotkania, ludzie i organizacja, a coraz mniej głębokiego kodu. Jeśli bardziej kręci cię wpływ na architekturę całego działu Go/PostgreSQL, możemy zbudować dla ciebie ścieżkę ekspercką (Staff / Architekt) z równoległymi widełkami — bez zmuszania cię do zarządzania ludźmi. A jeśli naprawdę chcesz spróbować liderskiej strony, zacznijmy od małego eksperymentu: poprowadź przez kwartał onboarding nowej osoby i zobacz, czy to daje ci energię, czy ją zabiera”*.

Ścieżkę ekspercką proponuj tylko wtedy, gdy w firmie naprawdę istnieje albo potrafisz ją wywalczyć. Eksperyment daje obu stronom dane zamiast przypuszczeń i pozwala się wycofać bez utraty twarzy.

</details>

### Zadanie w terenie
Wybierz dwie osoby ze swojego działu i sprawdź w notatkach z ostatnich 1:1, czy potrafisz jednym zdaniem odpowiedzieć na pytanie: **„Czego ta osoba chce się nauczyć w najbliższych 6 miesiącach i co ją teraz najbardziej obciąża?”**. Jeśli nie wiesz, wpisz to jako pytanie na najbliższe 1:1.

## Ściągawka

| Obszar | Dobra praktyka EM |
|--------|-------------------|
| Ścieżki kariery | Dwa równorzędne tory (IC vs EM); awans po wykazaniu wpływu na kolejnym poziomie |
| Oceny i podwyżki | Bez niespodzianek (ciągłość z 1:1), oparte na faktach (*brag doc*) i jasnej matrycy; [spisane](szablony/ocena-okresowa.md) językiem sytuacja–zachowanie–skutek |
| Wypalenie | Usuwaj systemową przyczynę (WIP, wrzutki, dyżury), nie tylko „wyślij na weekend” |
| Retencja | Regularne rozmowy o kierunku i sensie pracy, zanim pojawi się kontroferta |

## Podsumowanie

1. Rozdzielenie ścieżki eksperckiej (**IC**) od zarządczej (**EM**) pozwala awansować bez zmiany zawodu.
2. Przejrzyste kryteria awansu i konkretne zadania rozwojowe budują zaufanie — nawet wtedy, gdy nie możesz od razu dać podwyżki.
3. Reaguj na zmianę zachowania i pracę po godzinach także u osób z dobrymi wynikami. Usuwaj przyczynę przeciążenia.
4. Kolejny moduł opisuje rekrutację, od profilu roli do decyzji.

<!-- nawigacja -->

---

**Poprzedni moduł:** [6. Słabe wyniki (*underperformance*), PIP i rozstania](06-underperformance-pip-rozstania.md) · **Następny moduł:** [8. Rekrutacja inżynierów: profil, *scorecard* i rozmowa](08-rekrutacja-od-a-do-z.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
