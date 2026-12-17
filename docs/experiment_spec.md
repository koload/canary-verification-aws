# Specyfikacja eksperymentów i mechanizmów decyzyjnych

**Tytuł pracy:** Analiza i optymalizacja mechanizmów automatycznej weryfikacji wdrożeń Canary na przykładzie środowiska AWS
**Wariant architektury:** Opcja A — moduł analityczny w Pythonie (uruchamiany w CI/CD) steruje wagami ruchu na ALB (Application Load Balancer — rozdzielacz ruchu HTTP) przez AWS API (`boto3`, zakres wag `0–999`).
**Status:** Wersja robocza v1.0 (do kalibracji parametrów progowych i kosztowych po pilotażu).

---

## 1. Pytania badawcze i hipotezy

* **RQ1 (Szybkość detekcji vs fałszywe wycofania):** W jakim stopniu wielookienkowy mechanizm hybrydowy pozwala skrócić czas detekcji regresji (TTD — *Time-to-Detect*, czas od skierowania ruchu na Canary do decyzji o rollbacku) bez istotnego zwiększenia odsetka fałszywych wycofań (*False Rollback Rate*) względem progów statycznych i testu U Manna-Whitneya o stałym oknie?
* **RQ2 (Niski i średni ruch):** Jak spadek natężenia ruchu (liczba żądań na sekundę kierowanych na wersję Canary) wpływa na moc statystyczną i stabilność decyzji każdego z trzech porównywanych mechanizmów przy występowaniu szumu oraz skoków ruchu bez defektu w kodzie?
* **RQ3 (Narzut CI/CD):** Jaki jest narzut czasowy i kosztowy uruchomienia lekkiego modułu weryfikacji bezpośrednio w potoku CI/CD w architekturze bez Kubernetesa (AWS ECS)?

**Hipotezy weryfikowalne:**
* **H1:** Wariant hybrydowy osiąga krótszą medianę TTD dla ostrych awarii (błędy HTTP 5xx) niż wariant statyczny o stałym 10-minutowym oknie, przy zachowaniu *False Rollback Rate* niższego niż wariant progów statycznych w scenariuszach zdrowych z gwałtownymi skokami ruchu.
* **H2:** W warunkach niskiego ruchu (5 RPS łącznie, 0,5 RPS na Canary) wszystkie mechanizmy odnotowują spadek czułości (*Recall*) na subtelną degradację ogona opóźnień (p99) względem ruchu średniego (50 RPS łącznie, 5 RPS na Canary), natomiast wariant hybrydowy z kontrolą błędu I rodzaju utrzymuje empiryczny *False Rollback Rate* blisko założonego poziomu $\alpha = 0{,}05$.
* **H3:** Narzut czasowy wykonania samego modułu analitycznego w potoku CI/CD (poza czasem oczekiwania na okno pomiarowe Canary) oraz dodatkowy koszt infrastruktury i wywołań API AWS stanowią ułamek kosztu utrzymania ciężkich platform klastrowych (sprawdzenie ilościowe po pilotażu).

---

## 2. Architektura pomiarowa i rozdzielczość metryk

Domyślne metryki ALB w AWS CloudWatch publikowane są w stałym interwale **60 sekund**, niezależnie od krótszego okresu alarmu. Przy ostrych awariach i krótkim oknie pomiarowym ogranicza to rozdzielczość TTD do pełnych minut.

**Przyjęte rozwiązanie pomiarowe:**
1. **Własne metryki aplikacji o wysokiej rozdzielczości (High-Resolution Custom Metrics):** kontenery Django (wersje Baseline V1 i Canary V2) zapisują zagregowane w krótkich paczkach (np. co 5–10 s, aby nie wysyłać osobnego żądania API na każdy request) metryki opóźnień, liczby żądań i błędów HTTP 5xx oraz zużycia pamięci RAM poprzez `PutMetricData` z `StorageResolution=1`. Dane sub-minutowe w CloudWatch dostępne są przez **3 godziny** (60-sekundowe przez 15 dni), dlatego skrypt eksperymentalny po każdym przebiegu zapisuje surowe szeregi czasowe lokalnie do CSV w `experiments/raw/`.
2. **Rozdział ruchu na ALB:** stały podział testowy **90% Baseline (V1) / 10% Canary (V2)** realizowany przez `elbv2.modify_rule` (wagi `900` i `100` z dopuszczalnego zakresu `0–999`).
3. **Warunki końcowe wdrożenia:** maksymalny czas obserwacji `T_max = 600 s` (10 minut). Wcześniejszy sygnał alarmowy natychmiast ustawia wagi na `1000 / 0` (rollback).

---

## 3. Definicja niskiego i średniego natężenia ruchu

Przy podziale 90% Baseline / 10% Canary obciążenie trafiające na nową wersję V2 wynosi:

| Poziom ruchu | Ruch łączny (RPS) | Ruch na Canary (10%) | Próbek / min na V2 | Oczekiwana liczba błędów/min przy e = 0,5% | Wpływ 1 losowego błędu 5xx na V2 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Niski (Low)** | `5 RPS` | `0,5 RPS` | ~30 żądań | 0,15 | Skok wskaźnika błędów o **+3,33 p.p.** |
| **Średni (Medium)** | `50 RPS` | `5 RPS` | ~300 żądań | 1,50 | Skok wskaźnika błędów o **+0,33 p.p.** |

*Uzasadnienie statystyczne:* Przy niskim ruchu (30 żądań/min na Canary) pojedynczy losowy błąd HTTP 500 w 1-minutowym oknie zawyża obserwowany odsetek błędów ponad typowy próg statyczny 2%, co tłumaczy podatność progów na fałszywe wycofania. Jednocześnie przy 2% żądań z opóźnieniem ogona (scenariusz p99) na wersję Canary trafia średnio zaledwie **0,6 wolnego żądania na minutę** (6 próbek na 10 min), co drastycznie obniża moc klasycznych testów statystycznych.

**Profile obciążenia (dla realizmu środowiska):**
* **Profil A (Stały + szum):** odstępy między żądaniami o zmienności losowej wokół docelowego RPS (unika sztucznej równomierności).
* **Profil B (Zmienny / *bursty*):** baza RPS + okresowe skoki ruchu do 2x–3x wartości bazowej (bez błędów w kodzie).

---

## 4. Formalna definicja trzech mechanizmów decyzyjnych

Niech w chwili $t \in (0, T_{\max}]$:
* $X(W)$ — obserwacje z wersji Baseline (V1) w oknie $W$,
* $Y(W)$ — obserwacje z wersji Canary (V2) w oknie $W$,
* $\hat{e}_B(W), \hat{e}_C(W)$ — obserwowany odsetek błędów HTTP 5xx odpowiednio dla V1 i V2 w oknie $W$,
* $\text{SLO} = 0{,}995$ (dopuszczalny budżet błędów $e_0 = 1 - \text{SLO} = 0{,}005$, czyli 0,5%).

### 4.1. Wariant 1 — Progi statyczne (Baseline porównawczy)
Sprawdzany cyklicznie co $\Delta t = 15\text{ s}$ w kroczącym oknie $W_s = 60\text{ s}$ wyłącznie na metrykach Canary (bez porównania z V1 i bez kontroli wielokrotnego testowania):

$$\text{ROLLBACK} \iff \big(\bar{L}_C(W_s) > \tau_L\big) \lor \big(\hat{e}_C(W_s) > \tau_e\big)$$

Wartości wyjściowe (do kalibracji w pilotażu): $\tau_L = 200\text{ ms}$, $\tau_e = 0{,}02$ (2%).

### 4.2. Wariant 2 — Test U Manna-Whitneya w stałym oknie (Fixed-Horizon)
Jednorazowa ocena po zebraniu pełnego okna $T_{\max} = 600\text{ s}$ (brak *peeking* w czasie). W celu ograniczenia autokorelacji sąsiadujących żądań dane wejściowe mogą być agregowane do rozłącznych bloków czasowych (np. bloki 15-sekundowe).

Dla każdej z $K$ metryk (np. opóźnienia oraz zużycie RAM) testowana jest jednostronna hipoteza:
* $H_0$: rozkład metryki na Canary nie jest gorszy od Baseline,
* $H_1$: metryka na Canary jest stochastycznie większa (gorsza) niż na Baseline.

Dla kontroli błędu I rodzaju przy jednoczesnym testowaniu $K$ metryk stosowana jest poprawka **Bonferroniego** ($\alpha_k = \alpha / K$ przy globalnym $\alpha = 0{,}05$) oraz minimalny rozmiar efektu praktycznego $\delta_{\min}$ (np. różnica median lub p95 większa niż ustalony próg ms/MB):

$$\text{ROLLBACK} \iff \exists k \in \{1,\dots,K\}:\; \big(p_k < \alpha / K\big) \land \big(\Delta_k \ge \delta_{\min,k}\big)$$

### 4.3. Wariant 3 — Mechanizm hybrydowy / wielookienkowy (zoptymalizowany)

Globalny budżet błędu I rodzaju $\alpha_{\text{total}} = 0{,}05$ jest dzielony pomiędzy trzy niezależne warstwy decyzyjne (suma Bonferroniego):
* Warstwa A (błędy 5xx): $\alpha_A = 0{,}015$,
* Warstwa B (opóźnienia / ogon p95–p99): $\alpha_B = 0{,}020$,
* Warstwa C (zużycie RAM): $\alpha_C = 0{,}015$.

Decyzja o wycofaniu zapada natychmiast po uruchomieniu **dowolnej** z warstw (reguła `OR`). Promocja wymaga przetrwania do $T_{\max}$ bez alarmu.

#### Warstwa A: Szybkie okno — błędy HTTP 5xx (*Multi-Window Burn Rate* + zabezpieczenie na małą próbę)
Tempo spalania budżetu błędów (*Burn Rate*) definiuje się jako:

$$\text{BR}_C(W) = \frac{\hat{e}_C(W)}{1 - \text{SLO}}$$

Aby uniknąć fałszywych alarmów wywołanych pojedynczym błędem przy niskim ruchu (30 żądań/min), reguła łączy dwa okna czasowe ($W_{\text{short}} = 60\text{ s}$, $W_{\text{med}} = 180\text{ s}$), minimalną liczbę błędów $k_{\min}$ (np. $k_{\min} = 3$) oraz test porównawczy z V1 (np. dokładny jednostronny test Fishera, który nie wymaga dużej próby):

$$\text{Alarm}_A(t) \iff \text{BR}_C(W_{\text{short}}) \ge B_{\text{fast}} \;\land\; \text{BR}_C(W_{\text{med}}) \ge B_{\text{fast}} \;\land\; k_C(W_{\text{med}}) \ge k_{\min} \;\land\; p_{\text{Fisher}}(t) \le \alpha_{A,t}$$

*(Korekta $\alpha_{A,t}$ przy wielokrotnym sprawdzaniu w punktach kontrolnych realizowana przez podział Bonferroniego $\alpha_A / M$, gdzie $M$ to liczba ocen w trakcie wdrożenia).* Wartość $B_{\text{fast}}$ (np. $B_{\text{fast}} = 4$, co dla $\text{SLO} = 99{,}5\%$ odpowiada 2% błędów) zostanie skalibrowana offline.

#### Warstwa B: Długie okno sekwencyjne — dryf opóźnień i ogon p95/p99
Aby wyeliminować błąd wielokrotnego podglądania (*peeking*) i ograniczyć autokorelację szeregów czasowych, dane wejściowe agregowane są w rozłączne bloki (np. 15–30 s). W etapie walidacji offline porównane zostaną dwa podejścia (i jedno z nich zostanie wybrane jako finalne do przebiegów AWS):
1. **Test sekwencyjny mSPRT** (na zlogarytmowanych średnich/p95 bloków, zgodnie z Johari et al., 2017):
   $$\Lambda_t = \int \frac{L_t(\theta)}{L_t(0)}\, d\pi(\theta), \qquad p_t = \min\!\left(1,\, \frac{1}{\Lambda_t}\right)$$
   gwarantuje $\mathbb{P}_{H_0}(\exists t : p_t \le \alpha_B) \le \alpha_B$ przy ciągłej ocenie w czasie.
2. **Punkty kontrolne + korekta błędów** (alternatywa w pełni nieparametryczna): test U Manna-Whitneya (dla dryfu ogólnego) lub test bootstrap/permutacyjny różnicy p95/p99 uruchamiany wyłącznie w $M = 3$ z góry ustalonych chwilach ($t_1 = 180\text{ s}, t_2 = 360\text{ s}, t_3 = 600\text{ s}$) z poprawką **Bonferroniego** ($\alpha_{B,j} = \alpha_B / M$) lub funkcją wydatkowania błędu $\alpha$ typu O'Brien-Fleming (bardzo restrykcyjny próg na początku, łagodniejszy pod koniec okna).

Dodatkowy warunek: praktycznie istotna różnica względem V1 ($\Delta_{\text{latency}} \ge \delta_L$, np. $\ge 15\text{ ms}$ lub $\ge 10\%$).

#### Warstwa C: Wykrywanie powolnego wycieku pamięci (RAM)
Dla różnicy zużycia pamięci $\Delta R_i = \text{RAM}_C(b_i) - \text{RAM}_B(b_i)$ wyliczonej w rozłącznych blokach czasowych $b_i$ (np. co 30 s, w oknie narastającym od 5. minuty wdrożenia) stosowany jest nieparametryczny **test trendu Manna-Kendalla** (jednostronny: trend rosnący) połączony z estymatorem nachylenia **Theila-Sena** (wytrzymały na pojedyncze skoki garbage collectora):

$$\text{Alarm}_C(t) \iff \big(p_{\text{MK}}(t) \le \alpha_C / M_C\big) \land \big(\hat{\beta}_{\text{TS}} \ge \beta_{\min}\big) \land \big(\Delta R_{\text{total}} \ge R_{\min}\big)$$

Wartości wyjściowe: $R_{\min} = 20\text{ MB}$ całkowitego wzrostu względem Baseline, $\beta_{\min}$ do kalibracji offline.

---

## 5. Macierz scenariuszy testowych

Ten sam obraz Dockera aplikacji Django uruchamiany jest jako V1 (wszystkie flagi `0`) i V2 (zmienne środowiskowe wstrzykujące defekt):

| ID | Scenariusz | Klasa prawdziwa | Parametr defektu (wyjściowy) | Profil obciążenia |
| :--- | :--- | :---: | :--- | :--- |
| **S0** | Zdrowe wdrożenie | Negatywna | Brak (wszystkie flagi `0`) | Profil A (stały + szum) |
| **S1** | Zdrowe + skok ruchu | Negatywna | Brak + nagły wzrost ruchu **3x** w połowie okna | Profil B (*bursty*) |
| **S2a** | Ostry skok błędów 5xx | Pozytywna | `FAULT_500_RATE = 0.05` (5%) | Profil A |
| **S2b** | Umiarkowany skok błędów 5xx | Pozytywna | `FAULT_500_RATE = 0.02` (2%) | Profil A |
| **S3** | Degradacja ogona p99 | Pozytywna | `FAULT_TAIL_LATENCY_MS = 800` dla 2% żądań | Profil A |
| **S4** | Subtelna degradacja opóźnień | Pozytywna | `FAULT_LATENCY_DRIFT_PCT = 0.15` (+15%) | Profil A / B |
| **S5** | Stopniowy wyciek pamięci | Pozytywna | `FAULT_MEMORY_LEAK_KB = 256` / żądanie (lub stały przyrost/min) | Profil A |

---

## 6. Liczebność powtórzeń i analiza statystyczna wyników

1. **Etap 1 — Kalibracja i walidacja offline (Monte Carlo / lokalny generator):**
   * $N = 100$ niezależnych powtórzeń każdego scenariusza × 2 poziomy RPS × 3 mechanizmy.
   * Cel: sprawdzenie bez kosztów chmurowych, czy empiryczny błąd I rodzaju na S0 i S1 mieści się w założonym $\alpha = 0{,}05$, oraz wybór między mSPRT a punktami kontrolnymi w Warstwie B.
2. **Etap 2 — Eksperymenty w środowisku AWS:**
   * Start od **pilotażu** (po 1 przebiegu S0 i S2a na obu poziomach RPS) z pomiarem czasu trwania oraz rzeczywistych kosztów z AWS Cost Explorer (ALB, zadania ECS, `PutMetricData`/`GetMetricData`).
   * Docelowo wstępnie **$N = 5\text{–}10$ niezależnych powtórzeń** na kombinację (scenariusz × poziom ruchu), finalnie zatwierdzone po pilotażu pod założony budżet.
3. **Metody oceny statystycznej wyników:**
   * Proporcje (*False Rollback Rate*, *Precision*, *Recall*): estymator punktowy + **95% przedział ufności Wilsona** (poprawny przy małych próbach).
   * TTD (liczony wyłącznie na poprawnie wykrytych regresjach): **mediana, rozstęp ćwiartkowy (IQR)** oraz **95% przedział ufności bootstrap**.
   * Porównanie istotności różnic między wariantami na tych samych seriach danych: **test McNemara** dla decyzji binarnych (rollback/promocja) oraz **test Wilcoxona dla par wiązanych** dla TTD.

---

## 7. Metryki ewaluacji końcowej

* **Time-to-Detect (TTD) [s]:** czas od przełączenia wag na 90/10 do wydania decyzji `ROLLBACK`.
* **Precision, Recall, F1-score:** liczone łącznie na macierzy scenariuszy pozytywnych (S2–S5) i negatywnych (S0–S1).
* **False Rollback Rate (FRR):** raportowany **osobno** dla S0 (szum przy małym/średnim ruchu) oraz S1 (skok ruchu bez defektu).
* **Narzut czasowy CI/CD [s]:** czas wykonania kroku weryfikacji (bez `T_max` samego okna pomiarowego) oraz czas przełączenia wag/rollbacku przez API AWS.
* **Koszt [USD]:** rzeczywisty szacunek kosztu uruchomienia pojedynczej weryfikacji oraz utrzymania środowiska w wybranym regionie AWS (do uzupełnienia na podstawie pilotażu).

---

## 8. Ograniczenia (do omówienia w rozdziale 4.4)

* Syntetyczna aplikacja REST API (Django) i syntetyczne profile obciążenia (Locust) ograniczają pełne uogólnienie wyników (*external validity*) na złożone systemy mikroserwisowe z wieloma zależnościami.
* Testy sekwencyjne i korekty błędu I rodzaju opierają się na przybliżonej niezależności bloków czasowych — silna autokorelacja przy krótkich blokach może wymagać zwiększenia szerokości bloku.
* Wybór jednego regionu AWS i ograniczonej liczby powtórzeń na chmurze ze względów budżetowych; pełna macierz o dużej liczności uzupełniona jest walidacją offline.