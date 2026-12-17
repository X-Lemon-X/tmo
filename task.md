P7. A regional hospital network has received board approval to hire up to 25 new full-time clinical
staff members with an annual salary budget of $1,950,000. The hospital is recruiting across four
clinical roles: Medical Assistants (MA), Registered Nurses (RN), Nurse Practitioners (NP), and
Attending Physicians (MD). To maintain a balanced care structure, hospital policy mandates that:
 At least 25% of the newly hired staff must be Registered Nurses.
 At least 50% of the newly hired staff must be entry- or mid-level nursing staff (Medical
Assistants or Registered Nurses).
 At least 75% of the newly hired staff must be non-physicians (Medical Assistants, Registered
Nurses, or Nurse Practitioners).
However, clinical department heads have stipulated that at least 3 Attending Physicians must be
hired to cover specialized trauma and intensive care shifts.
The following table lists the annual salary and average patient-care efficiency rating (in points)
for each role. The hospital wants to hire the most effective team (measured by total combined
efficiency points) while respecting the budget, headcount limit, and staffing policies.
Role Annual Salary Efficiency Rating (points)
Medical Assistant (MA) $45,000 3
Registered Nurse (RN) $65,000 5
Nurse Practitioner (NP) $90,000 8
Attending Physician (MD) $150,000 13
Formulate and solve an integer linear programming model to determine the optimal hiring plan
for the hospital network.

---

# Zadanie P7: rozpisane

> Podgląd w VS Code: **Ctrl+Shift+V**.

## Dane

| rola | zmienna | pensja roczna | punkty |
|---|---|---|---|
| Medical Assistant | MA | $45 000 | 3 |
| Registered Nurse | RN | $65 000 | 5 |
| Nurse Practitioner | NP | $90 000 | 8 |
| Attending Physician | MD | $150 000 | 13 |

## Zmienne decyzyjne

| zmienna | znaczenie | typ |
|---|---|---|
| MA, RN, NP, MD | liczba zatrudnionych w danej roli | całkowita, ≥ 0 |
| N = MA + RN + NP + MD | liczba wszystkich zatrudnionych | (pomocnicza) |

## Funkcja celu

**max** z = 3·MA + 5·RN + 8·NP + 13·MD

## Ograniczenia

| warunek z treści | zapis | po pomnożeniu (całkowite współczynniki) |
|---|---|---|
| max 25 etatów | N ≤ 25 | MA + RN + NP + MD ≤ 25 |
| budżet $1 950 000 | 45 000·MA + 65 000·RN + 90 000·NP + 150 000·MD ≤ 1 950 000 | 9·MA + 13·RN + 18·NP + 30·MD ≤ 390 |
| min. 25% to RN | RN ≥ 0.25·N | 4·RN ≥ N |
| min. 50% to MA lub RN | MA + RN ≥ 0.5·N | 2·(MA + RN) ≥ N |
| min. 75% to nie-lekarze | MA + RN + NP ≥ 0.75·N | 4·(MA + RN + NP) ≥ 3·N |
| min. 3 lekarzy | MD ≥ 3 | MD ≥ 3 |
| całkowitość | MA, RN, NP, MD ∈ ℤ, ≥ 0 | |

## Wynik (z [LP7.ipynb](LP7.ipynb))

Maksymalnie **163 punkty**. Są dwa równie dobre plany:

| plan | MA | RN | NP | MD | osób | koszt | punkty |
|---|---|---|---|---|---|---|---|
| A | 0 | 12 | 8 | 3 | 23 | $1 950 000 | 163 |
| B (tańszy) | 0 | 11 | 7 | 4 | 22 | $1 945 000 | 163 |

Relaksacja LP (bez całkowitości) daje RN = 11.42, NP = 8.42, MD = 3 i 163.45 punktu. Zaokrąglenie w dół (11, 8, 3) daje tylko 158 punktów, więc całkowitość trzeba wymusić w modelu.
