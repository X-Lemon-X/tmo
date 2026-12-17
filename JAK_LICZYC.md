# TMO: jak liczyć zadania (Problem set 1)

> Podgląd w VS Code: otwórz ten plik i naciśnij **Ctrl+Shift+V**.

**Spis:** [Schemat LP](#0-schemat-każdego-zadania-z-lp) · [Zad. 1–4 ekstrema](#zadania-14-ekstrema-lokalne) · [Zad. 5–6 przekształcenia](#zadanie-5-zmienne-bez-ograniczenia-znaku) · [Zad. 7](#zadanie-7-parametry-i-interpretacja-graficzna) · [Simpleks 8–10](#zadania-810-simpleks-dwufazowy) · [Zad. 11](#zadanie-11-iloraz-funkcji-liniowych) · [Zad. 12 dualność](#zadanie-12-zadanie-dualne) · [LP7](#lp7-twoje-zadanie-komputerowe)

---

## 0. Schemat każdego zadania z LP

![schemat](img/schemat.png)

Słowa z treści i ich zapis:

| w treści | zapis |
|---|---|
| co najwyżej, nie więcej niż, budżet | ≤ |
| co najmniej, minimum | ≥ |
| dokładnie | = |
| co najmniej 25% zatrudnionych to RN | RN ≥ 0.25·(MA+RN+NP+MD) |

---

## Zadania 1–4: ekstrema lokalne

**Przepis (zawsze ten sam):**

1. Policz pochodne cząstkowe i przyrównaj wszystkie do zera: ∇f = 0. Dostajesz punkty stacjonarne.
2. Zbuduj hesjan H (tablica drugich pochodnych).
3. W każdym punkcie sprawdź znaki **minorów wiodących** D1, D2, D3 (wyznaczniki lewych górnych kwadratów 1×1, 2×2, 3×3):

| D1, D2, D3 | wniosek |
|---|---|
| +, +, + | minimum lokalne |
| −, +, − | maksimum lokalne |
| inny układ, wszystkie ≠ 0 | siodło |
| któryś = 0 | test nie wystarcza, sprawdź wartości własne λ |

![typy](img/typy_punktow.png)

### Zadanie 1: f = (x² − 2y²)·e^(−x²−y²)

- fx = 2x·e^(…)·(1 − x² + 2y²) = 0
- fy = 2y·e^(…)·(−2 − x² + 2y²) = 0

e^(…) nigdy nie jest zerem. Przypadek x≠0 i y≠0 jest sprzeczny (oba nawiasy naraz nie mogą być zerem).

| punkt | fxx | fyy | typ | f |
|---|---|---|---|---|
| (0,0) | 2 | −4 | siodło | 0 |
| (±1,0) | −4/e | −6/e | **maksimum** | 1/e |
| (0,±1) | 6/e | 8/e | **minimum** | −2/e |

(fxy = 0 we wszystkich tych punktach.)

![z1](img/z1.png)

### Zadanie 2: f = (x−z)²(y+4) + (y−z)² + z²

- fx = 2(x−z)(y+4) = 0
- fy = (x−z)² + 2(y−z) = 0
- fz = −2(x−z)(y+4) − 2(y−z) + 2z = 0

Z pierwszego równania: x = z albo y = −4.

- x = z → y = z → z = 0, punkt **(0,0,0)**
- y = −4 → z = −2, (x+2)² = 4, punkty **(0,−4,−2)** i **(−4,−4,−2)**

W (0,0,0): H = [[8,0,−8],[0,2,−2],[−8,−2,12]], D = 8, 16, 32 → **minimum**, f = 0.
W pozostałych dwóch D1 = 0 i D2 = −16 < 0 → **siodła**. Maksimów brak.

### Zadanie 3: f = x³ + y³ + z³ + 3xy + 3xz

- x² + y + z = 0
- y² + x = 0
- z² + x = 0

Z dwóch ostatnich z = ±y. Wychodzą punkty (0,0,0) i P = (−2^(2/3), −2^(1/3), −2^(1/3)).

- (0,0,0): λ = 0, +3√2, −3√2 → **siodło**
- P: D1 < 0, D2 > 0, D3 < 0 → **maksimum**, f = 4. Minimów brak.

### Zadanie 4: f = x⁴ − x²y + y² − y − yz + z²/2

- 4x³ − 2xy = 0
- −x² + 2y − 1 − z = 0
- −y + z = 0

z = y, więc y = x² + 1. Z pierwszego: x = 0 albo y = 2x².

| punkt | D1, D2, D3 | typ | f |
|---|---|---|---|
| (0,1,1) | −2, −4, −2 | siodło | −1/2 |
| (±1,2,2) | 8, 12, 4 | **minimum** | −1 |

---

## Zadanie 5: zmienne bez ograniczenia znaku

**Trik:** liczbę dowolnego znaku zapisujesz jako różnicę nieujemnych. Dla trzech zmiennych wystarczy **jedno wspólne** t:

x1 = y1 − t, x2 = y2 − t, x3 = y3 − t, gdzie y1, y2, y3, t ≥ 0

Podstawiasz i porządkujesz:

- max y1 − 4y2 + 8y3 − 5t
- 5y1 − 2y2 + 4y3 − 7t ≤ 17
- y1 + y2 − 2t ≤ 6
- y1 − 3y3 + 2t ≤ 9

---

## Zadanie 6: min z max i wartości bezwzględnych

**Trik:** wprowadź t, które jest „sufitem” dla wszystkich wyrażeń, i minimalizuj t. Warunek |u| ≤ t to dwie liniowe nierówności: u ≤ t oraz −u ≤ t.

![z6](img/z6.png)

- min t
- x1 − 3x2 ≤ t, −x1 + 3x2 ≤ t
- 4x2 − x1 ≤ t, x1 − 4x2 ≤ t
- x1 + x2 ≤ 5, x1 − 2x2 ≤ 1
- x1, x2 ≥ 0 (t ≥ 0 wynika z powyższych)

Rozwiązanie: x1 = x2 = 0, t = 0.

---

## Zadanie 7: parametry i interpretacja graficzna

**(a)** Z dwóch równości wyliczasz dwie zmienne:

- x2 = 4 + 2Δ − x1 + x4
- x3 = 3 + 3Δ − x1 + x4

Warunki x2 ≥ 0 i x3 ≥ 0 dają x1 − x4 ≤ M, gdzie **M = min(4+2Δ, 3+3Δ)**, czyli M = 3+3Δ dla Δ ≤ 1 i M = 4+2Δ dla Δ > 1.

Po podstawieniu: **max (α−3)·x1 − x4 + 11 + 7Δ**, przy x1 − x4 ≤ M, x1, x4 ≥ 0.

**(b)** Obszar zawsze jest niepusty i nieograniczony. Wzdłuż brzegu x4 = x1 − M cel rośnie z nachyleniem α − 4.

![z7](img/z7.png)

| α | Δ ≥ −1 (M ≥ 0) | Δ < −1 (M < 0) |
|---|---|---|
| α > 4 | nieograniczone | nieograniczone |
| α = 4 | cała półprosta x4 = x1−M, x1 ≥ M; z = 11+7Δ+M | półprosta x4 = x1−M, x1 ≥ 0; z = 11+7Δ+M |
| 3 < α < 4 | (M, 0); z = 11+7Δ+(α−3)M | (0, −M); z = 14+10Δ |
| α = 3 | odcinek x1 ∈ [0, M], x4 = 0; z = 11+7Δ | (0, −M); z = 14+10Δ |
| α < 3 | (0, 0); z = 11+7Δ | (0, −M); z = 14+10Δ |

---

## Zadania 8–10: simpleks dwufazowy

**Przygotowanie:**

1. Prawa strona ma być ≥ 0 (jak jest ujemna, pomnóż przez −1 i odwróć znak).
2. „≤” → dodaj zmienną dopełniającą +s.
3. „≥” → odejmij s i dodaj zmienną sztuczną +a.
4. „=” → dodaj tylko a.

**Faza I** szuka dowolnego wierzchołka dopuszczalnego (zeruje zmienne a). **Faza II** idzie po wierzchołkach do optimum.

**Jeden krok:**

1. Kolumna wchodząca: najbardziej ujemna liczba w dolnym wierszu.
2. Wiersz wychodzący: najmniejszy iloraz prawa strona / liczba w kolumnie (tylko dla liczb **dodatnich**).
3. Podziel wiersz przez element na przecięciu, potem wyzeruj resztę kolumny.

Dolny wiersz to zapis z − cᵀx = 0, dlatego szukamy liczb ujemnych. Niektórzy wykładowcy używają odwrotnych znaków: sprawdź w notatkach.

### Zadanie 8: max −x1 + 2x2

![z8](img/z8.png)

#### Faza I: maksymalizujemy w = −(suma zmiennych sztucznych)

| baza | x1 | x2 | s1 | s2 | s3 | a1 | prawa str. |
|---|---|---|---|---|---|---|---|
| **a1** | 1 | 0 | -1 | 0 | 0 | 1 | 1 |
| **s2** | -1 | 1 | 0 | 1 | 0 | 0 | 1 |
| **s3** | 3 | -1 | 0 | 0 | 1 | 0 | 5 |
| **w** | -1 | 0 | 1 | 0 | 0 | 0 | -1 |

Punkt (x1=0, x2=0). Wchodzi **x1** (najbardziej ujemne: -1). Test ilorazów: a1: 1 ÷ 1 = 1, s3: 5 ÷ 3 = 5/3. Wychodzi **a1**.

| baza | x1 | x2 | s1 | s2 | s3 | a1 | prawa str. |
|---|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1 | 0 | 0 | 1 | 1 |
| **s2** | 0 | 1 | -1 | 1 | 0 | 1 | 2 |
| **s3** | 0 | -1 | 3 | 0 | 1 | -3 | 2 |
| **w** | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

W wierszu w nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=1, x2=0)).

w = 0, więc istnieje punkt dopuszczalny. Kasujemy kolumny sztuczne.

#### Faza II: prawdziwa funkcja celu

| baza | x1 | x2 | s1 | s2 | s3 | prawa str. |
|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1 | 0 | 0 | 1 |
| **s2** | 0 | 1 | -1 | 1 | 0 | 2 |
| **s3** | 0 | -1 | 3 | 0 | 1 | 2 |
| **z** | 0 | -2 | 1 | 0 | 0 | -1 |

Punkt (x1=1, x2=0). Wchodzi **x2** (najbardziej ujemne: -2). Test ilorazów: s2: 2 ÷ 1 = 2. Wychodzi **s2**.

| baza | x1 | x2 | s1 | s2 | s3 | prawa str. |
|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1 | 0 | 0 | 1 |
| **x2** | 0 | 1 | -1 | 1 | 0 | 2 |
| **s3** | 0 | 0 | 2 | 1 | 1 | 4 |
| **z** | 0 | 0 | -1 | 2 | 0 | 3 |

Punkt (x1=1, x2=2). Wchodzi **s1** (najbardziej ujemne: -1). Test ilorazów: s3: 4 ÷ 2 = 2. Wychodzi **s3**.

| baza | x1 | x2 | s1 | s2 | s3 | prawa str. |
|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | 0 | 1/2 | 1/2 | 3 |
| **x2** | 0 | 1 | 0 | 3/2 | 1/2 | 4 |
| **s1** | 0 | 0 | 1 | 1/2 | 1/2 | 2 |
| **z** | 0 | 0 | 0 | 5/2 | 1/2 | 5 |

W wierszu z nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=3, x2=4)).


**Wynik: x1 = 3, x2 = 4, z = 5.**

### Zadanie 9: max −2x1 − x2

![z9](img/z9.png)

#### Faza I: maksymalizujemy w = −(suma zmiennych sztucznych)

| baza | x1 | x2 | s1 | s2 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|
| **a1** | 1 | 1 | -1 | 0 | 1 | 0 | 3 |
| **a2** | -1 | 1 | 0 | -1 | 0 | 1 | 1 |
| **w** | 0 | -2 | 1 | 1 | 0 | 0 | -4 |

Punkt (x1=0, x2=0). Wchodzi **x2** (najbardziej ujemne: -2). Test ilorazów: a1: 3 ÷ 1 = 3, a2: 1 ÷ 1 = 1. Wychodzi **a2**.

| baza | x1 | x2 | s1 | s2 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|
| **a1** | 2 | 0 | -1 | 1 | 1 | -1 | 2 |
| **x2** | -1 | 1 | 0 | -1 | 0 | 1 | 1 |
| **w** | -2 | 0 | 1 | -1 | 0 | 2 | -2 |

Punkt (x1=0, x2=1). Wchodzi **x1** (najbardziej ujemne: -2). Test ilorazów: a1: 2 ÷ 2 = 1. Wychodzi **a1**.

| baza | x1 | x2 | s1 | s2 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1/2 | 1/2 | 1/2 | -1/2 | 1 |
| **x2** | 0 | 1 | -1/2 | -1/2 | 1/2 | 1/2 | 2 |
| **w** | 0 | 0 | 0 | 0 | 1 | 1 | 0 |

W wierszu w nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=1, x2=2)).

w = 0, więc istnieje punkt dopuszczalny. Kasujemy kolumny sztuczne.

#### Faza II: prawdziwa funkcja celu

| baza | x1 | x2 | s1 | s2 | prawa str. |
|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1/2 | 1/2 | 1 |
| **x2** | 0 | 1 | -1/2 | -1/2 | 2 |
| **z** | 0 | 0 | 3/2 | -1/2 | -4 |

Punkt (x1=1, x2=2). Wchodzi **s2** (najbardziej ujemne: -1/2). Test ilorazów: x1: 1 ÷ 1/2 = 2. Wychodzi **x1**.

| baza | x1 | x2 | s1 | s2 | prawa str. |
|---|---|---|---|---|---|
| **s2** | 2 | 0 | -1 | 1 | 2 |
| **x2** | 1 | 1 | -1 | 0 | 3 |
| **z** | 1 | 0 | 1 | 0 | -3 |

W wierszu z nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=0, x2=3)).


**Wynik: x1 = 0, x2 = 3, z = −3.**

### Zadanie 10: max 3x1 + 2x2

![z10](img/z10.png)

#### Faza I: maksymalizujemy w = −(suma zmiennych sztucznych)

| baza | x1 | x2 | s1 | s2 | s3 | s4 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|---|---|
| **a1** | 1 | -1 | -1 | 0 | 0 | 0 | 1 | 0 | 1 |
| **a2** | 0 | 1 | 0 | -1 | 0 | 0 | 0 | 1 | 2 |
| **s3** | 2 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 10 |
| **s4** | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 4 |
| **w** | -1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | -3 |

Punkt (x1=0, x2=0). Wchodzi **x1** (najbardziej ujemne: -1). Test ilorazów: a1: 1 ÷ 1 = 1, s3: 10 ÷ 2 = 5, s4: 4 ÷ 1 = 4. Wychodzi **a1**.

| baza | x1 | x2 | s1 | s2 | s3 | s4 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|---|---|
| **x1** | 1 | -1 | -1 | 0 | 0 | 0 | 1 | 0 | 1 |
| **a2** | 0 | 1 | 0 | -1 | 0 | 0 | 0 | 1 | 2 |
| **s3** | 0 | 3 | 2 | 0 | 1 | 0 | -2 | 0 | 8 |
| **s4** | 0 | 1 | 1 | 0 | 0 | 1 | -1 | 0 | 3 |
| **w** | 0 | -1 | 0 | 1 | 0 | 0 | 1 | 0 | -2 |

Punkt (x1=1, x2=0). Wchodzi **x2** (najbardziej ujemne: -1). Test ilorazów: a2: 2 ÷ 1 = 2, s3: 8 ÷ 3 = 8/3, s4: 3 ÷ 1 = 3. Wychodzi **a2**.

| baza | x1 | x2 | s1 | s2 | s3 | s4 | a1 | a2 | prawa str. |
|---|---|---|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1 | -1 | 0 | 0 | 1 | 1 | 3 |
| **x2** | 0 | 1 | 0 | -1 | 0 | 0 | 0 | 1 | 2 |
| **s3** | 0 | 0 | 2 | 3 | 1 | 0 | -2 | -3 | 2 |
| **s4** | 0 | 0 | 1 | 1 | 0 | 1 | -1 | -1 | 1 |
| **w** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |

W wierszu w nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=3, x2=2)).

w = 0, więc istnieje punkt dopuszczalny. Kasujemy kolumny sztuczne.

#### Faza II: prawdziwa funkcja celu

| baza | x1 | x2 | s1 | s2 | s3 | s4 | prawa str. |
|---|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1 | -1 | 0 | 0 | 3 |
| **x2** | 0 | 1 | 0 | -1 | 0 | 0 | 2 |
| **s3** | 0 | 0 | 2 | 3 | 1 | 0 | 2 |
| **s4** | 0 | 0 | 1 | 1 | 0 | 1 | 1 |
| **z** | 0 | 0 | -3 | -5 | 0 | 0 | 13 |

Punkt (x1=3, x2=2). Wchodzi **s2** (najbardziej ujemne: -5). Test ilorazów: s3: 2 ÷ 3 = 2/3, s4: 1 ÷ 1 = 1. Wychodzi **s3**.

| baza | x1 | x2 | s1 | s2 | s3 | s4 | prawa str. |
|---|---|---|---|---|---|---|---|
| **x1** | 1 | 0 | -1/3 | 0 | 1/3 | 0 | 11/3 |
| **x2** | 0 | 1 | 2/3 | 0 | 1/3 | 0 | 8/3 |
| **s2** | 0 | 0 | 2/3 | 1 | 1/3 | 0 | 2/3 |
| **s4** | 0 | 0 | 1/3 | 0 | -1/3 | 1 | 1/3 |
| **z** | 0 | 0 | 1/3 | 0 | 5/3 | 0 | 49/3 |

W wierszu z nie ma liczb ujemnych → **koniec tej fazy** (punkt (x1=11/3, x2=8/3)).


**Wynik: x1 = 11/3, x2 = 8/3, z = 49/3.**

---

## Zadanie 11: iloraz funkcji liniowych

**Trik (Charnes–Cooper):** t = 1/(x1 + 2x2 + 2), y1 = t·x1, y2 = t·x2. Mianownik staje się warunkiem „= 1”, a ograniczenia mnożysz przez t.

- max 2y1 − y2 + 3t
- y1 − t ≤ 0
- −y2 + t ≤ 0
- 2y1 + y2 − 2t ≤ 0
- y1 + 2y2 + 2t = 1
- y1, y2, t ≥ 0

Numery s i a w tabelach odpowiadają kolejności warunków powyżej.

#### Faza I: maksymalizujemy w = −(suma zmiennych sztucznych)

| baza | y1 | y2 | t | s1 | s2 | s3 | a4 | prawa str. |
|---|---|---|---|---|---|---|---|---|
| **s1** | 1 | 0 | -1 | 1 | 0 | 0 | 0 | 0 |
| **s2** | 0 | -1 | 1 | 0 | 1 | 0 | 0 | 0 |
| **s3** | 2 | 1 | -2 | 0 | 0 | 1 | 0 | 0 |
| **a4** | 1 | 2 | 2 | 0 | 0 | 0 | 1 | 1 |
| **w** | -1 | -2 | -2 | 0 | 0 | 0 | 0 | -1 |

Punkt (y1=0, y2=0, t=0). Wchodzi **y2** (najbardziej ujemne: -2). Test ilorazów: s3: 0 ÷ 1 = 0, a4: 1 ÷ 2 = 1/2. Wychodzi **s3**.

| baza | y1 | y2 | t | s1 | s2 | s3 | a4 | prawa str. |
|---|---|---|---|---|---|---|---|---|
| **s1** | 1 | 0 | -1 | 1 | 0 | 0 | 0 | 0 |
| **s2** | 2 | 0 | -1 | 0 | 1 | 1 | 0 | 0 |
| **y2** | 2 | 1 | -2 | 0 | 0 | 1 | 0 | 0 |
| **a4** | -3 | 0 | 6 | 0 | 0 | -2 | 1 | 1 |
| **w** | 3 | 0 | -6 | 0 | 0 | 2 | 0 | -1 |

Punkt (y1=0, y2=0, t=0). Wchodzi **t** (najbardziej ujemne: -6). Test ilorazów: a4: 1 ÷ 6 = 1/6. Wychodzi **a4**.

| baza | y1 | y2 | t | s1 | s2 | s3 | a4 | prawa str. |
|---|---|---|---|---|---|---|---|---|
| **s1** | 1/2 | 0 | 0 | 1 | 0 | -1/3 | 1/6 | 1/6 |
| **s2** | 3/2 | 0 | 0 | 0 | 1 | 2/3 | 1/6 | 1/6 |
| **y2** | 1 | 1 | 0 | 0 | 0 | 1/3 | 1/3 | 1/3 |
| **t** | -1/2 | 0 | 1 | 0 | 0 | -1/3 | 1/6 | 1/6 |
| **w** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

W wierszu w nie ma liczb ujemnych → **koniec tej fazy** (punkt (y1=0, y2=1/3, t=1/6)).

w = 0, więc istnieje punkt dopuszczalny. Kasujemy kolumny sztuczne.

#### Faza II: prawdziwa funkcja celu

| baza | y1 | y2 | t | s1 | s2 | s3 | prawa str. |
|---|---|---|---|---|---|---|---|
| **s1** | 1/2 | 0 | 0 | 1 | 0 | -1/3 | 1/6 |
| **s2** | 3/2 | 0 | 0 | 0 | 1 | 2/3 | 1/6 |
| **y2** | 1 | 1 | 0 | 0 | 0 | 1/3 | 1/3 |
| **t** | -1/2 | 0 | 1 | 0 | 0 | -1/3 | 1/6 |
| **z** | -9/2 | 0 | 0 | 0 | 0 | -4/3 | 1/6 |

Punkt (y1=0, y2=1/3, t=1/6). Wchodzi **y1** (najbardziej ujemne: -9/2). Test ilorazów: s1: 1/6 ÷ 1/2 = 1/3, s2: 1/6 ÷ 3/2 = 1/9, y2: 1/3 ÷ 1 = 1/3. Wychodzi **s2**.

| baza | y1 | y2 | t | s1 | s2 | s3 | prawa str. |
|---|---|---|---|---|---|---|---|
| **s1** | 0 | 0 | 0 | 1 | -1/3 | -5/9 | 1/9 |
| **y1** | 1 | 0 | 0 | 0 | 2/3 | 4/9 | 1/9 |
| **y2** | 0 | 1 | 0 | 0 | -2/3 | -1/9 | 2/9 |
| **t** | 0 | 0 | 1 | 0 | 1/3 | -1/9 | 2/9 |
| **z** | 0 | 0 | 0 | 0 | 3 | 2/3 | 2/3 |

W wierszu z nie ma liczb ujemnych → **koniec tej fazy** (punkt (y1=1/9, y2=2/9, t=2/9)).


**Wynik: y1 = 1/9, y2 = 2/9, t = 2/9, więc x1 = y1/t = 1/2, x2 = y2/t = 1, a wartość to 2/3.**

---

## Zadanie 12: zadanie dualne

Najpierw zapisz prymalne jako max z samymi „≤”: −x1 ≤ −1, −x1 + x2 ≤ 1, 3x1 − x2 ≤ 5.

| prymalne | dualne |
|---|---|
| max | min |
| każde ograniczenie | jedna zmienna y ≥ 0 |
| każda zmienna x ≥ 0 | jedno ograniczenie „≥” |
| prawe strony | współczynniki celu |
| współczynniki celu | prawe strony |

Dualne:

- min −y1 + y2 + 5y3
- −y1 − y2 + 3y3 ≥ −1
- y2 − y3 ≥ 2
- y ≥ 0

**Odczyt z ostatniej tabeli zad. 8:** liczby w wierszu z pod s1, s2, s3 to y = (0, 5/2, 1/2).

Sprawdzenie: −0 − 5/2 + 3/2 = −1 ✔, 5/2 − 1/2 = 2 ✔, cel = 0 + 5/2 + 5/2 = **5** ✔ (tyle co w zad. 8).

---

## LP7: Twoje zadanie komputerowe

Kod i objaśnienia są w [LP7.ipynb](LP7.ipynb). Zastosowania w praktyce: [ZASTOSOWANIA.md](ZASTOSOWANIA.md).

Model (MA, RN, NP, MD ≥ 0, całkowite; N = MA+RN+NP+MD):

- max 3MA + 5RN + 8NP + 13MD
- N ≤ 25
- 45000MA + 65000RN + 90000NP + 150000MD ≤ 1 950 000
- RN ≥ 0.25N
- MA + RN ≥ 0.5N
- MA + RN + NP ≥ 0.75N
- MD ≥ 3

Wykres to tylko przekrój (są 4 zmienne): ustalone MA = 0 i MD = 3.

![lp7](img/lp7.png)
