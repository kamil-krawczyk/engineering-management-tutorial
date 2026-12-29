# Scorecard rekrutacyjny: [Nazwa roli, np. Senior Backend Engineer (Go / PostgreSQL)]

> **Zasada:** Wypełnij sekcje 1–3 **zanim** przeczytasz pierwsze CV. Każdy członek panelu ocenia przypisane sobie kryteria **niezależnie** w ciągu 24 godzin po rozmowie, zanim zobaczy oceny pozostałych osób (ogranicza to efekt zakotwiczenia). Kandydat może poprosić o wgląd w notatki, więc zapisuj fakty związane z rolą, a nie wrażenia ani informacje prywatne.

---

## 1. Misja roli (po co zatrudniamy tę osobę)

Jednozdaniowy opis rezultatu, jaki ma wnieść ta rola w pierwszym roku:
> *Przejąć współodpowiedzialność za stabilność i rozwój usług backendowych systemu SIP (Go + PostgreSQL), podnosząc niezawodność integracji z operatorami i wspierając młodszych programistów w zespole.*

## 2. Oczekiwane rezultaty (3 / 6 / 12 miesięcy)

- **Po 3 miesiącach:** samodzielnie dowozi zmiany end-to-end w usługach Go/PostgreSQL, uczestniczy w dyżurach i *code review*.
- **Po 6 miesiącach:** prowadzi od RFC do produkcji jeden większy epik (np. nowy moduł raportowania lub optymalizację zapytań wysokiego obciążenia).
- **Po 12 miesiącach:** aktywnie podnosi standardy inżynierskie w dziale (mentoring, usprawnienia observability/CI).

---

## 3. Kryteria oceny (*Must-have* vs *Nice-to-have*)

**Skala ocen:**
- **1 — Silne NIE:** wyraźne czerwone flagi lub brak podstawowych kompetencji.
- **2 — Słabe NIE:** poniżej poprzeczki zespołu; wymagałaby zbyt dużego wsparcia.
- **3 — TAK:** spełnia standard roli, wniesie solidną wartość.
- **4 — Silne TAK (*Bar Raiser*):** podnosi średni poziom działu w tym obszarze.

*(Uwaga: celowo brak oceny „2,5 / może” — wymusza jasne stanowisko oparte na dowodach).*

| Kryterium | Priorytet | Etap weryfikacji | Co jest dowodem na 3–4 | Co jest czerwoną flagą (1–2) |
|-----------|-----------|------------------|------------------------|------------------------------|
| Projektowanie i debugowanie Go + SQL | Must-have | Zadanie praktyczne (live debugging / CR) | Systematyczna diagnoza, dbałość o błędy, timeouty, indeksy, testy | Zgadywanie na ślepo, ignorowanie obsługi błędów i warunków brzegowych |
| Architektura i kompromisy (*trade-offs*) | Must-have | Rozmowa techniczna (System Design) | Zadaje pytania o skalę i NFR, waży prostotę vs złożoność | Rysuje mikroserwisy bez powodu, brak świadomości awarii i kosztów |
| Współpraca i komunikacja (PR, spory) | Must-have | Rozmowa z EM + *bar raiser* (oceniający spoza zespołu) | Konkretne przykłady sporów rozwiązanych rzeczowo, jasne tłumaczenie | Obwinianie byłych zespołów, agresywny ton w CR, unikanie odpowiedzialności |
| Samodzielność i odpowiedzialność (*ownership*) | Must-have | Rozmowa behawioralna (STAR) | Doprowadza tematy do produkcji, interesuje się działaniem po wdrożeniu | „Kod wrzucony, reszta to problem QA/Ops” |
| Doświadczenie z kontenerami / obserwowalnością | Nice-to-have | Rozmowa techniczna | Zna podstawy logów, metryk, kontenerów | Brak (sam brak doświadczenia nie dyskwalifikuje) |

---

## 4. Arkusz oceny kandydata (wypełnia każdy rekruter osobno)

- **Kandydat:** [Imię i Nazwisko]
- **Oceniający:** [Imię] | **Etap:** [np. Live Code Review + Debugging] | **Data:** RRRR-MM-DD

| Kryterium | Ocena (1–4) | Konkretne dowody z rozmowy (cytaty, zachowania — nie przeczucia) |
|-----------|-------------|-------------------------------------------------------------------|
| Projektowanie i debugowanie Go + SQL | | |
| Architektura i kompromisy | | |
| Współpraca i komunikacja | | |
| Samodzielność (*ownership*) | | |

- **Rekomendacja końcowa:** `[ ] Zatrudnić` / `[ ] Nie zatrudniać`
- **Największe ryzyko po zatrudnieniu (i jak je zmitygować w onboardingu):** …
- **Pytania dla kolejnego etapu (czego nie udało się sprawdzić):** …

---

**Moduł:** [8. Rekrutacja inżynierów: profil, *scorecard* i rozmowa](../08-rekrutacja-od-a-do-z.md) · [Spis treści](../../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
