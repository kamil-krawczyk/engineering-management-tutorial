---
id: "09"
title: "Zarządzanie ryzykiem organizacyjnym i kulturą działu"
difficulty: "advanced"
section: "03-strategia"
prerequisites:
  - "03-strategia/05-praca-przez-tech-leadow.md"
  - "03-strategia/08-struktura-zespolow-i-zmiany.md"
---

# 9. Zarządzanie ryzykiem organizacyjnym i kulturą działu

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [5. Skalowanie działu: praca przez Tech Leadów](05-praca-przez-tech-leadow.md), [8. Struktura zespołów i zmiany organizacyjne](08-struktura-zespolow-i-zmiany.md)
- **Cele nauki:**
  1. Przeprowadzić **audyt *bus factora*** działu i zaplanować przekazywanie wiedzy oraz zastępstwa.
  2. Zrozumieć, czym jest **bezpieczeństwo psychologiczne** (także na podstawie Google Project Aristotle) i co je wzmacnia.
  3. Dbać o kulturę inżynierską podczas szybkiego wzrostu, zmian priorytetów lub restrukturyzacji.

---

Piątek po południu. Marek — jedyny senior, który od czterech lat zna integrację płatności w SIP, konfigurację certyfikatów produkcyjnych i wszystkie zawiłości starej bazy — prosi cię o krótką rozmowę i wypowiada kontrakt B2B z miesięcznym okresem wypowiedzenia. W 14-osobowym dziale nikt inny nie odnawiał certyfikatu ani nie wdrażał zmian w tym module.

Replika PostgreSQL nie pomoże, jeśli tylko jedna osoba umie się na nią przełączyć. To **pojedynczy punkt awarii (SPOF)**, tyle że po stronie wiedzy. Ten moduł pokazuje, jak go znaleźć i usunąć oraz co w zachowaniu kierownika wpływa na to, czy ludzie dzielą się wiedzą i mówią o problemach.

Taka sytuacja nie bierze się z zaniedbania jednej osoby. Zwykle narasta latami: ktoś zna dany fragment najlepiej, więc dostaje kolejne zadania, a pozostali nie mają okazji się go nauczyć. Obie sprawy, wiedza i kultura, są tu ze sobą związane, bo w zespole, w którym przyznanie się do niewiedzy jest ryzykowne, nikt nie poprosi o wprowadzenie w cudzy moduł.

## 1. Audyt *Bus Factora* i plan sukcesji

***Bus factor*** (współczynnik autobusu) to najmniejsza liczba osób, których nagła nieobecność zatrzymuje krytyczny obszar systemu lub procesu. Wartość 1 oznacza, że wystarczy choroba jednej osoby. Nazwa jest ponura, a powody zwykle zwyczajne: urlop, zwolnienie lekarskie, zmiana pracy. **Plan sukcesji** to spisana odpowiedź na pytanie, kto przejmie czyje obowiązki.

Zrób raz na pół roku audyt całego działu (ok. 45 minut) z użyciem [szablonu audytu bus factora](szablony/audyt-bus-factor.md):
- Wypisz 8–12 najbardziej krytycznych obszarów (nie tylko kod Go/Angular, ale też: dostępy produkcyjne, certyfikaty, skrypty CI/CD, relacje z kluczowym dostawcą, konfiguracja bazy).
- Oceń każdą osobę (Ekspert / Samodzielny / Podstawowy / Brak) i zaznacz na **czerwono** wszystkie obszary z `BF = 1`.

Do *bus factora* licz tylko osoby, które potrafią w tym obszarze pracować same (Ekspert i Samodzielny). Wypełniajcie macierz razem i mów jasno, że mierzy ryzyko działu, a nie jakość ludzi. Inaczej każdy oceni się na „Samodzielny”. Czerwonych pól będzie więcej, niż zdołasz naprawić naraz, więc uszereguj je według skutków przestoju danego obszaru i prawdopodobieństwa, że do niego dojdzie.

### Jak NAPRAWDĘ obniżyć *bus factor* — źle vs dobrze

#### Źle („Napisz dokumentację na wiki!”)
> **EM:** „Marek, mamy u ciebie *bus factor = 1* w module płatności. Napisz w przyszłym tygodniu dokładną dokumentację na Confluence, żeby wszyscy wiedzieli, jak to działa.”

**Dlaczego to nie działa?** Samo przeczytanie strony nie wystarczy, żeby utrzymywać krytyczny system, a nieużywany dokument szybko się dezaktualizuje.

#### Dobrze (praktyczny transfer wiedzy w działaniu)
> **EM:** „Marek, chcemy zbić *bus factor* w module płatności z 1 do 2 w tym kwartale — nie tylko dla bezpieczeństwa firmy, ale też żebyś mógł spokojnie jechać na 3-tygodniowy urlop bez telefonów. Zamiast pisania długiego wiki robimy trzy konkretne kroki: (1) nagrywamy 60-minutowy *walkthrough* architektury modułu dla zespołu, (2) najbliższe dwa zadania w tym module robi Piotrek w *pair programmingu* z tobą (klawiaturę trzyma Piotrek), (3) kolejne odnowienie certyfikatu na stagingu wykonuje Piotrek według krótkiego *runbooka*, a ty tylko obserwujesz.”

***Walkthrough*** to przejście przez system z objaśnieniami, ***pair programming*** to praca dwóch osób nad jednym zadaniem, a ***runbook*** to instrukcja krok po kroku dla konkretnej czynności operacyjnej.

**Dlaczego to działa?** Druga osoba **wykonuje zadanie sama** (*learning by doing*), więc od razu widać, czego jeszcze nie wie. Krótki *runbook* jest nadal potrzebny, ale powstaje przy okazji i jest sprawdzony w użyciu. Na ten czas zaplanuj wolniejszą pracę obu osób.

W sytuacji ze wstępu masz na to tylko miesiąc. Zacznij od tego, czego brak zatrzyma produkcję (dostępy, certyfikaty, procedura przywracania), a architekturę modułu nagraj w dalszej kolejności. Audyt robiony co pół roku istnieje po to, żeby nie działać w takim trybie.

### Plan sukcesji obejmuje również ciebie!
Jeśli ty jako EM znikniesz na 3 tygodnie (urlop, L4, awans), kto przejmuje pilne decyzje operacyjne, akceptacje urlopów i kontakt z PM-em? Przygotuj zastępcę i sprawdź to podczas zwykłego urlopu, zanim będzie potrzebne nagle.

## 2. Bezpieczeństwo psychologiczne (*Google Project Aristotle*)

Google w badaniu własnych zespołów (Project Aristotle) sprawdzało, co odróżnia zespoły skuteczne od pozostałych. Ważniejsze od tego, kto jest w zespole, okazało się to, jak ludzie współpracują, a pierwszym z pięciu czynników było **bezpieczeństwo psychologiczne**. Pojęcie to spopularyzowała wcześniej Amy Edmondson. Oznacza przekonanie członków zespołu, że mogą:
- przyznać się do błędu lub niewiedzy (*„Nie rozumiem tego fragmentu Go, czy możemy przejść go razem?”*),
- zakwestionować pomysł szefa lub seniora,
- zgłosić wczesne ryzyko projektu,

**bez strachu przed wyśmianiem, upokorzeniem czy karą.**

> **Ważne rozróżnienie:** Bezpieczeństwo psychologiczne to **NIE** jest „miła atmosfera bez wymagań i bez trudnego feedbacku”. Chodzi o połączenie: **wysokie bezpieczeństwo psychologiczne** i **wysokie wymagania (*High Standards*)**. Możemy otwarcie powiedzieć *„ten projekt ma słabe testy i musimy go poprawić”*, bo każdy wie, że mówimy o problemie, a nie o człowieku.

```mermaid
flowchart LR
    subgraph MAT["Kultura działu: Bezpieczeństwo vs Poprzeczka"]
        direction TB
        Z1["Niskie bezpieczeństwo + Wysoka poprzeczka<br/>= Strefa Lęku (ukrywanie błędów, wypalenie)"]
        Z2["Wysokie bezpieczeństwo + Niska poprzeczka<br/>= Strefa Komfortu (brak rozwoju, stagnacja)"]
        Z3["Wysokie bezpieczeństwo + Wysoka poprzeczka<br/>= Strefa Uczenia się i Wysokich Wyników (CEL EM)"]
    end
```

Diagram pomija czwarte pole: niskie bezpieczeństwo i niska poprzeczka to strefa apatii, w której nikomu nie zależy.

Bezpieczeństwa nie da się ogłosić. Buduje je to, co robisz, gdy ktoś zaryzykuje: czy po „nie rozumiem” dostaje wyjaśnienie, czy westchnienie, i czy po zgłoszeniu problemu słyszy „dzięki, że mówisz”, czy „dlaczego dopiero teraz?”. Pomaga, gdy otwarcie przyznajesz się do własnych pomyłek i niewiedzy.

## 3. Kultura to to, co robisz, kiedy jest ciężko (nie plakaty na ścianie)

Kultura to zachowania, które w zespole uchodzą za normalne. Najwięcej mówią o niej **trzy rzeczy, które zespół widzi na co dzień**:
1. **Jakie zachowania nagradzasz i chwalisz** (np. czy chwalisz „bohatera”, który naprawiał produkcję w niedzielę o 2:00 w nocy, czy zespół, który napisał dobre testy i spał spokojnie?).
2. **Jakie zachowania tolerujesz** (jeśli tolerujesz jednego „toksycznego geniusza” — to inni uznają takie zachowanie za dopuszczalne).
3. **Jak reagujesz w kryzysie** (podczas awarii P1, opóźnienia projektu czy cięcia budżetu — czy szukasz winnych, czy spokojnie prowadzisz zespół przez fakty i opcje?).

### Ochrona kultury podczas wzrostu lub restrukturyzacji
- **Podczas szybkiego wzrostu (nowi ludzie co miesiąc):** nowe osoby nie znają niepisanych zasad, więc trzeba je zapisać i pokazać. Pomagają stałe kryteria w rekrutacji ([część 1, moduł 8](../01-ludzie/08-rekrutacja-od-a-do-z.md)) oraz onboarding z *buddym* ([część 1, moduł 9](../01-ludzie/09-onboarding-30-60-90.md)).
- **Podczas trudnych zmian / cięć / restrukturyzacji:** **brak informacji zastępują plotki**. Powiedz, co wiesz na pewno, czego jeszcze nie wiesz i kiedy wrócisz z kolejną informacją. Uczciwe *„Na dziś nie znam odpowiedzi na pytanie o Q4, ale wrócę do was w piątek o 14:00 z konkretami”* jest lepsze niż uspokajanie, w które nikt nie wierzy. Jeśli części informacji nie wolno ci ujawnić, powiedz to, zamiast udawać, że nic nie wiesz.

## Ćwiczenia

W obu sytuacjach oddziel obserwacje od przypuszczeń.

### Dylemat 1: Senior „chomikuje” wiedzę, żeby czuć się niezastąpiony
Zauważasz, że jedyny ekspert od krytycznego modułu integracji (BF = 1) unika *pair programmingu* i szybko zamyka tickety z tego obszaru sam w nocy, zanim ktokolwiek inny zdąży je wziąć. Podejrzewasz, że boi się przestać być niezastąpionym. Jak z nim o tym rozmawiasz?

### Dylemat 2: „Kultura bohaterstwa” niszczy spokój działu
Na spotkaniu całej firmy prezes publicznie pochwalił programistę, który siedział w sobotę i niedzielę, żeby „uratować” wdrożenie po tym, jak wcześniej pominął testy i zignorował uwagi w *code review*. Widzisz, że reszta zespołu, która pracuje stabilnie i bez pożarów, czuje się niedoceniona. Co robisz?

<details><summary>Analiza i rozwiązania referencyjne</summary>

#### Dylemat 1 — analiza i skrypt rozmowy
To tylko podejrzenie. Może po prostu nie ma czasu uczyć innych albo lubi pracować wieczorem, więc najpierw zapytaj. Potem **powiedz, czego oczekujesz i co ta osoba na tym zyska**:
> *„Marek, bardzo cenię, jak pewnie trzymasz moduł integracji. Chcę jednak z tobą szczerze porozmawiać o dwóch rzeczach: po pierwsze, posiadanie tylko jednej osoby znającej ten obszar to ogromne ryzyko operacyjne, ale też pułapka dla ciebie samego — bo dopóki nikt inny tego nie zna, nie mogę cię uwolnić do ciekawszych nowych projektów (ani nawet dać ci spokojnego urlopu). Na poziomie Seniora+ największą wartością nie jest bycie jedyną osobą, która potrafi coś naprawić, lecz **mnożenie możliwości zespołu** przez przekazanie tej wiedzy innym. Umówmy się na ten kwartał, że twoim głównym celem rozwojowym jest wdrożenie Piotrka do poziomu samodzielności w tym module — a dzięki temu w Q4 przejmiesz architekturę nowego projektu X”*.

Obietnicy projektu X musisz dotrzymać, inaczej potwierdzisz obawę, że oddanie wiedzy to oddanie pozycji. Zmień też to, na co masz wpływ od razu: przydzielaj tickety z tego obszaru imiennie drugiej osobie, z ekspertem jako recenzentem, żeby nie zależało to od tego, kto pierwszy je weźmie.

#### Dylemat 2 — analiza i działania
1. **W swoim dziale (od razu):** doceniasz publicznie (SBI) pracę, dzięki której nic się nie stało — np. zespół, który dzięki dobrym testom i migracji *zero-downtime* wdrożył duży moduł bez żadnego incydentu w godzinach pracy.
2. **1:1 z prezesem (zarządzanie „w górę”):** spokojnie tłumaczysz efekt uboczny: *„Wiem, że chciałeś docenić zaangażowanie w weekend, ale chcę zwrócić uwagę na ryzyko: ta weekendowa akcja była skutkiem wcześniejszego ominięcia testów. Jeśli publicznie nagradzamy gaszenie własnych pożarów w niedzielę, wysyłamy sygnał, że nie opłaca się pracować stabilnie i bez awarii. Na kolejnym spotkaniu chętnie podsunę ci 1–2 przykłady świetnych, spokojnych wdrożeń, które warto pochwalić”*.

**SBI** (*Situation, Behavior, Impact*: sytuacja, zachowanie, skutek) to sposób formułowania feedbacku z części People. Z samym programistą porozmawiaj osobno: weekendowy wysiłek był prawdziwy i można za niego podziękować, a pominięcie testów i uwag z recenzji to osobny temat. Sprawdź przy okazji, czy to nie terminy zmusiły go do skrótu.

</details>

### Zadanie w terenie
Skopiuj [szablon audytu bus factora](szablony/audyt-bus-factor.md) i wypełnij macierz dla 6–8 najbardziej krytycznych obszarów swojego działu. Wybierz **jeden** obszar z `BF = 1` i zaplanuj na najbliższy miesiąc konkretny, praktyczny transfer wiedzy (*walkthrough* + *pair programming* z klawiaturą po stronie osoby uczącej się).

## Ściągawka

| Filary odporności i kultury | W praktyce |
|-----------------------------|------------|
| *Bus factor* (`BF ≥ 2`) | Półroczny audyt ([szablon](szablony/audyt-bus-factor.md)) + transfer przez *pair programming* i *runbooki* w działaniu, nie martwe wiki |
| Bezpieczeństwo psychologiczne | Wysokie bezpieczeństwo + wysoka poprzeczka (*High Standards*): krytykuj rozwiązania, nie ludzi |
| Kształtowanie kultury | Nagradzaj prewencję zamiast „bohaterstwa w weekend”; nie toleruj zachowań toksycznych |
| Komunikacja w zmianie | Informacja o tym, co wiesz i czego nie wiesz + konkretna data aktualizacji zamiast ciszy i plotek |

## Podsumowanie

1. Audyt *bus factora* ([audyt-bus-factor.md](szablony/audyt-bus-factor.md)) i praktyczny transfer wiedzy zmniejszają skutki nagłych nieobecności i odejść.
2. Celem jest **strefa uczenia się**: ludzie nie boją się pytać i zgłaszać ryzyk, a wymagania pozostają wysokie.
3. Kultura działu zależy w dużej mierze od codziennych decyzji kierownika — tego, co chwalisz, czego nie tolerujesz i jak zachowujesz się pod presją.
4. To ostatni moduł tutorialu. Do szablonów z części **People**, **Delivery** i **Strategy** można wracać osobno, gdy pojawi się konkretna sytuacja.

<!-- nawigacja -->

---

**Poprzedni moduł:** [8. Struktura zespołów i zmiany organizacyjne](08-struktura-zespolow-i-zmiany.md) · **Koniec tutorialu!** · [Spis treści](../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
