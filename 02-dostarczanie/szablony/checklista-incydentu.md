# Checklista prowadzenia incydentu produkcyjnego (P1 / P2)

> **Zasada:** Podczas incydentu najważniejsze jest **przywrócenie usługi (mitygacja)**, a nie szukanie winnego ani głębokie śledztwo przyczyny źródłowej. Śledztwo robimy po ustabilizowaniu systemu (na *post-mortem*).

---

## 1. Klasyfikacja pilności

- **P1 (Krytyczny):** system SIP niedostępny, brak kluczowej funkcji biznesowej (np. sprzedaż/logowanie/raporty bieżące) lub zagrożenie utraty/wycieku danych. Reakcja: **natychmiastowa**, dedykowany kanał i call incydentowy.
- **P2 (Wysoki):** istotna degradacja wydajności lub niedziałający ważny moduł, ale istnieje obejście (*workaround*). Reakcja: **do 4 godzin roboczych**, a jeśli problem się nasila — jak przy P1.

---

## 2. Podział ról (wyznacz w pierwszych 5 minutach!)

| Rola | Kto pełni | Odpowiedzialność |
|------|-----------|------------------|
| **Incident Commander (IC)** | Dyżurny Senior / TL / EM | Koordynuje działania, pilnuje priorytetu mitygacji, pilnuje czasu, deleguje — **sam nie grzebie głęboko w kodzie**, jeśli ma ludzi do pomocy. |
| **Tech Lead / Operacje** | 1–2 inżynierów znających obszar | Diagnostyka (logi, metryki, baza PostgreSQL, ostatnie wdrożenia), wykonanie rollbacku lub obejścia. |
| **Comms Lead (Komunikacja)** | EM / PM / Wsparcie | Pisze aktualizacje do biznesu, zarządu i klientów co **30 minut** (P1) — chroni inżynierów przed pytaniami „czy już działa?”. |
| **Scribe (Notatki)** | Dowolna wolna osoba | Zapisuje na bieżąco oś czasu (godzina, akcja, wynik) na kanale incydentu — gotowy wkład do *post-mortem*. |

---

## 3. Sekwencja działań (pierwsze 15 minut)

- [ ] Załóż dedykowany wątek / kanał incydentu (np. `#inc-2026-07-14-api-sip`) i podaj link do pokoju głosowego.
- [ ] Wyznacz **IC** i **Comms Leada** (*„Przejmuję rolę IC, [Imię] prowadzi komunikację do biznesu”*).
- [ ] Sprawdź **pierwszą hipotezę:** czy w ostatnich 24 h było wdrożenie, zmiana konfiguracji, migracja bazy lub wygaśnięcie certyfikatu?
- [ ] Oceń najszybszą ścieżkę przywrócenia usługi: **rollback wdrożenia** (sprawdź, czy pozwala na to migracja bazy) / wyłączenie *feature flagi* / przełączenie na replikę / zwiększenie limitów.
- [ ] Wyślij **pierwszy komunikat do biznesu** (w ciągu 15 min): co nie działa, jaki jest wpływ na użytkowników, kiedy kolejna aktualizacja (np. za 30 min).
- [ ] Przy podejrzeniu wycieku danych osobowych od razu powiadom osobę odpowiedzialną za ich ochronę (termin zgłoszenia z RODO to co do zasady 72 godziny).

---

## 4. Szablon aktualizacji do biznesu (co 30 min dla P1)

```text
[INCYDENT P1 — Aktualizacja #2 | 14:30]
Wpływ: Logowanie do panelu SIP zwraca błąd 503 dla ok. 40% użytkowników.
Status: Zidentyfikowaliśmy wyczerpanie puli połączeń PostgreSQL po wdrożeniu v2.14.
Działanie: Właśnie wykonujemy rollback do wersji v2.13 (szacowany czas: 10 min).
Następna aktualizacja: 15:00 (lub wcześniej po przywróceniu pełnego działania).
Osoba kontaktowa (Comms): [Imię]
```

---

## 5. Zamknięcie incydentu

- [ ] Potwierdź w metrykach i logach, że usługa działa stabilnie przez min. 15–30 minut.
- [ ] Wyślij komunikat końcowy (*Resolved*) do biznesu i wsparcia.
- [ ] Zabezpiecz zrzuty logów/wykresów przed rotacją.
- [ ] Zaplanuj spotkanie *blameless post-mortem* w ciągu **24–72 godzin** (póki fakty są świeże).

---

**Moduł:** [7. Zarządzanie incydentem i kultura *blameless post-mortem*](../07-incydenty-i-blameless-postmortem.md) · [Spis treści](../../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
