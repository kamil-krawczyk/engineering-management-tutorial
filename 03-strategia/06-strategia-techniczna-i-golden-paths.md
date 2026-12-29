---
id: "06"
title: "Strategia techniczna działu i golden paths"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "03-strategia/05-praca-przez-tech-leadow.md"
---

# 6. Strategia techniczna działu i *golden paths*

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [5. Skalowanie działu: praca przez Tech Leadów](05-praca-przez-tech-leadow.md); pomocniczo, tematycznie powiązane moduły części 3 tutorialu System Design: [10. Model C4](../../system-design-tutorial/03-architektura/10-model-c4.md), [11. ADR i RFC](../../system-design-tutorial/03-architektura/11-adr-rfc.md) oraz [12. Architecture Review](../../system-design-tutorial/03-architektura/12-architecture-review.md)
- **Cele nauki:**
  1. Napisać 2–3-stronicową **roczną strategię techniczną działu** powiązaną z celami biznesowymi firmy.
  2. Ujednolicać narzędzia bez zakazów, za pomocą ***Golden Paths*** (złotych ścieżek) i **radaru technologicznego**.
  3. Ustalić, które decyzje wymagają RFC/ADR, a które podejmuje zespół.

---

Masz trzy zespoły produktowe. Ponieważ każdy zespół miał „pełną autonomię”, po roku odkrywasz, że Zespół A pisze backend w Go na `net/http` i `pgx`, Zespół B dorzucił własnego ORM-a i inny system logowania, a Zespół C eksperymentuje z mikroserwisem w Node.js „bo było szybciej”. Trudno zastąpić kogoś na czas urlopu osobą z innego zespołu, trzeba utrzymywać trzy konfiguracje CI, a uruchomienie nowej usługi zajmuje tydzień.

Z drugiej strony, jeśli w reakcji na ten chaos napiszesz 40-stronicowy „Regulamin Standardów IT” i wprowadzisz zakaz użycia czegokolwiek bez podpisu komitetu — spowolnisz cały dział, a część osób zacznie obchodzić zasady. Pośrednie rozwiązanie to **krótka strategia techniczna i *Golden Paths***, czyli gotowe, wspierane sposoby wykonania typowych zadań.

Moduł pokazuje, jak zapisać na kilku stronach, co dział chce osiągnąć w najbliższym roku i z czego rezygnuje, jak sprawić, żeby wspólny standard był wygodniejszy niż własne rozwiązanie, i które decyzje wymagają pisemnej propozycji, a które zespół podejmuje sam.

## 1. Jak wygląda dobra roczna strategia techniczna (wzór Rumelta)

**Strategia techniczna** odpowiada na pytanie, na czym dział skupi ograniczony czas, żeby pomóc firmie osiągnąć jej cele, i z czego świadomie rezygnuje. Model Richarda Rumelta z książki *Good Strategy / Bad Strategy* daje jej trzyczęściowy szkielet. Całość mieści się na **2–3 stronach** — dokument do wypełnienia znajdziesz w [szablonie strategii technicznej działu](szablony/strategia-techniczna-dzialu.md):

1. **Szczera diagnoza (co dziś najbardziej przeszkadza):** 2–3 główne ograniczenia hamujące cele biznesowe firmy na najbliższe 12–18 miesięcy (np. wolne wdrożenia, brak spójnych logów, ryzyko SLA bazy przy wzroście z 6 do 15 miast).
2. **Zasady przewodnie z jawnym kompromisem (u Rumelta *guiding policy*):** dobra zasada odrzuca coś, co też ma zalety.
   - *Słaba zasada (puste hasło):* „Piszemy kod wysokiej jakości i skalowalny”. (Nikt się z tym nie kłóci, więc nic z tego nie wynika).
   - *Dobra zasada (realny kompromis):* „Wybieramy **nudny, spójny stos (Go + Angular + PostgreSQL)** ponad lokalną optymalizację nowym językiem w pojedynczym zespole” albo „Wybieramy **modularny monolit** ponad przedwczesne mikroserwisy”.
3. **3–4 spójne inicjatywy na cały rok:** z jednym właścicielem (Tech Lead / Staff) i mierzalnym efektem biznesowym. Przy 15 inicjatywach nie wiadomo, która jest ważniejsza.

**Modularny monolit** to jedna aplikacja wdrażana w całości, ale podzielona w kodzie na moduły o jasnych granicach. **Mikroserwisy** to osobno wdrażane usługi, które rozmawiają przez sieć.

Części muszą z siebie wynikać. Każda inicjatywa powinna usuwać któreś ograniczenie z diagnozy i być zgodna z zasadami. Inicjatywa, której nie da się tak przypisać, to zwykle czyjeś hobby. Diagnozę opieraj na danych, które już masz (czas od commitu do produkcji, incydenty, zgłoszenia wsparcia), i napisz ją razem z Tech Leadami. Strategię napisaną w pojedynkę trzeba potem „wdrażać”, a ta, którą współtworzyli, jest już częściowo przyjęta. Raz na kwartał sprawdź, czy diagnoza nadal jest prawdziwa.

## 2. *Golden Paths* (Złote Ścieżki) zamiast zakazów

Nazwę spopularyzował Spotify, a Netflix podobne podejście nazywa *paved road*. Zamiast pisać zakazy, **budujesz „złotą ścieżkę” — zestaw gotowych szablonów repozytoriów, konfiguracji CI, logowania `slog`, metryk, `Containerfile` (Podman) i obsługi `pgx`**, dzięki któremu standardowy sposób jest zarazem **najłatwiejszy**.

- **Chcesz iść Złotą Ścieżką?** Masz gotowe CI, alerty, podstawowe zabezpieczenia i wsparcie działu, bez dodatkowych zgód.
- **Potrzebujesz zejść ze Złotej Ścieżki?** Nie masz zakazu — ale piszesz krótki 1-stronicowy RFC z uzasadnieniem biznesowym/TCO i **twój zespół bierze na siebie utrzymanie** niestandardowego rozwiązania.

Złota ścieżka też wymaga utrzymania: ktoś musi aktualizować szablon i przenosić poprawki do usług, które już z niego powstały. Bez właściciela i czasu w *capacity* zestarzeje się szybciej niż dokument z zakazami. Przy jednym lub dwóch zespołach często wystarczy wzorcowe repozytorium.

Nie wszystko może być opcjonalne. Wymagania wynikające z prawa i bezpieczeństwa (np. kontrola dostępu czy szyfrowanie danych) obowiązują także poza ścieżką. Ścieżka ma jedynie sprawić, że ich spełnienie nic nie kosztuje.

### Standaryzacja — źle vs dobrze

#### Źle (betonowy nakaz z „wieży z kości słoniowej”)
> **EM:** „Od jutra obowiązuje zakaz dodawania jakichkolwiek nowych bibliotek w Go i Angularze bez mojej pisemnej zgody i 2-tygodniowego przeglądu komitetu.”

**Skutek:** Praca czeka na zgody, a zasady są obchodzone po cichu.

#### Dobrze (*Golden Path* + Radar technologiczny: `ADOPT / TRIAL / HOLD`)
> **EM:** „Ustaliliśmy wspólnie z Tech Leadami nasz prosty [radar technologiczny](szablony/strategia-techniczna-dzialu.md): wszystko z kategorii **ADOPT** (Go `net/http`, `pgx`, `slog`, Angular signals, PostgreSQL, Podman) ma gotowy szablon *Golden Path* — używacie bez pytania. Jeśli zespół chce przetestować coś nowego (np. `sqlc` lub testy kontraktowe), wrzucamy to na kwartał w **TRIAL** w jednym wybranym projekcie i po kwartale oceniamy na faktach, czy wchodzi do *Golden Path*, czy odpuszczamy. Rzeczy z **HOLD** po prostu nie dokładamy do nowego kodu.”

**Radar technologiczny** to lista technologii z przypisanym statusem. Pomysł spopularyzowała firma Thoughtworks, której radar ma dziś pierścienie *Adopt*, *Trial*, *Assess* (warto się przyjrzeć) i *Caution* (ostrożnie; wcześniej ten pierścień nazywał się *Hold*). Małemu działowi zwykle wystarczą trzy; tutaj zostajemy przy nazwie *HOLD*.

**Dlaczego to działa?** Większość kodu wygląda podobnie, więc łatwiej go utrzymać i zmieniać zespół, a nowe rzeczy można sprawdzić w ograniczonym zakresie (`TRIAL`). Po próbie trzeba podjąć decyzję, także o usunięciu kodu, który się nie sprawdził. Dlatego warunki oceny zapisz przed rozpoczęciem próby, a nie po niej.

## 3. Lekkie procesy RFC / ADR w skali całego działu

**RFC** (*Request for Comments*) to propozycja, którą inni mogą skomentować przed decyzją. **ADR** (*Architecture Decision Record*) to krótki zapis już podjętej decyzji: co wybrano, dlaczego i z jakimi skutkami. Jako EM odpowiadasz za to, **kiedy** RFC/ADR jest wymagane, a kiedy nie jest potrzebne (szablony i sposób prowadzenia *Architecture Review* masz w [modułach 11–12 części 3 System Design](../../system-design-tutorial/03-architektura/11-adr-rfc.md)):
- **Decyzja lokalna, łatwo odwracalna (drzwi dwukierunkowe):** np. struktura komponentu Angulara wewnątrz jednego zespołu → **żadnego RFC**, decyduje zespół / Tech Lead.
- **Decyzja międzydziałowa lub trudno odwracalna (drzwi jednokierunkowe):** np. nowa baza danych, zmiana protokołu uwierzytelniania, wydzielenie osobnego serwisu, nowy dostawca zewnętrzny → **krótkie 1–2-stronicowe RFC** (48 h na komentarze asynchroniczne + 30-minutowe *Architecture Review* tylko dla otwartych wątpliwości) zamknięte zapisem **ADR** w repozytorium.

Porównanie z drzwiami pochodzi od Jeffa Bezosa: przez dwukierunkowe można wrócić, więc nie ma sensu długo przed nimi stać. Pytanie pomocnicze brzmi „ile kosztowałoby wycofanie się za rok?”.

## Ćwiczenia

W obu dylematach ktoś ma dobry powód, żeby nie chcieć wspólnego standardu. Znajdź go, zanim odpowiesz.

### Dylemat 1: Senior chce przepisać nowy mikroserwis w Ruście
Senior Go proponuje: *„Nowy moduł przetwarzania plików GPS napiszmy w Ruście — będzie szybszy, bezpieczniejszy pamięciowo i ja już świetnie znam Rusta!”*. Zespół ma 10 programistów Go i 0 (poza nim) programistów Rusta. Jak rozgrywasz tę rozmowę w oparciu o strategię techniczną?

### Dylemat 2: „Nikt nie używa naszego *Golden Patha*!”
Zainwestowaliście 3 tygodnie w przygotowanie wzorcowego szablonu nowej usługi Go + CI, ale po kwartale odkrywasz, że dwa zespoły i tak kopiowały stare repozytoria „bo szablon był zbyt skomplikowany i brakowało w nim obsługi migracji bazy”. Co robisz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
Nie odpowiadaj „bo nie, u nas jest Go” — pokaż **koszt dla całego działu**:
> *„Doceniam twoją inicjatywę i wiem, że Rust jest świetny technicznie. Spójrzmy jednak przez pryzmat naszej strategii działu: po pierwsze, czy mamy dziś realny problem wydajnościowy w Go w tym module, którego nie da się rozwiązać profilowaniem (benchmark)? Po drugie, jeśli w 10-osobowym dziale Go wprowadzimy jeden produkcyjny serwis w Ruście, tworzymy natychmiast **bus factor = 1**, komplikujemy rekrutację, dyżury i CI. Żeby zejść ze Złotej Ścieżki, potrzebujemy twardego uzasadnienia w 1-stronicowym RFC, że Go realnie nie dowiezie NFR-ów i że zysk przewyższa koszt utrzymania drugiego stosu. Jeśli chcesz, zrób 1-dniowy benchmark w Go — a jeśli okaże się, że Go daje radę z 10× zapasem, zostajemy przy spójnym stosie”*.

**NFR** (*non-functional requirements*) to wymagania o tym, jak system ma działać: wydajność, niezawodność, bezpieczeństwo. ***Bus factor* = 1** oznacza, że obszar zna tylko jedna osoba (o tym [moduł 9](09-ryzyko-bus-factor-i-kultura.md)). Senior może też po prostu szukać czegoś nowego do nauczenia. To potrzeba, o której warto porozmawiać na 1:1 i zaspokoić inaczej niż kosztem produkcji, np. narzędziem wewnętrznym.

#### Dylemat 2 — analiza i działanie
Traktuj *Golden Path* jak **wewnętrzny produkt, którego klientami są twoje zespoły**.
- Jeśli klienci nie używają produktu, zwykle produkt im nie pomaga. Przymus tego nie zmieni.
- **Co robisz:** przeprowadzasz 20-minutowy wywiad z dwoma programistami, którzy odrzucili szablon, usuwasz zbędne komplikacje i dokładasz brakujące migracje bazy (główny powód), a potem prosisz jednego z nich, by przeszedł start nowej usługi i zmierzył czas (cel: np. < 15 minut do pierwszego zielonego CI). Jeśli szablon oszczędza pół dnia pracy, będzie używany bez nakazów.

Zwróć uwagę, gdzie popełniono błąd: szablon powstawał przez 3 tygodnie bez sprawdzania na prawdziwym zadaniu. Następnym razem zacznij od małej wersji, użytej od razu przy pierwszej nowej usłudze razem z zespołem, który ją buduje.

</details>

### Zadanie w terenie
Skopiuj [szablon strategii technicznej działu](szablony/strategia-techniczna-dzialu.md) i wypełnij w nim tylko sekcję **3 (3 zasady przewodnie z jawnym kompromisem)** oraz **5 (prosty radar: ADOPT / TRIAL / HOLD)** dla swojego działu. Skonsultuj ten jednostronicowy szkic z Tech Leadami w przyszłym tygodniu.

## Ściągawka

| Element strategii | Dobra praktyka EM | Antywzorzec |
|-------------------|-------------------|-------------|
| Dokument strategii | 2–3 strony: Diagnoza → Zasady (z kompromisem) → 3–4 inicjatywy ([szablon](szablony/strategia-techniczna-dzialu.md)) | 40-stronicowy PDF z ogólnymi hasłami |
| Standaryzacja | *Golden Paths* (łatwiej zrobić dobrze niż źle) + Radar (`ADOPT / TRIAL / HOLD`) | Zakazy i biurokratyczny komitet |
| Proces RFC / ADR | Tylko dla decyzji trudno odwracalnych lub międzyzespołowych; reszta lokalnie | RFC na każdą drobną bibliotekę |

## Podsumowanie

1. Krótka strategia techniczna łączy cele biznesowe firmy z 3–4 konkretnymi inwestycjami technicznymi działu w skali roku.
2. ***Golden Paths*** i radar technologiczny dają spójność, a zespołom zostawiają możliwość wyboru.
3. Strategia mówi, na czym dział się skupia w skali roku. Jak przełożyć to na cele kwartału, pokazuje kolejny moduł.

<!-- nawigacja -->

---

**Poprzedni moduł:** [5. Skalowanie działu: praca przez Tech Leadów i liderów](05-praca-przez-tech-leadow.md) · **Następny moduł:** [7. Cele zespołu i działu (OKR i cele kwartalne)](07-cele-zespolu-i-dzialu.md) · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
