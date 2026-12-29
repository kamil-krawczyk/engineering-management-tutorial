# Raport kwartalny działu inżynierii dla zarządu: [np. Q2 2026]

> **Zasada:** Maksymalnie **1 strona** (czas czytania: 3 minuty). Bez żargonu technicznego (skróty wyjaśnij przy pierwszym użyciu): wyniki biznesowe, kluczowe metryki zdrowia, otwarte ryzyka z propozycją mitygacji oraz konkretne decyzje potrzebne od zarządu.

---

## 1. Podsumowanie wykonawcze (3 zdania)

- **Ogólny status działu:** `ZIELONY` / `ŻÓŁTY` / `CZERWONY` *(np. ŻÓŁTY — 2 z 3 głównych celów dowiezione w terminie, 1 przesunięty o 2 tygodnie z powodu opóźnienia integracji zewnętrznej).*
- **Największy sukces kwartału:** uruchomienie modułu rozliczeń SIP v2 dla 3 miast bez przestoju produkcyjnego; spadek liczby zgłoszeń wsparcia o 35%.
- **Główny priorytet na kolejny kwartał:** wdrożenie nowego panelu operatora i zamknięcie 2 wakatów (Senior Go, Mid Angular).

---

## 2. Realizacja celów kwartalnych (Roadmap)

| Cel biznesowy | Status | Komentarz / wpływ biznesowy |
|---------------|--------|-----------------------------|
| Moduł rozliczeń SIP v2 | Dowiezione w terminie | Działa u 3 klientów; skraca miesięczne rozliczenia z 2 dni do 15 min. |
| Eksport danych i filtry operatorów | Dowiezione w terminie | Zamknęło warunek umowy z klientem X. |
| Migracja autoryzacji OIDC (etap 1) | Opóźnienie +2 tyg. | Zależność: dostawca klienta przekazał środowisko testowe z 3-tygodniowym poślizgiem. Nowa data: 14.07. |

---

## 3. Zdrowie i stabilność działu (Trend kwartalny)

| Obszar | Q1 | Q2 | Trend / komentarz |
|--------|----|----|-------------------|
| Dostępność usług SIP (SLA 99,9%) | 99,92% | 99,96% | 1 incydent P1 (MTTR 42 min); wszystkie 3 zabezpieczenia z *post-mortem* wdrożone. |
| Częstotliwość wdrożeń | 1,2 / tydz. | 2,8 / tydz. | Mniejsze, bezpieczniejsze paczki; *Change Failure Rate* spadł z 14% do 7%. |
| Zespół i rotacja | 11 os. (0 odejść) | 12 os. (0 odejść) | 1 nowa osoba po pozytywnym onboardingu; otwarte 2 rekrutacje na Q3. |
| Budżet infrastruktury i narzędzi | 98% planu | 101% planu | W normie; w Q3 planowana optymalizacja zapytań zmniejszy zużycie serwera bazy. |

---

## 4. Najważniejsze ryzyka i plan mitygacji (zasada „żadnych niespodzianek”)

1. **Ryzyko #1 — *Bus factor = 1* w module integracji płatności:** wiedzę ma tylko jeden senior. **Mitygacja:** w Q3 parujemy drugiego seniora i dokumentujemy moduł (cel: *bus factor ≥ 2* do 30.09).
2. **Ryzyko #2 — Wersja Angulara zbliża się do końca wsparcia (EOL w Q4):** ryzyko audytu bezpieczeństwa u klientów publicznych. **Mitygacja:** aktualizacja zaplanowana w ramach stałego budżetu utrzymaniowego w sierpniu (5 osobodni).

---

## 5. Decyzje i wsparcie potrzebne od zarządu

- [ ] **Decyzja #1 (do 10.07):** zatwierdzenie budżetu na 1 dodatkowy etat Senior Go w Q3 (koszt roczny X zł) w związku z planowanym wejściem 2 nowych miast — bez tego w Q4 konieczne będzie przesunięcie funkcji Y.
- [ ] **Decyzja #2 (do 15.07):** wybór opcji *Build vs Buy* dla nowego systemu raportowania PDF (załączony arkusz TCO — rekomendacja działu: *Buy*, oszczędność 45 tys. zł w horyzoncie 3 lat).

---

**Moduł:** [3. Zarządzanie „w górę”: komunikacja z zarządem i dyrektorem](../03-zarzadzanie-w-gore-i-raportowanie.md) · [Spis treści](../../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
