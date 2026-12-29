# Blameless Post-Mortem: [INC-RRRR-MM-DD — krótki tytuł]

> **Zasada tego dokumentu:** Zakładamy, że każdy uczestnik działał w dobrej wierze na podstawie informacji i narzędzi, jakie miał w tamtej chwili. Nie pytamy **„kto zawinił?”**, lecz **„jak system, proces lub narzędzia pozwoliły, by ten błąd trafił na produkcję i pozostał niewidoczny?”**.

---

## 1. Metryczka incydentu

- **Data i czas trwania:** RRRR-MM-DD, od HH:MM do HH:MM (**łączny czas wpływu: XX min**)
- **Priorytet:** P1 / P2
- **Wpływ na użytkowników / biznes:** [np. brak możliwości generowania raportów SIP przez 42 minuty; ok. 120 nieudanych żądań]
- **Czas wykrycia (MTTD):** [np. 8 min — alert lub zgłoszenie klienta]
- **Czas przywrócenia usługi (MTTR):** [np. 42 min]
- **Incident Commander:** [Imię] | **Autor dokumentu:** [Imię]

---

## 2. Podsumowanie wykonawcze (3 zdania — zrozumiałe dla biznesu)

*Co się stało, jaki był wpływ na klientów, jak przywróciliśmy usługę i jaka główna zmiana ma zapobiec powtórce.*

---

## 3. Oś czasu (*Timeline*, czas lokalny / UTC)

| Godzina | Zdarzenie / Akcja |
|---------|-------------------|
| 13:55 | Wdrożenie nowej wersji serwisu `sip-api` v2.14 na produkcję. |
| 14:03 | Alert: wzrost błędów HTTP 500 powyżej 5% (wykrycie po 8 min). |
| 14:07 | Wyznaczenie IC i uruchomienie kanału `#inc-...`. |
| 14:15 | Wysłanie 1. komunikatu do biznesu i działu wsparcia. |
| 14:22 | Diagnoza: nowe, wolne zapytanie SQL w raporcie zajęło wszystkie połączenia z puli `pgx`, więc kolejne żądania czekały i kończyły się błędem. |
| 14:28 | Rozpoczęcie rollbacku do v2.13. |
| 14:37 | Metryki błędów wróciły do 0%; potwierdzenie stabilności i komunikat końcowy. |

---

## 4. Analiza przyczyn (nie jedna „wina”, lecz łańcuch czynników)

- **Bezpośredni wyzwalacz:** zapytanie raportowe bez limitu czasu (`statement_timeout`) i bez indeksu na kolumnie `created_at` w tabeli 15 mln wierszy.
- **Dlaczego przeszło przez testy / CI:** środowisko staging miało tylko 500 wierszy testowych — problem wydajnościowy był tam niewidoczny.
- **Dlaczego przywrócenie trwało 42 min:** brak szybkiego przełącznika (*feature flag*) dla nowego raportu wymusił pełny rollback całej aplikacji.

---

## 5. Co zadziałało dobrze / co wymaga poprawy / gdzie mieliśmy szczęście

- **Zadziałało dobrze:** szybki rollback (9 min), jasna komunikacja do biznesu bez paniki.
- **Wymaga poprawy:** brak alertu na wysycenie puli połączeń bazy; brak realistycznych wolumenów danych na stagingu.
- **Gdzie mieliśmy szczęście:** awaria wystąpiła poza porannym szczytem komunikacyjnym.

---

## 6. Plan działań naprawczych (*Action Items*)

> **Zasada EM:** 3–5 zadań z **jednym właścicielem**, **linkiem do ticketa w Jirze** i **realnym terminem**. Przeglądamy je na spotkaniu operacyjnym działu aż do zamknięcia.

| Nr | Typ | Zadanie naprawcze | Właściciel | Ticket | Termin | Status |
|----|-----|-------------------|------------|--------|--------|--------|
| 1 | Zapobieganie | Dodać domyślny `statement_timeout` (np. 10 s) w kliencie `pgx` dla zapytań raportowych | [Imię] | SIP-812 | RRRR-MM-DD | Do zrobienia |
| 2 | Wykrywanie | Dodać alert przy > 80% wykorzystania puli połączeń PostgreSQL przez 2 min | [Imię] | SIP-813 | RRRR-MM-DD | Do zrobienia |
| 3 | Proces | Zaktualizować skrypt seedowania stagingu o reprezentatywny wolumen danych (1 mln wierszy) | [Imię] | SIP-814 | RRRR-MM-DD | Do zrobienia |

---

**Moduł:** [7. Zarządzanie incydentem i kultura *blameless post-mortem*](../07-incydenty-i-blameless-postmortem.md) · [Spis treści](../../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
