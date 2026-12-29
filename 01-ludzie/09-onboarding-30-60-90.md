---
id: "09"
title: "Onboarding 30/60/90 — jak nie zmarnować dobrej rekrutacji"
difficulty: "beginner"
section: "01-ludzie"
prerequisites:
  - "01-ludzie/08-rekrutacja-od-a-do-z.md"
---

# 9. Onboarding 30/60/90 — jak nie zmarnować dobrej rekrutacji

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [8. Rekrutacja inżynierów: profil, *scorecard* i rozmowa](08-rekrutacja-od-a-do-z.md)
- **Cele nauki:**
  1. Przygotować środowisko, dostępy i plan pierwszego tygodnia **przed** dniem startu nowej osoby.
  2. Wykorzystać rolę *buddy'ego* oraz zasadę pierwszego małego wdrożenia na produkcję w 1. tygodniu.
  3. Prowadzić jasne cele 30/60/90 dni, dzięki którym zamknięcie okresu próbnego jest przewidywalne dla obu stron.

---

Po trzech miesiącach szukania do zespołu dołącza mid backendowiec Go. Pierwszego dnia rano laptop nie ma jeszcze zainstalowanego VPN-a, dostępy do Gita i Jiry czekają na akceptację IT przez cztery dni, a ty masz cały tydzień spotkań budżetowych, więc wysyłasz mu link do 200-stronicowej, nieaktualnej dokumentacji na Confluence ze słowami *„Poczytaj sobie, jak coś to pytaj”*. W piątek nowa osoba zastanawia się, czy dobrze wybrała.

**Onboarding** to wprowadzenie nowej osoby do pracy: od przygotowania sprzętu, przez poznanie ludzi i systemu, po moment, w którym pracuje samodzielnie. Pierwsze tygodnie ważą więcej niż późniejsze, bo nowa osoba dopiero buduje obraz firmy i sprawdza, czy to, co usłyszała na rekrutacji, było prawdą. Źle poprowadzony start potrafi zmarnować całą wcześniejszą pracę: ktoś, kto przez miesiąc nie wie, czego się od niego oczekuje, pracuje ostrożnie, pyta coraz rzadziej i przed końcem okresu próbnego może szukać czegoś innego.

Większości problemów z tej historii da się uniknąć, jeśli ktoś zajmie się nimi tydzień wcześniej. Ten moduł opisuje przygotowanie, pierwszy tydzień i trzy punkty kontrolne w ciągu 90 dni.

## 1. Dzień 0 (przed startem): bez wpadek logistycznych

Dzień 1 nie powinien polegać na czekaniu na konta i uprawnienia. Każdy dzień oczekiwania na dostęp to dzień, w którym nowa osoba nie może nic zrobić i czuje, że nikt się jej nie spodziewał. Tydzień przed startem odhacz razem z IT i zespołem checklistę przedstartową (pełna wersja w [szablonie onboardingu 30/60/90](szablony/onboarding-30-60-90.md)):

- gotowy sprzęt, działające konto e-mail, komunikator, Git, Jira, VPN i dostęp do środowiska dev/staging,
- wypełniony kalendarz na 1. tydzień (powitanie z EM, sesja z *buddym*, krótka sesja domenowa z PM, pierwsze 1:1 w piątek),
- wybrane **pierwsze małe zadanie** (dobrze opisane, niskie ryzyko, konkretny efekt w aplikacji).

**Sesja domenowa** to rozmowa o tym, czym zajmuje się produkt i kto go używa. Programista, który wie, że pasażer na przystanku czeka na aktualną godzinę odjazdu, podejmuje lepsze decyzje niż ktoś, kto zna tylko nazwy tabel.

## 2. Rola *buddy'ego* i zasada „pierwszego wdrożenia w 1. tygodniu”

### Dlaczego *buddy* NIE powinien być kierownikiem (EM)?

**Buddy** to doświadczony członek zespołu (najlepiej mid lub senior z empatią), który przez pierwsze 30–60 dni jest pierwszym adresem dla nowej osoby. Ma ona w pierwszych tygodniach dziesiątki „głupich” pytań (*„Jak tu nazywacie ten serwis?”*, *„Który skrypt stawia lokalną bazę PostgreSQL?”*, *„Gdzie zamawiacie obiad?”*). Łatwiej je zadać komuś, kto nie ocenia jej pracy. EM decyduje o przedłużeniu umowy, więc każde pytanie do niego wygląda w głowie nowej osoby jak przyznanie się, że czegoś nie wie.

**Uwzględnij czas *buddy'ego* w planowaniu sprintu** (orientacyjnie 15–20% jego czasu przez pierwsze 2–3 tygodnie), inaczej każde pytanie będzie opóźniać jego własne zadania, a on zacznie odpowiadać „zerknę za dwie godziny”. *Buddy'ego* wybierz osobiście i zapytaj, czy chce nim być. Dla mida to dobra okazja, żeby ćwiczyć mentoring.

### Pierwszy PR na produkcji w 1. tygodniu

Mała zmiana pozwala przejść **w ciągu pierwszych 5 dni** całą ścieżkę: od postawienia środowiska lokalnego, przez napisanie drobnej zmiany (np. poprawa walidacji, drobny filtr w Angularze, dodanie brakującego logu lub testu w Go) i *code review*, aż po wdrożenie na produkcję. Przy okazji wychodzi na jaw, czego brakuje w dostępach i instrukcjach, a nowa osoba widzi, jak wygląda wasz proces, lepiej niż z dowolnego opisu. Jeśli wdrożenia odbywają się u was rzadziej, celem niech będzie zmergowany PR.

To cel dla zespołu, a nie test dla nowej osoby. Powiedz to wprost. Jeśli PR nie trafi na produkcję, bo przez trzy dni brakowało dostępu, problem jest po waszej stronie.

Poproś też każdą nową osobę o **poprawienie instrukcji uruchomienia (`README.md`)** tam, gdzie sama utknęła. Nowa osoba widzi braki, których zespół już nie zauważa, i ma tę przewagę tylko przez kilka tygodni.

## 3. Onboarding — źle vs dobrze

Obie wersje pierwszego dnia mogą być tak samo życzliwe. Różni je to, czy nowa osoba po tej rozmowie wie, co ma zrobić w tym tygodniu i do kogo pójść, gdy utknie.

### Źle („wrzucenie na głęboką wodę” lub „czytanie wiki przez 2 tygodnie”)

> **EM (dzień 1):** „Cześć, witamy w zespole. Masz tu link do wiki, przeklikaj sobie architekturę SIP, a w poniedziałek wrzucimy cię na sprint i dostaniesz moduł rozliczeń do rozbudowy. Jakby co, pytaj.”

**Skutek:** przez pierwszy tydzień nowa osoba czyta nieaktualne strony, a w drugim dostaje duży moduł, choć nie zna jeszcze konwencji zespołu ani osób, które mogłyby pomóc. Czytanie bez zadania szybko się rozmywa, bo nie wiadomo, co z przeczytanych rzeczy jest ważne. Duże zadanie bez kontekstu kończy się tygodniami ciszy.

### Dobrze (struktura 30/60/90 + jasne wsparcie)

> **EM (dzień 1, 30 min):** „Witamy na pokładzie. Przygotowaliśmy dla ciebie [plan 30/60/90](szablony/onboarding-30-60-90.md), żebyś dokładnie wiedział, czego oczekujemy — i czego **nie** oczekujemy — w pierwszym kwartale. W pierwszym tygodniu celem nie jest szybkość, tylko uruchomienie środowiska, poznanie zespołu i wdrożenie jednego małego, bezpiecznego PR-a razem z twoim *buddym* Tomkiem. W piątek o 14:00 mamy nasze pierwsze 1:1, żeby sprawdzić, co było jasne, a co cię blokowało. Po 30, 60 i 90 dniach zrobimy krótki przegląd tego planu, więc decyzja po okresie próbnym nie będzie niespodzianką dla żadnej ze stron.”

Zdanie o tym, czego **nie** oczekujesz, zdejmuje presję, która inaczej sama się pojawia. Nowa osoba, zwłaszcza senior, często zakłada, że powinna od razu pokazać, ile jest warta.

## 4. Cele 30 / 60 / 90 dni i ocena okresu próbnego bez zaskoczeń

Cele w tym planie rosną od rozumienia, przez samodzielność, do własnej inicjatywy. Konkretne zadania dopasuj do poziomu: od juniora po 90 dniach oczekuje się mniej niż od seniora, i ma to być zapisane w planie, a nie domyślane.

```mermaid
flowchart LR
    D30["Dni 1–30<br/>Kontekst i pierwszy PR<br/>(poznanie domeny, narzędzi,<br/>check-in nr 1)"] --> D60["Dni 31–60<br/>Rosnąca samodzielność<br/>(pełny cykl zadania, CR,<br/>shadowing, check-in nr 2)"]
    D60 --> D90["Dni 61–90<br/>Pełny rytm zespołu<br/>(własna mini-inicjatywa,<br/>rotacja, decyzja po próbnym)"]
```

***Shadowing*** to towarzyszenie komuś przy pracy, np. przy dyżurze, bez przejmowania odpowiedzialności.

- **Check-in po 30 dniach** służy głównie sprawdzeniu, czy **my jako firma** dowieźliśmy dobry start. Pytaj: *„Co okazało się inne niż w obrazie z rekrutacji?”*. Odpowiedzi mówią, co poprawić zarówno w onboardingu, jak i w ogłoszeniu.
- **Check-in po 60 dniach** to najważniejszy punkt kontrolny przed końcem okresu próbnego. Jeśli widzisz poważne luki wobec oczekiwań roli, **powiedz to najpóźniej w 60. dniu**, a nie w 88., kiedy zostają dwa dni na decyzję. Zostaje wtedy czas na poprawę.
- **Przegląd po 90 dniach** to podsumowanie realizacji planu, zebranie 3 obserwacji „świeżym okiem” (co w dziale możemy usprawnić) i płynne przejście do regularnego rytmu rozwoju na 1:1.

Sprawdź daty z HR. Umowa na okres próbny trwa najwyżej 3 miesiące i kończy się sama, a przy krótszej planowanej umowie może trwać tylko miesiąc lub dwa. Plan 30/60/90 trzeba wtedy skrócić. Decyzję o dalszej umowie podejmij przed ostatnim dniem.

> **Pułapka:** przedłużanie współpracy po okresie próbnym z nadzieją „jakoś to będzie”, mimo że po 90 dniach z jasnym wsparciem osoba wyraźnie nie radzi sobie z podstawami roli. Okres próbny jest po to, by zweryfikować dopasowanie z obu stron — decyzja po 90 dniach jest trudna, ale odkładanie jej zwykle kończy się tym samym problemem po roku.

## Ćwiczenia

W obu sytuacjach zacznij od pytania, co w tym przypadku zależy od ciebie.

### Dylemat 1: Świetny senior, ale po 45 dniach wciąż nie wypchnął kodu
Od zatrudnienia doświadczonego Seniora (Go + PostgreSQL) minęło 6 tygodni: jest miły, bierze udział w spotkaniach, czyta kod, ale wciąż nie otworzył ani jednego PR-a — na daily mówi: *„Jeszcze analizuję wszystkie zależności w systemie SIP, chcę mieć pewność, że niczego nie zepsuję”*. Jak reagujesz?

### Dylemat 2: Nowa osoba zgłasza na 30-dniowym check-inie, że *buddy* nie ma dla niej czasu
Podczas przeglądu po 30 dniach nowa developerka Angulara mówi: *„Zespół jest fajny, ale mój buddy jest tak zawalony zadaniami przed wydaniem, że za każdym razem, gdy pytam o coś w kodzie, słyszę 'zerknę za dwie godziny', a potem dzień mija. Czuję się jak intruz”*. Co robisz natychmiast i co zmieniasz w procesie?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i działanie
Możliwa przyczyna to **obawa przed pierwszym niedoskonałym PR-em**: od seniora oczekuje się dużo, więc woli poczekać. Sprawdź też inne: brak dostępu, niejasne zadania, zespół, który nie odpowiada na pytania.
- **Co robisz na 1:1:** mówisz, co widzisz, i zmniejszasz zadanie: *„Widzę, że bardzo dokładnie analizujesz system — to cenna cecha, ale w naszym zespole nie oczekujemy od ciebie idealnej znajomości całego SIP przed pierwszym kodem. Zacznijmy do końca tego tygodnia od jednego małego, dobrze opisanego PR-a (np. 1–2 dni pracy) — mniejsze kroki dadzą ci szybszy feedback od zespołu i szybciej poznasz kod w praktyce niż samo czytanie. Wybierzmy ten ticket razem dzisiaj”*.
- Jeśli mimo zdjęcia presji i małego zadania po kolejnych 2 tygodniach problem trwa, traktujesz to jako poważny sygnał przed check-inem 60-dniowym.

Zauważ też, że w szóstym tygodniu to już spóźniona reakcja: cel z pierwszego tygodnia nie został dotrzymany i nikt tego nie podjął. Sprawdź, co zawiodło w twoim rytmie 1:1.

#### Dylemat 2 — analiza i kroki
Zawiódł **proces, za który odpowiadasz ty**, a nie *buddy*. Dostał nową rolę, ale nadal ma pełny zakres zadań w sprincie.
1. **Natychmiast:** przepraszasz nową osobę za to tarcie i umawiasz stałe okno 2 × 20 minut dziennie (np. 10:30 i 14:30) przeznaczone wyłącznie na jej pytania — albo zmieniasz *buddy'ego* na osobę, która realnie ma teraz przestrzeń.
2. **Rozmowa z obecnym *buddym*:** bez obwiniania sprawdzasz jego obciążenie i zdejmujesz z niego część zadań sprintu (lub zwalniasz go z roli *buddy'ego*, jeśli ma krytyczny deadline).
3. **Zmiana systemowa:** od kolejnej rekrutacji wpisujesz 20% bufora czasowego dla *buddy'ego* w kalkulatorze *capacity* sprintu.

</details>

### Zadanie w terenie
Skopiuj [szablon onboardingu 30/60/90](szablony/onboarding-30-60-90.md) i dostosuj go do specyfiki twojego działu (dopisz konkretne narzędzia, repozytoria i osoby do poznania w 2. tygodniu). Zapytaj osobę, która dołączyła do was najpóźniej, co najbardziej bolało w jej pierwszym miesiącu — i dopisz poprawkę do checklisty „przed dniem 1”.

## Ściągawka

| Etap | Zasada | Narzędzie |
|------|-----------------|-----------|
| Przed dniem 1 | Bez czekania na sprzęt, VPN i dostępy; gotowy kalendarz 1. tygodnia | Checklista przedstartowa w [onboarding-30-60-90.md](szablony/onboarding-30-60-90.md) |
| Tydzień 1 | Dedykowany *buddy* (z buforem w sprincie) + pierwszy mały PR na produkcję + poprawka `README` | Pierwsze małe zadanie niskiego ryzyka |
| Dzień 30 / 60 | Dwustronne check-iny — problemy wykrywaj i nazywaj najpóźniej w 60. dniu | Rozmowa oparta na celach z planu |
| Dzień 90 | Zamknięcie okresu próbnego bez niespodzianek + 3 obserwacje „świeżym okiem” | Przejście do celów rozwojowych w 1:1 |

## Podsumowanie

1. Dobry onboarding zaczyna się tydzień **przed** przyjściem nowej osoby — od działającego sprzętu, dostępów i wybranego pierwszego małego zadania.
2. *Buddy* (z realnym czasem w sprincie) i pierwsze wdrożenie na produkcję w 1. tygodniu ułatwiają wejście w rytm zespołu.
3. Jawne cele 30/60/90 sprawiają, że ocena okresu próbnego opiera się na ustaleniach znanych obu stronom.
4. Druga część tutorialu (**Delivery**) dotyczy planowania, standardów inżynierskich i reagowania na incydenty.

<!-- nawigacja -->

---

**Poprzedni moduł:** [8. Rekrutacja inżynierów: profil, *scorecard* i rozmowa](08-rekrutacja-od-a-do-z.md) · **Następna część:** [2. Procesy, dostarczanie i jakość w skali działu (Delivery)](../02-dostarczanie/01-planowanie-kwartalne-capacity.md) · [Spis treści](../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
