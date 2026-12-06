# SWPS | Big Data & Data Science – laboratorium preprocessingu

6 grudnia 2026 | 180 minut (bez przerwy) | Python/Jupyter

## Uruchomienie
Rozpakuj ZIP do jednego katalogu; uruchom notebooki z tego katalogu. Zależności: `pip install pandas numpy matplotlib scikit-learn jupyter`. W Google Colab wgraj notebook i odpowiedni CSV do katalogu roboczego. Notebooki 01–03 wykonano w Pythonie z pandas 2.2.3 i scikit-learn 1.8.0. Wyniki mogą nieznacznie różnić się między wersjami. Praca na 50 tys. wierszy to ćwiczenie podstaw Data Science, nie demonstracja rozproszonego Big Data. Pliki CSV są UTF-8, separator przecinek, kropka dziesiętna, puste pola oznaczają NaN przy domyślnym `pd.read_csv`.

## Plan
| Minuty | Notebook | Co zrobić i powiedzieć |
|---|---|---|
| 0–10 | 01 | Pokaż CSV i `head`, `shape`, `isna`, rozkład klasy. Brak to informacja o pomiarze, nie wartość pomiaru. |
| 10–20 | 01 | Oddziel X/y, usuń ID, pokaż stratyfikację. Wykonaj `fit` mediany z train oraz `transform` train i test. |
| 20–35 | 01 | Wyjaśnij ColumnTransformer, OneHotEncoder i Pipeline. Trenuj dwa identyczne drzewa; interpretuj F1 i AUC, macierz pomyłek. |
| 35–45 | 02 | Pokaż błędne zera, poprawne zera, zakresy, zapis kategorii. Zapytaj, czy globalny replace(0, NaN) jest dopuszczalny. |
| 45–60 | 02 | Przejdź przez clean_sales, wyliczenie netto, warunek kompletnych składników. Wyjaśnij, że reguły są ustalone z góry. |
| 60–75 | 02 | Dwa drzewa, porównanie wyników. Dlaczego spadek metryki nie dowodzi, że poprawienie błędów jest niewłaściwe? |
| 75–90 | 03 | Zera i zakresy w medycynie, korelacje na train, flagi braków. Omów MCAR, MAR i MNAR (nie da się rozstrzygnąć mechanizmu jedynie z obserwowanych danych). |
| 90–110 | 03 | Random Forest; cztery warianty tego samego modelu. IterativeImputer wielokrotnie przewiduje brakującą cechę na podstawie innych. |
| 110–125 | 03 | Omów train/test, ROC-AUC, F1, accuracy, balanced accuracy, macierz i ważność cech. Nie myl ważności z przyczynowością. |
| 125–180 | 04 | Rozdaj wyłącznie paczkę studencką. Grupy pracują nad readmisją. Własny wkład każdej osoby. |

## Wyniki rzeczywiste z uruchomienia
| Eksperyment | Wariant | Acc train | Acc test | F1 test | AUC test |
|---|---|---:|---:|---:|---:|
| 01 | Stała | .7453 | .7283 | .5708 | .7736 |
| 01 | Mediana | .7434 | .7256 | .5845 | .7686 |
| 02 | Imputacja | .7273 | .7163 | .5457 | .7612 |
| 02 | Reguły + imputacja | .7229 | .7109 | .4999 | .7581 |
| 03 | Stała | .7848 | .7449 | .6035 | .7970 |
| 03 | Mediana po regułach | .7884 | .7528 | .6236 | .8016 |
| 03 | Mediana + flagi | .7877 | .7484 | .6134 | .8020 |
| 03 | Iteracyjna + flagi | .7890 | .7474 | .6149 | .8029 |

Nie ma gwarancji wzrostu metryk. W 02 naprawa danych poprawia zgodność ze słownikiem, lecz konkretne drzewo osiąga niższe metryki; możliwe przyczyny to rozkład cech, szum, zmienione progi i utrata niezamierzonych sygnałów. Bez dodatkowych eksperymentów nie przesądzamy przyczyny. W 03 mediana wygrywa F1 i accuracy, iteracyjna osiąga najwyższe AUC, ale różnica AUC jest mała i bez analizy niepewności nie przesądzamy przewagi. Accuracy klasy większościowej medycznej ok. 63,5%, sprzedażowej ok. 64,8%. Porównujemy z góry ustalone warianty dydaktycznie, w realnym projekcie wybieramy na walidacji/CV i testujemy raz. Różnica train/test to wskazówka, nie samodzielny dowód przeuczenia.

## Klucz dla prowadzącego – nie rozdawać przed ćwiczeniem
Zbiór 03 ma 50 000 rekordów, 19 pól, 500 dokładnych duplikatów, po deduplikacji 49 500 obserwacji (39 600 train / 9 900 test). 67 319 brakujących komórek przed deduplikacją. `status_po_30d` jest deterministycznym odwzorowaniem targetu i powstaje po momencie predykcji: koniecznie wykluczyć. Nie używać `patient_id`. Prawidłowe zera: wizyty_rok, liczba_lekow, przyjecie_wczesniej. Nieprawidłowe zera w tej symulacji: BMI, ciśnienie, glukoza, cholesterol, kreatynina, HbA1c, pobyt_dni. -9 w licznikach traktować jako brak. Dla kategorii strip/lower, BRAK/unknown -> NaN. Przykładowe zakresy dla generatora (nie kliniczne): wiek 18–95, BMI 15–60, ciśnienie 60–250, glukoza 30–400, cholesterol 60–500, kreatynina 0.3–2.4, HbA1c 3.7–12, pobyt >=1, liczniki >=0, wcześniejsze przyjęcie w {0,1}. Braki HbA1c są częstsze u starszych pacjentów (dodatkowy mechanizm zależny od obserwowanego wieku). Warto poprosić o porównanie wyników po usunięciu przecieku, a nie nagradzać sztucznego AUC=1. Zadanie otwarte: różne poprawne strategie dają różne wyniki; nie ustalamy minimalnej wymaganej metryki.

## Trzy puenty
- Nie każde zero jest brakiem, nie każdy brak należy uzupełnić zerem.
- Imputer jest uczonym elementem modelu i nie może korzystać z testu.
- Złożoność metody nie gwarantuje lepszej generalizacji; jakość danych i modelu trzeba oceniać oddzielnie.
