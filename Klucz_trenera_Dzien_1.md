# Klucz trenera | 8 grudnia 2026

## Uruchomienie zajęć
Rozdaj wyłącznie ZIP dla uczestników. Własny ZIP zawiera rozwiązania i wykonany notebook. PRE przed nauczaniem: https://e-profesor.comarch.pl/zadania/course/view.php?id=387. Plan 9–17 obejmuje 420 min i 60 min przerw; potwierdź godzinę zakończenia z organizatorem. Nowe ćwiczenia są powiązane tematycznie z prezentacją 70 slajdów, ale mają nową numerację i mocniejszy blok AI. Nie trzeba zmieniać kolejności slajdów: po slajdzie 17 wykonaj LAB 01–04, później wróć do slajdu 18. Pierwsze 100 min po PRE poświęć AI i podstawom obliczeń; teoria grafów i typy map są częściowo realizowane już w tym bloku. Uzgodnij zmianę rozkładu akcentów względem oferty (2 h fundamentów, 3 h źródeł, 2 h map). 

| LAB | Slajdy / miejsce demonstracji | Co mówisz na początku | Co sprawdzasz |
|---|---|---|---|
| 01 | 12–13,17 | „Model tworzy odpowiedź zależną od celu i kontekstu.” | Dwa różne prompty, różnice w odpowiedzi |
| 02 | 10,15–16 | „Płynność języka nie jest dowodem.” | 24/40 = 60%; nieznane DOI, brak wniosku o efekcie nauczania |
| 03 | 14 | „Python jest wykonawcą, GPT projektuje instrukcję.” | 5×6, lata 2023:1, 2024:2, 2025:1, 2026:1 |
| 04 | 14,23 (zapowiedź) | „Graf to zbiór węzłów i relacji, nie obrazek.” | Ręczny wynik = wynik Pythona |
| 05 | 18–35 | „Każda definicja krawędzi odpowiada na inne pytanie.” | Pięć poprawnych typów relacji |
| 06 | 36–44 | „Zaczynamy od pytania, nie od kolorowej mapy.” | Dwa zapytania, dziennik, kontrola trafień |
| 07 | 45–50 | „Bazy nie są wymienne; porównujmy pokrycie.” | Trzy DOI, zakres, filtry; przy awarii OpenAlex |
| 08 | 43,46,51 | „Zanim zbudujemy mapę, sprawdzimy, co faktycznie wyeksportowaliśmy.” | Obecność pól, nie tylko rozmiar CSV |
| 09 | 52–56 | „Brak danych to informacja; nie wolno jej zmyślać.” | 124 → 120, raport i zachowane braki |
| 10 | 57–62 | „Zmienimy tylko jeden parametr, by zbadać jego wpływ.” | Dwie mapy i identyczne pozostałe ustawienia |
| 11 | 63–65 | „GPT może przygotować i wykonać algorytm, ale wynik sprawdzamy.” | Kod, pliki, weryfikacja krawędzi |
| 12 | 66–70 | „Mapa jest początkiem pytania, nie końcem badania.” | Raport i 60 s wystąpienie każdej pary |

## Rozwiązania i komentarz krok po kroku
**LAB 01:** pokaż prostą odpowiedź, dopiero potem dodaj odbiorcę, format i ograniczenie. Poproś o konkretny fragment, który poprawiono. Nie oceniaj tylko stylu.

**LAB 02:** procent to 60%, nie 24%. DOI, autor, uczelnia i data są nieznane. Brak danych o wynikach nauczania nie oznacza braku wpływu AI, tylko brak podstaw do wniosku. Przy nowej rozmowie model nie musi mieć materiału w kontekście (pamięć i personalizacja mogą wpływać na odpowiedź). Jeżeli GPT wymyśli dane, pokaż korektę; jeżeli nie, pochwal procedurę, nie obiecuj nieomylności.

**LAB 03:** 5 rekordów, 6 kolumn. Publikacje 2023–2026: 1,2,1,1. Po filtrze zostają 4 rekordy. `pandas` to tabele, `matplotlib` wizualizacja. `NumPy` to macierze, `NetworkX` grafy; `scikit-learn` przyda się następnego dnia do NLP/ML. Uruchom wykonany notebook lub demonstrację GPT. Jeśli uczestnik nie ma analizy danych, pracuje z partnerem; nie wymaga się kupowania konta.

**LAB 04:** autorzy A,B,C,D,E; krawędzie AB, AC, BC, DE, CD — wszystkie waga 1. Słowa AI i education występują wspólnie w P1 (waga 1). W kolejności AI, education, ethics, library macierz C to [[3,1,1,1],[1,3,1,1],[1,1,2,0],[1,1,0,2]]. Przekątna zlicza wystąpienia, poza przekątną współwystąpienia. W grafie nie rysujemy przekątnej jako pętli.

**LAB 05:** P1→R1, P1→R2 to cytowania skierowane. R1–R2 współcytowanie w P1. P1–P2 sprzężenie o wadze 1 (R1). P5: AI–library. Autorzy to współautorstwo. Cytowania to nie współcytowania. Użyj dwóch kolorów dla krawędzi źródłowych i wyliczonych.

**LAB 06:** wynik 6690 pochodzi z porannego testu trenera, nie jest wymaganą liczbą. Zwróć uwagę, że zapytanie może trafiać w abstrakt, a nie tytuł; otwórz rekord. Zapisz datę, sortowanie, filtr lat i ewentualne typy. Nie obiecuj kompletności ani trafności każdego rekordu.

**LAB 07:** różnice to m.in. pokrycie indeksów, aktualizacja, klasyfikacja, pola. Sprawdź DOI zamiast porównywać same tytuły. Brak dostępu = wynik organizacyjny, nie błąd uczestnika. Wykorzystaj demonstrację otwartego źródła, jeśli sieć działa.

**LAB 08:** rano eksport 6690 rekordów umożliwił mapę współautorstwa; pozostałe typy były wyszarzone. Prawdopodobnie brak odpowiednich metadanych lub nierozpoznane pola; nie potwierdziliśmy zawartości pliku. Zademonstruj drugi eksport z Author keywords, Affiliations i Include references; zachowaj oryginał. Dydaktycznie wystarczy próbka 100–300 z zapisanego sortowania, większy zbiór jeśli dopuszczony. Nie uploaduj rzeczywistego pliku do chmury bez zgody.

**LAB 09:** 124 rekordy, 11 kolumn, 4 duplikaty po tytule, 120 po czyszczeniu. Braki przed: DOI 124, po jednym year, affiliation, keywords, cited_by, references. Po: DOI 120, pozostałe po 1. Nie usuwaj automatycznie tych rekordów; dana mapa może pomijać niepełne pola. W prawdziwych danych wspólny tytuł nie przesądza o tożsamości publikacji; sprawdź DOI/EID. Zachowaj log transformacji.

**LAB 10:** poranna mapa trenera miała 8 autorów, 2 klastry, 13 links, Total link strength 64. To wynik konkretnego ustawienia, nie całego korpusu. W nowej mapie liczby mogą się zmienić. Zmniejsz próg z 5 do 2 i odnotuj, czy wybrano największą składową. W przypadku słów kluczowych nie interpretuj braku dostępności opcji jako braku tematu w literaturze. Gotowe syntetyczne mapy w paczce mają progi WAGI krawędzi, nie progi częstości terminów. 

**LAB 11:** notebook wykonany i pliki wynikowe są w katalogu `wyniki_python`. Progi częstości terminów 3, 5 i 10 dają w tym korpusie identycznie 17 węzłów, 56 krawędzi, 3 klastry; właśnie to jest ciekawy wynik. Zademonstruj wyższy próg, np. 20 lub 40, jeśli potrzebujesz widocznej zmiany. Nie utożsamiaj centralności stopnia z siłą węzła; betweenness jest nieważona, ponieważ waga współpracy nie jest odległością. Louvain i VOSviewer nie muszą wyznaczać identycznych klastrów. Graf współautorstwa: 40 węzłów, 103 krawędzie, 6 klastrów. Para assessment–generative ai występuje wspólnie w 7 dokumentach (waga 7). Zwróć uwagę na syntetyczny charakter danych.

**LAB 12:** punktacja warsztatowa (nie oficjalny POST): 0–2 za pytanie, 0–2 za odtwarzalność, 0–2 za poprawność mapy, 0–2 za obserwacje oparte na danych, 0–2 za hipotezy i ograniczenia. Maks. 10. Uczestnicy prezentują po 60 s, reszta czasu na przygotowanie i feedback. POST oficjalny po całym szkoleniu.

## Awaryjnie, gdy internet zawiedzie
Pokaż pobrany plik CSV lokalnie w VOSviewer, a notebook wykonany w trybie offline (zapisane wyniki i wykresy). Jeżeli nie ma Pythona, użyj plików PNG i tabel w ZIP trenera. Uczestnicy mogą zrealizować LAB 04 i 05 ręcznie. Przy braku dostępu do WoS nie wymyślaj wyników, zapisz brak dostępu. Przy braku analizy GPT przeprowadź demonstrację na jednym koncie z syntetycznym plikiem. Nie obiecuj identycznych wyników generowanych przez modele.
