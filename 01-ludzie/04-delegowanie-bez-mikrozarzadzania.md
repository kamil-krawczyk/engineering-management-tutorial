---
id: "04"
title: "Delegowanie odpowiedzialności, nie tylko zadań"
difficulty: "intermediate"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/03-feedback-i-docenianie.md"
---

# 4. Delegowanie odpowiedzialności, nie tylko zadań

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](03-feedback-i-docenianie.md)
- **Cele nauki:**
  1. Przekazywać odpowiedzialność za rezultat (kontekst + granice) zamiast mikro-instrukcji krok po kroku.
  2. Stosować 7 poziomów delegowania (*Delegation Poker*) w codziennych decyzjach działu.
  3. Akceptować „inne, ale wystarczająco dobre” rozwiązania zespołu i przestać być wąskim gardłem.

---

Masz 11 programistów w dwóch zespołach produktowych, a mimo to każdego dnia dostajesz dwadzieścia pytań: *„Jaką bibliotekę do walidacji w Go użyć?”*, *„Czy mogę zmergować tę migrację PostgreSQL?”*, *„W jakiej kolejności robimy te dwa tickety?”*. Praca czeka na twoje odpowiedzi, a seniorzy mówią na 1:1, że tylko wykonują cudze instrukcje.

Tak wygląda **delegowanie zadań zamiast odpowiedzialności**. Zadanie to czynność do wykonania („dodaj indeks na tej kolumnie”). Odpowiedzialność to rezultat, o który ktoś ma zadbać („raport otwiera się w mniej niż dwie sekundy”) razem z prawem do decydowania, jak to osiągnąć. Kto dostaje same zadania, musi wracać po kolejne i po każdą decyzję, bo nie wie, czemu służy to, co robi.

Błąd w drugą stronę to przekazanie tematu bez kontekstu („radź sobie”). Między nimi jest delegowanie rezultatu: druga osoba decyduje, jak go osiągnąć, a ty określasz cel i granice ryzyka.

Od tego, jak delegujesz, zależy, ile dział jest w stanie zrobić. Dopóki każda decyzja przechodzi przez ciebie, pracuje tak szybko, jak szybko odpowiadasz, a ludzie nie mają gdzie nauczyć się podejmować decyzji sami. Moduł pokazuje stopnie przekazywania decyzji, przykład przekazania dużego tematu, moment, w którym lepiej się nie wtrącać, i sposób na znalezienie spraw, które niepotrzebnie zatrzymują się na tobie.

## 1. Poziomy delegowania (*Delegation Poker* / skala 1–7)

Delegowanie nie jest przełącznikiem z dwiema pozycjami „robię to osobiście” i „puszczam kontrolę”. Po drodze jest kilka stopni, różniących się tym, kto ma ostatnie słowo i kiedy druga strona się o nim dowiaduje. *Delegation Poker* z Management 3.0 (zestawu praktyk zarządzania opisanego przez Jurgena Appelo) rozróżnia 7 poziomów. Ich nazwy opisują, co robi kierownik:

| Poziom | Nazwa | Kto decyduje |
|--------|-------|--------------|
| 1 | Powiedz (*Tell*) | Ty decydujesz i informujesz |
| 2 | Przekonaj (*Sell*) | Ty decydujesz i tłumaczysz dlaczego |
| 3 | Skonsultuj (*Consult*) | Pytasz o zdanie, potem decydujesz |
| 4 | Uzgodnij (*Agree*) | Decydujecie wspólnie |
| 5 | Doradź (*Advise*) | Decyduje właściciel, ty doradzasz przed decyzją |
| 6 | Zapytaj (*Inquire*) | Decyduje właściciel, ty pytasz po fakcie |
| 7 | Deleguj (*Delegate*) | Decyduje właściciel, nie musisz o tym wiedzieć |

```mermaid
flowchart LR
    L1["1–2: Powiedz / Przekonaj<br/>(Decyduje EM)"] --> L3["3–4: Skonsultuj / Uzgodnij<br/>(Wspólny wpływ)"]
    L3 --> L5["5: Doradź<br/>(Decyduje właściciel,<br/>EM wskazuje ryzyka)"]
    L5 --> L6["6–7: Zapytaj / Deleguj<br/>(Pełna autonomia<br/>w granicach)"]
```

Żaden poziom nie jest sam w sobie lepszy. Decyzja o sposobie reakcji na wyciek danych może zostać na poziomie 1, bo czas goni i obowiązują przepisy. Kolejność zadań w sprincie może spokojnie być na 7. Pełne opisy i wzór tabeli dla działu znajdziesz w [matrycy delegowania](szablony/matryca-delegowania.md).

Poziom warto nazwać na głos, bo spory o „mikrozarządzanie” często biorą się z niedopowiedzenia. Senior myślał, że ma poziom **7 (Deleguj)**, a w twojej głowie był to poziom **3 (Skonsultuj)**, więc twoje weto w ostatniej chwili odebrał jako lekceważenie. Żaden z was nie postąpił w złej wierze, po prostu graliście w dwie różne gry.

Właściwy poziom zależy nie od stażu, lecz od doświadczenia w **danym temacie**. Grove nazywał to dojrzałością względem zadania (*task-relevant maturity*). Senior, który od pięciu lat projektuje bazy, może dostać poziom 6 przy zmianie schematu, a przy pierwszej w życiu negocjacji z zewnętrznym dostawcą potrzebować poziomu 4. To nie degradacja, tylko dopasowanie wsparcia, i warto to tak nazwać.

> **Pułapka:** porzucenie (*abdication*) udające delegowanie. Jeśli rzucasz juniorowi temat *„Ogarnij integrację z zewnętrznym API operatora, masz pełną wolność”* (poziom 7), kiedy on potrzebuje poziomu **4 (Uzgodnij)** i punktów kontrolnych, nie dajesz mu autonomii. Zostawiasz go samego z problemem.

## 2. Kontekst i granice zamiast instrukcji — źle vs dobrze

Chcesz przekazać seniorowi backendu (Piotrkowi) przebudowę powiadomień w SIP. Dziś usługa co chwilę pyta bazę PostgreSQL, czy pojawiło się coś nowego (to się nazywa **polling**), i te zapytania obciążają bazę. Docelowo powiadomienia mają być wysyłane w reakcji na zdarzenie.

### Źle (mikrozarządzanie — delegowanie „rąk”)

> **EM:** „Piotrek, zrób migrację powiadomień. Użyj tabeli `outbox_events`, napisz worker w Go na 4 goroutines z `FOR UPDATE SKIP LOCKED`, interwał ustaw na 250 ms, a przed mergem pokaż mi każdy commit, żebym sprawdził strukturę pakietów.”

**Skutek:** decyzje i odpowiedzialność zostały u ciebie. Piotrek nie ma powodu się zastanawiać, czy cztery goroutines to dobra liczba ani co się stanie po restarcie usługi w połowie wysyłki. Jeśli po wdrożeniu pojawi się problem z wydajnością, słusznie powie: *„Jest dokładnie tak, jak w poleceniu”*. Do tego przeglądanie każdego commita zajmuje ci godziny, więc oszczędność jest prawie żadna.

### Dobrze (delegowanie odpowiedzialności: cel + granice + punkty kontrolne)

> **EM:** „Piotrek, chcę, żebyś przejął pełną odpowiedzialność za odchudzenie mechanizmu powiadomień SIP — pracujemy tu na **poziomie 5 (Doradź)**: ty wybierasz architekturę i prowadzisz wdrożenie, ja recenzuję ryzyka biznesowe i operacyjne.
> - **Cel:** zmniejszyć obciążenie CPU bazy poniżej 40% w szczycie i utrzymać opóźnienie powiadomień p95 < 1 s bez gubienia zdarzeń po restarcie.
> - **Granice (*guardrails*):** bez dokładania nowej infrastruktury wymagającej osobnego klastra (zostajemy na naszym PostgreSQL i Go), wdrożenie bez przestoju, budżet czasowy do 2 tygodni.
> - **Punkty kontrolne:** podeślij krótki jednostronicowy ADR/RFC w środę przed rozpoczęciem kodowania, a potem spotkamy się na 15 minut przed przełączeniem ruchu na produkcji. Co potrzebujesz ode mnie na start?”

Trzy skróty z tego komunikatu: **p95 < 1 s** znaczy, że 95% powiadomień dociera w czasie krótszym niż sekunda. **ADR** (*Architecture Decision Record*) i **RFC** (*Request for Comments*) to krótkie dokumenty opisujące proponowaną lub podjętą decyzję techniczną: problem, rozważane warianty, wybór i jego koszty.

**Dlaczego to działa?** Cel jest mierzalny, więc po wdrożeniu da się sprawdzić, czy został osiągnięty, bez sporu o wrażenia. Granice chronią firmę przed nadmiarową złożonością i kosztami: Piotrek nie postawi nowego brokera komunikatów, którego potem ktoś musi utrzymywać. Piotrek podejmuje decyzje, więc ma powód, by sam przeanalizować przypadki brzegowe. A ty masz dwa lekkie punkty kontrolne (dokument na początku i przegląd przed wdrożeniem) zamiast codziennej kontroli.

Kolejność elementów nie jest przypadkowa. Zacznij od celu i od tego, dlaczego jest ważny, potem granice, na końcu sposób kontaktu. Pytanie „co potrzebujesz ode mnie?” zamyka przekazanie i często ujawnia brak dostępu, danych z produkcji albo czasu, bo Piotrek ma jeszcze dwa inne tematy.

Delegujesz decyzje, ale przed firmą nadal ty odpowiadasz za wynik. Dlatego punkty kontrolne ustala się na początku, a nie dopiero wtedy, gdy coś zacznie się psuć. Zapowiedziany przegląd to element umowy. Niezapowiedziane „pokaż mi, co tam masz” w połowie pracy wygląda jak utrata zaufania, nawet jeśli jest tylko ciekawością.

## 3. Reguła 80% i akceptacja „innego, ale dobrego” rozwiązania

Dla kogoś, kto sam dobrze programuje, trudne bywa to, że zespół napisze kod **inaczej**. Inne nazwy pakietów, inna kolejność warstw w Angularze, nieco inny styl obsługi błędów w Go. Każda z tych różnic kłuje w oczy i każdą da się uzasadnić jako „można lepiej”. Zanim zaingerujesz, zadaj sobie pytanie:

> **Czy to rozwiązanie łamie ustalone granice bezpieczeństwa, wydajności, utrzymywalności lub standardu zespołu — czy po prostu nie jest „po mojemu”?**

Jeśli łamie standard lub generuje realne ryzyko (brak timeoutu przy wywołaniu HTTP, migracja wymagająca przestoju, możliwość wycieku danych), reaguj stanowczo. Jeśli jest wystarczająco dobre i ma właściciela, który będzie je utrzymywał, **zostaw je**. „80%” to umowna liczba: chodzi o to, że rozwiązanie spełnia wymagania, choć ty widzisz w nim rzeczy do dopieszczenia. Poprawianie pod własny gust kosztuje więcej, niż daje: następnym razem ta osoba poczeka na twoją decyzję, zamiast podjąć własną.

Zostawić nie znaczy przemilczeć. Możesz powiedzieć, jak wyglądałoby to w twojej wersji, o ile jasne jest, że to opinia, a nie warunek: *„Mnie kusi, żeby wydzielić to do osobnego pakietu, ale to twoja decyzja”*. Z ust szefa takie zdanie i tak brzmi mocniej, niż zamierzasz, więc dawkuj je oszczędnie.

A jeśli rozwiązanie jest wyraźnie gorsze, ale odwracalne i tanie? Często warto pozwolić je wdrożyć razem z umową, co będziecie obserwować. Własne doświadczenie uczy lepiej niż twój werdykt. Przy decyzjach trudnych do cofnięcia (format danych, publiczne API, wybór bazy) ten margines jest dużo mniejszy.

## 4. Jak wychodzić z roli wąskiego gardła (test dwutygodniowego urlopu)

Wąskim gardłem rzadko zostaje się jedną decyzją. Zbiera się to po trochu: raz ktoś zapyta, bo tak szybciej, potem pyta już z przyzwyczajenia, i po roku przez ciebie przechodzą sprawy, o które nikt świadomie nie prosił. Dlatego najpierw trzeba je zobaczyć na liście.

Przejrzyj własny kalendarz i skrzynki z ostatniego tygodnia i wypisz decyzje, które musiały przejść przez ciebie. Każda należy do jednej z trzech grup:

1. **Tylko ja mogę lub muszę to zdecydować** (budżet działu, wynagrodzenia, trudne decyzje kadrowe, spór między działami). Te zostają.
2. **Mógłby to zdecydować Tech Lead albo Senior, ale nie ma jasnego mandatu.** Wpisz obszar do [matrycy delegowania](szablony/matryca-delegowania.md) i zakomunikuj to zespołowi. Samo „możesz o tym decydować” powiedziane na korytarzu nie wystarczy, jeśli reszta zespołu i PM nadal pytają ciebie.
3. **Mógłby to zdecydować zespół, ale brakuje mu kontekstu lub narzędzia.** Udostępnij kontekst (np. metryki SLA, limity budżetu) zamiast pośredniczyć. **SLA** (*Service Level Agreement*) to obietnica złożona klientowi, np. jak szybko usuniecie awarię.

Po wpisaniu obszaru do matrycy przychodzi trudniejsza część: kiedy ktoś i tak zapyta cię o zdanie, odeślij go do właściciela albo zapytaj, co sam by zrobił. Jeśli odpowiesz, mandat istnieje tylko na papierze.

**Test urlopu:** co w dziale zatrzymałoby się, gdyby jutro zabrakło cię na 14 dni, bez dostępu do telefonu? To, co znajdzie się na tej liście, warto delegować w pierwszej kolejności. Test przy okazji pokazuje ryzyko dla firmy: choroba nie pyta o dogodny termin. Ten sam sposób myślenia zastosowany do wiedzy w zespole to *bus factor*, omawiany w [części o strategii](../03-strategia/09-ryzyko-bus-factor-i-kultura.md).

Delegowanie na początku zajmuje więcej czasu niż zrobienie czegoś samemu i przez kilka tygodni decyzje mogą być gorsze niż twoje. To koszt nauki. Warto go ponosić tam, gdzie pomyłka jest niegroźna, i tam zaczynać.

## Ćwiczenia

Zanim otworzysz analizę, określ w obu sytuacjach, na którym poziomie delegowania jesteście i co by się zmieniło przy odruchowej reakcji.

### Dylemat 1: „Zrobił to inaczej, niż ja bym zrobił”
Senior z frontendu (Angular) dostał od ciebie do zaprojektowania nowy moduł filtrów i eksportu w panelu SIP na poziomie 5 (*Doradź*). Przynosi działający projekt: spełnia wszystkie wymagania biznesowe, jest szybki i ma testy, ale zamiast wzorca reaktywnego, który był twoim pierwszym wyborem, użył prostszego podejścia opartego na sygnałach i lokalnym stanie komponentu. Twoja wersja byłaby bardziej generyczna, „pod przyszłe ekrany”. Co robisz?

### Dylemat 2: Delegowanie wróciło jak bumerang („małpka na plecach”)
Mid developer dostał od ciebie prowadzenie drobnego wdrożenia i uzgodnienie okna serwisowego (uzgodnionej pory na prace, które mogą zakłócić działanie systemu) z działem operacji. Po dwóch godzinach przychodzi do ciebie i mówi: *„Operacje nie odpisały mi jeszcze na maila i nie wiem, czy możemy wdrożyć to w czwartek — czy możesz do nich zadzwonić i to ustalić?”*. Jak reagujesz, żeby nie przejąć tematu z powrotem? („Małpka” to w znanym artykule z *Harvard Business Review* autorstwa Onckena i Wassa następny krok, który przeskakuje z pleców pracownika na plecy szefa).

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza opcji
- **Opcja A (wymuszenie własnej wizji):** „Przepisz to na generyczny serwis, bo za pół roku może się przydać”. -> **Skutek:** naruszasz uzgodniony poziom delegowania (5), pokazujesz, że ustalony poziom nic nie znaczy, a przy okazji dokładacie spekulatywną złożoność (zasada YAGNI, *You Aren't Gonna Need It*, mówi: nie buduj na zapas).
- **Opcja B (zalecana — akceptacja + pytanie sprawdzające granice):**
  Sprawdzasz, czy rozwiązanie łamie granice (wydajność, testy, standard zespołu). Skoro nie — chwalisz prostotę i pytasz tylko o jedno ryzyko: *„Wygląda bardzo czysto i prosto. Powiedz tylko krótko: jeśli za kwartał dołożymy eksport w drugim module, ile pracy będzie kosztowało wydzielenie tego komponentu?”*. Jeśli odpowiedź jest rozsądna (np. pół dnia refaktoringu), zatwierdzasz i dziękujesz za przejęcie tematu.

  Jeśli okaże się, że wydzielenie kosztowałoby dwa tygodnie, masz powód do rozmowy, ale nadal na poziomie 5: przedstawiasz ryzyko, a decyzję podejmuje senior.

#### Dylemat 2 — analiza opcji
- **Opcja A (przejęcie zadania):** „Dobra, zaraz zadzwonię do szefa operacji i ci dam znać”. -> **Skutek:** następna nieodpisana wiadomość też trafi do ciebie.
- **Opcja B (twarde odrzucenie):** „To twoje zadanie, radź sobie”. -> **Skutek:** mid może utknąć bez wiedzy, jak eskalować między działami.
- **Opcja C (zalecana — coaching bez przejmowania własności):**
  *„To wciąż twój temat, więc nie zadzwonię za ciebie, ale pomogę ci to odblokować: na czacie operacji dyżurnym jest dzisiaj Krzysiek — napisz do niego krótko z konkretną propozycją okna (czwartek 16:00, brak przestoju, czas 15 min) i poproś o potwierdzenie do jutra 10:00. Jeśli do jutra 11:00 nadal nie będzie odpowiedzi, daj mi znać — wtedy pomogę ci to eskalować”*.

  Developer wychodzi z tej rozmowy z wiedzą, do kogo pisać, co dokładnie zaproponować i kiedy uznać brak odpowiedzi za problem. Przy kolejnym oknie serwisowym nie będzie cię potrzebował. **Eskalacja** to przekazanie sprawy wyżej, gdy zwykła droga zawodzi, i z góry ustalony próg sprawia, że nie jest odbierana jako donos.

</details>

### Zadanie w terenie
Skopiuj [matrycę delegowania](szablony/matryca-delegowania.md) i wypełnij 6–8 realnych obszarów decyzyjnych w twoim dziale. Omów ją z Tech Leadem lub zespołem na krótkim spotkaniu i wybierz **jeden** obszar, który w tym miesiącu świadomie przesuniesz o jeden poziom wyżej (np. z 3 na 4 lub z 5 na 6).

## Ściągawka

| Zasada delegowania | W praktyce |
|--------------------|------------|
| Deleguj rezultat, nie instrukcję | Zdefiniuj: cel (*Definition of Done*, czyli po czym poznać, że gotowe), granice (*guardrails*), poziom (1–7) i punkty kontrolne |
| Dopasuj poziom do doświadczenia w danym temacie | Zwykle Junior: poziom 3–4 z częstszym wsparciem; Senior: poziom 5–7. Senior w nowym dla siebie obszarze też może potrzebować poziomu 4 |
| Reguła 80% | Akceptuj inne rozwiązania, jeśli mieszczą się w granicach i standardach |
| Nie zbieraj cudzych „małpek” | Pomóż ułożyć kolejny krok, ale zostaw wykonanie właścicielowi |

## Podsumowanie

1. Delegowanie to przekazanie **celu, decyzji i granic**, a nie listy instrukcji.
2. Skala 1–7 ([matryca-delegowania.md](szablony/matryca-delegowania.md)) pozwala ustalić, kto ma ostatnie słowo w danej decyzji.
3. Gdy zespół sam decyduje, częściej pojawiają się różnice zdań — o prowadzeniu sporów jest kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](03-feedback-i-docenianie.md) · **Następny moduł:** [5. Konflikty w zespole i trudne rozmowy](05-konflikty-i-trudne-rozmowy.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
