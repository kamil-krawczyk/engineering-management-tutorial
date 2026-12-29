---
id: "08"
title: "Kultura jakości: współpraca z QA i odpowiedzialność end-to-end"
difficulty: "intermediate"
section: "02-dostarczanie"
prerequisites:
  - "02-dostarczanie/03-code-review-i-standardy.md"
  - "02-dostarczanie/07-incydenty-i-blameless-postmortem.md"
---

# 8. Kultura jakości: współpraca z QA i odpowiedzialność *end-to-end*

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [3. Code review i standardy](03-code-review-i-standardy.md), [7. Zarządzanie incydentem i *blameless post-mortem*](07-incydenty-i-blameless-postmortem.md)
- **Cele nauki:**
  1. Wdrożyć w rozsądnej skali zasadę ***You build it, you run it*** — odpowiedzialność zespołu od wymagań po działanie na produkcji.
  2. Zlikwidować antywzorzec „przerzucania kodu przez mur do QA” i przesunąć myślenie o jakości na początek pracy (*shift-left*).
  3. Ustalić **Definicję *Done* (DoD)** i zarządzać ryzykiem wdrożeń bez zamrażania zmian na tygodnie.

---

Piątek, 11:00 — ostatni dzień sprintu. Programiści w zespole SIP przerzucają naraz siedem ticketów do kolumny `Ready for QA` i uznają swoją pracę za zakończoną (*„U mnie lokalnie działa, resztą zajmie się QA”*). Dwie osoby z QA klikają ręcznie do poniedziałku wieczora, znajdują 12 prostych błędów walidacji, po czym zadania wracają ping-pongiem do programistów w kolejnym sprincie. Programiści narzekają, że „QA spowalnia wdrożenia”, a QA ma dość tego, że wszystko trafia do nich na końcu.

**QA** (*quality assurance*) to osoby zajmujące się jakością i testowaniem. Obie strony mają tu rację i obie opisują ten sam błąd w organizacji pracy: **jakości nie da się „dotestować” na końcu przez osobny dział**. Testy na końcu znajdują błędy wtedy, gdy ich naprawa jest najdroższa (autor myśli już o czymś innym) i gdy czasu jest najmniej. Dlatego za jakość odpowiada cały zespół, od wymagań po działanie kodu na produkcji. ***End-to-end*** znaczy właśnie tyle: od początku do końca drogi zmiany.

Moduł pokazuje, jak włączyć testowanie na początku pracy, co uznawać za zadanie skończone, co znaczy odpowiedzialność zespołu za kod na produkcji i jak wypuszczać zmiany małymi porcjami, żeby błąd dotknął niewielu osób i dał się szybko wycofać.

## 1. Koniec „przerzucania przez mur” — nowa rola QA (*Shift-Left*)

QA na samym końcu sprintu staje się wąskim gardłem, bo wszystkie zadania przychodzą naraz. ***Shift-left*** („przesunięcie w lewo” na osi czasu) oznacza włączenie testowania wcześniej, na początku i w środku pracy:

```mermaid
flowchart LR
    BAD["Antywzorzec (przerzucanie przez mur):<br/>Wymagania → Kod (9 dni) → Mur → QA (1 dzień paniki) → Ping-pong"]
    GOOD["Zdrowy przepływ (Shift-Left):<br/>1. Three Amigos (PM+Dev+QA) przed kodem<br/>→ 2. Dev pisze kod + testy auto<br/>→ 3. QA: testy eksploracyjne i ryzyka<br/>→ 4. Wspólne wdrożenie i metryki"]
    BAD -.->|"Zmiana kultury EM"| GOOD
```

**Przed kodowaniem: *Three Amigos*** (15 minut dla większych zadań). „Trzej przyjaciele” to PM, programista i QA, którzy wspólnie doprecyzowują przypadki brzegowe (*„Co jeśli operator wyśle pusty plik CSV? Co przy równoczesnej edycji w dwóch kartach Angulara?”*). Każdy z nich patrzy inaczej: PM wie, czego chce użytkownik, programista, co jest trudne technicznie, a tester, gdzie zwykle się psuje. Lukę w wymaganiach znalezioną w tej rozmowie usuwa się jednym zdaniem w tickecie. Znaleziona po wdrożeniu wymaga poprawki, testów i nieraz naprawiania danych.

**W trakcie kodowania programiści piszą testy automatyczne** (jednostkowe i integracyjne dla Go i PostgreSQL, testy komponentów dla Angulara). Testy są częścią zadania, a nie „dodatkiem, jeśli zostanie czas”.

**Rola QA się zmienia, a nie znika.** Zamiast ręcznie przeklikiwać podstawową ścieżkę (*happy path*, scenariusz, w którym wszystko idzie dobrze), QA zajmuje się głównie **testami eksploracyjnymi** (szukaniem błędów bez gotowego scenariusza), scenariuszami obejmującymi cały system, narzędziami testowymi i pomocą zespołowi w wyborze przypadków testowych. Powiedz to testerom wprost: „automatyzacja” łatwo brzmi jak zapowiedź, że nie będą potrzebni.

## 2. Pragmatyczna *Definition of Done* (DoD)

Słowo „gotowe” każdy rozumie inaczej. Dla programisty bywa to działający kod, dla testera kod z testami, dla klienta funkcja, z której może korzystać. Dopóki różnica nie jest spisana, ujawnia się w najgorszym momencie, czyli pod koniec sprintu, jako spór o to, czy zadanie w ogóle można zamknąć.

Zadanie nie jest „gotowe” w chwili, gdy programista wypchnął kod na brancha. ***Definition of Done*** to wspólna, spisana lista warunków, po spełnieniu których wolno tak powiedzieć. Ustal z zespołem krótką listę (do 6 punktów, żeby dało się jej przestrzegać):

1. Kod spełnia kryteria akceptacji i przeszedł *code review* zgodnie ze [standardem działu](szablony/standard-code-review.md).
2. Testy automatyczne (nowa logika i główny przypadek błędu) są napisane i przechodzą w CI.
3. Migracje bazy PostgreSQL są bezpieczne dla działania bez przestoju (*expand-contract*) i przetestowane na reprezentatywnych danych.
4. Dodane są podstawowe logi i metryki pozwalające zobaczyć, czy funkcja działa poprawnie na produkcji.
5. Zmiana jest zweryfikowana na stagingu (przy zmianach wysokiego ryzyka także przez QA).
6. **Jest wdrożona na produkcję i sprawdzona przez autora w logach i metrykach przez 15 minut po wydaniu.**

Punkty dostosuj do rodzaju zadania. Poprawka tekstu nie potrzebuje migracji ani metryk. Kwadrans po wydaniu wykryje błąd widoczny od razu, ale nie problem z nocnym raportem, więc takie zmiany trzeba sprawdzić także później.

## 3. *You build it, you run it* — w rozsądnej skali

Hasło *You build it, you run it* („budujesz, to utrzymujesz”, spopularyzowane przez Wernera Vogelsa z Amazona) nie oznacza, że każdy programista musi być całodobowym administratorem serwerów. W praktyce działu z 2–3 zespołami oznacza trzy nawyki:

- Autor zmiany interesuje się tym, co dzieje się z jego kodem **po** kliknięciu *Merge* (sprawdza wykres błędów, czas zapytań SQL, logi wdrożenia).
- Zespół ma dostęp (choćby tylko do odczytu) do logów i metryk produkcji, zamiast zgadywać na podstawie zrzutu ekranu od klienta. Logi mogą zawierać dane osobowe, więc dostęp trzeba nadawać świadomie.
- Gdy funkcja sprawia problem na produkcji, naprawia ją zespół, który ją stworzył, dzięki czemu autorzy widzą skutki swoich decyzji i mogą je zmienić.

Ta trzecia zasada ma warunek: zespół, który ma odpowiadać za działanie, musi mieć też czas i prawo na naprawianie przyczyn. Bez tego jest to tylko przeniesienie dyżurów na programistów.

## 4. Zarządzanie ryzykiem wdrożeń — źle vs dobrze

### Źle („Zamrażamy wdrożenia na tydzień przed dużym wydaniem!”)
> **EM:** „Od poniedziałku robimy *code freeze*, nic nie wdrażamy na produkcję, a QA przez 5 dni będzie klikać całą aplikację od początku do końca.”

**Skutek:** ***code freeze*** wygląda na ostrożność, ale tylko gromadzi ryzyko. Zmiany się piętrzą, w dniu wdrożenia wchodzi 120 commitów naraz, a gdy coś przestaje działać, trudno wskazać przyczynę.

### Dobrze (małe partie + *feature flags* + bezpieczny rollback)
> **EM:** „Zamiast tygodniowego *code freeze*, wdrażamy mniejsze zmiany na bieżąco za *feature flagą*. Nowy moduł rozliczeń SIP idzie na produkcję wyłączony dla klientów, testujemy go najpierw na jednym koncie wewnętrznym, potem włączamy dla jednego miasta pilotażowego (*canary*), a dopiero po 48 godzinach czystych metryk otwieramy dla wszystkich. Jeśli coś pójdzie nie tak — wyłączamy flagę w 10 sekund bez rollbacku całego systemu.”

**Dlaczego to działa?** Oddzielasz **wdrożenie techniczne (*deploy*)**, czyli umieszczenie kodu na serwerze, od **udostępnienia funkcji (*release*)**, czyli włączenia jej użytkownikom. Błąd dotyka najpierw małej grupy, a wycofanie nie wymaga nowego wdrożenia. ***Canary*** to właśnie takie wypuszczenie zmiany do małej części ruchu, nazwane od kanarków, które w kopalniach ostrzegały przed gazem.

To rozwiązanie też kosztuje. Każda flaga oznacza dwie ścieżki do przetestowania i trzeba ją usunąć po wydaniu, inaczej po roku nikt nie wie, które kombinacje działają. Wyłączenie flagi nie cofa migracji ani danych zapisanych przez nowy kod. „48 godzin” ma sens tylko wtedy, gdy w tym czasie pilotażowe miasto rzeczywiście używa nowej funkcji: przy rozliczeniach miesięcznych trzeba poczekać do końca miesiąca. Krótki *code freeze* bywa też uzasadniony, np. gdy przez święta nie ma kto reagować na awarie.

## Ćwiczenia

W obu sytuacjach zastanów się, co w procesie sprawiło, że taka rozmowa w ogóle się odbywa.

### Dylemat 1: „Nie mamy czasu na pisanie testów w tym sprincie”
Na planowaniu sprintu jeden z programistów proponuje: *„Żeby wyrobić się przed demo w piątek, pomińmy tym razem testy integracyjne w Go — dopiszemy je w przyszłym sprincie”*. PM kiwa głową z ulgą. Co robisz jako EM?

### Dylemat 2: Konflikt między Dev a QA o liczbę „błędów”
Zespół QA skarży się, że programiści wrzucają niedokończony kod bez podstawowego przeklikania na środowisku deweloperskim. Programiści odpowiadają, że QA „czepia się drobiazgów nieopisanych w tickecie” i blokuje wydania. Jak rozwiązujesz to tarcie?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i odpowiedź
Testy odłożone na przyszły sprint często **nie powstają**, bo wtedy są już inne pilne zadania.
- **Twoja reakcja:** nie negocjujesz jakości (DoD), **negocjujesz zakres**.
  *„Nie wycinamy testów dla nowej logiki, bo to tylko pożyczka na bardzo wysoki procent — jeśli w piątek wybuchnie błąd na demo albo produkcji, stracimy więcej czasu. Zamiast ciąć testy, zobaczmy z PM-em, które z drugorzędnych wymagań tego zadania (np. dodatkowy filtr albo eksport) możemy przesunąć na poniedziałek, żeby w piątek pokazać węższy zakres, ale solidny i przetestowany”*.

Zwróć uwagę, że propozycja wyszła od programisty, który chciał pomóc. Nie karć go za nią, tylko pokaż, którym parametrem wolno ruszać.

#### Dylemat 2 — analiza i kroki
Przyczyną obu skarg jest **brak ustaleń, kiedy zadanie można zacząć i kiedy przekazać do QA**:
1. Wprowadź lekkie ***Three Amigos*** (10–15 min) dla złożonych zadań przed startem prac. Programista, tester i PM razem spisują 3–5 kluczowych przypadków brzegowych w tickecie, co kończy spór „tego nie było w opisie”.
2. Wprowadź 2-minutową **listę kontrolną przed przekazaniem do QA**: autor sam uruchamia główną ścieżkę na stagingu i dopisuje w komentarzu, co sprawdził.
3. Na retrospektywie po 2 sprintach sprawdźcie razem, ile razy zadania wracały do poprawy. Nie licz jednak błędów na osobę, bo wróci spór, który chcesz zakończyć.

</details>

### Zadanie w terenie
Spisz z zespołem (Dev + QA + PM) na jednej stronie waszą **Definicję *Done* (DoD)** (maks. 6 konkretnych punktów) oraz wybierz jedno najbliższe większe zadanie, w którym zastosujecie 15-minutowe spotkanie *Three Amigos* przed napisaniem pierwszej linijki kodu.

## Ściągawka

| Wymiar jakości | Zdrowa praktyka działu | Antywzorzec |
|----------------|------------------------|-------------|
| Rola QA | *Shift-left*: przypadki brzegowe przed kodem, testy eksploracyjne, wsparcie automatyzacji | „Bramkarz” klikający ręcznie w ostatni dzień sprintu |
| Testy automatyczne | Część zadania programisty i *Definition of Done* | „Dopiszemy w kolejnym sprincie” |
| Wdrożenia | Małe partie, *feature flags*, weryfikacja w metrykach po wydaniu (*You build it, you run it*) | Tygodniowy *code freeze* i wielki piątkowy release |
| Negocjacje przy braku czasu | Tniemy **zakres**, nie jakość i testy | Tniemy testy, żeby „zmieścić wszystko” |

## Podsumowanie

1. Jakość jest wspólną odpowiedzialnością całego zespołu od etapu wymagań (*Three Amigos*) po działanie kodu na produkcji (*You build it, you run it*).
2. Krótka, przestrzegana *Definition of Done* i małe wdrożenia za *feature flagami* zmniejszają ryzyko wydań i liczbę zwrotów między Dev a QA.
3. Trzecia część (**Strategy**) dotyczy działu w firmie: języka biznesu, współpracy z zarządem, budżetu, pracy przez Tech Leadów i strategii technicznej.

<!-- nawigacja -->

---

**Poprzedni moduł:** [7. Zarządzanie incydentem i kultura *blameless post-mortem*](07-incydenty-i-blameless-postmortem.md) · **Następna część:** [3. Biznes, strategia i kierowanie działem (Strategy)](../03-strategia/01-jezyk-biznesu-i-tradeoffy.md) · [Spis treści](../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
