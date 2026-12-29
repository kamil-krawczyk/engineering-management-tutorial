# Cele kwartalne działu: [kwartał i rok]

> **Jak używać:** maksymalnie 2–3 cele. Każdy kluczowy wynik ma wartość początkową, docelową i osobę, która pilnuje pomiaru. Poniższy przykład dotyczy działu rozwijającego system SIP; liczby zastąp własnymi.

## Po co ten kwartał

> *Firma chce w tym roku obsługiwać 15 miast zamiast 6. Dział ma doprowadzić do tego, żeby uruchomienie miasta i rozliczenie miesiąca nie wymagały ręcznej pracy programisty.*

---

## Cel 1: Klienci miejscy rozliczają miesiąc bez naszej pomocy

**Rodzaj:** ambitny · **Właściciel:** [Tech Lead zespołu rozliczeń]

| Kluczowy wynik | Start | Cel | Obecnie | Ocena | Kto mierzy |
|----------------|-------|-----|---------|-------|------------|
| Czas generowania rozliczenia miesięcznego | 40 min | 5 min | 18 min | na dobrej drodze | [osoba] |
| Zgłoszenia do wsparcia o rozliczeniach (mies.) | 22 | 8 | 17 | zagrożony | [osoba] |
| Klienci używający eksportu bez ręcznych poprawek | 3 z 10 | 8 z 10 | 5 z 10 | na dobrej drodze | [osoba] |

## Cel 2: Trzy nowe miasta działają na produkcji do końca kwartału

**Rodzaj:** zobowiązany · **Właściciel:** [Tech Lead zespołu integracji]

| Kluczowy wynik | Start | Cel | Obecnie | Ocena | Kto mierzy |
|----------------|-------|-----|---------|-------|------------|
| Miasta działające na produkcji | 6 | 9 | 7 | zagrożony | [osoba] |
| Czas konfiguracji nowego miasta (praca programisty) | 8 dni | 2 dni | 5 dni | na dobrej drodze | [osoba] |

**Warunek zewnętrzny:** dane o rozkładach od każdego nowego miasta najpóźniej 6 tygodni przed końcem kwartału.

---

## Wskaźniki zdrowia (nie mogą się pogorszyć)

| Wskaźnik | Próg | Obecnie |
|----------|------|---------|
| Dostępność systemu (miesięcznie) | co najmniej 99,9% | 99,94% |
| Odsetek nieudanych wdrożeń | poniżej 10% | 12% — do omówienia na retro |
| Alerty nocne na tydzień | najwyżej 2 | 1 |

## Czego w tym kwartale świadomie nie robimy

- Nowy moduł raportów dla zarządów miast: przeniesiony na kolejny kwartał (decyzja: [PM i EM, data]).
- Przepisanie panelu administracyjnego na nowe komponenty.

## Przeglądy i zmiany

| Data | Co się zmieniło i dlaczego | Kto zatwierdził |
|------|----------------------------|-----------------|
| [15.05] | Miasto C nie dostarczyło danych; uruchomienie 3 tygodnie po ich otrzymaniu | [dyrektor] |

## Rozliczenie na koniec kwartału

| Cel | Wynik | Czego się dowiedzieliśmy |
|-----|-------|--------------------------|
| 1 | [np. 2 z 3 wyników osiągnięte] | [np. zgłoszenia wynikały głównie z niejasnego ekranu, nie z błędów] |
| 2 | | |

---

**Moduł:** [7. Cele zespołu i działu (OKR i cele kwartalne)](../07-cele-zespolu-i-dzialu.md) · [Spis treści](../../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
