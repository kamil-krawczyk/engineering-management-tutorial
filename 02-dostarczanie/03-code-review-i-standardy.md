---
id: "03"
title: "Code review i standardy inżynierskie w skali działu"
difficulty: "beginner"
section: "02-dostarczanie"
prerequisites:
  - "01-ludzie/03-feedback-i-docenianie.md"
---

# 3. Code review i standardy inżynierskie w skali działu

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [3. Dawanie i przyjmowanie feedbacku (model SBI)](../01-ludzie/03-feedback-i-docenianie.md)
- **Cele nauki:**
  1. Przejść z osobistego sprawdzania każdego PR-a do zasad *code review*, które działają bez ciebie.
  2. Wprowadzić limity wielkości PR, SLA czasu reakcji i automatyzację w CI, która kończy spory o styl.
  3. Pisać konkretne komentarze (*Conventional Comments*) i rozstrzygać paty.
  4. Ustalić zasady korzystania z asystentów AI i sprawdzać ich wpływ na liczbach, a nie na wrażeniach.

---

W 4-osobowym zespole Tech Lead może czytać każdy PR. Teraz kierujesz dwoma zespołami (11 osób, trzy repozytoria Go/Angular). PR-y czekają na recenzję po 3 dni, juniorzy boją się wysyłać kod, bo wraca z 40 komentarzami o średnikach i nazwach zmiennych, a wielkie PR-y po 1800 linii dostają „LGTM” (*looks good to me*, „wygląda dobrze”) po dwóch minutach i psują produkcję.

***Code review***, czyli recenzja kodu, to przeczytanie czyjejś zmiany przez drugą osobę, zanim trafi do głównej gałęzi. Ma wyłapać błędy, ale też rozprowadzać wiedzę: po roku recenzowania więcej osób rozumie więcej części systemu. Przy twojej skali **nie przeczytasz każdej zmiany**. Możesz natomiast ustalić z zespołem zasady, dzięki którym recenzje są szybkie i dotyczą tego, co ważne.

Recenzje są też miejscem, w którym zespół codziennie widzi, jak ludzie się do siebie odnoszą. Złe zasady spowalniają dostarczanie i zniechęcają młodsze osoby, brak zasad przepuszcza błędy na produkcję. Moduł obejmuje cztery filary sprawnej recenzji, sposób pisania komentarzy, rozstrzyganie sporów o drobiazgi i zasady korzystania z asystentów AI.

## 1. Cztery filary zdrowego systemu *Code Review*

Dokument z zasadami do skopiowania znajdziesz w [standardzie code review](szablony/standard-code-review.md). Opiera się na czterech zasadach. Kolejność nie jest przypadkowa: każda zdejmuje z recenzenta inny rodzaj zbędnej pracy.

**1. Automatyzacja, zanim człowiek spojrzy na kod.** Wszystko, co da się sprawdzić maszynowo (`gofmt`, `golangci-lint`, `eslint`, `prettier`, testy, sprawdzenie migracji SQL), sprawdza **CI**, czyli automat uruchamiany po każdej zmianie. Recenzent zajmuje się logiką, architekturą, bezpieczeństwem, obsługą błędów i czytelnością. Spór o styl rozstrzyga się raz, w konfiguracji narzędzia, i nikt nie musi potem wypominać tego koledze.

**2. Małe PR-y (cel: do 300–400 linii).** W PR-ze na 150 linii recenzent może prześledzić logikę. Przy 1500 liniach zwykle przegląda go pobieżnie i zatwierdza, bo rzetelne przeczytanie zajęłoby pół dnia. Limit jest orientacyjny: zmiana nazwy w 60 plikach może mieć 800 linii i być łatwa, a 40 linii obsługi blokad w bazie trudne. Ucz zespół dzielenia dużych funkcji na małe, bezpieczne kroki, np. osobny PR na refaktoring i osobny na nową funkcję albo kod schowany za *feature flagą* (przełącznikiem), który można zmergować, zanim funkcja będzie gotowa.

**3. Jasne SLA czasu reakcji (np. maks. 4 godziny robocze).** Gdy PR czeka, autor zaczyna kolejne zadanie, a po dwóch dniach wraca do kodu, którego już dobrze nie pamięta. Rośnie też ryzyko konfliktów z główną gałęzią. Recenzje „od razu” mają z kolei własny koszt, bo przerywają pracę innym (zob. [*maker's schedule*](02-praca-nieplanowana-i-priorytety.md)). Dlatego umówcie się na stałe pory: **rano i po obiedzie najpierw domykamy cudze PR-y, dopiero potem bierzemy nowy ticket**. Cztery godziny to ambitny cel; wytyczne Google mówią, że odpowiedź nie powinna zająć dłużej niż jeden dzień roboczy.

**4. Jasne etykiety komentarzy (*Conventional Comments*).** Odróżnianie `blocker:` od `suggestion:` i `nit:` (od *nitpick*, czepianie się drobiazgu) mówi autorowi, co musi poprawić przed mergem, a co jest propozycją. Bez etykiet ostrożny junior poprawia wszystko, a pewny siebie senior ignoruje także to, czego nie powinien.

## 2. Komentarze w *code review* — źle vs dobrze

### Źle (atak personalny, brak „dlaczego” i mieszanie drobiazgów z błędami)

> **Recenzent:** „Źle to napisałeś. Zmień nazwę tej funkcji, użyj tutaj pętli `for` zamiast `map`, no i czemu nie ma timeoutu na bazie? Do poprawy.”

**Skutek:** autor czuje się atakowany, nie wie, czy zmiana nazwy jest obowiązkowa, a brak timeoutu, najważniejsza uwaga, ginie między dwiema uwagami o stylu.

### Dobrze (konkret, prefiks, „dlaczego” i docenienie)

> **Recenzent:**
> - `blocker:` Brakuje `context.WithTimeout` przy tym zapytaniu do PostgreSQL — jeśli tabela się zablokuje, ten handler przytrzyma połączenie w nieskończoność i wysyci pulę. Dodajmy proszę timeout z konfiguracji (np. 5 s) i krótki test z anulowanym kontekstem.
> - `nit:` Nazwa `processData` jest dość ogólna — może `calculateDailySettlement`? Zostawiam tobie.
> - `praise:` Bardzo czytelne wydzielenie walidacji do osobnej funkcji, świetnie się to czyta.

**Dlaczego to działa?** Uwagi dotyczą kodu, wiadomo, która blokuje merge, a `praise:` mówi, co warto powtórzyć. Komentarz blokujący ma trzy części: co jest nie tak, jaki będzie skutek i co proponujesz. Ta środkowa uczy najwięcej, bo pozwala autorowi zauważyć podobne miejsca samodzielnie. Słowa „w nieskończoność” są skrótem: połączenie będzie zajęte, dopóki nie zwolni się blokada, nie rozłączy się klient albo nie zadziała inny limit, np. `statement_timeout`.

Kiedy recenzent nie rozumie, dlaczego coś jest zrobione w określony sposób, lepiej napisać `question:` niż z góry zakładać błąd. Autor często wie coś, czego nie widać w diffie.

## 3. Jak rozstrzygać paty (*bikeshedding*)

***Bikeshedding*** to długie spory o drobiazgi. Nazwa pochodzi od obserwacji Parkinsona: komisja zatwierdzająca elektrownię atomową dyskutuje o kolorze wiaty na rowery, bo na reaktorze mało kto się zna, a o wiacie każdy ma zdanie. W recenzji wygląda to jak 20 komentarzy o to, czy plik ma być w folderze `utils` czy `helpers`. Pomaga **reguła 3 wymian**:

- Jeśli pod jednym wątkiem padły 3 komentarze bez zbliżenia stanowisk, **kończycie pisanie**. Autor i recenzent dzwonią do siebie na 5 minut (albo proszą Tech Leada o rozstrzygnięcie). Ustalenie dopisują w wątku, żeby inni je widzieli.
- Jeśli dyskusja dotyczy sprawy powtarzalnej (jak nazywamy testy, jak obsługujemy błędy HTTP w Go), zamieniacie wynik rozmowy w 2-zdaniowy wpis w standardzie zespołu lub nową regułę lintera, żeby nie wracać do tego samego sporu.

> **Pułapka:** wymóg akceptacji każdego PR-a przez jednego „głównego architekta” lub ciebie jako EM-a. Jeśli jedna osoba musi kliknąć *Approve* w 10-osobowym dziale, wszystkie zmiany czekają na nią, także podczas jej urlopu. Włączaj juniorów i midów do czytania PR-ów (poznają wtedy kod i konwencje), a dla krytycznych obszarów (schemat bazy, bezpieczeństwo) użyj pliku `CODEOWNERS`, który przypisuje fragmenty repozytorium do recenzentów, i wskaż w nim grupę 2–3 osób, nie jedną osobę.

## 4. Narzędzia AI w zespole

**Asystent AI** w kodowaniu to narzędzie oparte na modelu językowym: podpowiada kod w edytorze albo, jako **agent**, sam czyta repozytorium, wprowadza zmiany i uruchamia testy. Ludzie w twoim dziale najpewniej już z takich korzystają. Jeśli nie ustalisz zasad, każdy ustali własne, także co do tego, jakie dane wysyła na zewnątrz.

### Cztery zasady na start

1. **Autor odpowiada za cały PR**, także za fragmenty wygenerowane. „Tak zaproponował asystent” nie jest wyjaśnieniem. Jeśli ktoś nie umie powiedzieć, dlaczego kod działa, PR nie jest gotowy.
2. **Dane i dostęp:** lista dopuszczonych narzędzi i planów (różnią się tym, co dostawca robi z przesłaną treścią), zakaz wklejania danych osobowych, sekretów i kodu klientów, którego umowa nie pozwala udostępniać. Agentowi daj tylko te uprawnienia, których potrzebuje; dostępu do produkcji nie potrzebuje.
3. **Recenzja bez zniżek.** Wygenerowany kod wygląda porządnie, więc łatwo go przepuścić. Sprawdzaj to samo co zwykle, a szczególnie: czy wywoływane biblioteki i funkcje istnieją, czy nowa zależność jest potrzebna, czy testy sprawdzają zachowanie, a nie przepisują implementację.
4. **Małe PR-y tym bardziej.** Napisanie 2000 linii przestało być pracochłonne, a ich przeczytanie nie. Bez limitu wąskim gardłem staje się recenzent.

### Co z produktywnością

Własne wrażenie jest tu słabym miernikiem. W eksperymencie organizacji METR z pierwszej połowy 2025 r. doświadczeni programiści pracujący nad znanymi sobie projektami byli z AI o około 19% **wolniejsi**, a po badaniu oceniali, że AI przyspieszyło ich o 20%. Narzędzia od tego czasu się zmieniły i autorzy w 2026 r. uznali, że przyspieszenie jest dziś prawdopodobne, ale nowe badanie nie pozwala go wiarygodnie zmierzyć. Raport DORA 2025 pokazuje na danych ankietowych, że większe użycie AI idzie w parze z większą przepustowością dostarczania, lecz także z **większą niestabilnością**, i opisuje AI jako wzmacniacz tego, jak zespół już działa.

Dla ciebie wynika z tego jedno: nie obiecuj zarządowi procentów. Porównaj przed i po [*cycle time*, czas czekania na recenzję i odsetek nieudanych wdrożeń](05-metryki-dora-i-przeplyw.md), a nie liczbę linii ani to, jak często ktoś przyjmuje podpowiedź.

### Osoby na początku drogi

Junior z asystentem szybko dostarcza działający kod i może przez rok nie nauczyć się diagnozować, dlaczego przestał działać. Nie zakazuj narzędzia, tylko pilnuj nauki: część zadań diagnostycznych rozwiązujcie w parze bez podpowiedzi, na recenzji pytaj „dlaczego tak?”, a o to, co asystent wygenerował, niech ta osoba umie odpowiedzieć własnymi słowami. O zadaniach rekrutacyjnych mówi [moduł o rekrutacji](../01-ludzie/08-rekrutacja-od-a-do-z.md).

## Ćwiczenia

W pierwszym dylemacie oddziel to, co zrobisz dziś, od tego, co zmienisz po sprincie. Mieszanie tych dwóch rzeczy kończy się tym, że autor dostaje w czwartek wieczorem wykład o procesie.

### Dylemat 1: PR na 1800 linii tuż przed końcem sprintu
W czwartek o 16:00 (dzień przed demo) programista otwiera jeden PR na 1800 linii w Angularze i Go z opisem „Nowy moduł raportów”. Nikt z zespołu nie chce go dotknąć, bo boi się przegapić błędy, a PM liczy na demo jutro o 13:00. Co robisz teraz i co zmieniasz na przyszłość?

### Dylemat 2: „Rubber-stamping” (ślepe akceptowanie PR-ów)
Zauważasz po dwóch ostatnich błędach na produkcji, że dwaj koledzy z zespołu wzajemnie klikają sobie *Approve* w 90 sekund po otwarciu PR-a — bez żadnego pytania i bez sprawdzenia przypadków brzegowych. Jak reagujesz bez kontrolowania każdej recenzji?

### Dylemat 3: Junior nie umie wyjaśnić własnego PR-a
Junior przysyła w dwa dni funkcję, którą zwykle robiłby tydzień. Kod przechodzi testy. Na pytanie recenzenta, czemu jest tu blokada w transakcji, odpowiada: „asystent tak zrobił i działa”. Jak reagujesz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i kroki
- **Teraz (pragmatycznie):** nie każesz autorowi w czwartek wieczorem dzielić 1800 linii na 6 sztucznych PR-ów (to strata czasu). Zamiast tego robisz **30-minutowe przejście na żywo (*walkthrough*)**: autor pokazuje na ekranie architekturę zmiany dwóm recenzentom (backend + frontend), skupiając się na ścieżkach krytycznych (migracja SQL, obsługa błędów, uprawnienia). Jeśli wykryją poważne ryzyka, demo idzie ze stagingu, a wdrożenie na produkcję dopiero po poprawkach.
- **Na przyszłość (systemowo):** na retrospektywie sprawdzacie, *dlaczego* PR urósł do 1800 linii (zbyt duże zadanie? brak podziału przed kodowaniem?) i dodajecie regułę: przy zadaniu dłuższym niż 3 dni pracy planujemy podział na 2–3 mniejsze PR-y, **zanim** powstanie pierwsza linijka kodu.

Demo ze stagingu rozdziela dwie sprawy, które w tej sytuacji się zlały: pokazanie funkcji i wypuszczenie jej do użytkowników.

#### Dylemat 2 — analiza i działania
1. **Rozmowa 1:1 z obiema osobami (SBI):** pokazujesz konkretny błąd z produkcji, który przeszedł przez 90-sekundowe *review*, i pytasz o przyczynę (często nie jest nią lenistwo, lecz presja terminu albo zbyt duże obciążenie sprintu).
2. **Drobna zmiana systemowa:** rotacyjne przypisywanie recenzentów zamiast stałej pary (GitHub i GitLab potrafią przydzielać je automatycznie, np. po kolei) oraz krótka checklista w opisie PR: co przetestowano i jakie są ryzyka migracji.

Nie ustawiaj minimalnego czasu recenzji. Łatwo go obejść, otwierając kartę i idąc po kawę, a mierzy nie to, co trzeba.

#### Dylemat 3 — analiza i działanie
To nie jest przewinienie, tylko sygnał, że zabrakło zasady albo że nikt jej nie powiedział.
1. **Na PR-ze** recenzent nie zatwierdza i nie zawstydza: *„blocker: przejdźmy razem przez tę transakcję, zanim zmergujemy”*.
2. **W parze** junior sprawdza, co się dzieje bez blokady, najlepiej testem z dwoma równoległymi żądaniami. Po tym ćwiczeniu umie wyjaśnić kod albo go poprawić.
3. **Na 1:1** mówisz o oczekiwaniu wprost: szybkość cieszy, a odpowiedzialność za zrozumienie zostaje po jego stronie. Zapytaj też, czy tempo nie wynika z presji, żeby nadgonić resztę.
4. **W zespole** dopisujecie zasadę „autor umie wyjaśnić każdą linię” do standardu.

</details>

### Zadanie w terenie
Sprawdź w swoim repozytorium średni czas oczekiwania na pierwszą reakcję w ostatnich 10 PR-ach oraz ich średni rozmiar (w liniach). Skopiuj [standard code review](szablony/standard-code-review.md), omów go z zespołem na najbliższej retrospektywie i wybierz **jedną** rzecz do wdrożenia od poniedziałku (np. prefiksy `blocker:`/`nit:` lub SLA 4 h).

## Ściągawka

| Wymiar *Code Review* | Zdrowy standard działu | Antywzorzec |
|----------------------|------------------------|-------------|
| Styl i formatowanie | 100% w CI (lintery, formatter, testy) | Ręczne kłótnie o spacje i średniki |
| Wielkość PR | Cel ≤ 300–400 linii, opisane „dlaczego” i „jak przetestowano” | 2000 linii raz na tydzień |
| Czas reakcji | SLA ≤ 4 h robocze; najpierw domykamy PR-y, potem nowy ticket | PR wisi 4 dni |
| Komunikacja | Prefiksy (`blocker:`, `suggestion:`, `nit:`, `praise:`) + reguła 3 wymian | Etykiety personalne i niekończące się wątki |
| Kod z pomocą AI | Autor rozumie i odpowiada za całość; dopuszczone narzędzia i zakazane dane spisane | „Asystent tak zrobił i działa” |

## Podsumowanie

1. W większym dziale jakości pilnują **wspólne zasady *code review*** ([standard-code-review.md](szablony/standard-code-review.md)), a nie kierownik czytający każdy PR.
2. Automatyzacja w CI, małe PR-y, SLA czasu reakcji i prefiksy komentarzy skracają czekanie i zmniejszają liczbę sporów.
3. Przy asystentach AI autor nadal odpowiada za cały PR, a wpływ narzędzi oceniasz na metrykach zespołu, nie na wrażeniach.
4. Kolejny moduł dotyczy kodu, który już istnieje: długu technicznego.

<!-- nawigacja -->

---

**Poprzedni moduł:** [2. Praca nieplanowana, wsparcie i ochrona skupienia zespołu](02-praca-nieplanowana-i-priorytety.md) · **Następny moduł:** [4. Zarządzanie długiem technicznym i utrzymaniem](04-dlug-techniczny-w-praktyce.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
