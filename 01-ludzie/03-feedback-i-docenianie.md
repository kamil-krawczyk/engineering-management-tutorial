---
id: "03"
title: "Dawanie i przyjmowanie feedbacku (model SBI)"
difficulty: "beginner"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/02-spotkania-1-na-1.md"
---

# 3. Dawanie i przyjmowanie feedbacku (model SBI)

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [2. Spotkania 1:1, które naprawdę działają](02-spotkania-1-na-1.md)
- **Cele nauki:**
  1. Przekazywać szybki, konkretny feedback korygujący i doceniający z użyciem modelu **SBI** (*Situation – Behavior – Impact*).
  2. Odróżnić konstruktywną korektę od krytyki personalnej oraz nieskutecznej „kanapki feedbackowej”.
  3. Aktywnie zbierać szczery feedback o własnej pracy jako kierownika.

---

Na wczorajszym przeglądzie architektury senior backendowiec przerwał juniorowi w pół zdania i skwitował jego propozycję słowami: *„To jest kompletnie bez sensu, przecież w PostgreSQL to się wywali”*. Junior na twoich oczach zamknął się w sobie i do końca spotkania nie powiedział już ani słowa. Zastanawiasz się: czy zwrócić seniorowi uwagę od razu, czy poczekać do oceny kwartalnej, żeby „nie psuć atmosfery”?

**Feedback** (informacja zwrotna) to powiedzenie komuś, co w jego działaniu warto powtarzać, a co zmienić. Odkładanie go wydaje się bezpieczne, ale tylko pogarsza sprawę. Po trzech miesiącach nikt nie pamięta szczegółów, a uwaga brzmi jak zarzut zbierany po cichu (*„czemu mówisz mi to dopiero teraz?”*). Przez ten czas zachowanie się powtarza, a junior uczy się, że na przeglądach lepiej milczeć. Dobry feedback jest **szybki (do 24–48 godzin), konkretny i wolny od ocen charakteru**.

Feedback jest przy tym podstawowym narzędziem kierownika. Nie poprawisz pracy zespołu, pisząc za ludzi kod, możesz za to sprawić, żeby każdy wiedział, co robi dobrze i co mu szkodzi. Bez tej informacji ludzie zgadują, czego się od nich oczekuje, a dowiadują się dopiero przy ocenie okresowej, kiedy na zmianę jest już późno. Moduł pokazuje prosty sposób budowania takiej wypowiedzi, przykłady korekty i docenienia, to, kiedy mówić przy innych, a kiedy we dwoje, oraz jak uzyskać szczery feedback o własnej pracy.

## 1. Model SBI (*Situation – Behavior – Impact*)

Kłopot z trudną uwagą polega na tym, że w głowie masz gotowy wniosek („Marek jest arogancki”), a nie obserwacje, z których on wynika. Jeśli powiesz wniosek, rozmówca zacznie z nim dyskutować i ma do tego podstawy: nie znasz jego intencji. Model SBI, opracowany przez Center for Creative Leadership, pomaga cofnąć się od wniosku do tego, co da się sprawdzić. Zamiast oceniać, *jakim człowiekiem* jest rozmówca, opisujesz trzy rzeczy:

1. **S — Situation (sytuacja):** kiedy i gdzie dokładnie to się wydarzyło (konkretne spotkanie, PR, rozmowa). Dzięki temu oboje mówicie o tym samym zdarzeniu.
2. **B — Behavior (zachowanie):** co dokładnie osoba zrobiła lub powiedziała. Tylko to, co zarejestrowałaby kamera, bez odczytywania intencji w rodzaju „byłeś arogancki” lub „nie zależało ci”.
3. **I — Impact (wpływ):** jaki był skutek tego zachowania dla zespołu, projektu, klienta lub ciebie. To odpowiada na pytanie „dlaczego w ogóle mi o tym mówisz?”.

Po tych trzech elementach warto dodać czwarty, który nie należy do samej nazwy modelu: **pytanie albo oczekiwanie na przyszłość**, czyli jak robimy to inaczej następnym razem. Bez niego rozmowa kończy się na tym, że ktoś czuje się źle, ale nie wie, co z tym zrobić.

Jak odróżnić zachowanie od oceny? Pomaga proste pytanie: czy druga osoba może temu zaprzeczyć, nie kłamiąc? „Przerwałeś Kubie w połowie zdania” albo się zdarzyło, albo nie. „Zlekceważyłeś Kubę” to już twoja interpretacja, z którą Marek może się szczerze nie zgadzać.

### Dlaczego „kanapka feedbackowa” nie działa?

„Kanapka” (pochwała → krytyka → pochwała) ma złagodzić cios, ale ma dwie wady. Właściwa uwaga może zginąć między pochwałami i rozmówca wychodzi przekonany, że wszystko jest w porządku. A po kilku takich rozmowach każda pochwała zapowiada *„ale”*, więc przestaje cokolwiek znaczyć. Dlatego pochwały i korekty przekazuj **osobno**. Trudną uwagę łagodzi nie otoczenie jej komplementami, tylko widoczna dobra intencja: mówisz wprost, o co ci chodzi, i pokazujesz, że zależy ci na tej osobie i na wspólnym wyniku.

## 2. Feedback korygujący i doceniający — źle vs dobrze

Model łatwo przyjąć na spokojnie i zgubić w chwili, gdy trzeba się nim posłużyć. Dwa przykłady pokazują te same elementy w praktyce: pierwszy przy zachowaniu, które trzeba zmienić, drugi przy takim, które warto utrwalić.

### Przypadek A: Korekta ostrego tonu na spotkaniu

#### Źle (etykieta + uogólnienie)
> **EM:** „Marek, musisz popracować nad komunikacją, bo jesteś ostatnio zbyt agresywny wobec młodszych kolegów i ludzie boją się z tobą pracować.”

**Co się dzieje?** Marek zaczyna się bronić (*„Ja? Przecież tylko pilnuję jakości”*). Słowo „agresywny” to ocena jego osoby, a nie fakt. „Ostatnio” nie wskazuje żadnego zdarzenia, więc nie ma czego przeanalizować. „Ludzie boją się” brzmi jak anonimowe skargi i Marek będzie się teraz zastanawiał, kto na niego naskarżył.

#### Dobrze (model SBI + pytanie o przyszłość)
> **EM:** „Marek, chcę wrócić do wczorajszego przeglądu architektury modułu SIP **(S)**. Kiedy Kuba prezentował schemat tabeli, przerwałeś mu w połowie i powiedziałeś, że jego pomysł jest 'kompletnie bez sensu' **(B)**. Kuba nie odezwał się już potem do końca spotkania, a pozostali też wycofali się z dyskusji — przez co straciliśmy szansę na realną rozmowę o alternatywach **(I)**. Wiem, że zależy ci na jakości bazy, i zgadzam się merytorycznie z ryzykiem, które wychwyciłeś. Jak możemy następnym razem przekazać tę samą uwagę merytoryczną tak, żeby młodszy inżynier chciał dalej zadawać pytania?”

**Dlaczego to działa?** O fakty (S + B) trudniej się spierać niż o ocenę. Pokazujesz wpływ na wynik zespołu (I), oddzielasz intencję („zależy ci na jakości”) od formy zachowania i prosisz o propozycję rozwiązania. Przyznanie, że ryzyko techniczne było prawdziwe, nie jest tu pochwałą na osłodę. Marek musi wiedzieć, że nie oczekujesz od niego przemilczania problemów, tylko innego sposobu mówienia o nich.

Po tych słowach zrób przerwę i wysłuchaj. Jeśli usłyszysz inną wersję zdarzeń, potraktuj ją poważnie: tobie też mogło coś umknąć, na przykład to, że Kuba i Marek omawiali ten schemat już wcześniej. Nie zmienia to faktu, że Kuba zamilkł, ale może zmienić to, o czym trzeba porozmawiać. Pamiętaj też o drugiej stronie: Kubie należy się krótka rozmowa, z której dowie się, że to, co się stało, nie umknęło twojej uwadze i że jego propozycje są mile widziane.

### Przypadek B: Docenianie (feedback wzmacniający)

Pochwała to nie nagroda za dobre sprawowanie, tylko informacja: „to rób dalej”. Dlatego podlega tym samym regułom co korekta. Samo *„Dobra robota”* nie mówi, **co konkretnie** warto powtarzać.

#### Źle
> **EM:** „Dzięki za ogarnięcie wczorajszego wdrożenia, super robota.”

#### Dobrze (SBI wzmacniający)
> **EM:** „Aniu, podczas wczorajszego wdrożenia nowej wersji API SIP **(S)** przygotowałaś wcześniej plan rollbacku i wysyłałaś co 15 minut krótki status na kanał wsparcia **(B)**. Dzięki temu dział operacji nie dzwonił z pytaniami, a zespół mógł spokojnie dokończyć migrację bez stresu **(I)**. Dokładnie taki standard chcę budować w całym dziale — dzięki.”

**Plan rollbacku** to przygotowana przed wdrożeniem procedura powrotu do poprzedniej wersji. Ania dowiaduje się, co konkretnie było dobre (plan rollbacku i częste statusy) i że to widać, a reszta zespołu, jeśli to słyszy, wie, czego oczekujesz przy następnym wdrożeniu. Takie rzeczy łatwo przeoczyć właśnie dlatego, że dzięki nim nic złego się nie stało.

Nie ma ustalonej, naukowo potwierdzonej proporcji pochwał do uwag, do której warto dążyć, choć krąży ich kilka. Praktyczniejsza wskazówka: jeśli ktoś słyszy od ciebie cokolwiek tylko wtedy, gdy coś poszło źle, zacznie się spinać na sam widok twojej wiadomości.

## 3. Publiczne docenianie vs prywatna korekta — i wyjątek od reguły

Zasada **„chwal publicznie, koryguj prywatnie”** zwykle się sprawdza. Krytyka przy innych stawia człowieka w sytuacji, w której broni twarzy zamiast słuchać. Są jednak dwa zastrzeżenia.

**Sprawdź preferencje przy pochwałach.** Nie każdy lubi być wywoływany na spotkaniu firmowym. Czasem lepsze jest podziękowanie na kanale zespołu albo na 1:1. Zapytaj o to, najlepiej przy okazji jednego z pierwszych spotkań.

**Wyjątek dla korekty na forum.** Jeśli na spotkaniu ktoś przekracza granicę szacunku (np. otwarcie wyśmiewa kolegę), zareaguj **od razu, krótko i rzeczowo** (*„Zatrzymajmy się na moment — krytykujmy rozwiązanie, nie osobę. Dokończ proszę, Kuba”*), a pełną rozmowę w modelu SBI przeprowadź później w cztery oczy. Brak reakcji wszyscy odczytają jako zgodę. Krótka interwencja na forum służy przede wszystkim osobie atakowanej i reszcie zespołu, a dopiero potem korygowaniu atakującego.

Tu dotykamy **bezpieczeństwa psychologicznego**. Tak Amy Edmondson, badaczka zespołów, nazwała przekonanie, że można w zespole zadać pytanie, przyznać się do błędu albo nie zgodzić się bez ryzyka ośmieszenia czy kary. Nie oznacza ono, że wszyscy są dla siebie mili i nikt nie krytykuje pomysłów. Ostra merytoryczna dyskusja jest możliwa właśnie wtedy, gdy nikt nie boi się, że zostanie potraktowany jak idiota.

## 4. Jak samemu prosić zespół o szczery feedback

Jako kierownik masz nad ludźmi formalną władzę (oceny, podwyżki, decyzje o projektach). Krytykowanie cię jest dla nich ryzykowne, więc jeśli zapytasz na końcu 1:1 *„Masz jakiś feedback dla mnie?”*, najczęściej usłyszysz *„Nie, wszystko jest super”*. To nie znaczy, że nie mają uwag. Pytanie ogólne wymaga, żeby ktoś sam wybrał, z czym zaryzykować.

**Zadawaj konkretne, małe pytania.** Zamiast *„Jak oceniasz moją pracę?”* zapytaj: *„Jaką jedną rzecz w moim prowadzeniu planowania sprintów warto zmienić, żeby łatwiej ci się pracowało?”* albo *„Czy po ostatnim spotkaniu z PM-em zostało wam dość czasu na testy?”*. Takie pytanie zakłada, że coś do poprawy istnieje, więc odpowiedź przestaje być oskarżeniem.

**Nie broń się, kiedy dostaniesz trudny feedback.** Pierwsza reakcja na krytykę z ust pracownika decyduje, czy usłyszysz następną. Nawet jeśli uważasz, że brakuje mu kontekstu, powiedz najpierw: *„Dzięki, że mówisz mi to wprost. Potrzebuję chwili na przemyślenie, wrócę do tego na kolejnym 1:1”*. Masz prawo się nie zgodzić, ale nie w tej samej minucie, w której ktoś zdobył się na odwagę.

**Pokaż zmianę na zewnątrz.** Jeśli ktoś zwrócił ci uwagę, że wysyłasz wiadomości późnym wieczorem i zespół czuje presję odpowiadania po godzinach, zmień nawyk (np. ustaw planowane wysyłanie na 9:00) i powiedz, skąd ta zmiana. Jeśli czegoś nie zmienisz, też to powiedz i wyjaśnij powód. Milczenie po zebraniu uwag uczy tego samego co ignorowanie: nie warto.

Ta sama zasada obowiązuje, gdy to ty słuchasz korekty od swojego przełożonego. Możesz poprosić o model SBI w drugą stronę, dopytując: *„Czy możesz podać przykład sytuacji, o którą chodzi?”*. Pytaj tak, żeby zrozumieć, a nie żeby podważyć przykład.

## Ćwiczenia

Napisz pełny komunikat, zdanie po zdaniu, i zaznacz w nim części S, B oraz I. Sprawdź potem, czy w części B nie kryje się ocena.

### Dylemat 1: „Spóźniony” feedback
Od dwóch miesięcy zauważasz, że Tomek (Angular) zostawia na PR-ach kolegów wyłącznie lakoniczne komentarze typu „nie tak” lub „do poprawy”, bez wyjaśnienia dlaczego. Rozmowy na ten temat jeszcze nie było, bo pochłonęła cię rekrutacja. Dziś znów widzisz taki komentarz na PR-ze nowej osoby. Czy warto zaczynać od tego, że „od dwóch miesięcy tak robisz”, czy inaczej? Ułóż konkretny komunikat SBI.

### Dylemat 2: Bolesny feedback o tobie
Podczas 1:1 programista mówi ci: *„Szczerze? Mam wrażenie, że obiecujesz PM-owi terminy bez pytania nas o zdanie, a potem mamy ciśnienie w ostatnim tygodniu sprintu”*. Wiesz, że w ostatnim sprincie data demo faktycznie padła z twoich ust na spotkaniu zarządu bez konsultacji, bo wyglądało to na drobną zmianę. Jak odpowiadasz w tej sekundzie?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i wzorcowy komunikat SBI
Nie wracaj z listą pretensji sprzed dwóch miesięcy (zwłoka była po twojej stronie; jeśli o niej wspominasz, przyznaj to). Oprzyj się na **świeżym, dzisiejszym przykładzie**:
> *„Tomek, w dzisiejszym code review PR-a #318 dla nowej osoby **(S)** zostawiłeś trzy komentarze 'do poprawy' i 'nie tak', bez wskazania przyczyny ani propozycji kierunku **(B)**. Nowa osoba spędziła dwie godziny, zgadując, co miała zmienić, i w efekcie bała się dopytać — a samo PR utknęło na kolejny dzień **(I)**. Ten temat trzeba było poruszyć wcześniej i to jest po mojej stronie, bo podobne komentarze widać od kilku tygodni. Ustalmy proszę, że w uwagach blokujących zawsze dopisujemy krótkie 'dlaczego' albo proponujemy 5-minutowe zdzwonienie. Co o tym sądzisz?”*

Ten komunikat zakłada, że o dwóch godzinach zgadywania i obawie przed dopytaniem wiesz od nowej osoby. Jeśli to tylko twój domysł, nie podawaj go jako faktu: powiedz, że PR utknął, i zapytaj Tomka, czy autor wiedział, co poprawić. Jeśli podobne komentarze zostawia więcej osób, obok rozmowy z Tomkiem przyda się wspólny standard (zob. [code review w skali działu](../02-dostarczanie/03-code-review-i-standardy.md)).

#### Dylemat 2 — analiza opcji
- **Źle (defensywa):** „No ale to był drobny formularz, zarząd naciskał, nie przesadzaj, nie miałeś aż tyle pracy”. -> **Skutek:** następnej takiej uwagi możesz już nie usłyszeć.
- **Dobrze (przyjęcie + odpowiedzialność + konkretna zmiana):**
  *„Dzięki, że mówisz mi to wprost. Masz rację — przy ostatnim demo data padła z moich ust na spotkaniu zarządu bez sprawdzenia z wami, bo skala zmian w formularzu wyglądała mi na mniejszą. To mój błąd. Od tego sprintu przyjmuję zasadę, że nie potwierdzam żadnego terminu bez wcześniejszej estymacji z zespołem lub Tech Leadem. Jeśli jeszcze raz zobaczysz, że łamię tę zasadę, wywołaj mnie od razu”*.

  Zasadę ogłaszaj tylko wtedy, gdy naprawdę zamierzasz jej przestrzegać, także wtedy, gdy zarząd będzie czekał na odpowiedź. Na spotkaniu możesz wtedy powiedzieć: „datę potwierdzę jutro po rozmowie z zespołem”.

</details>

### Zadanie w terenie
W tym tygodniu przekaż **dwa** komunikaty w modelu SBI: jeden wzmacniający (konkretne docenienie zachowania, które chcesz widzieć częściej) oraz jeden korygujący, jeśli masz do niego powód (nie szukaj go na siłę). Dodatkowo na jednym ze spotkań 1:1 zadaj konkretne pytanie o feedback dla siebie.

## Ściągawka

| Element modelu SBI | Przykład pytania pomocniczego | Czego unikać |
|--------------------|-------------------------------|--------------|
| **S — Situation** | Kiedy i gdzie dokładnie to zaszło? | „Zawsze”, „ciągle”, „ostatnio” |
| **B — Behavior** | Co zarejestrowałaby kamera? | Ocen intencji i charakteru („arogancki”, „leniwy”) |
| **I — Impact** | Jaki to miało skutek dla ludzi / wyniku? | Przesady lub przemilczenia konsekwencji |
| **Krok naprzód** | Co zrobimy inaczej następnym razem? | „Kanapki” i odkładania na ocenę roczną |

## Podsumowanie

1. Feedback jest przydatny, gdy jest **szybki** (24–48 h), **konkretny** i oparty na faktach, a nie na ocenach osobowości.
2. Model **SBI** (*Situation – Behavior – Impact*) sprawdza się zarówno przy trudnych korektach, jak i przy docenianiu.
3. Rezygnuj z „kanapki feedbackowej” — chwal i koryguj oddzielnie, z szacunkiem i jasno.
4. Jeśli chcesz dostawać szczery feedback od zespołu, pytaj o konkretne zachowania i nie broń się, gdy usłyszysz odpowiedź.

<!-- nawigacja -->

---

**Poprzedni moduł:** [2. Spotkania 1:1, które naprawdę działają](02-spotkania-1-na-1.md) · **Następny moduł:** [4. Delegowanie odpowiedzialności, nie tylko zadań](04-delegowanie-bez-mikrozarzadzania.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
