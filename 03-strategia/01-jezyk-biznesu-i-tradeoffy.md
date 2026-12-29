---
id: "01"
title: "Tłumaczenie technologii na biznes i mówienie „nie”"
difficulty: "intermediate"
section: "03-strategia"
prerequisites:
  - "02-dostarczanie/01-planowanie-kwartalne-capacity.md"
  - "02-dostarczanie/04-dlug-techniczny-w-praktyce.md"
---

# 1. Tłumaczenie technologii na biznes i mówienie „nie”

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [1. Planowanie kwartalne i *capacity*](../02-dostarczanie/01-planowanie-kwartalne-capacity.md), [4. Zarządzanie długiem technicznym](../02-dostarczanie/04-dlug-techniczny-w-praktyce.md)
- **Cele nauki:**
  1. Zamieniać problemy i inicjatywy techniczne na język zrozumiały dla biznesu: **ryzyko, czas, pieniądze i wynik klienta**.
  2. Zamiast mówić „nie da się”, negocjować kompromisy (*trade-offy*) między zakresem, czasem i zasobami.
  3. Budować zaufanie zarządu i interesariuszy przez dotrzymywanie terminów i wczesne informowanie o ryzyku.

---

Wchodzisz na spotkanie z zarządem, żeby zdobyć 3 tygodnie czasu zespołu Go/PostgreSQL na przebudowę warstwy połączeń i dodanie testów obciążeniowych systemu SIP. Zaczynasz mówić: *„Mamy problem z `autovacuum` i brakiem indeksów pokrywających, `pgxpool` nam się wysyca przy goroutines, a bez refaktoringu tego repozytorium wzrośnie sprzężenie”*. Po 30 sekundach prezes patrzy w telefon, dyrektor handlowy wzdycha, a na koniec słyszysz: *„To bardzo ciekawe, ale na razie skupmy się na nowych funkcjach dla klientów”*.

Zarząd nie usłyszał, **co się stanie, jeśli tych trzech tygodni nie będzie**, więc nie miał czego rozważyć. Kierownik działu musi umieć to powiedzieć (zob. też [Winda Architekta w tutorialu System Design](../../system-design-tutorial/03-architektura/13-team-lead-do-architekta.md)): jaki jest skutek problemu, ile kosztuje jego usunięcie i jaka decyzja jest potrzebna.

W tej części **biznes** to skrót na ludzi, którzy decydują o pieniądzach, priorytetach i umowach: zarząd, sprzedaż, produkt. **Interesariusze** (*stakeholders*) to szerzej wszyscy, na których twoja praca wpływa i którzy mają na nią wpływ. Nie są mniej inteligentni od programistów. Mają inne pytania i mało czasu na każde z nich.

## 1. Słownik tłumaczenia: Maszynownia → Zarząd

Zanim pójdziesz na rozmowę z biznesem, odpowiedz na pytanie: **jaką korzyść albo jakie ryzyko w złotówkach, czasie lub umowach z klientem to oznacza?**

Pomaga przejść po kolei przez pięć ogniw: *co jest nie tak technicznie → co się przez to stanie → kogo to dotknie → kiedy → ile kosztuje zapobieżenie*. Zarządowi wystarczą cztery ostatnie. Pierwsze trzymasz w zanadrzu na pytania.

| Język techniczny (nie działa u biznesu) | Język biznesu (otwiera budżet i czas) |
|-----------------------------------------|---------------------------------------|
| „Musimy zaktualizować PostgreSQL i Angulara, bo mamy stary stos.” | „Obecna wersja traci poprawki bezpieczeństwa w Q4 — bez aktualizacji (5 dni pracy) nie przejdziemy audytu bezpieczeństwa w dwóch nadchodzących przetargach.” |
| „Nasza pula połączeń `pgx` wysyca się przy większym ruchu.” | „Przy obecnym ruchu 6 miast system działa stabilnie, ale po podłączeniu 2 kolejnych miast w październiku w godzinach szczytu czas odpowiedzi panelu przekroczy 10 s i naruszymy zapisy SLA z karami umownymi.” |
| „Brakuje nam testów integracyjnych w Go i mamy dług w CI.” | „Każde wdrożenie wymaga dziś 2 dni ręcznego testowania i co 7. wydanie kończy się awaryjną poprawką. Po 2 tygodniach inwestycji skrócimy czas dostarczania zmian z tygodnia do 1 dnia.” |

**SLA** (*Service Level Agreement*) to zapisany w umowie poziom usługi, np. dostępność albo czas odpowiedzi, którego niedotrzymanie może kosztować.

Liczby w prawej kolumnie muszą pochodzić z pomiaru albo być wyraźnie nazwane szacunkiem. Jeśli obiecasz „1 dzień”, a po inwestycji będą trzy, następnym razem trudniej będzie ci uwierzyć. To samo dotyczy ryzyka: tłumaczenie nie polega na straszeniu. Po dwóch zapowiedzianych katastrofach, które nie nadeszły, trzeciego ostrzeżenia nikt nie potraktuje poważnie.

Nie każdą pracę techniczną trzeba tak uzasadniać. Bieżące utrzymanie i drobny dług powinny mieścić się w stałej puli ustalonej przy planowaniu kwartalnym. Osobnej rozmowy wymagają rzeczy, które zmieniają plan.

## 2. Sztuka mówienia „nie” przez opcje (*Yes, if…*)

Suche **„Nie da się”** kończy rozmowę. **„Jasne, zrobimy wszystko”** odbiera ci wiarygodność miesiąc później, gdy termin mija.

Zamiast tego użyj formuły **„Tak, pod warunkiem że… (wybierzmy kompromis)”**, opartej na trzech zmiennych: **Zakres – Czas – Zasoby**. ***Trade-off*** to wymiana: poprawiasz jedno kosztem drugiego. Jeśli termin jest sztywny i ludzi nie przybywa, musi ustąpić zakres. Testów i bezpieczeństwa nie tniemy, bo koszt błędów wraca zwykle jeszcze przed końcem projektu. Zasoby też mają granicę: nowe osoby trzeba wdrożyć, więc dołożenie ich pod koniec projektu często go opóźnia.

### Rozmowa z dyrektorem o nierealnym terminie — źle vs dobrze

Dyrektor sprzedaży przychodzi w połowie sierpnia: *„Wygrywamy duży kontrakt, jeśli do 15 września dowieziemy pełny nowy moduł rozliczeń + integrację z systemem księgowym klienta”*. Wiesz, że pełny zakres to 8 tygodni pracy.

#### Źle (sucha odmowa albo nierealna obietnica)
- **Odmowa:** *„Nie ma szans, to jest 8 tygodni pracy, nie wyrobimy się na 15 września.”* → Dyrektor idzie do prezesa z komunikatem „IT blokuje sprzedaż”.
- **Obietnica:** *„Spróbujemy, najwyżej ludzie posiedzą po godzinach i odpuścimy testy.”* → 15 września oddajecie system z błędami, a zespół jest przemęczony.

#### Dobrze (3 konkretne opcje biznesowe z ceną każdej)
> **EM:** „Rozumiem wagę tego kontraktu — sprawdźmy wspólnie, jak możemy pomóc wam go wygrać bez składania obietnicy, której nie dowieziemy. Pełny zakres to 8 tygodni, a do 15 września mamy 4 tygodnie. Widzę trzy realne opcje:
> - **Opcja A (MVP na 15 września — rekomendowana):** na 15.09 dostarczamy gotowy moduł rozliczeń z eksportem CSV kompatybilnym z księgowością klienta; pełną automatyczną integrację API dowozimy 5 tygodni później (20 października). To pozwala uruchomić klienta w terminie.
> - **Opcja B (przesunięcie innego projektu):** przesuwamy 2 seniorów z projektu X (co opóźni projekt X o 3 tygodnie) — wtedy na 15.09 zdążymy z rozliczeniami i połową integracji API.
> - **Opcja C (pełny zakres bez cięć):** dowozimy całość na 15 października bez naruszania obecnych zobowiązań.
>
> Która z tych opcji najlepiej wpisuje się w rozmowy z klientem?”

**MVP** (*Minimum Viable Product*) to najmniejsza wersja, która daje klientowi realny pożytek. Tutaj rozliczenia działają, tylko dane do księgowości przenosi się plikiem.

**Dlaczego to działa?** **Każda opcja ma podaną cenę**, więc dyrektor może wybrać z klientem tę, która najmniej przeszkadza. W opcji A ceną jest to, że pełna integracja przychodzi później niż w C, bo eksport CSV to dodatkowa praca. Zanim przedstawisz warianty, sprawdź je z zespołem i PM-em: opcja, której nie możecie wykonać, jest tylko kolejną obietnicą. Opcja B ma sens, jeśli przesuwani seniorzy znają ten obszar.

Czasem uczciwa odpowiedź to po prostu „nie”: gdy żądanie łamie prawo, naraża dane klientów albo żaden wariant nie mieści się w terminie. Powiedz to wprost i podaj powód. Nie dorabiaj opcji na siłę.

## 3. Zaufanie buduje się przez przewidywalność

Złą wiadomość („to zajmie 6 tygodni, nie 3”) da się uwzględnić w planach. Najbardziej szkodzą **powtarzające się zaskoczenia w ostatniej chwili** („przez 5 tygodni mówiliście, że wszystko gra, a dzień przed wdrożeniem prosicie o kolejne 3 tygodnie”).
- Dawaj przedziały zamiast fałszywej precyzji (np. *„4–6 tygodni, po pierwszym tygodniu analizy zawęzimy do ±3 dni”*). Na początku wiecie o zadaniu najmniej, więc pojedyncza data udaje wiedzę, której jeszcze nie ma.
- Jeśli termin jest zagrożony — powiedz o tym, **gdy tylko widzisz ryzyko** (nie czekaj, aż „może się uda nadrobić”).

## Ćwiczenia

Zanim otworzysz rozwiązania, napisz swoją odpowiedź w takiej formie, w jakiej padłaby na spotkaniu. Potem sprawdź, czy zrozumiałby ją ktoś, kto nie wie, czym jest migracja bazy.

### Dylemat 1: „Dlaczego prosta zmiana pola zajmuje aż 4 dni?!”
Prezes na spotkaniu dziwi się z lekką irytacją: *„Przecież to jest tylko jedno nowe pole 'NIP odbiorcy' w formularzu. Czemu zespół wycenił to na 4 dni zamiast 2 godzin?”*. Wiesz, że pole przechodzi przez walidację w Angularze, API w Go, migrację PostgreSQL na 10-milionowej tabeli bez blokowania ruchu, 3 raporty PDF i testy. Jak odpowiadasz spokojnie, bez defensywy i żargonu?

### Dylemat 2: Dwa „najważniejsze” priorytety naraz
W poniedziałek prezes mówi ci, że absolutnym priorytetem #1 firmy jest stabilność obecnego SIP przed sezonem jesiennym. We wtorek wiceprezes ds. produktu prosi o natychmiastowe przerzucenie całego zespołu na prototyp nowej aplikacji dla inwestora. Jak rozgrywasz sprzeczne polecenia?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
- **Błąd:** obrażenie się (*„Jak pan myśli, że to takie proste, to proszę samemu napisać”*) albo wykład o `ALTER TABLE`, blokadach i MVCC.
- **Dobra odpowiedź (krótka, przejrzysta dekompozycja wartości):**
  *„Samo dodanie pola na ekranie rzeczywiście zajmuje 2 godziny. Reszta to bezpieczeństwo danych naszych obecnych klientów: musimy bez wyłączania systemu dopisać to pole do bazy z 10 mln rekordów, zapewnić spójność w trzech raportach księgowych i automatycznie przetestować, czy nie zepsuło to eksportów dla obecnych miast. Jeśli wystarczy nam samo zapisywanie pola bez raportów PDF na teraz — możemy zrobić to w 1,5 dnia, a raporty dołożyć w kolejnym tygodniu. Który wariant wybieramy?”*

Zanim to powiesz, sprawdź z zespołem, z czego naprawdę składają się te 4 dni. Samo dodanie kolumny dopuszczającej `NULL` jest w PostgreSQL szybkie także na dużej tabeli, choć na chwilę wymaga wyłącznej blokady. Drogie bywają uzupełnianie starych wierszy, indeksy, ograniczenia, raporty i testy. Nie uzasadniaj wyceny rozmiarem tabeli, jeśli to nie on kosztuje.

#### Dylemat 2 — analiza i działanie
Nie próbuj po cichu robić obu rzeczy naraz: obie się opóźnią, a nikt nie będzie wiedział dlaczego.
- Zamiast tego **zestawiasz oba priorytety na jednym krótkim spotkaniu (lub jednym mailu) do obu decydentów naraz**:
  *„Mamy obecnie dwa ważne cele zgłoszone na ten miesiąc: (1) stabilizację SIP przed sezonem oraz (2) prototyp dla inwestora. Przy naszym obecnym zespole możemy dowieźć oba, ale sekwencyjnie (albo jeden w pełnym zakresie, a drugi w okrojonym). Który z nich ma wyższy priorytet na najbliższe 3 tygodnie, żebyśmy mogli jednoznacznie ustawić pracę zespołów?”*
  Decyzję podejmują wtedy osoby, które mogą ją podjąć, i obie wiedzą o jej skutkach.

Opisz fakty tak, żeby żadna z osób nie wyszła na tę, która namieszała. Do czasu decyzji zespół potrzebuje domyślnego kierunku, więc go podaj: *„Do czwartku pracujemy nad stabilizacją, bo to ostatnie ustalenie z zarządu”*.

</details>

### Zadanie w terenie
Wybierz jeden obecny problem techniczny ze swojego działu (dług, narzędzie, ryzyko wydajnościowe) i zapisz go w dwóch wersjach: (1) taka, jaką usłyszeliby programiści, (2) 3-zdaniowy komunikat dla zarządu bez nazw technologii, z kosztem, ryzykiem i 2 opcjami decyzji.

## Ściągawka

| Zasada komunikacji z biznesem | W praktyce |
|-------------------------------|------------|
| Tłumacz na język wartości | Koszt · czas · ryzyko SLA/bezpieczeństwa · wpływ na klienta |
| Mów „nie” przez opcje | Zamiast „nie da się” → 2–3 warianty (MVP / przesunięcie / dłuższy czas) |
| Zaufanie = przewidywalność | Przedziały + wczesne sygnalizowanie ryzyk |
| Sprzeczne priorytety z góry | Przedstaw oba decydentom naraz i poproś o kolejność |

## Podsumowanie

1. Biznes nie potrzebuje wykładu o Go i PostgreSQL — potrzebuje jasnych opcji z ceną i ryzykiem, żeby móc podjąć dobrą decyzję.
2. Formuła **„Tak, pod warunkiem że…”** z 2–3 konkretnymi wariantami pozwala rozmawiać o kompromisie zamiast o odmowie.
3. Kolejny moduł dotyczy współpracy „w bok”: z Product Managerem, Sprzedażą, Operacjami i Bezpieczeństwem.

<!-- nawigacja -->

---

**Poprzednia część:** [2. Procesy, dostarczanie i jakość w skali działu (Delivery)](../02-dostarczanie/08-jakosc-testy-i-odpowiedzialnosc.md) · **Następny moduł:** [2. Zarządzanie „w bok”: Produkt, Sprzedaż, Operacje, Bezpieczeństwo](02-wspolpraca-z-produktem-i-dzialami.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
