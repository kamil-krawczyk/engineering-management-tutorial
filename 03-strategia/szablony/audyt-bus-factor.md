# Audyt *Bus Factora* i plan sukcesji działu

> **Definicja:** *Bus factor* (współczynnik autobusu — albo łagodniej: *lottery factor*) to minimalna liczba osób, których nagła nieobecność (urlop, L4, odejście) **zatrzymuje rozwój lub utrzymanie** danego krytycznego obszaru systemu.
> - **`BF = 1` (CZERWONY):** krytyczne ryzyko biznesowe — wymagany plan mitygacji w tym kwartale.
> - **`BF = 2` (ŻÓŁTY):** akceptowalne krótkoterminowo, ale wrażliwe na jednoczesny urlop i L4.
> - **`BF ≥ 3` (ZIELONY):** nieobecność jednej, a nawet dwóch osób nie zatrzyma prac.

---

## 1. Macierz wiedzy krytycznej działu (aktualizowana co 6 miesięcy)

Legenda poziomu wiedzy:
- **E (Ekspert):** samodzielnie projektuje, debuguje awarie P1 i uczy innych.
- **S (Samodzielny):** potrafi wdrożyć zmianę i przeprowadzić podstawową diagnostykę.
- **P (Podstawowy):** zna strukturę kodu, potrzebuje wsparcia przy trudniejszych tematach.
- **— (Brak):** nie dotykał tego obszaru.

| Obszar krytyczny systemu / procesu | Marek (Sr Go) | Ania (Mid Go) | Piotrek (Sr Go) | Kasia (Sr Ang) | Tomek (Mid Ang) | Aktualny BF (E+S) | Ryzyko |
|------------------------------------|---------------|---------------|-----------------|----------------|-----------------|-------------------|--------|
| Silnik rozliczeń SIP (Go) | **E** | P | **S** | — | — | **2** | ŻÓŁTY |
| Integracja płatności / operatorzy | **E** | — | — | — | — | **1** | **CZERWONY** |
| Schemat i tuning PostgreSQL | **E** | **S** | **S** | — | — | **3** | ZIELONY |
| Panel operatora SIP (Angular) | — | — | — | **E** | **S** | **2** | ŻÓŁTY |
| Pipeline CI/CD, Podman i wdrożenia | **S** | — | **E** | P | — | **2** | ŻÓŁTY |
| Dostępy, certyfikaty, tajemnice prod | **E** | — | — | — | — | **1** | **CZERWONY** |

---

## 2. Plan podnoszenia *Bus Factora* na najbliższy kwartał (priorytet: wszystkie `BF = 1`)

| Obszar `BF = 1` | Obecny ekspert | Osoba przejmująca wiedzę | Konkretne działanie (nie „napisz wiki”) | Termin weryfikacji |
|-----------------|----------------|--------------------------|------------------------------------------|--------------------|
| Integracja płatności | Marek | Piotrek + Ania | 1) Krótki *architecture walkthrough* (60 min, nagrany). 2) Piotrek robi najbliższe 2 zadania w tym module w *pair programmingu* z Markiem. 3) Ania robi *code review* i przejmuje *shadowing* dyżuru. | RRRR-MM-DD |
| Certyfikaty i tajemnice prod | Marek | Piotrek + EM | Przeniesienie sekretów do wspólnego menedżera haseł / procedury; Piotrek wykonuje testowe odnowienie certyfikatu na stagingu według *runbooka*. | RRRR-MM-DD |

---

## 3. Plan sukcesji kluczowych ról liderskich

Kto może bezpiecznie zastąpić daną osobę podczas 2-tygodniowego urlopu lub nagłej nieobecności?

| Rola kluczowa | Obecna osoba | Zastępca na urlop (gotowy dziś) | Kandydat do rozwoju (za 6–12 mies.) | Czego potrzebuje, by przejąć rolę? |
|---------------|--------------|----------------------------------|-------------------------------------|-------------------------------------|
| Tech Lead Zespołu A | Marek | Piotrek | Ania | Poprowadzenie 2 RFC + *Architecture Review* |
| Tech Lead Zespołu B | Kasia | Tomek | — | Mentoring w komunikacji z PM |
| Engineering Manager | [Ty] | [Dyrektor / drugi EM] | Marek / Kasia (na czas urlopu: operacyjnie) | Uprawnienia urlopowe i lista kontaktów do biznesu |

---

**Moduł:** [9. Zarządzanie ryzykiem organizacyjnym i kulturą działu](../09-ryzyko-bus-factor-i-kultura.md) · [Spis treści](../../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
