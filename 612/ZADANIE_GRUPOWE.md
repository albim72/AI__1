# SWPS | Zadanie zespołowe – readmisja w ciągu 30 dni

**Czas:** 55 minut. **Zespoły:** proponowane 3–4 osoby. **Plik:** `03_medyczny_zadanie_50000.csv`.

## Kontekst
Fikcyjny szpital chce opracować model przewidujący ponowną hospitalizację w ciągu 30 dni od wypisu. Model ma być użyty **w momencie wypisu**, zatem wolno używać wyłącznie cech dostępnych w tej chwili. Zbiór jest syntetyczny, nie służy do decyzji klinicznych. Zmienna docelowa: `readmisja_30d` (0 – nie, 1 – tak).

## Słownik danych
| Pole | Znaczenie |
|---|---|
| patient_id | Syntetyczny identyfikator pacjenta |
| wiek, plec | Wiek w latach, kategoria płci |
| bmi | Wskaźnik masy ciała |
| cisnienie_skurczowe | Ciśnienie w mmHg |
| glukoza, cholesterol | Stężenia w mg/dl |
| palenie, aktywnosc | Palenie i aktywność fizyczna |
| kreatynina | Stężenie w mg/dl |
| hba1c | Hemoglobina glikowana (%) |
| wizyty_rok | Liczba wizyt w poprzednim roku |
| liczba_lekow | Liczba leków przy wypisie |
| pobyt_dni | Długość zakończonego pobytu |
| przyjecie_wczesniej | Wcześniejsza hospitalizacja (0/1) |
| oddzial, tryb | Oddział i tryb przyjęcia |
| readmisja_30d | Etykieta docelowa |
| status_po_30d | Status pacjenta odnotowany po 30 dniach |

## Zadania i harmonogram
1. **0–10 min: audyt.** Podaj wymiary, typy, braki, zera, duplikaty, wartości odstające i niespójne kategorie. Zrób wykres braków. Oceń dostępność cech w momencie predykcji.
2. **10–20 min: przygotowanie.** Usuń dokładne duplikaty, zweryfikuj unikalność ID, wyklucz cechy niedostępne w momencie predykcji oraz ID. Podziel na train/test 80/20 ze stratyfikacją, `random_state=42`. Zachowaj te same rekordy testowe we wszystkich wariantach.
3. **20–35 min: preprocessing.** Zbuduj trzy warianty: A – mediany/dominanty bez reguł; B – walidacja zakresów, normalizacja kategorii, mediana/dominanta; C – reguły i bardziej zaawansowana metoda (np. IterativeImputer lub imputacja z flagami braków). Uzasadnij wybór. W szczególności nie traktuj wszystkich zer jako błędów. Dopasuj imputery i kodowanie wyłącznie na train. Dla kategorii zastosuj OneHotEncoder(handle_unknown='ignore').
4. **35–48 min: trening.** Użyj identycznego modelu (np. DecisionTreeClassifier(max_depth=7,min_samples_leaf=30,random_state=42) lub RandomForestClassifier(n_estimators=60,max_depth=12,min_samples_leaf=15,random_state=42,n_jobs=2)) we wszystkich trzech wariantach. Raportuj Accuracy, balanced accuracy, F1 dla klasy 1 i ROC-AUC na train i test. Pokaż macierz pomyłek i wykres porównawczy.
5. **48–55 min: wnioski.** Czy złożona metoda rzeczywiście pomogła? Jakie błędy są kosztowne w kontekście zadania? Czy model wygląda na przeuczony? Czy w danych są cechy mogące powodować wyciek? Wskaż ograniczenia syntetycznych danych. Nie dobieraj hiperparametrów na teście.

## Oddanie
Jeden notebook na zespół, tabela wyników i 3–5 zdań wniosków. Każda osoba oddaje dodatkowo krótką indywidualną notatkę: swój wkład, jedną decyzję preprocessingową i jej uzasadnienie oraz jedno ryzyko metodologiczne. Możliwy podział ról: audyt, preprocessing, modelowanie, interpretacja.

## Punktacja (20 pkt)
| Kryterium | Punkty |
|---|---:|
| Audyt i rozpoznanie błędów | 4 |
| Podział, duplikaty, brak wycieku | 5 |
| Trzy poprawne i porównywalne warianty | 5 |
| Metryki i wizualizacja | 4 |
| Interpretacja i wkład indywidualny | 2 |

**Bonus:** walidacja krzyżowa na train do wyboru wariantu, porównanie czasu obliczeń lub analiza mechanizmu braków. Nie premiujemy najwyższej accuracy bez poprawności procesu.
