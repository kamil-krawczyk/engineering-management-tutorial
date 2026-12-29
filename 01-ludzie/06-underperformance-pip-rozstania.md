---
id: "06"
title: "Słabe wyniki (underperformance), PIP i rozstania"
difficulty: "advanced"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/03-feedback-i-docenianie.md"
  - "01-ludzie/05-konflikty-i-trudne-rozmowy.md"
---

# 6. Słabe wyniki (*underperformance*), PIP i rozstania

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](03-feedback-i-docenianie.md), [5. Konflikty w zespole i trudne rozmowy](05-konflikty-i-trudne-rozmowy.md)
- **Cele nauki:**
  1. Trafnie zdiagnozować przyczynę słabych wyników (*skill vs will vs context*), zanim sięgniesz po narzędzia formalne.
  2. Przeprowadzić jasną rozmowę o luce w wynikach i spisać mierzalny Plan Naprawczy (**PIP**).
  3. Przeprowadzić trudną decyzję o rozstaniu uczciwie i z szacunkiem dla tej osoby i zespołu.

---

Od trzech sprintów widzisz wyraźny spadek jakości pracy jednego z mid programistów w zespole. Jego zadania w Go regularnie się przeciągają, PR-y wracają po trzy razy z podstawowymi błędami, a reszta zespołu zaczyna po cichu brać trudniejsze tickety, „żeby nie dawać ich jemu”. Odkładasz poważną rozmowę, bo go lubisz, bo „może ma gorszy okres”, a poza tym nie chcesz wyjść na bezdusznego szefa.

**Unikanie tej rozmowy nie jest życzliwe.** Osoba nie wie, że powinna coś zmienić, więc nie ma szansy tego zrobić. Zespół przejmuje jej pracę, seniorzy tracą czas na poprawianie, a po kilku miesiącach ktoś zaczyna się zastanawiać, czy u ciebie w ogóle warto się starać. Kiedy w końcu zareagujesz, zrobisz to pod presją i zwykle gorzej.

**Underperformance** to utrzymująca się rozbieżność między tym, czego wymaga stanowisko, a tym, co ktoś faktycznie dostarcza. Ważne są oba słowa. „Utrzymująca się”, bo gorszy tydzień ma każdy. „Czego wymaga stanowisko”, bo punktem odniesienia jest uzgodniony poziom roli, a nie najlepsza osoba w zespole ani to, jak wyglądałoby to w twoim wykonaniu.

Moduł prowadzi przez całą drogę w kolejności, w jakiej warto ją przechodzić: najpierw szukanie przyczyny, potem coraz wyraźniejsze etapy reakcji, rozmowa o tym, czego brakuje, a dopiero na końcu rozstanie, jeśli nic innego nie pomogło. Celem na każdym etapie jest poprawa, nie zebranie dokumentów do zwolnienia.

> **Zanim zastosujesz ten moduł:** opisuje on pracę kierownika, a nie procedurę prawną. **PIP** (*Performance Improvement Plan*, plan naprawczy) nie jest pojęciem z Kodeksu pracy. Przy umowie o pracę wypowiedzenie przez pracodawcę wymaga formy pisemnej, a przy umowie na czas określony i nieokreślony także konkretnej, prawdziwej przyczyny i ewentualnej konsultacji ze związkiem zawodowym. Część osób jest chroniona, np. podczas usprawiedliwionej nieobecności czy ciąży. Umowy B2B rządzą się innymi zasadami. Kroki formalne ustal z HR lub prawnikiem.

## 1. Najpierw diagnoza: *Skill* vs *Will* vs *Context*

Zanim założysz, że ktoś „się nie nadaje”, sprawdź trzy możliwe przyczyny. Każda wymaga innej reakcji, a reakcja dobrana do złej przyczyny może pogorszyć sytuację: szkolenie nie pomoże komuś, kto nie śpi po nocach, a odciążenie nie pomoże komuś, kto nie wie, jak pisać testy.

```mermaid
flowchart TD
    START["Obserwowane słabe wyniki<br/>(fakty z ostatnich 4–8 tyg.)"] --> CTX{"Czy problem leży<br/>w kontekście?<br/>(złe wymagania, brak narzędzi,<br/>zły onboarding, kryzys życiowy)"}
    CTX -->|Tak| FIX_CTX["Napraw kontekst / wsparcie<br/>(jasne zadania, odciążenie,<br/>krótki czas na stabilizację)"]
    CTX -->|Nie| SKILL{"Czy brakuje konkretnych<br/>umiejętności (Skill)?"}
    SKILL -->|Tak| FIX_SKILL["Coaching, pair programming,<br/>szkolenie, jasne kryteria"]
    SKILL -->|Nie| WILL["Problem z motywacją / dopasowaniem<br/>(Will / oczekiwania roli)"]
    WILL --> PIP["Jasna rozmowa + formalny PIP<br/>(30–60 dni) lub zmiana roli"]
```

**Kontekst (*context*)** sprawdzasz pierwszy, bo często leży po twojej stronie. Czy osoba dostała w ogóle jasne oczekiwania? Czy ma działające środowisko, dostęp do bazy i wsparcie? Czy nie jest przeciążona, np. trzema zespołami, które wrzucają jej drobne prośby? Przyczyną mogą być też sprawy prywatne. Nie wypytuj o zdrowie; powiedz, że jeśli coś utrudnia pracę, można o tym porozmawiać z tobą lub z HR.

**Umiejętności (*skill*):** czy ktoś został zatrudniony albo przesunięty w obszar, którego jeszcze nie zna (np. programista Angulara przerzucony nagle na optymalizację zapytań PostgreSQL bez mentora)? Test, który pomaga odróżnić brak umiejętności od braku chęci: czy ta osoba umiałaby to zrobić, gdyby od tego naprawdę dużo zależało? Jeśli nie, potrzebuje nauki, a nie motywowania.

**Motywacja i dopasowanie (*will*):** osoba potrafi, ma warunki i jasny feedback, ale mimo to nie realizuje zadań, ignoruje standardy lub nie chce rozwijać się w kierunku wymaganym przez rolę. To rozpoznanie zostaw na koniec, bo najłatwiej się w nim pomylić: brak chęci często okazuje się skutkiem dwóch poprzednich przyczyn. Ktoś, kto od pół roku przegrywa z zadaniami, których nie rozumie, w końcu przestaje się starać i wygląda to jak lenistwo.

Przyczyny mogą też występować razem. Diagram porządkuje kolejność sprawdzania, a nie zakłada, że zawsze winna jest tylko jedna rzecz.

## 2. Cztery etapy reagowania (żadnych niespodzianek!)

**Rozstanie z powodu wyników nie może być zaskoczeniem.** Jeśli ktoś pierwszy raz słyszy o problemie w dniu wypowiedzenia, zawiodło zarządzanie, a nie tylko ta osoba. Dlatego reakcja narasta stopniami, a każdy kolejny daje czas na poprawę i jest jaśniejszy od poprzedniego.

1. **Etap 1 — szybki, nieformalny feedback (SBI na 1:1):** nazywasz konkretne fakty z ostatnich 2–3 tygodni, sprawdzasz przyczynę (*context/skill/will*), ustalacie wsparcie. Zapisujesz to w notatkach z 1:1. Większość spraw powinna kończyć się tutaj.
2. **Etap 2 — wyraźne postawienie oczekiwań (*clear expectations*):** jeśli po 3–4 tygodniach nie ma poprawy, odbywasz osobną rozmowę. Mówisz jasno, że wyniki są **poniżej oczekiwań roli**, i wysyłasz po spotkaniu krótkie podsumowanie mailem z oczekiwaniami na najbliższe 30 dni. Mail chroni obie strony przed różnymi wspomnieniami z tej samej rozmowy.
3. **Etap 3 — formalny plan naprawczy (PIP, 30 do 60 dni):** jeśli nadal brak trwałej poprawy, uruchamiasz plan z jasnymi, mierzalnymi celami, cotygodniowymi check-inami (krótkimi przeglądami postępu) i wsparciem, konsultowany z HR lub kadrami. Gotowy dokument znajdziesz w [szablonie planu PIP](szablony/plan-pip.md).
4. **Etap 4 — decyzja końcowa:** albo pracownik trwale spełnia cele i wraca do normalnego rytmu (o to chodziło), albo plan kończy się niezaliczeniem i podejmujecie decyzję o zmianie roli lub zakończeniu współpracy.

Jak napisać mierzalny cel? „Poprawa jakości kodu” niczego nie rozstrzygnie, bo po 60 dniach każdy oceni to po swojemu. Cel musi pozwalać dwóm osobom dojść do tego samego wniosku na podstawie tych samych danych: „nowa logika ma testy, a PR przechodzi recenzję najwyżej po jednej rundzie merytorycznych poprawek”. Uważaj jednak, żeby liczba nie zastąpiła sensu. Sam limit rund da się „spełnić”, dzieląc pracę na trywialne PR-y, więc obok liczby zapisz też, jakiego rodzaju zadania wchodzą w okres oceny.

> **Pułapka:** „PIP jako papierkowa formalność przed zwolnieniem, z nierealnymi celami”. Jeśli ustawiasz w PIP cele niemożliwe do spełnienia, zespół szybko to zauważy i kolejny plan nikogo już nie przekona. PIP ma dawać **uczciwą szansę na sukces** (z realnym wsparciem) i jednoznaczne kryteria. Jeśli decyzja o rozstaniu już zapadła, nie udawaj planu naprawczego; porozmawiaj z HR o innej drodze, np. porozumieniu stron.

## 3. Rozmowa o luce w wynikach — źle vs dobrze

### Źle (owijanie w bawełnę — brak jasności)

> **EM:** „Słuchaj, ogólnie fajnie się z tobą pracuje, zespół cię lubi, tylko czasem te zadania w Go idą troszkę wolniej i wiesz, fajnie by było, gdybyś trochę bardziej przykładał się do testów, bo ostatnio było parę drobnych poprawek. Dasz radę trochę podkręcić tempo?”

**Co słyszy pracownik?** *„Wszystko w porządku, mam tylko dopisać parę testów”*. Każde zmiękczenie („troszkę”, „czasem”, „drobnych”) zmniejsza w jego oczach wagę sprawy. Kiedy za dwa miesiące dostaje PIP, jest w szoku i czuje się oszukany, i ma do tego prawo.

### Dobrze (życzliwa, ale absolutnie jasna prawda)

> **EM:** „Chcę z tobą porozmawiać bardzo otwarcie o twoich wynikach z ostatnich dwóch miesięcy, bo zależy mi, żebyś dokładnie wiedział, na czym stoisz. Na poziomie Mid Developera oczekujemy samodzielnego dostarczania średnich zadań w Go wraz z testami i wcześniejszego zgłaszania blokerów. W ostatnich czterech sprintach pięć z sześciu PR-ów wymagało wielokrotnych poprawek podstawowej logiki, a opóźnienia były zgłaszane dopiero w ostatnim dniu sprintu. Na dziś te wyniki są **poniżej oczekiwań twojej roli**. Zanim ułożymy konkretny plan na najbliższe 30 dni, chcę usłyszeć twoją perspektywę — co najbardziej cię teraz blokuje?”

**Dlaczego to działa?** Jest tu oczekiwanie przypisane do poziomu stanowiska, fakty z określonego okresu i jedno zdanie, którego nie da się zrozumieć inaczej. Nie ma oceny osoby. Pytanie o perspektywę stoi po ocenie, nie przed nią, więc nie wygląda na to, że wynik zależy od tego, jak przekonująco ktoś opowie. Może jednak ujawnić przyczynę, o której nie wiesz, i zmienić plan.

Licz się z tym, że druga strona będzie zaprzeczać, złościć się albo zamilknie. Nie cofaj wtedy zdania o wynikach, żeby rozładować napięcie. Możesz powiedzieć: *„Rozumiem, że to trudne do usłyszenia. Możemy wrócić do rozmowy jutro, ale chcę, żebyś miał jasność, że sprawa jest poważna”*.

## 4. Etyczne i profesjonalne rozstanie

Jeśli PIP nie przyniósł trwałej poprawy (lub nastąpiło ciężkie naruszenie zasad), dalsze odkładanie decyzji nikomu nie pomaga. Rozmowę o rozstaniu przygotowuje się staranniej niż jakąkolwiek inną.

**Ustal wszystko z HR wcześniej:** dokumenty, terminy, rozliczenie urlopu, zwrot sprzętu i odebranie dostępów (dostępy odbiera się w trakcie rozmowy lub po niej, a nie przed, żeby nikt nie dowiedział się o zwolnieniu z komunikatu o zablokowanym haśle). Pisemne wypowiedzenie z uzasadnieniem przygotowuje HR lub prawnik; przyczyna musi w nim być konkretna, więc samo hasło „niezaliczony PIP” może nie wystarczyć.

**Powiedz to krótko i jednoznacznie w pierwszych dwóch minutach.** Nie rób 15-minutowego wstępu o pogodzie ani nie otwieraj na nowo dyskusji o wynikach, które omawialiście przez ostatnie dwa miesiące.

> *„Podjęliśmy decyzję o zakończeniu naszej współpracy. Powodem jest niespełnienie celów planu naprawczego, które omawialiśmy podczas ostatnich przeglądów. Od jutra do końca okresu wypowiedzenia zwalniamy cię z obowiązku świadczenia pracy — teraz przejdziemy spokojnie przez wszystkie kwestie formalne i wsparcie na okres przejściowy”.*

Zwolnienie z obowiązku świadczenia pracy to decyzja pracodawcy przy wypowiedzeniu: pracownik nie przychodzi do pracy, ale zachowuje prawo do wynagrodzenia. Stosuj je tylko, jeśli tak ustaliliście z HR.

**Zachowaj spokój i godność drugiej osoby.** Pracownik ma prawo do złości, smutku lub ciszy. Nie spieraj się, nie przepraszaj nadmiernie (bo to podważa decyzję) i nie obwiniaj „góry” (*„zarząd mi kazał”*). Jako kierownik przekazujesz tę decyzję w swoim imieniu.

**Poinformuj zespół tego samego dnia,** bez szczegółów personalnych i ocen, krótko i z szacunkiem: *„Chcę wam przekazać, że dzisiaj kończymy współpracę z [Imię]. Dziękujemy za ten wkład w projekt. Od jutra jego bieżące zadania przejmą [X] i [Y] — z pytaniami o organizację pracy przychodźcie do mnie na 1:1”*. Treść uzgodnij wcześniej z osobą, która odchodzi. Jeśli zwlekasz, zespół dowie się z plotek, a plotki będą gorsze niż prawda.

## Ćwiczenia

W obu przypadkach zapisz nie tylko, co robisz, ale też czego nie mówisz i komu.

### Dylemat 1: „Mam trudną sytuację w domu”
W trakcie rozmowy o wyraźnym spadku wyników od 6 tygodni (Etap 2) programista mówi ci łamiącym się głosem, że od dwóch miesięcy opiekuje się ciężko chorym rodzicem i śpi po 4 godziny na dobę. Nie chciał nikomu mówić, żeby nie robić kłopotu. Co robisz? Czy uruchamiasz PIP?

### Dylemat 2: „Zespół pyta o powód zwolnienia”
Dzień po rozstaniu z pracownikiem, który nie zaliczył 60-dniowego PIP-u, na retrospektywie jeden z programistów pyta wprost: *„Czy możesz nam powiedzieć, co takiego zrobił Bartek, że go zwolniliście? Ludzie trochę się boją, że teraz każdy może wylecieć z dnia na dzień”*. Jak odpowiadasz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i działanie
To **context**, nie *will*. PIP nie usunąłby przyczyny, a tylko dołożył stresu.
- **Co robisz:** dziękujesz za zaufanie i pytasz, co by teraz pomogło. Potem, za zgodą tej osoby, szukacie rozwiązania z HR: np. 2 tygodnie urlopu, czasowe zmniejszenie wymiaru etatu (np. 4/5) albo przejście na mniej krytyczne, dobrze zdefiniowane zadania bez dyżurów na uzgodniony okres (np. 4–6 tygodni). HR sprawdzi też urlop opiekuńczy (5 dni w roku, bezpłatny) i zasiłek opiekuńczy. Zespołowi mówisz tylko o zmianie zakresu pracy, bez podawania powodu.
- **Jednocześnie zachowujesz jasność:** umawiacie konkretny termin ponownej rozmowy o sytuacji i powrocie do pełnego zakresu roli, żeby obie strony miały jasny horyzont. Życzliwość nie oznacza tu rezygnacji z oczekiwań, tylko ich czasowe zawieszenie na znanych warunkach.

#### Dylemat 2 — analiza i odpowiedź
Nie ujawniaj szczegółów PIP-u ani nie krytykuj byłego pracownika (to narusza poufność i niszczy zaufanie zespołu do ciebie — bo każdy pomyśli: *„skoro opowiada o nim, to kiedyś będzie opowiadał o mnie”*). Odpowiedz jednak na **obawę, że decyzje są arbitralne**.
- **Wzorcowa odpowiedź:**
  *„Rozumiem ten niepokój i dobrze, że pytasz wprost. Z szacunku do Bartka i zasady poufności nie chcę omawiać szczegółów jego indywidualnej sytuacji. Mogę wam jednak powiedzieć jedną bardzo ważną rzecz o tym, jak pracujemy w tym dziale: nikt nie traci tu pracy z powodu wyników bez wcześniejszego ostrzeżenia. Jeśli kiedykolwiek pojawią się rozbieżności wobec oczekiwań roli, najpierw rozmawiamy o tym wielokrotnie na 1:1, potem układamy jasny, pisemny plan ze wsparciem i czasem na poprawę. Jeśli coś w waszej pracy będzie poniżej oczekiwań, usłyszycie to ode mnie na 1:1”*.

  Powiedz to tylko wtedy, gdy jest prawdą, i nie obiecuj więcej. Nie możesz zagwarantować, że nie będzie np. zwolnień z powodów finansowych.

</details>

### Zadanie w terenie
Przejrzyj listę osób w swoim zespole i odpowiedz na jedno pytanie: **czy jest ktoś, komu od tygodni nie mówisz, że jego wyniki są poniżej oczekiwań roli?** Jeśli tak — nie zaczynaj od PIP-u; przygotuj 3 konkretne fakty (SBI) i otwórz szczerą rozmowę diagnostyczną (*skill / will / context*) na najbliższym 1:1.

## Ściągawka

| Krok | Cel | Narzędzie |
|------|-----|--------------------|
| 1. Diagnoza | Odróżnić brak kontekstu od braku umiejętności i motywacji | Model *Context → Skill → Will* |
| 2. Jasny sygnał | Uniknąć zaskoczenia | Konkretny feedback SBI + pisemne podsumowanie |
| 3. PIP (30–60 dni) | Dać uczciwą, mierzalną szansę na poprawę ze wsparciem | [szablony/plan-pip.md](szablony/plan-pip.md) + cotygodniowe check-iny |
| 4. Rozstanie | Zakończyć współpracę z godnością i bez plotek | Krótka, jasna rozmowa (z HR) + spokojny komunikat do zespołu |

## Podsumowanie

1. Unikanie trudnej rozmowy o słabych wynikach szkodzi i danej osobie (brak szansy na korektę), i całemu zespołowi (przejmuje dodatkową pracę).
2. Zaczynaj od diagnozy *Context → Skill → Will*, zanim sięgniesz po plan naprawczy.
3. Dobrze przeprowadzony PIP ([plan-pip.md](szablony/plan-pip.md)) jest oparty na faktach, mierzalnych celach i realnym wsparciu kierownika — dzięki temu końcowa decyzja nie jest zaskoczeniem.
4. Następny moduł dotyczy osób, które pracują dobrze: ich rozwoju, wynagrodzeń i przeciążenia.

<!-- nawigacja -->

---

**Poprzedni moduł:** [5. Konflikty w zespole i trudne rozmowy](05-konflikty-i-trudne-rozmowy.md) · **Następny moduł:** [7. Rozwój, ścieżki kariery, wynagrodzenia i wypalenie](07-rozwoj-kariera-retencja.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
