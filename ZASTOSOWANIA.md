# Po co to w prawdziwym życiu?

## W skrócie

Zadania z listy LP to **uproszczone wersje prawdziwych problemów**. Rodzaj modelu jest taki sam jak w praktyce. Różni się to, że w rzeczywistości:

- zmiennych są tysiące lub miliony, a dane pochodzą z bazy, nie z tabelki w treści,
- dane są niepewne (popyt to prognoza, czasy się wahają),
- część ograniczeń jest „miękka”: można je złamać za karę (jak w LP6),
- model liczy się w kółko, gdy coś się zmienia,
- najtrudniejsze bywa zebranie danych i przekonanie ludzi do wyniku, a nie sam solver.

## Jak realistyczne są zadania z listy

| zad. | typ problemu | realizm | czego brakuje w prawdziwym świecie |
|---|---|---|---|
| LP1, LP5 | mieszanki (stop, paliwo) | **wysoki** | zmienny skład surowca; lepkość nie miesza się dokładnie liniowo |
| LP2 | rafineria | średni | prawdziwa rafineria ma wiele etapów i nieliniowości |
| LP3 | mikrosieć z baterią | **wysoki** | prognozy słońca i popytu, więcej bloków czasu |
| LP4 | pasza | **wysoki** | więcej składników odżywczych, wahania jakości |
| LP6 | oczyszczalnia | średnio-wysoki | kary i parametry reaktorów rzadko są tak liniowe |
| LP7 | zatrudnianie | **niski-średni** | „punktów efektywności” nie da się tak po prostu sumować |
| LP8 | rozmieszczenie karetek | wysoki jako model | czasy dojazdu zależą od korków; karetka bywa zajęta |
| LP9, LP16 | przydział zadań | **wysoki** | czasy są szacunkowe, zadania przychodzą na bieżąco |
| LP10 | transport | **wysoki** | całe ciężarówki, okna czasowe |
| LP11, LP14 | planowanie produkcji | **wysoki** | przezbrojenia, awarie, niepewny popyt |
| LP12, LP13 | cięcie materiału | **wysoki** | szerokość cięcia, dużo więcej wzorów |
| LP15 | grafik pracowników | **wysoki** | urlopy, preferencje, prawo pracy |
| LP17 | przepływ w sieci drogowej | niski | kierowcy sami wybierają trasę, ruch zmienia się w czasie |
| LP18 | dwie rozłączne trasy | średni | niepewne czasy przejazdu |

## Przykłady w aplikacjach

### Zarządzanie (aplikacja desktopowa lub webowa)

| przykład | zmienne | cel | podobne do |
|---|---|---|---|
| grafik w przychodni, sklepie, na infolinii | kto pracuje na której zmianie (0/1) | najniższy koszt | LP15 |
| przydział zgłoszeń w zespole IT | ile zadań komu | największy przychód | LP9 |
| planer produkcji w małej piekarni | ile skrzynek czego | największy zysk | LP11 |
| rozkrój w stolarni | ile desek ciąć którym wzorem | najmniej materiału | LP12, LP13 |

### Optymalizacja na serwerze (usługa z API)

| przykład | zmienne | cel | podobne do |
|---|---|---|---|
| przydział zadań obliczeniowych na maszyny | zadanie → serwer (0/1) | najkrótszy czas lub koszt | LP16 |
| ładowanie magazynu energii wg cen godzinowych | moc ładowania w każdej godzinie | najniższy rachunek | LP3 |
| z którego magazynu wysłać zamówienie | liczba sztuk na trasie | najtańszy transport | LP10 |
| gdzie postawić serwery lub punkty obsługi | otworzyć / nie (0/1) | pokryć wszystkich najtaniej | LP8 |

Typowa budowa: **baza danych → skrypt buduje model → solver → wynik w aplikacji**. Na serwerze np. FastAPI + PuLP, a przy dużych modelach solver HiGHS, SCIP lub komercyjny Gurobi.

### Robotyka

| przykład | zmienne | dlaczego tak | podobne do |
|---|---|---|---|
| który robot jedzie po które zlecenie | robot → zlecenie (0/1) | każdy ma najwyżej jedno, minimalna łączna droga | LP9, LP16 |
| kolejność czynności w celi z ramieniem | zadanie → stanowisko i kolejność | skrócenie cyklu | LP16 |
| rozstawienie kamer lub stacji ładowania | postawić / nie | pokrycie obszaru | LP8 |
| trasy wielu robotów bez kolizji | przepływ po grafie w czasie | wspólne ograniczenia przejazdów | LP17, LP18 |
| rozdział siły na nogi robota kroczącego | siły w stopach | stożek tarcia przybliżony liniowo; częściej QP | LP z ciągłymi zmiennymi |
| bateria robota: co robić i kiedy ładować | energia w kolejnych chwilach | bilans jak w baterii | LP3 |

Przykład: 3 roboty, 3 zlecenia, w tablicy odległości w metrach.

```python
from pulp import *
d = [[4, 2, 8], [4, 3, 7], [3, 1, 6]]            # d[robot][zlecenie]
R = range(3)
m = LpProblem("przydzial", LpMinimize)
x = LpVariable.dicts("x", (R, R), cat="Binary")
m += lpSum(d[i][j] * x[i][j] for i in R for j in R)
for i in R: m += lpSum(x[i][j] for j in R) == 1   # robot ma 1 zlecenie
for j in R: m += lpSum(x[i][j] for i in R) == 1   # zlecenie ma 1 robota
m.solve(PULP_CBC_CMD(msg=False))
print([(i, j) for i in R for j in R if x[i][j].value() > 0.5], value(m.objective))
```

## Dlaczego LP/ILP, a nie coś innego?

**Za:** dostajesz **dowiedzione optimum** (lub wiesz, jak daleko od niego jesteś), a nową regułę dodajesz jedną linijką. Własny algorytm zwykle trzeba wtedy przepisać.

**Przeciw:** wszystko musi być liniowe, a zmienne całkowite potrafią bardzo wydłużyć obliczenia.

| gdy masz... | lepiej użyć | dlaczego |
|---|---|---|
| jedną najkrótszą trasę | Dijkstra / A* | dużo szybsze, ILP to armata na muchę |
| sam przydział 1 do 1 | algorytm węgierski (`scipy.optimize.linear_sum_assignment`) | gotowy i szybki |
| grafik z masą reguł logicznych | CP-SAT (OR-Tools) | lepiej radzi sobie z „jeśli... to”, kolejnością i brakiem nakładania |
| sterowanie robotem w czasie rzeczywistym | LQR / MPC (zwykle QP, np. OSQP) | koszt kwadratowy daje płynniejszy ruch |
| silnie nieliniowy model | solver NLP (CasADi + IPOPT) | linearyzacja za bardzo by przekłamała |
| decyzje w milisekundach, wystarczy „dość dobre” | heurystyka (zachłanna, przeszukiwanie lokalne) | przewidywalny czas działania |

Zasada: **jeśli istnieje wyspecjalizowany algorytm i nie masz dodatkowych ograniczeń, użyj jego. Gdy dochodzą kolejne reguły, ILP zaczyna wygrywać.** Przykład: sama trasa N→S to Dijkstra, ale dwie rozłączne trasy z minimalizacją dłuższej (LP18) to już wygodnie ILP.
