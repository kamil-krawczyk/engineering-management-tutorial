# Analiza decyzji *Build vs Buy* (TCO w horyzoncie 3 lat)

> **Zasada:** Koszt własnego rozwiązania (*Build*) to nie tylko napisanie kodu, ale też **3 lata utrzymania, aktualizacji bezpieczeństwa, dyżurów, onboardingu nowych osób i koszt utraconych możliwości** (czego w tym czasie zespół NIE zbuduje dla klientów).

---

## 1. Kontekst decyzji

- **Rozwiązanie / potrzeba biznesowa:** [np. moduł generowania i archiwizacji faktur / raportów PDF z podpisem lub system uwierzytelniania OIDC]
- **Czy to nasza przewaga konkurencyjna (*Core Domain*)?**
  - `[ ] TAK` — to wyróżnia nasz produkt na rynku (silny argument za *Build*).
  - `[x] NIE` — to standardowy element wspierający (*Supporting / Generic*, np. logowanie, wysyłka maili, generowanie PDF — silny argument za *Buy / Open Source*).

---

## 2. Porównanie pełnego kosztu posiadania (TCO — 3 lata)

Założenie kosztowe do wyliczeń: pełny koszt 1 osobodnia inżynierskiego (wynagrodzenie + narzuty + sprzęt/narzędzia) = **[np. 1 500 zł/dzień]**.

| Pozycja kosztu (3 lata) | Opcja A: *Build* (własny kod) | Opcja B: *Buy* (SaaS / licencja) | Opcja C: *Open Source* (self-hosted) |
|-------------------------|-------------------------------|----------------------------------|--------------------------------------|
| **1. Budowa / Integracja początkowa** | 40 dni × 1 500 zł = **60 000 zł** | 8 dni × 1 500 zł = **12 000 zł** | 15 dni × 1 500 zł = **22 500 zł** |
| **2. Licencje / subskrypcja (36 mies.)** | 0 zł | 36 × 2 000 zł = **72 000 zł** | 0 zł |
| **3. Infrastruktura (serwery, backup, 36 mies.)** | **9 000 zł** | 0 zł | **14 400 zł** |
| **4. Utrzymanie, poprawki, aktualizacje (3 lata)** | 15 dni/rok × 3 = **67 500 zł** | 2 dni/rok × 3 = **9 000 zł** | 8 dni/rok × 3 = **36 000 zł** |
| **RAZEM TCO (3 lata)** | **136 500 zł** | **93 000 zł** | **72 900 zł** |
| **Czas do uruchomienia (*Time to Market*)** | 10 tygodni | **2 tygodnie** | 4 tygodnie |

---

## 3. Ocena ryzyk pozafinansowych

| Ryzyko | Opcja A (*Build*) | Opcja B (*Buy*) | Opcja C (*Open Source*) |
|--------|-------------------|-----------------|-------------------------|
| *Vendor lock-in* / zmiana cen dostawcy | Niskie | Średnie (zabezpieczamy warstwą ACL) | Niskie |
| Bezpieczeństwo / zgodność (RODO, on-prem) | Pełna kontrola | Wymaga umowy powierzenia i audytu | Pełna kontrola (wymaga własnych patchy) |
| Obciążenie *bus factora* i dyżurów | Wysokie | Niskie | Średnie |
| Koszt utraconych możliwości (opóźnienie roadmapy) | Wysoki (−40 osobodni z produktu) | Niski | Średni |

---

## 4. Rekomendacja i plan wyjścia (*Exit Strategy*)

- **Rekomendacja:** **Opcja [B / C]** — w tym przykładzie obie mają niższe TCO niż *Build*. B uruchamia się o 8 tygodni szybciej i najmniej obciąża zespół. C jest najtańsza i działa on-premise, ale wymaga własnego utrzymania. Uzasadnij wybór.
- **Zabezpieczenie (*Exit Strategy*):** zamykamy integrację za cienkim interfejsem (wzorzec *Anti-Corruption Layer* w Go), dzięki czemu w razie nagłej podwyżki cen dostawcy łatwiej go wymienić. Wpisz też szacowany czas zmiany i sposób eksportu danych.

---

**Moduł:** [4. Budżet działu, TCO i decyzje *build vs buy*](../04-budzet-tco-build-vs-buy.md) · [Spis treści](../../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
