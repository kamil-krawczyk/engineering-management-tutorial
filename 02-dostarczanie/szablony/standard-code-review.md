# Standard *Code Review* działu inżynierii

> **Cel tego dokumentu:** *Code review* służy poprawie jakości kodu, dzieleniu się wiedzą i zapobieganiu błędom w produkcji — **nie** udowadnianiu racji ani ręcznemu sprawdzaniu formatowania, które powinien robić automat w CI.

---

## 1. Automatyzacja najpierw (czego ludzie NIE sprawdzają)

Zanim PR trafi do recenzenta, CI musi przejść:
- Formatowanie i styl (`gofmt`, `golangci-lint`, `eslint`, `prettier`).
- Kompilacja i testy jednostkowe/integracyjne.
- Podstawowy skan bezpieczeństwa zależności i sekretów.

Jeśli dyskusja w PR dotyczy nawiasów, importów albo kolejności pól — dodajemy regułę do lintera, zamiast powtarzać komentarz.

---

## 2. Wielkość i opis PR (obowiązki autora)

- **Zalecany rozmiar:** do **300–400 linii zmienionego kodu** (bez plików generowanych i lockfile'ów). To orientacja, a nie sztywny limit. Większe zmiany dzielimy na mniejsze, logiczne PR-y (np. za *feature flagą* lub najpierw refaktoring, potem funkcja).
- **Krótki opis PR odpowiada na 3 pytania:**
  1. *Co i dlaczego zmieniamy?* (link do ticketa / ADR).
  2. *Jak to przetestowano?* (testy automatyczne, zrzut ekranu dla Angulara, plan zapytania dla krytycznego SQL).
  3. *Czy są ryzyka wdrożeniowe?* (migracja bazy, zmiana konfiguracji, kolejność wdrożenia).
- **Self-review:** autor sam przegląda diff w Gicie przed poproszeniem innych o review.

---

## 3. SLA czasu reakcji (priorytet recenzji)

- **Pierwsza reakcja recenzenta:** cel to **4 godziny robocze**, a najpóźniej do końca tego samego dnia roboczego.
- **Wskazówka operacyjna:** sprawdzamy oczekujące PR-y przed podjęciem nowego zadania z tablicy (zasada „najpierw domykamy pracę w toku, potem otwieramy nową”).
- Pilny *hotfix* produkcyjny: recenzja natychmiastowa po sygnale na kanale zespołu.

---

## 4. Konwencja komentarzy (jasność intencji)

Używamy prefiksów, żeby autor od razu wiedział, co blokuje merge, a co jest tylko sugestią (inspirowane *Conventional Comments*):

| Prefiks | Znaczenie | Czy blokuje merge? |
|---------|-----------|--------------------|
| **`blocker:`** | Błąd logiczny, luka bezpieczeństwa, wyciek zasobów, brak obsługi błędów lub brak kluczowego testu. | **Tak** |
| **`suggestion:`** | Pomysł na czytelniejszy lub prostszy kod — decyzja należy do autora. | **Nie** |
| **`nit:`** | Drobiazg kosmetyczny (np. nazwa zmiennej, literówka w komentarzu). | **Nie** |
| **`question:`** | Pytanie o kontekst („dlaczego tutaj potrzebujemy tej blokady?”) — bez intencji krytyki. | Zależnie od odpowiedzi |
| **`praise:`** | Docenienie dobrego rozwiązania lub czytelnego testu | **Nie** |

---

## 5. Kultura i rozstrzyganie sporów

1. **Krytykuj kod, nie autora:** pisz *„To zapytanie wykona pełny skan tabeli”*, a nie *„Zrobiłeś wolne zapytanie”*.
2. **Dodawaj „dlaczego”** przy komentarzach blokujących i proponuj kierunek poprawy.
3. **Reguła 3 wymian:** jeśli pod jednym wątkiem pojawiły się 3 komentarze bez porozumienia — przerwij pisanie i zdzwoń się na 5 minut. Jeśli pat nadal trwa, rozstrzyga Tech Lead (a decyzję zapisujecie krótko w komentarzu PR).

---

## Kod pisany z pomocą AI

- **Autor odpowiada za cały PR** i umie wyjaśnić każdą zmianę bez odsyłania do narzędzia.
- **Dopuszczone narzędzia:** [lista, z planem lub typem konta].
- **Nie wysyłamy do narzędzi:** danych osobowych, sekretów, kodu i dokumentów klientów objętych poufnością.
- **Agenci** działają na osobnej gałęzi, bez dostępu do produkcji i bez prawa do mergowania.
- Recenzent sprawdza w szczególności nowe zależności, istnienie wywoływanych funkcji i to, czy testy opisują zachowanie.
- Te same limity wielkości PR obowiązują bez względu na to, kto lub co pisało kod.

---

**Moduł:** [3. Code review i standardy inżynierskie w skali działu](../03-code-review-i-standardy.md) · [Spis treści](../../README.md#część-2-procesy-dostarczanie-i-jakość-w-skali-działu-delivery)
