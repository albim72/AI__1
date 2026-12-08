# Klucz trenera – Python i biblioteki

Każdy LAB: pokaż działający kod, poproś o przewidzenie wyniku, uruchom, zmień jeden parametr i zinterpretuj.


## LAB 01 | Python od zera

Cel: Zmienna, typ, lista, słownik, warunek, pętla i funkcja.

**Zmienne i typy:** Python przechowuje wartości w zmiennych. Funkcja type pozwala sprawdzić rodzaj danych.

**Listy, słowniki, warunki:** Lista przechowuje wiele elementów; słownik przypisuje wartości do kluczy. Pętla przechodzi przez elementy.

**Funkcje:** Funkcja to wielokrotnie używany fragment kodu z argumentami i wynikiem.

Zadanie: Oblicz średnią i liczbę ocen zaliczonych dla [2, 3, 4, 5, 5]. Napisz funkcję zwracającą odsetek zaliczonych.

```python
nowe = [2,3,4,5,5]
def odsetek(w):
    return 100 * sum(x >= 3 for x in w) / len(w) if w else None
print(srednia_ocen(nowe), odsetek(nowe))
assert srednia_ocen(nowe) == 3.8 and odsetek(nowe) == 80
```

---

## LAB 02 | NumPy – wektory i macierze

Cel: Operacje na tablicach bez ręcznych pętli.

**Wektory:** Tablica NumPy jest strukturą do obliczeń liczbowych. Operacje działają element po elemencie.

**Macierze:** Wiersze reprezentują osoby, kolumny trzy umiejętności. Transpozycja zmienia wiersze z kolumnami.

Zadanie: Dodaj osobę [1,0,0]. Oblicz nową macierz współwystępowania i liczbę osób z każdą umiejętnością.

```python
M2 = np.vstack([M, [1,0,0]])
print(M2.sum(axis=0)); print(M2.T @ M2)
assert np.array_equal(M2.sum(axis=0), [4,3,3])
```

---

## LAB 03 | Pandas – analiza danych

Cel: DataFrame, filtrowanie, agregacja, braki, duplikaty.

**Tworzenie i zapis CSV:** DataFrame przypomina tabelę z nazwanymi kolumnami. Dane demonstracyjne są syntetyczne.

**Czyszczenie:** Najpierw usuwamy dokładne duplikaty. Brak kwoty oznaczamy jako brak, nie zero. Mediana to tylko demonstracyjna imputacja.

Zadanie: Wybierz rekordy o kwocie >= 150. Oblicz ich liczbę i sumę, zapisz do CSV wyniki_pandas.csv.

```python
wynik = clean.loc[clean["kwota"] >= 150]
print(wynik, wynik["kwota"].sum())
wynik.to_csv("wyniki_pandas.csv", index=False)
assert len(wynik)==4 and wynik["kwota"].sum()==825
```

---

## LAB 04 | Matplotlib – wizualizacja

Cel: Dobór wykresu do pytania, osie i jednostki.

**Wykres słupkowy:** Służy do porównywania kategorii. Zawsze nazywaj osie i podawaj jednostki.

**Wykres liniowy:** Linia pokazuje zmiany uporządkowane w czasie, nie dowodzi ich przyczyny.

Zadanie: Zbuduj wykres punktowy dla godzin nauki [1,2,3,4,5] i punktów [35,50,48,70,80]. Opisz, czego wykres nie dowodzi.

```python
plt.scatter([1,2,3,4,5],[35,50,48,70,80])
plt.xlabel("Godziny nauki"); plt.ylabel("Punkty")
plt.title("Czas nauki a wynik – dane syntetyczne")
plt.show()
print("Zależność na wykresie nie dowodzi przyczynowości.")
```

---

## LAB 05 | SciPy – statystyka

Cel: Średnia, mediana, korelacja i wartość odstająca.

**Statystyki opisowe:** Porównujemy średnią z medianą w obecności ekstremalnej obserwacji.

**Korelacja:** Pearson mierzy zależność liniową; Spearman zależność monotoniczną. Żaden nie dowodzi przyczynowości.

Zadanie: Porównaj średnią i medianę po usunięciu 80. Czy usunięcie obserwacji jest automatycznie uzasadnione?

```python
bez = czasy[czasy != 80]
print(np.mean(bez), np.median(bez))
assert np.isclose(np.mean(bez), 11.6)
print("Najpierw trzeba ustalić, czy 80 jest błędem czy rzeczywistym pomiarem.")
```

---

## LAB 06 | Scikit-learn – regresja

Cel: Uczenie modelu, predykcja, wydzielony zbiór testowy.

**Dane i podział:** Dane syntetyczne. Zbiór testowy odkładamy przed uczeniem, aby ocenić model na niewidzianych przykładach.

**Uczenie i ocena:** Model dopasowuje zależność liniową. MAE opisuje przeciętny bezwzględny błąd na teście.

Zadanie: Porównaj MAE regresji z prostym modelem przewidującym średnią zbioru uczącego. Dlaczego nie oceniamy na danych uczących?

```python
baseline = np.full(len(yte), ytr.mean())
print("MAE baseline:", mean_absolute_error(yte,baseline))
print("MAE regresja:", mean_absolute_error(yte,pred))
assert mean_absolute_error(yte,pred) < mean_absolute_error(yte,baseline)
```

---

## LAB 07 | Scikit-learn – klasteryzacja

Cel: Uczenie bez etykiet: K-means i wpływ liczby klastrów.

**Generowanie punktów:** Tworzymy trzy syntetyczne skupiska punktów. Algorytm nie otrzyma etykiet.

**K-means:** Model minimalizuje sumę kwadratów odległości od centroidów. Liczbę grup wybiera badacz.

Zadanie: Porównaj k=2,3,4,5 według silhouette. Czy kolor klastra ma znaczenie semantyczne sam w sobie?

```python
for k in range(2,6):
    lab = KMeans(n_clusters=k,random_state=42,n_init=10).fit_predict(X)
    print(k, round(silhouette_score(X,lab),3))
print("Kolor to etykieta techniczna; znaczenie nadaje interpretacja.")
```

---

## LAB 08 | NetworkX – sieci i grafy

Cel: Węzły, krawędzie, stopień, pośrednictwo, społeczności.

**Budowa sieci:** Przykład syntetycznej współpracy dwóch zespołów z jednym połączeniem między nimi.

**Centralność:** Stopień mówi o liczbie sąsiadów. Betweenness mierzy udział w najkrótszych ścieżkach między innymi węzłami.

Zadanie: Usuń krawędź C–D i sprawdź liczbę spójnych składowych. Co to oznacza w kontekście sieci współpracy?

```python
H = G.copy(); H.remove_edge("C","D")
print(list(nx.connected_components(H)))
assert nx.number_connected_components(H)==2
```

---

## LAB 09 | JSON i API – skąd biorą się dane

Cel: Struktura JSON, zagnieżdżone pola, odczyt danych z odpowiedzi API.

**JSON bez internetu:** Symulowana odpowiedź API; to nie są wyniki prawdziwego zapytania. W rzeczywistej integracji odpowiedź HTTP ma podobną strukturę.

**Walidacja:** Sprawdzamy, czy istnieje oczekiwany klucz i czy dane mają prawidłowy typ.

Zadanie: Dodaj trzeci rekord P3 z rokiem 2025, przelicz liczbę rekordów na rok.

```python
obj["results"].append({"id":"P3","title":"Study C","year":2025})
counts = pd.DataFrame(obj["results"]).groupby("year").size()
print(counts)
assert counts.loc[2025]==2
```

---