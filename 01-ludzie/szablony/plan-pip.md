# Plan Naprawczy (PIP — *Performance Improvement Plan*)

> **Uwaga:** PIP **nie** może być niespodzianką. Uruchamiaj go dopiero po wcześniejszym, udokumentowanym feedbacku w 1:1 i po wykluczeniu problemów po stronie organizacji (brak narzędzi, niejasne wymagania, przeciążenie). Treść i sposób zakończenia uzgodnij z HR lub prawnikiem: PIP nie jest dokumentem z Kodeksu pracy i nie zastępuje wymagań dotyczących wypowiedzenia.

---

## 1. Dane podstawowe

- **Pracownik:** [Imię i Nazwisko], [Stanowisko, np. Mid Backend Developer (Go)]
- **Przełożony (EM):** [Imię i Nazwisko]
- **Data rozpoczęcia:** RRRR-MM-DD
- **Czas trwania:** [np. 60 dni kalendarzowych — do RRRR-MM-DD]
- **Rytm przeglądów postępu:** co tydzień, [dzień tygodnia, godzina], 30 min (z notatką wysyłaną mailem po spotkaniu)

---

## 2. Podsumowanie luki względem oczekiwań roli

Krótki, oparty na faktach opis rozbieżności między poziomem stanowiska a obserwowanymi wynikami w ostatnich [np. 3 miesiącach]. Bez ocen charakteru („nie stara się”, „ma złe nastawienie”).

- **Obszar 1 — Jakość i samodzielność w dostarczaniu kodu:** W ostatnich 4 sprintach 5 z 6 PR-ów wymagało wielokrotnych poprawek podstawowej obsługi błędów i testów (linki do konkretnych PR-ów / incydentów).
- **Obszar 2 — Komunikacja ryzyk i terminowość:** W 3 zadaniach opóźnienie > 3 dni było zgłaszane dopiero w dniu zakończenia sprintu, bez wcześniejszego sygnału na daily lub w 1:1.

---

## 3. Mierzalne cele i kryteria zaliczenia

Każdy cel musi być jednoznaczny — obie strony muszą tak samo ocenić, czy został spełniony.

| Nr | Obszar | Konkretny, mierzalny cel na okres PIP | Jak zweryfikujemy |
|----|--------|---------------------------------------|-------------------|
| 1 | Jakość dostarczania | Wszystkie PR-y przechodzą CI (testy jednostkowe i integracyjne dla nowej logiki) oraz wymagają ≤ 1 rundy merytorycznych poprawek w *code review* w obszarze wymagań z opisu zadania. | Historia PR-ów i przegląd z Tech Leadem na cotygodniowym check-inie |
| 2 | Komunikacja i przewidywalność | Każde zadanie ma aktualizowany status; blokery przekraczające 4 godziny są zgłaszane na kanale zespołu lub do Tech Leada tego samego dnia. | Logi z daily, Jiry i cotygodniowe podsumowania |
| 3 | Samodzielna realizacja | Samodzielne dostarczenie od projektu po wdrożenie na produkcję zadania [nazwa konkretnego, dobrze opisanego modułu] do [data]. | Działająca funkcja na produkcji, brak krytycznych błędów regresji |

---

## 4. Wsparcie ze strony przełożonego i zespołu

PIP to umowa dwustronna — tu wpisujesz, co **ty** zapewniasz pracownikowi:

- Dedykowane 2 × 45 min tygodniowo *pair programmingu* lub przeglądu podejścia z wyznaczonym Seniorem / Tech Leadem przed rozpoczęciem implementacji.
- Brak nowych zadań ad-hoc i wyłączenie z rotacji dyżurów *supportowych* na czas trwania PIP, żeby umożliwić skupienie.
- Cotygodniowe pisemne podsumowanie postępu (co już jest na poziomie oczekiwań, a co jeszcze wymaga korekty).

---

## 5. Harmonogram przeglądów i możliwe wyniki

| Kamień milowy | Data | Cel spotkania |
|---------------|------|---------------|
| Tydzień 2 — check-in | RRRR-MM-DD | Weryfikacja pierwszych PR-ów i rytmu komunikacji |
| Połowa okresu (Dzień 30) | RRRR-MM-DD | Formalna ocena śródokresowa: na dobrej drodze / zagrożony |
| Zakończenie (Dzień 60) | RRRR-MM-DD | Ostateczna ocena spełnienia celów |

**Możliwe zakończenia planu:**
1. **Zaliczenie PIP:** wszystkie cele zostały spełnione i utrzymane w sposób powtarzalny — powrót do standardowego trybu pracy.
2. **Niezaliczenie PIP:** brak trwałej poprawy mimo zapewnionego wsparcia — podjęcie decyzji kadrowej (zmiana roli lub zakończenie współpracy zgodnie z procedurą HR).

---

*Podpis pracownika (potwierdzenie zapoznania się z planem):* ___________________ Data: __________
*Podpis przełożonego:* ___________________ Data: __________

---

**Moduł:** [6. Słabe wyniki (*underperformance*), PIP i rozstania](../06-underperformance-pip-rozstania.md) · [Spis treści](../../README.md#część-1-ludzie-rekrutacja-i-budowanie-zespołu-people)
