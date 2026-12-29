# Kalkulator kwartalnego *capacity* zespołu (wzór)

> **Zasada:** Nie planuj na 100% nominalnych dni roboczych z kalendarza. Zespół, który ma w kwartale 5 osób × 63 dni robocze = 315 osobodni na papierze, w tym przykładzie ma ok. **138 osobodni** na roadmapę, z czego 118 można obiecać. Reszta to urlopy, utrzymanie, dług techniczny, spotkania i nieplanowane zdarzenia. Procenty są przykładowe — podstaw dane swojego zespołu.

---

## 1. Parametry kwartału: [np. Q3 2026 — Zespół SIP Backend + Frontend]

- **Liczba dni roboczych w kwartale (po odjęciu świąt ustawowych):** `63` dni
- **Wielkość zespołu:** `5` osób (3× Go/PostgreSQL, 2× Angular)

## 2. Kalkulacja realnej dostępności (krok po kroku)

| Pozycja | Wyliczenie | Osobodni | Uwagi |
|---------|------------|----------|-------|
| **1. Nominalna pojemność** | 5 osób × 63 dni | **315** | Punkt wyjścia (papier) |
| − Planowane urlopy i dni wolne | suma z kalendarza urlopowego + 2 dni/os. na L4 | **−45** | Dolicz średnią liczbę dni chorobowych z ostatnich kwartałów |
| − Onboarding / wsparcie *buddy'ego* | np. 1 nowa osoba (50% mocy w Q) + 20% *buddy* | **−20** | Jeśli nikt nie dołącza = 0 |
| **= Dostępność netto po nieobecnościach** | 315 − 45 − 20 | **250** | |
| − Stały narzut organizacyjny (15%) | spotkania, 1:1, rekrutacja, CR, demo/retro | **−38** | Typowo 15–20% czasu |
| **= Czas inżynierski do rozdysponowania** | 250 − 38 | **212** | **To jest realne 100% budżetu prac** |

---

## 3. Alokacja czasu inżynierskiego (budżet kwartału)

Podziel **212 osobodni** razem z Product Managerem przed wyborem inicjatyw:

| Kategoria | Udział % | Osobodni | Przeznaczenie |
|-----------|----------|----------|---------------|
| **Utrzymanie, dyżury i nieplanowane (KTLO)** | 20% | **42** | Rotacja dyżuru *supportowego*, pilne błędy P1/P2, poprawki produkcji |
| **Dług techniczny i zdrowie systemu** | 15% | **32** | Aktualizacje Go/Angular/PostgreSQL, testy, refaktoring, observability |
| **Nowe inicjatywy produktowe (Roadmap)** | 65% | **138** | Główne cele kwartalne uzgodnione z PM |
| **RAZEM** | **100%** | **212** | |

---

## 4. Lista inicjatyw produktowych (budżet: 138 osobodni)

> **Reguła 85% zobowiązania (*Commitment*):** nie zapełniaj 100% puli produktowej „twardymi obietnicami”. Zarezerwuj ~15% (tu: ~20 osobodni) jako bufor na niedoszacowania lub wpisz ostatnią pozycję jako cel opcjonalny (*stretch goal*).

| Priorytet | Inicjatywa / kamień milowy | Szacunek (osobodnie) | Zależności zewnętrzne | Status w planie |
|-----------|----------------------------|----------------------|-----------------------|-----------------|
| **P1** | Moduł rozliczeń SIP v2 (API Go + widok Angular) | 55 | Akceptacja wzoru raportu przez dział finansowy do 15.07 | Zobowiązanie (*Commit*) |
| **P2** | Eksport danych i nowe filtry dla operatorów | 35 | Brak | Zobowiązanie (*Commit*) |
| **P3** | Migracja autoryzacji na OIDC (etap 1) | 28 | Dostęp do testowego IdP klienta | Zobowiązanie (*Commit*) |
| *Stretch* | Podgląd historii zmian uprawnień w panelu | 20 | Brak | Opcjonalne (*Stretch*) |
| **Suma Commit** | | **118 / 138** | **Bufor: 20 osobodni (14,5%)** | |

---

**Moduł:** [1. Planowanie kwartalne i *capacity planning*](../01-planowanie-kwartalne-capacity.md) · [Spis treści](../../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
