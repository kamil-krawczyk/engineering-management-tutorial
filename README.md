# Engineering Management: kierowanie zespołami i działem inżynierii

Tutorial dla osób, które zaczynają kierować zespołem deweloperów albo całym działem (**Engineering Manager**, **Head of Engineering**). Prowadzi **od pierwszych 90 dni w nowej roli, przez spotkania 1:1, feedback i rekrutację, po planowanie, incydenty, budżet i strategię techniczną**. Moduły zaczynają się od sytuacji z życia działu (2–3 zespoły produktowe: backend Go, frontend Angular, PostgreSQL, utrzymanie na produkcji systemu SIP, czyli Systemu Informacji Pasażerskiej), pokazują konkretne dialogi **„źle vs dobrze”**, dylematy z analizą konsekwencji i gotowe szablony.

> **Poza zakresem:** zagadnienia techniczno-architektoniczne (TCO/FinOps od strony infrastruktury, observability/SLO, model C4, szablony ADR/RFC, *Architecture Review*, *Architect Elevator*). Omawia je osobny tutorial System Design w części [Architektura i rola Architekta](../system-design-tutorial/README.md#część-3-architektura-i-rola-architekta).

Tutorial ma **26 modułów w 3 częściach**. Numeracja modułów zaczyna się od 1 w każdej części.

> **Informacja o sposobie powstania materiału:** Ten tutorial został przygotowany z asystą AI pod nadzorem merytorycznym autora. Wszystkie scenariusze, analizy decyzji oraz gotowe szablony zostały przejrzane i zweryfikowane pod kątem realiów pracy działów inżynierii. Mimo zachowania wysokiej staranności, zawsze warto podchodzić do materiałów z krytycznym spojrzeniem praktyka — szczególnie przy przenoszeniu opisanych wzorców do własnej organizacji oraz w sprawach kadrowo-prawnych (np. PIP, dyżury), które należy konsultować z HR i działem prawnym.

## Jak korzystać

1. Części i moduły najlepiej czytać po kolei. Na modułach 1–4 części 1 opierają się trudniejsze tematy (konflikty, PIP, rozmowy o podwyżkach).
2. W modułach znajdziesz przykłady rozmów „źle vs dobrze” oraz ćwiczenia z ukrytą analizą opcji (`<details>`) i krótkie **Zadanie w terenie** do wykonania w pracy.
3. Każda część ma katalog `szablony/` — pliki można skopiować do Notion, Confluence, Google Docs lub repozytorium działu. Dokumenty kadrowe (np. PIP) sprawdź wcześniej z HR.

## Spis treści

1. [Ludzie, rekrutacja i budowanie zespołu (People)](#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
2. [Procesy, dostarczanie i jakość w skali działu (Delivery)](#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
3. [Biznes, strategia i kierowanie działem (Strategy)](#część-3-biznes-strategia-i-kierowanie-działem-strategy)

## Część 1. Ludzie, rekrutacja i budowanie zespołu (People)

- **Dla kogo:** dla osób, które dotąd programowały lub prowadziły zespół technicznie, a teraz odpowiadają za ludzi.
- **Co obejmuje:** pierwsze 90 dni po zmianie roli, organizację własnego czasu, spotkania 1:1, feedback (SBI), delegowanie bez mikrozarządzania, konflikty, *underperformance* i PIP, rozwój kariery, wynagrodzenia, wypalenie, rekrutację ze *scorecardem* oraz onboarding 30/60/90.

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1 | [Od programisty / Tech Leada do kierownika: pierwsze 90 dni](01-ludzie/01-pierwsze-90-dni-zmiana-roli.md) | beginner | Zmiana miary sukcesu, pułapka „super-programisty”, plan 30/60/90, budowanie relacji, własny kalendarz i energia. |
| 2 | [Spotkania 1:1, które naprawdę działają](01-ludzie/02-spotkania-1-na-1.md) | beginner | Czemu 1:1 to nie status z Jiry, agenda, pytania otwarte, notatki współdzielone. |
| 3 | [Dawanie i przyjmowanie feedbacku (model SBI)](01-ludzie/03-feedback-i-docenianie.md) | beginner | Situation–Behavior–Impact, korekta i pochwała, docenianie, zbieranie feedbacku o sobie. |
| 4 | [Delegowanie odpowiedzialności, nie tylko zadań](01-ludzie/04-delegowanie-bez-mikrozarzadzania.md) | intermediate | Poziomy delegowania (*Delegation Poker*), kontekst i granice, wychodzenie z wąskiego gardła. |
| 5 | [Konflikty w zespole i trudne rozmowy](01-ludzie/05-konflikty-i-trudne-rozmowy.md) | intermediate | Konflikt merytoryczny vs personalny, spory seniorów, „toksyczny geniusz”, bierny opór. |
| 6 | [Słabe wyniki (*underperformance*), PIP i rozstania](01-ludzie/06-underperformance-pip-rozstania.md) | advanced | Diagnoza przyczyny, oczekiwania na piśmie, prowadzenie PIP, profesjonalne rozstanie. |
| 7 | [Rozwój, ścieżki kariery, wynagrodzenia i wypalenie](01-ludzie/07-rozwoj-kariera-retencja.md) | intermediate | Matryca kompetencji (IC vs lider), spisywanie ocen okresowych, podwyżki, wczesne sygnały wypalenia. |
| 8 | [Rekrutacja inżynierów: profil, *scorecard* i rozmowa](01-ludzie/08-rekrutacja-od-a-do-z.md) | intermediate | Realny profil roli, *scorecard*, zadania praktyczne, ograniczanie biasów i *bar raising*, narzędzia AI w rekrutacji. |
| 9 | [Onboarding 30/60/90 — jak nie zmarnować dobrej rekrutacji](01-ludzie/09-onboarding-30-60-90.md) | beginner | Przygotowanie przed dniem 1, rola *buddy'ego*, pierwsze wdrożenie w 1. tygodniu, cele 30/60/90. |

**Gotowe szablony**

| Plik | Zastosowanie | Powiązany moduł |
|------|--------------|-----------------|
| [agenda-1-na-1.md](01-ludzie/szablony/agenda-1-na-1.md) | Współdzielony dokument 1:1 z sekcjami i pulą pytań otwartych | [Moduł 2](01-ludzie/02-spotkania-1-na-1.md) |
| [matryca-delegowania.md](01-ludzie/szablony/matryca-delegowania.md) | Mapa obszarów i poziomów delegowania (1–7) w zespole | [Moduł 4](01-ludzie/04-delegowanie-bez-mikrozarzadzania.md) |
| [plan-pip.md](01-ludzie/szablony/plan-pip.md) | Formalny plan naprawczy (PIP) z mierzalnymi kryteriami i check-inami | [Moduł 6](01-ludzie/06-underperformance-pip-rozstania.md) |
| [scorecard-rekrutacyjny.md](01-ludzie/szablony/scorecard-rekrutacyjny.md) | Karta oceny kandydata wypełniana przed pierwszą rozmową | [Moduł 8](01-ludzie/08-rekrutacja-od-a-do-z.md) |
| [onboarding-30-60-90.md](01-ludzie/szablony/onboarding-30-60-90.md) | Checklista przed dniem 1 i cele na 30, 60 oraz 90 dni | [Moduł 9](01-ludzie/09-onboarding-30-60-90.md) |
| [ocena-okresowa.md](01-ludzie/szablony/ocena-okresowa.md) | Wypełniony przykład półrocznej oceny z planem rozwoju | [Moduł 7](01-ludzie/07-rozwoj-kariera-retencja.md) |

## Część 2. Procesy, dostarczanie i jakość w skali działu (Delivery)

- **Dla kogo:** dla Engineering Managerów, Team Leadów i Tech Leadów, którzy chcą lepiej planować pracę i rzadziej reagować na nagłe problemy.
- **Co obejmuje:** planowanie kwartalne i *capacity planning*, zarządzanie pracą nieplanowaną i ochronę skupienia zespołu, *code review* w skali działu, zasady korzystania z asystentów AI, dług techniczny, metryki DORA i prawo Goodharta, lekki rytm spotkań, pracę zdalną i hybrydową, dyżury po godzinach, zarządzanie incydentem i *blameless post-mortem* oraz kulturę jakości we współpracy z QA.

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1 | [Planowanie kwartalne i *capacity planning*](02-dostarczanie/01-planowanie-kwartalne-capacity.md) | intermediate | Realistyczne liczenie mocy przerobowych, bufory, kamienie milowe, zależności między zespołami. |
| 2 | [Praca nieplanowana, wsparcie i ochrona skupienia zespołu](02-dostarczanie/02-praca-nieplanowana-i-priorytety.md) | intermediate | Wrzutki „na wczoraj”, rotacja dyżuru *supportowego*, dyżur po godzinach (*on-call*) i przepisy, klasy pilności SLA, *maker's schedule*. |
| 3 | [Code review i standardy inżynierskie w skali działu](02-dostarczanie/03-code-review-i-standardy.md) | beginner | System zamiast ręcznego sprawdzania PR-ów: limity wielkości, SLA reakcji, automatyzacja, kultura CR, zasady pracy z asystentami AI. |
| 4 | [Zarządzanie długiem technicznym i utrzymaniem](02-dostarczanie/04-dlug-techniczny-w-praktyce.md) | intermediate | Klasyfikacja długu, stały budżet (15–20%), jak uzgadniać z Produktem czas na refaktoring. |
| 5 | [Metryki zdrowia zespołu (DORA, *cycle time*, WIP)](02-dostarczanie/05-metryki-dora-i-przeplyw.md) | intermediate | 4 metryki DORA, *cycle time*, limity WIP, prawo Goodharta i pułapki metryk indywidualnych. |
| 6 | [Rytm operacyjny i spotkania bez marnowania czasu](02-dostarczanie/06-procesy-i-spotkania-bez-biurokracji.md) | beginner | Lekki rytm (daily, planowanie, demo, retro), praca asynchroniczna, zespół zdalny i hybrydowy, audyt zbędnych spotkań. |
| 7 | [Zarządzanie incydentem i kultura *blameless post-mortem*](02-dostarczanie/07-incydenty-i-blameless-postmortem.md) | advanced | Role podczas awarii (*Incident Commander*), komunikacja do biznesu, *blameless post-mortem* i *action items*. |
| 8 | [Kultura jakości: współpraca z QA i odpowiedzialność *end-to-end*](02-dostarczanie/08-jakosc-testy-i-odpowiedzialnosc.md) | intermediate | *You build it, you run it*, koniec „przerzucania przez mur” do QA, *Definition of Done*, ryzyko wdrożeń. |

**Gotowe szablony**

| Plik | Zastosowanie | Powiązany moduł |
|------|--------------|-----------------|
| [kalkulator-capacity.md](02-dostarczanie/szablony/kalkulator-capacity.md) | Arkusz realistycznego liczenia kwartalnych mocy przerobowych zespołu | [Moduł 1](02-dostarczanie/01-planowanie-kwartalne-capacity.md) |
| [standard-code-review.md](02-dostarczanie/szablony/standard-code-review.md) | Kontrakt *code review* działu (SLA, wielkość PR, etykiety uwag, rozstrzyganie sporów) | [Moduł 3](02-dostarczanie/03-code-review-i-standardy.md) |
| [checklista-incydentu.md](02-dostarczanie/szablony/checklista-incydentu.md) | Karta prowadzenia incydentu P1/P2 dla *Incident Commandera* | [Moduł 7](02-dostarczanie/07-incydenty-i-blameless-postmortem.md) |
| [blameless-postmortem.md](02-dostarczanie/szablony/blameless-postmortem.md) | Szablon raportu po incydencie bez szukania winnych + śledzenie *action items* | [Moduł 7](02-dostarczanie/07-incydenty-i-blameless-postmortem.md) |

## Część 3. Biznes, strategia i kierowanie działem (Strategy)

- **Dla kogo:** dla EM-ów kierujących wieloma zespołami, którzy odpowiadają także za budżet, strategię i wyniki całego działu.
- **Co obejmuje:** tłumaczenie technologii na język biznesu i mówienie „nie”, zarządzanie „w bok” (Produkt, Sprzedaż, Operacje, Bezpieczeństwo), zarządzanie „w górę” i raportowanie do zarządu, budżet działu / TCO / *build vs buy*, pracę przez Tech Leadów, strategię techniczną i *golden paths*, cele kwartalne (OKR), strukturę zespołów i reorganizacje oraz *bus factor* i kulturę organizacyjną.

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1 | [Tłumaczenie technologii na biznes i mówienie „nie”](03-strategia/01-jezyk-biznesu-i-tradeoffy.md) | intermediate | Ryzyko, czas i pieniądze zamiast żargonu; negocjowanie zakresu, czasu i zasobów. |
| 2 | [Zarządzanie „w bok”: Produkt, Sprzedaż, Operacje, Bezpieczeństwo](03-strategia/02-wspolpraca-z-produktem-i-dzialami.md) | intermediate | Relacja EM ↔ PM, obsługa obietnic sprzedażowych, współpraca z Legal/Security/Ops. |
| 3 | [Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem](03-strategia/03-zarzadzanie-w-gore-i-raportowanie.md) | advanced | Zasada „żadnych niespodzianek”, zwięzłe raportowanie kwartalne, argumentacja o etaty z przykładem wniosku. |
| 4 | [Budżet działu, TCO i decyzje *build vs buy*](03-strategia/04-budzet-tco-build-vs-buy.md) | advanced | Budżet roczny z przykładem w liczbach, pełny koszt utrzymania (TCO), kontraktorzy vs etaty. |
| 5 | [Skalowanie działu: praca przez Tech Leadów i liderów](03-strategia/05-praca-przez-tech-leadow.md) | advanced | Zarządzanie wieloma zespołami bez mikrozarządzania, podział ról EM vs TL vs Architekt. |
| 6 | [Strategia techniczna działu i *golden paths*](03-strategia/06-strategia-techniczna-i-golden-paths.md) | advanced | Roczna strategia techniczna, standaryzacja bez zakazów (*golden paths*, radar), lekkie RFC/ADR. |
| 7 | [Cele zespołu i działu (OKR i cele kwartalne)](03-strategia/07-cele-zespolu-i-dzialu.md) | advanced | Efekt zamiast listy zadań, kluczowe wyniki, cele zobowiązane i ambitne, przeglądy w kwartale. |
| 8 | [Struktura zespołów i zmiany organizacyjne](03-strategia/08-struktura-zespolow-i-zmiany.md) | advanced | Prawo Conwaya, *Team Topologies*, podział zespołu, mapa odpowiedzialności, ogłaszanie reorganizacji. |
| 9 | [Zarządzanie ryzykiem organizacyjnym i kulturą działu](03-strategia/09-ryzyko-bus-factor-i-kultura.md) | advanced | Audyt *bus factora* i plan sukcesji, bezpieczeństwo psychologiczne, kształtowanie kultury. |

**Gotowe szablony**

| Plik | Zastosowanie | Powiązany moduł |
|------|--------------|-----------------|
| [raport-kwartalny-zarzad.md](03-strategia/szablony/raport-kwartalny-zarzad.md) | 1-stronicowy raport kwartalny działu dla zarządu / dyrektora (wyniki, ryzyka, potrzeby) | [Moduł 3](03-strategia/03-zarzadzanie-w-gore-i-raportowanie.md) |
| [decyzja-build-vs-buy.md](03-strategia/szablony/decyzja-build-vs-buy.md) | Arkusz porównania TCO i ryzyk dla decyzji *Build vs Buy* / *Open Source* | [Moduł 4](03-strategia/04-budzet-tco-build-vs-buy.md) |
| [strategia-techniczna-dzialu.md](03-strategia/szablony/strategia-techniczna-dzialu.md) | Lekka roczna strategia techniczna działu (*Diagnoza → Zasady → Inicjatywy*) | [Moduł 6](03-strategia/06-strategia-techniczna-i-golden-paths.md) |
| [audyt-bus-factor.md](03-strategia/szablony/audyt-bus-factor.md) | Macierz wiedzy krytycznej działu i plan obniżania *bus factora* | [Moduł 9](03-strategia/09-ryzyko-bus-factor-i-kultura.md) |
| [wniosek-o-etat.md](03-strategia/szablony/wniosek-o-etat.md) | Wypełniony przykład wniosku o nowy etat (*business case*) | [Moduł 3](03-strategia/03-zarzadzanie-w-gore-i-raportowanie.md) |
| [budzet-roczny-dzialu.md](03-strategia/szablony/budzet-roczny-dzialu.md) | Roczny budżet działu z założeniami i wariantem cięcia o 10% | [Moduł 4](03-strategia/04-budzet-tco-build-vs-buy.md) |
| [cele-kwartalne.md](03-strategia/szablony/cele-kwartalne.md) | Cele działu na kwartał (OKR), wskaźniki zdrowia i rozliczenie | [Moduł 7](03-strategia/07-cele-zespolu-i-dzialu.md) |
