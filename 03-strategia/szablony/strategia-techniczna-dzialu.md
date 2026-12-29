# Strategia techniczna działu inżynierii: [Rok, np. 2026/2027]

> **Zasada:** Strategia techniczna **nie** jest listą frameworków do wypróbowania. To maksymalnie **2–3 strony** łączące cele biznesowe firmy z konkretnymi wyborami technicznymi działu: **Diagnoza → Zasady przewodnie → 3–4 główne inicjatywy + Radar technologiczny**.

---

## 1. Kontekst biznesowy (dokąd zmierza firma w najbliższych 12–18 miesiącach)

- Planowany wzrost liczby klientów (miast/operatorów SIP) z 6 do 15 (×2,5 obciążenia i wymagań SLA).
- Wejście na nowe przetargi wymagające certyfikacji bezpieczeństwa i szybkiego wdrażania zmian (< 2 tygodnie).
- Wzrost działu z 2 do 3 zespołów produktowych (z 11 do ~16 osób) — bez rozbicia spójności kodu.

---

## 2. Szczera diagnoza stanu obecnego (3 główne ograniczenia)

1. **Wąskie gardło wdrożeń i utrzymania:** ręczne kroki wdrożeniowe i niespójna konfiguracja środowisk powodują średni *Lead Time* 6 dni.
2. **Nierówna jakość obserwowalności:** każdy serwis loguje inaczej, przez co diagnoza incydentów trwa za długo.
3. **Niski *bus factor* i różne wzorce:** trzy różne sposoby obsługi błędów i zapytań SQL w Go spowalniają onboarding nowych osób.

---

## 3. Zasady przewodnie (*Guiding Principles* — czym kierujemy się przy wyborach)

Każda zasada zawiera jawny **kompromis** („wybieramy X **ponad** Y”):
1. **Nudna, sprawdzona technologia ponad nowinki:** trzymamy się wspólnego rdzenia (**Go, Angular, PostgreSQL, Podman**); nową technologię dokładamy tylko po zatwierdzonym RFC z wyraźnym uzasadnieniem TCO.
2. **Modularny monolit ponad przedwczesne mikroserwisy:** dzielimy kod na czyste moduły z granicami domenowymi; osobny serwis wydzielamy dopiero przy twardej potrzebie skalowania lub niezależnego cyklu wydań.
3. **Złote ścieżki (*Golden Paths*) ponad nakazy:** nie zakazujemy innych rozwiązań — dbamy o to, by skorzystanie z działowego szablonu (logi `slog`, metryki, CI, `pgx`, testy) było wyraźnie szybsze niż budowanie własnego.

---

## 4. Główne inicjatywy strategiczne (maks. 3–4 na cały rok!)

| Inicjatywa | Jaki problem biznesowy usuwa | Właściciel (TL / Staff) | Mierzalny efekt (*Success Metric*) | Horyzont |
|------------|--------------------------|-------------------------|------------------------------------|----------|
| **1. Golden Path dla usług Go + Angular** | Skraca start nowych modułów i onboarding z 6 do 2 tyg. | Tech Lead Backend + Frontend | 100% nowych usług i ≥ 70% istniejących korzysta ze wspólnego szablonu CI/logów/metryk | Q1–Q2 |
| **2. Odporność bazy PostgreSQL i *zero-downtime*** | Spełnienie wymagań SLA 99,95% w przetargach | Senior Backend / DBA | 0 przestojów przy migracjach; przetestowany failover < 2 min raz na kwartał | Q2 |
| **3. Automatyzacja wdrożeń i testów kontraktowych** | Skraca *Lead Time* i redukuje regresje między Go a Angularem | Tech Lead + QA Lead | *Deployment Frequency* ≥ 3/tydz., *CFR* < 8% | Q3 |

---

## 5. Radar technologiczny działu (kompas decyzji)

| Status | Technologie i wzorce | Zasada dla zespołów |
|--------|----------------------|---------------------|
| **ADOPT (Złota ścieżka)** | Go (standardowe `net/http`, `slog`, `pgx`), Angular (signals/standalone), PostgreSQL 17, Podman, OpenAPI | Domyślny wybór bez potrzeby osobnego RFC. |
| **TRIAL (Pilotaż w 1 projekcie)** | `sqlc`, testy kontraktowe OpenAPI, *feature flags* | Testujemy w 1 wybranym zespole, ocena po kwartale. |
| **HOLD (Nie dokładamy nowych użyć)** | Ręczne skrypty wdrożeniowe Bash bez CI, ORM-y ukrywające SQL, wersje Angulara bez wsparcia bezpieczeństwa | Nie wprowadzamy w nowym kodzie; stopniowo wygaszamy przy okazjach. |

---

**Moduł:** [6. Strategia techniczna działu i *golden paths*](../06-strategia-techniczna-i-golden-paths.md) · [Spis treści](../../README.md#część-3-biznes-strategia-i-kierowanie-działem-strategy)
