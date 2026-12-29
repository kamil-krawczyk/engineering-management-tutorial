---
id: "07"
title: "Zarządzanie incydentem i kultura blameless post-mortem"
difficulty: "advanced"
section: "02-dostarczanie"
prerequisites:
  - "02-dostarczanie/05-metryki-dora-i-przeplyw.md"
  - "01-ludzie/03-feedback-i-docenianie.md"
---

# 7. Zarządzanie incydentem i kultura *blameless post-mortem*

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [5. Metryki zdrowia zespołu (DORA)](05-metryki-dora-i-przeplyw.md), [3. Feedback (SBI)](../01-ludzie/03-feedback-i-docenianie.md)
- **Cele nauki:**
  1. Wprowadzić podział ról podczas awarii produkcyjnej (*Incident Commander*, komunikacja, diagnostyka, notatki).
  2. Pilnować kolejności: najpierw przywrócenie usługi (mitygacja), dopiero potem szukanie przyczyny źródłowej.
  3. Prowadzić ***blameless post-mortem*** (bez polowania na winnych) i dopilnować wdrożenia *action items*.

---

Wtorek, 14:05. Kilkanaście minut po wdrożeniu nowej wersji API SIP w Go na produkcję zaczynają spływać błędy `503 Service Unavailable`. Na ogólnym kanale firmy sześciu programistów jednocześnie loguje się na serwer, dwóch próbuje cofnąć wersję bez powiadomienia reszty, dyrektor handlowy dzwoni bezpośrednio na komórkę seniora z pytaniem *„Kiedy to wstanie?”*, a na koniec ktoś rzuca: *„To na pewno przez tę migrację, którą wczoraj puścił Kuba!”*.

**Incydent** to nieplanowane przerwanie albo pogorszenie działania usługi, które wymaga natychmiastowej reakcji (w klasyfikacji z [modułu 2](02-praca-nieplanowana-i-priorytety.md) to P1, czasem P2). Awarii nie da się całkiem uniknąć. Można natomiast wcześniej ustalić, **kto podczas niej decyduje, kto naprawia, a kto informuje resztę firmy**, i po każdej usunąć choć część przyczyn. To musi być ustalone zawczasu, bo pod presją nikt nie wymyśla dobrego procesu.

Twoja rola różni się przy tym od roli programisty: rzadko to ty naprawiasz, za to dbasz, żeby naprawiający mieli spokój, a reszta firmy wiedziała, co się dzieje. Od ciebie zależy też, czy po wszystkim zespół opowie, co naprawdę się stało, czy zacznie się bronić. Moduł obejmuje podział ról i przebieg reakcji, analizę po incydencie bez szukania winnych i pilnowanie, żeby ustalone poprawki zostały wykonane.

## 1. Role podczas incydentu i przepływ reakcji

Bez koordynacji dwie osoby mogą jednocześnie wykonywać sprzeczne działania, jak rollback z przykładu, a trzecia w tym czasie restartuje serwer i kasuje ślady. W pierwszych 5 minutach wyznacz 4 role (gotowa karta operacyjna znajduje się w [checkliście incydentu](szablony/checklista-incydentu.md)):

- ***Incident Commander* (IC)** prowadzi incydent: decyduje, co robimy w następnej kolejności, pilnuje czasu i tego, żeby każdy wiedział, czym się zajmuje.
- **Tech / operacje** (1–2 osoby) diagnozują i wykonują zmiany w systemie. Tylko oni.
- ***Comms Lead*** informuje resztę firmy i klientów.
- ***Scribe*** (protokolant) zapisuje na kanale, co i kiedy zauważono i zrobiono. Z tego powstanie oś czasu do analizy.

W małym zespole jedna osoba może pełnić dwie role, ale IC nie powinien jednocześnie diagnozować, bo ktoś zakopany w logach przestaje widzieć całość.

```mermaid
flowchart TD
    ALERT["Wykrycie incydentu P1/P2<br/>(alert lub zgłoszenie)"] --> ROOM["Dedykowany kanał + call<br/>Wyznaczenie ról w 5 min"]
    ROOM --> IC["Incident Commander (IC)<br/>Koordynuje, pilnuje czasu i mitygacji"]
    ROOM --> TECH["Tech / Operacje (1–2 os.)<br/>Diagnostyka, rollback, obejście"]
    ROOM --> COMMS["Comms Lead (EM / PM)<br/>Aktualizacje do biznesu co 30 min"]
    ROOM --> SCRIBE["Scribe<br/>Zapisuje oś czasu w kanale"]
    TECH --> MIT{"Usługa przywrócona?<br/>(Rollback / Feature flag)"}
    MIT -->|Nie| TECH
    MIT -->|Tak| STABLE["Potwierdzenie stabilności (15–30 min)<br/>Komunikat końcowy"]
    STABLE --> PM["Blameless Post-Mortem<br/>(w ciągu 24–72 h) + Action Items"]
```

### Dlaczego EM często najlepiej sprawdza się jako *Comms Lead* (albo IC), a NIE jako diagnosta?

Pytania *„Czy już działa?”* co 3 minuty **odrywają ludzi od diagnozy**, choć z punktu widzenia pytającego każde z nich jest w pełni zrozumiałe. Jako EM przejmujesz komunikację z biznesem: wysyłasz aktualizacje co 30 minut (nawet jeśli treść brzmi *„Nadal diagnozujemy, kolejna aktualizacja o 15:00”*), a inżynierowie nie muszą odpowiadać nikomu spoza kanału incydentu. Zapowiedziana godzina następnej wiadomości jest ważniejsza niż jej treść, bo to ona sprawia, że dyrektor przestaje dzwonić.

### Priorytet #1: Przywrócenie usługi (*Mitigate first, debug later*)

**Mitygacja** to działanie, które przywraca usługę, choć nie usuwa przyczyny. Jeśli awaria zaczęła się 10 minut po wdrożeniu v2.14, **najpierw cofnij wersję do v2.13** (lub wyłącz *feature flagę*), zabezpieczając tylko zrzut logów i metryk. Klienci nie powinni czekać, aż znajdziecie dokładną przyczynę. Programiści mają naturalną skłonność odwrotną: skoro „chyba już widzę, o co chodzi”, kusi poprawka na żywo, która w praktyce trwa trzy razy dłużej, niż obiecywano.

Zanim cofniesz wersję, sprawdź, czy to możliwe. Jeśli v2.14 usunęła kolumnę albo zapisała dane w nowym formacie, v2.13 może nie działać lub uszkodzić dane. Dlatego migracje robi się etapami (*expand-contract*: najpierw dodajesz nowe struktury, obie wersje kodu działają, a stare usuwasz dopiero później), a w checkliście wdrożenia zapisuje, czy rollback jest bezpieczny.

Przy wycieku danych osobowych równolegle powiadom osobę odpowiedzialną za ich ochronę: RODO daje co do zasady 72 godziny od stwierdzenia naruszenia na zgłoszenie go do urzędu.

## 2. Kultura *Blameless Post-Mortem* — źle vs dobrze

***Post-mortem*** to spisana analiza po incydencie. ***Blameless*** („bez obwiniania”) znaczy, że taka analiza pyta, dlaczego system dopuścił błąd, a nie kto go popełnił. Założenie jest praktyczne: człowiek, który popełnił pomyłkę, zwykle działał rozsądnie na podstawie tego, co wtedy widział, i inna osoba na jego miejscu mogłaby zrobić to samo. Jeśli za pomyłkę grozi wstyd lub kara:

- następnym razem ludzie zaczną **ukrywać** małe błędy i zwlekać ze zgłoszeniem incydentu,
- skupisz się na reprymendzie dla Kuby, zamiast naprawić **dziurę w systemie**, która pozwoliła, by zapytanie bez indeksu przeszło przez CI, staging i *code review*.

### Prowadzenie *post-mortem* — źle vs dobrze

#### Źle (polowanie na czarownice i bezużyteczne wnioski)
> **EM:** „Kuba, czemu wrzuciłeś to zapytanie bez indeksu i bez timeoutu? Przecież była mowa, żeby uważać na duże tabele. Zapisujemy wniosek: *programiści muszą bardziej uważać przy pisaniu SQL*.”

**Skutek:** Kuba czuje się upokorzony, zespół boi się wdrażać zmiany, a wniosek „uważać bardziej” **niczego nie zmienia w systemie**. Za pół roku ktoś inny będzie tak samo zmęczony i tak samo pewny siebie.

#### Dobrze (*blameless* — analiza systemu i konkretne zabezpieczenia)
> **EM:** „Zacznijmy od przypomnienia zasady: każdy działał wczoraj w dobrej wierze na podstawie informacji, jakie miał. Nie szukamy winnego — szukamy luk w naszym systemie. Zobaczmy oś czasu: zapytanie przeszło przez testy na stagingu, bo na stagingu mieliśmy tylko 500 wierszy zamiast 15 mln; połączenia aplikacji nie miały ustawionego `statement_timeout`; nie mieliśmy też alertu na wysycenie puli połączeń. Jakie 3 konkretne zmiany w narzędziach i procesie sprawią, że nawet jeśli którykolwiek z nas za rok napisze podobne zapytanie, system sam je zatrzyma lub bezpiecznie ograniczy jego skutki?”

**Dlaczego to działa?** Zespół może mówić o wszystkim, co się wydarzyło, także o własnych pomyłkach, a wynikiem są zabezpieczenia techniczne (timeout, alert puli połączeń, większy zbiór danych na stagingu) spisane w [szablonie blameless post-mortem](szablony/blameless-postmortem.md). Zwróć uwagę na pytanie „jak to się stało, że to wyglądało poprawnie?”. Daje więcej niż „dlaczego to zrobiłeś?”, bo nie wymaga obrony.

Ta zasada dotyczy pomyłek. Świadome łamanie ustaleń, np. omijanie recenzji, omawia się osobno, na 1:1. I nawet wtedy warto sprawdzić, czy proces nie zachęcał do skrótu.

*(O technicznej stronie projektowania systemów odpornych na awarie, alertów i SLO przeczytasz w [tutorialu System Design, moduł o observability](../../system-design-tutorial/03-architektura/03-observability-day2.md)).*

## 3. Najczęstsza porażka po *post-mortem*: martwe *action items*

Raport trafia na Confluence, a **zadania naprawcze czekają**, bo „w kolejnym sprincie był pilny projekt”. Pół roku później powtarza się ta sama awaria. Zespół wyciąga z tego wniosek, że *post-mortem* to teatr, i następnym razem nie przykłada się do analizy.

**Zasada EM:**

1. Ogranicz listę *action items* po incydencie do **3–5 najważniejszych** (lepiej wdrożyć 3 niż spisać 20).
2. Każde zadanie ma **jednego właściciela**, **ticket w Jirze** z etykietą `postmortem` i **konkretną datę**.
3. Zadania po incydencie P1 mają **pierwszeństwo przed nowymi funkcjami** (idą z puli KTLO lub długu technicznego, zob. [moduł 1](01-planowanie-kwartalne-capacity.md)), a ty sprawdzasz ich stan co tydzień, aż wszystkie będą zamknięte.

Dobre *action item* da się zweryfikować: „alert, gdy zajętych jest ponad 80% połączeń w puli, przetestowany na stagingu” zamiast „poprawić monitoring”.

## Ćwiczenia

Pierwszy dylemat to wiadomość, na którą odpisujesz w kilka minut i w emocjach. Napisz ją dokładnie w takiej formie, w jakiej poszłaby do adresata.

### Dylemat 1: Dyrektor żąda „wyciągnięcia konsekwencji” wobec programisty
Po 45-minutowej awarii SIP w szczycie dnia dyrektor generalny pisze do ciebie na priva: *„Kto wypchnął ten wadliwy kod na produkcję? Oczekuję, że ta osoba poniesie konsekwencje, bo klient był wściekły”*. Wiesz, że błąd popełnił solidny mid developer, który postępował zgodnie z obecnym (dziurawym) procesem wdrożenia. Co odpisujesz dyrektorowi?

### Dylemat 2: „Incydent trwał tylko 10 minut, szkoda czasu na *post-mortem*”
W piątek rano system stanął na 10 minut, ale senior szybko zrestartował kontener i wszystko wróciło do normy. Zespół mówi: *„Eee, drobnostka, nie róbmy post-mortem, szkoda godziny”*. Kiedy warto zrobić *post-mortem* nawet przy krótkim incydencie (lub *near-miss*)?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
**Bierzesz odpowiedzialność za proces na siebie**, nie podajesz nazwiska i pokazujesz plan. Obiecuj tylko to, czego możesz dotrzymać:
> *„Pełną odpowiedzialność za ten incydent biorę na siebie jako kierownik działu, bo to nasz proces wdrożeniowy i brak automatycznych zabezpieczeń pozwoliły, żeby ten błąd dotarł na produkcję. Programista działał zgodnie z naszymi dotychczasowymi procedurami. Jeśli ukarzemy pojedynczą osobę, nie usuniemy przyczyny — za miesiąc podobny błąd popełni ktoś inny, a zespół zacznie ukrywać problemy zamiast je zgłaszać. Jutro o 10:00 przeprowadzamy techniczny przegląd (post-mortem) i do 15:00 wyślę ci krótki raport z trzema zabezpieczeniami w CI i bazie danych, które mają zatrzymać taki błąd wcześniej, oraz z terminami ich wdrożenia”*.

Za słowami dyrektora stoi zwykle obawa, że to się powtórzy i że klient odejdzie. Odpowiedź z datą i planem odpowiada na tę obawę. Sama obrona pracownika na nią nie odpowiada.

#### Dylemat 2 — analiza i decyzja
Restart kontenera to **mitygacja**, nie usunięcie przyczyny. Jeśli nie wiecie, *dlaczego* kontener się zawiesił (wyciek goroutines? brak pamięci? deadlock w bazie?), awaria prawdopodobnie wróci. Restart usuwa też część dowodów, więc przed nim warto zebrać logi i zrzut goroutines.

Nie potrzebujecie godzinnego spotkania. Zróbcie **lekki 25-minutowy *mini post-mortem*** (10 minut na ustalenie przyczyny w logach i metrykach + 15 minut na 1–2 zadania naprawcze, np. dodanie metryki pamięci i testu obciążeniowego). Krótki incydent albo „bliskie minięcie” (*near-miss*, sytuacja, w której awaria prawie się wydarzyła) ujawnia ten sam problem mniejszym kosztem.

</details>

### Zadanie w terenie
Skopiuj [checklistę incydentu](szablony/checklista-incydentu.md) oraz [szablon blameless post-mortem](szablony/blameless-postmortem.md) do bazy wiedzy twojego działu. Przeprowadź z zespołem 20-minutową „suchą próbę” (*tabletop exercise*): wymyśl realistyczny scenariusz awarii (np. wyczerpanie puli połączeń PostgreSQL w południe) i przejdźcie na głos przez role IC, Comms Lead i ścieżkę rollbacku.

## Ściągawka

| Etap incydentu | Zasada | Szablon |
|----------------|--------------|---------|
| Pierwsze 5 min | Wyznacz role (IC, Tech, Comms, Scribe) + osobny kanał | [checklista-incydentu.md](szablony/checklista-incydentu.md) |
| W trakcie | Najpierw przywróć usługę (rollback / *feature flag*), potem szukaj przyczyny; update co 30 min | Szablon komunikatu w checkliście |
| 24–72 h po | *Blameless post-mortem*: analizuj luki systemu, nie „winę człowieka” | [blameless-postmortem.md](szablony/blameless-postmortem.md) |
| Po *post-mortem* | 3–5 konkretnych *action items* w Jirze z właścicielem, śledzonych do zamknięcia | Cotygodniowy przegląd EM |

## Podsumowanie

1. Jasny podział ról podczas awarii (zwłaszcza oddzielenie komunikacji z biznesem od diagnostyki technicznej) skraca przywracanie usługi i zmniejsza stres zespołu.
2. Kultura ***blameless post-mortem*** nie oznacza braku odpowiedzialności — oznacza, że odpowiedzialność polega na usunięciu przyczyn, a nie na wskazaniu osoby.
3. Raport *post-mortem* jest wart tyle, ile wdrożonych *action items* z niego wyniknie.
4. Ostatni moduł dotyczy zapobiegania: współpracy z QA i zasady *You build it, you run it*.

<!-- nawigacja -->

---

**Poprzedni moduł:** [6. Rytm operacyjny i spotkania bez marnowania czasu](06-procesy-i-spotkania-bez-biurokracji.md) · **Następny moduł:** [8. Kultura jakości: współpraca z QA i odpowiedzialność *end-to-end*](08-jakosc-testy-i-odpowiedzialnosc.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
