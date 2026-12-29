# Matryca delegowania (*Delegation Board*)

Użyj tej tabeli razem z zespołem lub Tech Leadem, żeby ustalić, **kto podejmuje decyzje** w poszczególnych obszarach. Zapobiega to zarówno mikrozarządzaniu, jak i zostawieniu kogoś bez wsparcia.

## Skala 7 poziomów delegowania (wg *Management 3.0 / Delegation Poker*)

| Poziom | Nazwa | Kto decyduje i jak to działa |
|--------|-------|------------------------------|
| **1** | **Powiedz (*Tell*)** | EM podejmuje decyzję i ją komunikuje (np. kwestie bezpieczeństwa, prawne, kryzys). |
| **2** | **Przekonaj (*Sell*)** | EM podejmuje decyzję, ale tłumaczy kontekst i odpowiada na pytania. |
| **3** | **Skonsultuj (*Consult*)** | EM zbiera opinie zespołu przed decyzją, ale sam podejmuje ostateczny wybór. |
| **4** | **Uzgodnij (*Agree*)** | Wspólna decyzja EM i zespołu (konsensus lub jasna reguła głosowania). |
| **5** | **Doradź (*Advise*)** | Zespół / właściciel decyduje; EM dzieli się opinią i ryzykami, ale nie narzuca wyboru. |
| **6** | **Zapytaj (*Inquire*)** | Właściciel decyduje samodzielnie i po fakcie wyjaśnia EM kontekst i wynik. |
| **7** | **Deleguj (*Delegate*)** | Pełna autonomia właściciela — EM nie musi być informowany, chyba że przekroczono granice budżetu/SLA. |

---

## Matryca obszarów decyzyjnych działu (przykład do dostosowania)

| Obszar decyzyjny | Obecny poziom | Docelowy poziom (za 2 kwartały) | Właściciel / Rola | Granice bezpieczeństwa (*guardrails*) |
|------------------|---------------|---------------------------------|-------------------|---------------------------------------|
| Dobór bibliotek Go / Angular w obrębie jednego serwisu | 6 (Zapytaj) | 7 (Deleguj) | Tech Lead / Senior | Licencja dopuszczona (MIT/Apache/BSD), brak krytycznych CVE |
| Zmiana schematu bazy PostgreSQL w produkcji | 5 (Doradź) | 6 (Zapytaj) | Senior Backend + DBA/TL | Migracja bez przestoju (*expand-contract*), plan rollbacku |
| Kolejność zadań wewnątrz sprintu | 7 (Deleguj) | 7 (Deleguj) | Zespół + PM | Cel sprintu i SLA incydentów P1/P2 nienaruszone |
| Standard code review i konfiguracja linterów | 4 (Uzgodnij) | 5 (Doradź) | Zespół | Czas reakcji na PR ≤ 1 dzień roboczy |
| Decyzja o zatrudnieniu kandydata (oferta) | 3 (Skonsultuj) | 3 (Skonsultuj) | EM (po *debriefie* zespołu) | Zgodność z widełkami budżetowymi i *scorecardem* |
| Prowadzenie incydentu P1 (*Incident Commander*) | 5 (Doradź) | 6 (Zapytaj) | Dyżurny Senior / TL | Komunikat do biznesu co 30 min, priorytet: przywrócenie usługi |
| Zakup nowego narzędzia SaaS > 2000 zł/mies. | 2 (Przekonaj) | 3 (Skonsultuj) | EM / Dyrektor | Wymagana analiza TCO i zgoda bezpieczeństwa |

---

## Brief delegowania konkretnej inicjatywy (skopiuj przed przekazaniem odpowiedzialności)

- **Inicjatywa / cel:** np. migracja powiadomień SIP z pollingu SQL na wzorzec Outbox (z `LISTEN/NOTIFY` najwyżej jako sygnałem, bo samo `NOTIFY` nie dostarczy zdarzeń odbiorcy, który był w tym czasie rozłączony).
- **Właściciel:** [Imię]
- **Poziom delegowania:** np. 5 (*Doradź*) — ty wybierasz architekturę i prowadzisz wdrożenie, ja recenzuję RFC pod kątem ryzyka SLA.
- **Kryterium sukcesu (*Definition of Done*):** opóźnienie p95 < 500 ms, 0 utraconych powiadomień po restarcie, metryki w dashboardzie.
- **Granice (*guardrails*):** termin do końca kwartału, brak nowych płatnych usług bez akceptacji budżetu, migracja bez przestoju.
- **Punkty kontrolne:** przegląd RFC (data), przegląd przed wdrożeniem na produkcję (data).

---

**Moduł:** [4. Delegowanie odpowiedzialności, nie tylko zadań](../04-delegowanie-bez-mikrozarzadzania.md) · [Spis treści](../../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
