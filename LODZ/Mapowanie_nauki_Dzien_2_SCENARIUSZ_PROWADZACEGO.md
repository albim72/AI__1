# MAPOWANIE NAUKI | DZIEŃ 02
## Od publikacji do odkrycia — scenariusz prowadzącego słowo w słowo
**dr Marcin Albiniak | Biblioteka Uniwersytetu Łódzkiego**  
**Podstawa:** `Mapowanie_nauki_Dzien_2_PREMIUM(1).pptx`, wszystkie 28 slajdów wraz z notatkami prelegenta.  
**Czas:** 420 minut pracy z uczestnikami + 60 minut przerw (09:00–17:00 według prezentacji).

> **Jak korzystać:** tekst pod nagłówkiem **MÓWIĘ** oraz **DRUGIE DNO**, **PIĄTE DNO**, **PYTAM**, **PUENTA** jest gotowy do wypowiedzenia. Nawiasy kwadratowe, instrukcje **POKAZUJĘ** i **LAB** są didaskaliami, nie tekstem do czytania. Czasy obejmują wypowiedź, dyskusję i działania uczestników, nie sam monolog. Rozwinięcia, przykłady i ciekawostki są autorskimi dodatkami do slajdów, a nie treścią prezentacji. Liczby z prezentacji dotyczą syntetyku i nie zostały niezależnie odtworzone z CSV, którego nie załączono. Przykłady miniaturowe są celowo fikcyjne. W razie braku dostępu do danych stosujemy demonstracje na tych przykładach.

## Reżyseria dnia

| Blok | Godziny | Slajdy | Czas |
|---|---|---|---:|
| Data Science | 09:00–11:00 | 01–12 | 120 min |
| Przerwa | 11:00–11:15 | | 15 min |
| AI i NLP | 11:15–14:15 | 13–20 | 180 min |
| Przerwa | 14:15–15:00 | | 45 min |
| Emerging topics, regresja, baza literatury | 15:00–17:00 | 21–28 | 120 min |

**Przygotowanie:** otwórz prezentację, ChatGPT, Jupyter i VOSviewer (jeśli dostępne), przygotuj dozwolony CSV lub syntetyk oraz katalog na wyniki. Nazwy pól w demonstracjach są przykładowe; dopasuj je do rzeczywistych nagłówków. Nie wysyłaj licencjonowanego eksportu do zewnętrznych usług bez potwierdzenia uprawnień. Dla 10 osób można utworzyć pięć par; przy innej liczebności dostosuj zespoły.

---

# BLOK I — DATA SCIENCE

## SLAJD 01 | Od publikacji do odkrycia
**09:00–09:05 | 5 minut**

### MÓWIĘ
Dzień dobry Państwu. Wczoraj zajmowaliśmy się pozyskiwaniem informacji naukowej i oglądaniem jej struktury. Dzisiaj chciałbym zrobić rzecz trochę bardziej ryzykowną intelektualnie. Chciałbym, żebyśmy przestali być wyłącznie użytkownikami narzędzi i zaczęli być projektantami własnych metod badawczych.

Proszę wyobrazić sobie, że dostajemy tysiąc publikacji na temat sztucznej inteligencji w edukacji. Mamy tytuły, abstrakty, autorów, słowa kluczowe i cytowania. Czy mamy wiedzę? Niezupełnie. Mamy reprezentację pewnego fragmentu działalności naukowej. Wiedza zacznie się pojawiać wtedy, kiedy zadamy temu zbiorowi właściwe pytanie, zaprojektujemy procedurę i będziemy potrafili obronić wynik.

Dzisiaj zrobimy właśnie to. Od surowego pliku przejdziemy do mapy pojęć, sieci współautorstwa i kandydatów na nowe kierunki badań. ChatGPT będzie pomagał projektować analizę, Python będzie wykonywał obliczenia, a Państwo będą decydowali, co wyniki rzeczywiście znaczą. Nie odwrotnie.

### DRUGIE DNO
Wyszukanie informacji i odkrycie relacji pomiędzy informacjami to dwa różne problemy. W pierwszym pytamy, które dokumenty odpowiadają zapytaniu. W drugim pytamy, czego jeszcze nie potrafiliśmy sformułować, zanim zobaczyliśmy strukturę danych.

### PIĄTE DNO
Jeżeli mapa pozwoli nam zadać pytanie, którego wcześniej nie umieliśmy zadać, to narzędzie przestaje być tylko interfejsem. Staje się częścią naszego aparatu poznawczego. Ale to nie oznacza, że ma prawo decydować za nas, co jest prawdą.

### PYTAM
Co Państwa zdaniem jest trudniejsze: znaleźć tysiąc publikacji czy odkryć w nich jedną naprawdę wartościową zależność?

[Zaczekaj na dwie odpowiedzi.]

### PUENTA
Dzisiaj nie będziemy uczyć się, jak dostać więcej odpowiedzi. Będziemy uczyć się, jak zadawać lepsze pytania.

## SLAJD 02 | Plan: 420 minut pracy
**09:05–09:09 | 4 minuty**

### MÓWIĘ
Podzielimy dzień na trzy części. Do jedenastej będziemy robić coś, czego często nie widać w efektownych prezentacjach o sztucznej inteligencji: audyt danych, ich czyszczenie i eksplorację. To właśnie tam rozstrzyga się jakość późniejszych analiz.

Po przerwie zmienimy sposób reprezentowania publikacji. Tekst stanie się wektorem, zestaw pojęć stanie się macierzą, a macierz stanie się grafem. Będziemy grupowali publikacje, nazywali klastry oraz analizowali sieci. Po przerwie obiadowej dołożymy czas. Sprawdzimy, co rośnie, co tylko wydaje się rosnąć, i jak z mapy wybrać konkretne publikacje do dalszej pracy.

Nie oczekuję, że wszyscy będą dziś programistami. Oczekuję, że każdy będzie potrafił powiedzieć, dlaczego zastosowaliśmy daną metodę, co otrzymaliśmy i czego na tej podstawie nie wolno nam stwierdzić.

### DRUGIE DNO
Będziemy rozdzielać trzy poziomy: obserwację, obliczenie i interpretację. Obserwacja mówi, co jest w danych. Obliczenie mówi, co z nich wynika według określonej reguły. Interpretacja jest już naszym twierdzeniem o znaczeniu wyniku.

### PYTAM
Kto z Państwa chciałby po dzisiejszym dniu potrafić przygotować analizę, którą inna osoba może uruchomić ponownie bez pytania autora, co właściwie zrobił?

### PUENTA
Nie zaliczamy dzisiaj narzędzi. Budujemy procedurę, którą będzie można wykorzystać przy następnym problemie badawczym.

## SLAJD 03 | Czego nie zrobi za nas wyszukiwarka?
**09:09–09:15 | 6 minut**

### MÓWIĘ
Wyszukiwarki naukowe są znakomite w tym, do czego zostały zaprojektowane. Indeksują, filtrują i pomagają poruszać się po literaturze. Ale to, że system oferuje gotowy raport, nie oznacza, że odpowiedział na nasze pytanie badawcze.

Załóżmy, że jedna publikacja występuje pod dwoma zapisami tytułu. Czy są to dwie publikacje? A co, jeśli jedna jest preprintem, a druga wersją wydawniczą? Czy interesuje nas liczba rekordów, liczba utworów naukowych czy liczba wersji? To są trzy różne definicje jednostki analizy. Nie da się wybrać właściwej bez wiedzy o celu badania.

Możemy również chcieć sprawdzić, czy dwa tematy zaczęły się łączyć dopiero po określonym roku, albo czy wynik przetrwa zmianę progu współwystępowania. Do tego potrzebujemy własnych obliczeń i dostępu do reguł analizy.

### CIEKAWOSTKA — MÓWIĘ
W 1955 roku Eugene Garfield opublikował w czasopiśmie Science artykuł o indeksach cytowań [1]. Istotą pomysłu było między innymi docieranie do literatury poprzez relacje między pracami, a nie wyłącznie poprzez tradycyjne indeksowanie tematyczne. Proszę zauważyć, że ta zmiana sposobu patrzenia na naukę wydarzyła się na długo przed współczesnymi modelami językowymi.

### PIĄTE DNO
Baza danych nie jest przezroczystym oknem na naukę. Jest rezultatem decyzji o tym, co indeksować, jak opisywać i co uznawać za rekord. Jeżeli nie rozumiemy mechanizmu selekcji, możemy pomylić właściwości bazy z właściwościami świata.

### PYTAM
Czy brak publikacji w wynikach wyszukiwania jest dowodem, że nikt nie bada danego problemu?

[Oczekiwana odpowiedź: nie; może to być skutek pokrycia bazy, języka, zapytania lub indeksowania.]

### PUENTA
Zanim zaczniemy liczyć, musimy wiedzieć, co właściwie liczymy.

## SLAJD 04 | Człowiek → GPT → Python → wynik
**09:15–09:23 | 8 minut**

### MÓWIĘ
To jest architektura całego dzisiejszego dnia. Na początku jest człowiek. Formułuje problem, określa jednostkę analizy, wybiera metodę albo zleca zaproponowanie kilku metod. Następnie GPT może pomóc zaprojektować procedurę i napisać kod. Python wykonuje obliczenia na konkretnych danych. Na końcu znowu jest człowiek, który kontroluje wynik i odpowiada za jego interpretację.

Dlaczego tak mocno odróżniam GPT od Pythona? Ponieważ wygenerowanie programu nie jest tym samym co jego wykonanie. Model może poprawnie opisać metodę, a jednocześnie nie mieć możliwości uruchomienia obliczeń. Może również przedstawić liczbę, która wygląda przekonująco, lecz nie pochodzi z naszego pliku. Z tego powodu będziemy wymagać kodu, pliku wynikowego i liczb kontrolnych.

### POKAZUJĘ — test kontrolny
Wklej do GPT poniższe polecenie; jeśli narzędzie wykonawcze jest niedostępne, wykonaj równoważne obliczenia w Jupyterze.

```text
Dane: cytowania = [0, 2, 8, 10, null]. Oblicz liczbę rekordów,
liczbę znanych wartości, sumę, średnią i medianę znanych cytowań.
Uruchom Python, pokaż kod, wynik wykonania i wyjaśnij różnicę
między zerem a brakiem danych. Jeżeli nie możesz uruchomić kodu,
powiedz to wprost.
```

### MÓWIĘ PO DEMONSTRACJI
Mamy pięć rekordów, cztery znane wartości, sumę dwadzieścia, średnią pięć i medianę pięć. Możemy sprawdzić to ręcznie. Gdybyśmy podzielili sumę przez pięć, otrzymalibyśmy cztery, ale odpowiedzielibyśmy na inne pytanie, przyjmując dodatkowo nieuzasadnione założenie o brakującej wartości.

### PIĄTE DNO
Sama płynność języka nie jest świadectwem przeprowadzenia obliczenia. To, że odpowiedź brzmi jak raport naukowy, mówi nam coś o formie wypowiedzi, ale jeszcze niczego nie dowodzi o jej pochodzeniu. Nawet wykonany kod może być błędny. Dlatego kontrola nie kończy się na pliku CSV.

### PUENTA
Nie interesuje mnie wyłącznie odpowiedź. Interesuje mnie łańcuch, który tę odpowiedź wytworzył.

## SLAJD 05 | Trzy drogi wykonania
**09:23–09:28 | 5 minut**

### MÓWIĘ
Mamy trzy podstawowe środowiska pracy. Pierwsze to ChatGPT z dostępnym narzędziem analizy danych. Jego zaletą jest szybkie przechodzenie od pytania do kolejnej wersji procedury. Drugie to lokalny Jupyter, w którym możemy zachować kod, parametry i kontrolować, gdzie są przetwarzane dane. Trzecie to VOSviewer, specjalistyczne narzędzie do map bibliometrycznych, z którym będziemy porównywać własne obliczenia.

Scopus i Web of Science pełnią dziś rolę źródeł. Mają własne funkcje analityczne, ale nie są naszym dowolnie programowalnym środowiskiem obliczeniowym. Jeżeli zapragniemy zastosować nietypową miarę, połączyć dwie metody albo sprawdzić dziesięć progów, łatwiej będzie nam zbudować własną procedurę.

### DRUGIE DNO
Specjalistyczny program daje nam gotowe decyzje metodologiczne, choć część z nich można konfigurować. Kod daje większą swobodę, ale zarazem większą odpowiedzialność. Możemy popełnić błąd w jednej linii i konsekwentnie powielać go przez cały raport.

### PYTAM
Czy wynik z własnego kodu jest automatycznie lepszy od wyniku specjalistycznego programu? Nie. Jest potencjalnie łatwiejszy do dostosowania i zbadania, o ile potrafimy go zweryfikować.

### PUENTA
Nie wybieramy narzędzia ze względu na efektowność. Wybieramy je ze względu na pytanie, dane i możliwość kontroli.

## SLAJD 06 | Licencja i granice danych
**09:28–09:35 | 7 minut**

### MÓWIĘ
Zanim zaczniemy cokolwiek przesyłać, musimy ustalić granice użycia danych. Dostęp do bazy na podstawie umowy uczelni nie oznacza automatycznie prawa do dalszego przekazywania pełnych eksportów zewnętrznym usługom. To zależy od konkretnych warunków licencji i zasad obowiązujących w instytucji.

Jeżeli mamy wątpliwość, pracujemy lokalnie w Jupyterze, a do modelu wysyłamy sztuczny przykład, strukturę kolumn lub własny opis problemu, o ile nie ujawnia danych chronionych. Na GitHubie umieszczamy kod i bezpieczny syntetyk. Nie umieszczamy prywatnych danych ani wyników bez ustalenia, czy mogą być publikowane.

To nie jest ograniczenie naszej kreatywności. To jest projekt architektury. Możemy oddzielić projektowanie algorytmu od wykonania na rzeczywistych danych. Model może pomóc przygotować procedurę deduplikacji, nie widząc ani jednej rzeczywistej publikacji.

### DRUGIE DNO
Anonimizacja nie zawsze sprowadza się do usunięcia nazwiska. Tytuł pracy, afiliacja, DOI czy unikalne kombinacje metadanych mogą prowadzić do identyfikacji osób. A dane publicznie dostępne nie zawsze są pozbawione ograniczeń umownych lub prawnych.

### LAB / PYTAM
Czy do przygotowania kodu liczącego publikacje według roku naprawdę potrzebujemy wysyłać cały plik? Nie. Wystarczy nazwa pola, jego typ i kilka sztucznych przykładów. Proszę, aby każdy wskazał jedną analizę, którą da się zaprojektować w ten sposób.

[Ustal zasady grupy. Jeśli licencja nie jest potwierdzona, cały pokaz chmurowy przeprowadź na syntetyku.]

### PUENTA
Najlepszy system nie zbiera wszystkiego, co może. Zbiera to, czego potrzebuje.

## SLAJD 07 | Pobierz dane, nie studiuj interfejsu
**09:35–09:45 | 10 minut**

### MÓWIĘ
Teraz potrzebujemy materiału. Zapisujemy jeden eksport CSV albo TSV i pozostawiamy oryginał bez zmian. Interesują nas tytuły, lata, autorzy, słowa kluczowe, DOI, abstrakty i liczba cytowań. Jeżeli nie możemy pozyskać któregoś pola, nie zastępujemy go wyobraźnią. Zapisujemy ograniczenie.

Na przykład bez abstraktów nadal możemy analizować tytuły, ale reprezentacja tekstowa będzie znacznie uboższa. Bez autorów nie zbudujemy wiarygodnej sieci współautorstwa. Bez list referencji nie zrobimy bezpośrednio analizy współcytowań, nawet jeśli mamy sumaryczne liczby cytowań. Każde pole otwiera określony rodzaj pytania, a jego brak ten rodzaj pytania zamyka lub ogranicza.

### LAB — polecenie dla uczestników
Proszę teraz otworzyć swój zbiór, zapisać jego kopię roboczą i przygotować krótki opis źródła. Nie chcę jeszcze żadnego wykresu. Chcę wiedzieć, skąd pochodzi plik, kiedy został pobrany i jakie zapytanie doprowadziło do jego powstania. Jeżeli używają Państwo syntetyku, proszę to wyraźnie zapisać.

[7 minut pracy; sprawdź zapis oryginału i metadane.]

```text
Źródło:
Data eksportu:
Pełne zapytanie i filtry:
Zakres lat:
Typy dokumentów:
Warunki użycia / ograniczenia:
Nazwa pliku oryginalnego:
```

### PIĄTE DNO
Jeśli powtórzymy identyczne zapytanie za pół roku, możemy otrzymać inny zbiór, nawet gdy badamy te same lata. Bazy uzupełniają rekordy i aktualizują informacje. Powtarzalność procedury i identyczność zmieniającego się źródła to różne rzeczy.

### PUENTA
Data eksportu nie jest biurokratycznym drobiazgiem. Jest częścią definicji eksperymentu.

## SLAJD 08 | Audyt to pierwszy wynik
**09:45–10:03 | 18 minut**

### MÓWIĘ
Pierwsze obliczenie nie powinno być spektakularne. Powinno odpowiedzieć na pytanie, z czym mamy do czynienia. Ile jest rekordów? Ile kolumn? Jakie mają nazwy i typy? Ile jest braków? Jaki jest zakres lat? Czy liczba cytowań jest rzeczywiście liczbą, czy tekstem, który tylko tak wygląda?

Na slajdzie widzimy przykład syntetyczny: dziewięćset pięćdziesiąt jeden rekordów i jedenaście kolumn. To punkt odniesienia dla tego konkretnego zbioru, a nie oczekiwany rezultat każdego eksportu.

Zero cytowań oznacza, że mamy wartość liczbową równą zero w określonym źródle i momencie. Pusta komórka nie mówi nam, czy publikacja była cytowana. Mówi, że nie mamy tej wartości. Jeżeli potraktujemy braki jako zera, wytworzymy informację, której w danych nie było.

### POKAZUJĘ — Jupyter
[Wskaż prawdziwą ścieżkę, separator i kodowanie. Kod jest przykładowy, nie uruchomiony na niezałączonym eksporcie.]

```python
import pandas as pd

df = pd.read_csv('publications.csv')
print(df.shape)
print(df.dtypes)
print(df.head())
audit = pd.DataFrame({'dtype': df.dtypes.astype(str),
                      'missing': df.isna().sum(),
                      'missing_pct': df.isna().mean() * 100})
audit.to_csv('audit.csv')
print(audit)
```

### LAB — MÓWIĘ
Proszę wykonać audyt, zapisać plik audit.csv i wskazać trzy potencjalne problemy. Proszę sprawdzić nie tylko puste wartości, ale również nietypowe oznaczenia, takie jak myślnik, tekst N/A, puste spacje czy niepoprawne lata. Nie zmieniamy jeszcze danych.

[10 minut pracy; 3 minuty porównania wyników.]

### DRUGIE DNO
Braki danych mogą mieć własną strukturę. Jeżeli starsze publikacje rzadziej zawierają abstrakty, to mapa wykonana tylko na pełnych abstraktach może systematycznie pomijać starszą literaturę. To nie musi być losowa strata.

### PYTAM
Czy zbiór, w którym nie ma żadnych pustych komórek, musi być dobrym zbiorem? Nie. Ktoś mógł wcześniej zastąpić wszystkie braki zerami, a my nawet o tym nie wiemy.

### PUENTA
Audyt jest pierwszym wynikiem badawczym, nie czynnością techniczną przed badaniem.

## SLAJD 09 | Preprocessing: decyzje, nie magia
**10:03–10:23 | 20 minut**

### MÓWIĘ
Czyszczenie danych jest często przedstawiane jako usuwanie śmieci. Nie podoba mi się to określenie. Czasami właśnie to, co algorytm uważa za śmieć, niesie istotną informację. Musimy rozróżnić błąd zapisu, brak danych oraz rzeczywistą niejednoznaczność.

Weźmy DOI. Ten sam identyfikator może być zapisany jako adres https://doi.org/..., z prefiksem DOI albo jako sam ciąg znaków. Normalizujemy zapis, nie zmieniając tożsamości dokumentu. Jeśli DOI brakuje, porównujemy tytuł i rok, lecz konflikty przekazujemy do ręcznej oceny. Nie łączymy automatycznie dwóch dokumentów tylko dlatego, że brzmią podobnie.

Na slajdzie mamy dziewięćset pięćdziesiąt jeden rekordów przed czyszczeniem i dziewięćset trzydzieści siedem po nim. Różnica wynosi czternaście. Musimy móc wyjaśnić los każdego z tych czternastu rekordów. Nie wiemy z samej prezentacji, jakie były indywidualne przyczyny ich usunięcia.

### POKAZUJĘ — miniaturowy przypadek

| ID | Tytuł | Rok | DOI |
|---|---|---:|---|
| A | AI in libraries | 2024 | https://doi.org/10.example/a |
| B | AI in libraries | 2024 | 10.example/A |
| C | AI in libraries | 2024 | brak |
| D | AI in libraries | 2025 | brak |

[DOI są fikcyjnymi zapisami demonstracyjnymi, nie prawdziwymi identyfikatorami.]

### MÓWIĘ
A i B mają po normalizacji tę samą wartość identyfikatora. C wymaga sprawdzenia, czy jest tą samą pracą. D może być inną publikacją albo inną wersją. Nie podejmuję tej decyzji na podstawie podobieństwa tytułu bez dodatkowych przesłanek.

### LAB
Proszę przygotować kopię roboczą, znormalizować DOI, wypisać kandydatów na duplikaty oraz zachować tabelę decyzji. Przy każdym połączeniu proszę zapisać identyfikatory źródłowe i przyczynę. Sprawdźmy bilans liczby rekordów przed i po operacji.

[12 minut pracy + omówienie dwóch konfliktów.]

### PIĄTE DNO
Deduplikacja dotyczy ontologii. Żeby odpowiedzieć, czy A i B są tym samym, musimy powiedzieć, czym jest obiekt A. Czy jest rekordem, artykułem, wersją artykułu, czy pewnym dziełem naukowym? To nie jest problem, który można w całości rozwiązać wyrażeniem regularnym.

### PUENTA
Każda reguła czyszczenia jest ukrytym twierdzeniem o naturze danych. Dlatego chcę ją widzieć w kodzie i dokumentacji.

## SLAJD 10 | Eksploracja danych (EDA)
**10:23–10:38 | 15 minut**

### MÓWIĘ
EDA, exploratory data analysis, czyli eksploracyjna analiza danych, to moment, w którym próbujemy zrozumieć rozkłady, zanim zaczniemy budować modele. Sprawdźmy liczbę publikacji według lat, rozkład cytowań i medianę dla rekordów, dla których cytowania są znane.

Proszę spojrzeć na wykres. W syntetyku liczba publikacji rośnie w latach od 2015 do 2025. Ale sam wykres nie pozwala nam stwierdzić, dlaczego. W rzeczywistej bazie mogłoby to wynikać z rozwoju dyscypliny, zwiększenia pokrycia bazy, zmiany języka opisu albo sposobu doboru dokumentów. W 2026 roku musimy dodatkowo brać pod uwagę niepełność roku lub opóźnienie indeksowania.

Weźmy cytowania: jeden artykuł ma tysiąc cytowań, dziewięć pozostałych ma po zero. Średnia to sto, mediana to zero. Która liczba lepiej opisuje typową publikację? Zależy od pytania, ale mediana jest odporna na ten pojedynczy skrajny przypadek.

### CIEKAWOSTKA — MÓWIĘ
W 1973 roku Francis Anscombe zaprezentował cztery zbiory o niemal identycznych podstawowych statystykach i bardzo różnych wykresach rozrzutu [2]. To jeden z najbardziej eleganckich argumentów za oglądaniem danych, a nie wyłącznie czytaniem tabeli wyników.

### LAB
Proszę teraz zrobić wykres liczby publikacji według roku. Pod nim proszę dopisać liczbę rekordów bez znanego roku. Następnie policzcie medianę i średnią znanych cytowań, liczbę braków oraz liczbę zer. Zapiszcie tabelę i PNG.

[8 minut pracy; sprawdź, czy liczby roczne sumują się do liczby rekordów z poprawnym rokiem.]

### PIĄTE DNO
Wzrost liczby artykułów może być zmianą w nauce albo zmianą naszego instrumentu obserwacji. Statystyka nie rozróżni tych mechanizmów bez dodatkowych informacji.

### PUENTA
Wykres nie jest wyjaśnieniem. Jest pytaniem zapisanym w formie obrazu.

## SLAJD 11 | Słowa kluczowe pod kontrolą
**10:38–10:53 | 15 minut**

### MÓWIĘ
W słowach kluczowych mamy problem znacznie ciekawszy od wielkich i małych liter. Mamy problem znaczenia. LLM oraz LLMs mogą być wariantami jednego pojęcia. AI i generative AI nie są automatycznie tym samym. To drugie pojęcie jest węższe. Gdy je połączymy bez uzasadnienia, utracimy możliwość śledzenia rozwoju bardziej szczegółowego tematu.

Spójrzmy na wykres. Learning outcomes, open science i student engagement należą do najczęstszych terminów w naszym syntetyku. To częstość występowania w publikacjach, nie ranking ważności naukowej. Liczymy raz na dokument. Gdy termin pojawi się trzy razy w polu tego samego artykułu, nadal opisuje jeden dokument.

### POKAZUJĘ

```text
Dokument 1: AI; generative AI; LLM; LLMs
Dokument 2: generative AI; learning analytics
Dokument 3: brak keywords
```

### MÓWIĘ
Po zatwierdzonej normalizacji LLMs do LLM mamy jeden dokument z LLM, dwa z generative AI i jeden z AI w rozumieniu dosłownego zapisu. Pokrycie słów kluczowych wynosi dwa dokumenty na trzy. Udział generative AI możemy podać względem wszystkich dokumentów lub względem dokumentów z keywords, ale mianownik musi być jawny.

### LAB
Proszę przygotować słownik pięciu proponowanych normalizacji. Każdą oznaczcie jako wariant pisowni, synonim albo decyzję wymagającą eksperta. Zbudujcie ranking przed normalizacją i po niej. Sprawdźcie, co zmieniło pozycję.

[8 minut pracy i dyskusja.]

### PIĄTE DNO
Słownik normalizacji jest miniaturową ontologią. Nie tylko porządkuje tekst. Decyduje, które różnice uważamy za istotne i które przestajemy widzieć. Jeżeli zbyt wcześnie zredukujemy bogactwo pojęć, możemy usunąć właśnie ten sygnał, którego chcieliśmy szukać.

### PUENTA
Najciekawsze zjawisko może ukrywać się nie w słowie najczęstszym, ale w słowie, którego nie odważyliśmy się potraktować osobno.

## SLAJD 12 | Jak rozmawiać z GPT o danych?
**10:53–11:00 | 7 minut**

### MÓWIĘ
Sformułowanie „przeanalizuj ten plik” zostawia modelowi zbyt wiele decyzji. Nie mówi, co ma policzyć, co ma uznać za błąd, jak potraktować braki i jak udowodnić, że wykonał zadanie. Zamiast prosić o ciekawy raport, proszę o konkretny eksperyment.

### POKAZUJĘ — prompt do skopiowania

```text
Pracuj wyłącznie na przekazanym, dozwolonym zbiorze. Najpierw
wyświetl nazwy kolumn, typy, rozmiar i braki. Nie zakładaj
istnienia żadnej kolumny. Rozdziel zera od brakujących wartości.
Zaproponuj mapowanie pól i zgłoś niejednoznaczności. Uruchom
rzeczywisty kod Python, pokaż kod i wyniki. Policz rekordy według
roku, podaj liczbę rekordów z niepoprawnym rokiem, wykonaj wykres.
Zapisz audit.csv, publications_by_year.csv i wykres PNG.
Podaj parametry, mianowniki, kontrole sum i ograniczenia.
Oddziel fakty z pliku od interpretacji. Jeżeli nie możesz wykonać
kodu albo utworzyć pliku, powiedz to wprost. Nie wymyślaj wyników.
```

### MÓWIĘ
To nie jest magiczna formuła. To jest specyfikacja wykonania. Dobry prompt nie zwalnia nas z kontroli wyniku, podobnie jak dobre polecenie dla programisty nie zastępuje testów.

### PYTAM
Jaką jedną instrukcję dodaliby Państwo do tego promptu, aby ułatwić niezależne sprawdzenie wyniku?

[Przykładowe odpowiedzi: wersje bibliotek, zapisana ścieżka, testy, parametry, hash pliku.]

### PUENTA
Sztuczna inteligencja jest niezwykle użyteczna, kiedy potrafimy precyzyjnie zdefiniować, co ma być wynikiem jej pracy. Po przerwie zrobimy coś bardziej intrygującego: zmienimy tekst w przestrzeń matematyczną.

**11:00–11:15 | PRZERWA**

---
# BLOK II — AI I NLP

## SLAJD 13 | Tekst jako wektor
**11:15–11:35 | 20 minut**

### MÓWIĘ
W pierwszej części analizowaliśmy publikację przede wszystkim jako rekord. Teraz potraktujemy ją jako tekst. Komputer nie może bezpośrednio wykonać operacji matematycznej na zdaniu w taki sposób, w jaki wykonuje ją na liczbach. Musimy wybrać reprezentację.

Połączymy tytuł i abstrakt, a następnie dokonamy tokenizacji. Token może być słowem, fragmentem słowa albo inną jednostką określoną przez reguły tokenizacji. Z tekstu zbudujemy macierz, w której każdy dokument otrzyma wektor cech. W metodzie TF-IDF znaczenie cechy zależy od tego, jak często pojawia się ona w dokumencie i jak powszechna jest w całym korpusie. Słowo obecne niemal wszędzie jest zwykle mniej użyteczne do rozróżniania dokumentów niż termin charakterystyczny dla niewielkiej części zbioru.

TF-IDF nie jest jednak bezpośrednim miernikiem znaczenia semantycznego. Dwa teksty mówiące o tym samym innymi słowami mogą być odległe. Embeddingi semantyczne próbują reprezentować podobieństwo treści w inny sposób. Nie są wolne od błędów, ale pozwalają testować inne hipotezy o podobieństwie.

### POKAZUJĘ — trzy dokumenty fikcyjne

```text
D1: neural networks improve document retrieval
D2: semantic search improves information retrieval
D3: neural networks predict protein structures
```

### MÓWIĘ
Pierwszy tekst ma wspólne słownictwo zarówno z drugim, jak i z trzecim. Który jest mu bliższy? Jeśli interesuje nas metoda, może być to trzeci. Jeśli interesuje nas zastosowanie, drugi. Nie istnieje jedna uniwersalna odpowiedź niezależna od pytania badawczego.

### LAB
Proszę stworzyć wektory TF-IDF z tytułów i abstraktów, odnotować liczbę dokumentów rzeczywiście użytych oraz liczbę cech. Porównamy wyniki dla pojedynczych słów i par słów. Sprawdźcie, co zmienia lista stopwords i czy odpowiada językowi korpusu. Nie używajcie angielskiej listy bezrefleksyjnie do polskich tekstów.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
texts = df['title'].fillna('') + ' ' + df['abstract'].fillna('')
mask = texts.str.strip().ne('')
vectorizer = TfidfVectorizer(ngram_range=(1, 2), min_df=2)
X = vectorizer.fit_transform(texts[mask])
print(X.shape)
```

[Przykładowy kod wymaga odpowiednich pól i co najmniej kilku tekstów o powtarzalnym słownictwie. 10 minut pracy.]

### PIĄTE DNO
Wektor nie jest dokumentem. Jest matematyczną projekcją jego wybranych właściwości. Wybierając reprezentację, wybieramy, które podobieństwa komputer będzie mógł zobaczyć, a które staną się dla niego niewidoczne.

### PUENTA
Zanim zapytamy algorytm, co jest do czego podobne, musimy mu powiedzieć, co znaczy podobieństwo.

## SLAJD 14 | K-means: grupowanie bez etykiet
**11:35–12:05 | 30 minut**

### MÓWIĘ
Wyobraźmy sobie, że każdy dokument jest punktem w przestrzeni wielowymiarowej. K-means próbuje podzielić te punkty na określoną liczbę grup, minimalizując sumę kwadratów odległości od środków grup. Nie zna wcześniej nazw dyscyplin, nie wie, co to pedagogika ani bibliometria. Dostaje wektory i liczbę k.

Jeżeli powiemy mu, że mają powstać trzy grupy, spróbuje utworzyć trzy grupy. Jeśli powiemy siedem, spróbuje utworzyć siedem. Dlatego nie możemy stwierdzić, że odkryliśmy pięć naturalnych dyscyplin tylko dlatego, że uruchomiliśmy algorytm z k równym pięć. Liczba grup była częściowo naszą decyzją.

Porównamy k równe trzy, pięć i siedem. Jednym z narzędzi oceny będzie silhouette. W uproszczeniu porównuje ona bliskość dokumentu do własnego klastra z jego odległością od najbliższej innej grupy. Wartości bliskie jedności oznaczają dobrą separację według użytej miary, wartości bliskie zeru mogą oznaczać pogranicze, a ujemne sugerują, że punkt może być bliższy innej grupie.

Spójrzmy na slajd. Widzimy kolorowe grupy w dwóch wymiarach. To projekcja SVD, a nie pełna przestrzeń TF-IDF. Dwie grupy mogą wyglądać na bliskie w projekcji, mimo że w przestrzeni użytej do klasteryzacji są dobrze rozdzielone. I odwrotnie. Kolory są etykietami modelu, a nie potwierdzonymi nazwami dziedzin.

### POKAZUJĘ — kod demonstracyjny

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.decomposition import TruncatedSVD
for k in (3, 5, 7):
    if not 2 <= k < X.shape[0]:
        continue
    model = KMeans(n_clusters=k, random_state=42, n_init=10)
    labels = model.fit_predict(X)
    if 2 <= len(set(labels)) < X.shape[0]:
        print(k, silhouette_score(X, labels, metric='euclidean'))
xy = TruncatedSVD(n_components=2, random_state=42).fit_transform(X)
```

[W większym korpusie rozważ próbkę do silhouette; dla projekcji potrzeba odpowiedniej liczby cech. Pokaż rozmiary klastrów i terminy o najwyższych wagach w centroidach.]

### LAB — MÓWIĘ
Proszę wykonać trzy konfiguracje na tym samym zbiorze. Zapiszcie parametry, silhouette, rozmiary grup oraz reprezentatywne terminy. Wybierzcie model nie tylko na podstawie jednej liczby. Otwórzcie kilka dokumentów z każdej grupy, zwłaszcza te bliskie granicy. Czy potraficie opisać grupę jednym zdaniem?

[15 minut pracy; 5 minut porównania.]

### DRUGIE DNO
Klaster może powstać dlatego, że dokumenty dotyczą wspólnego problemu. Może też powstać dlatego, że zostały napisane w tym samym języku, mają podobny styl abstraktu albo pochodzą z jednego czasopisma. Wysoka wartość miary wewnętrznej nie gwarantuje, że odkryliśmy interesujące nas zjawisko.

### PIĄTE DNO
Algorytm nie wie, czym jest dziedzina nauki. Potrafi znaleźć podział zgodny z określoną funkcją celu. Nadanie temu podziałowi znaczenia to osobna operacja, która wymaga kompetencji dziedzinowej.

### PYTAM
Jeżeli silhouette dla trzech grup jest wyższe niż dla pięciu, a pięć grup lepiej odpowiada naszemu problemowi badawczemu, co wybieramy? Nie ma automatycznej odpowiedzi. Dokumentujemy kompromis i sprawdzamy stabilność.

### PUENTA
K-means daje nam propozycję porządku. Nie daje nam prawa do ogłoszenia, że świat dokładnie tak wygląda.

## SLAJD 15 | Klasyfikacja i nazwy klastrów
**12:05–12:25 | 20 minut**

### MÓWIĘ
Rozróżnijmy teraz dwa zadania. Grupowanie tworzy grupy na podstawie podobieństwa, bez dostarczonych nazw kategorii. Klasyfikacja przypisuje dokument do wcześniej zdefiniowanej kategorii albo zestawu kategorii. GPT może nam pomóc w obu zadaniach, ale robi to na różnych etapach.

Model może przeczytać tytuł i abstrakt, zaproponować kategorię oraz wskazać fragment, który uzasadnia propozycję. Jeżeli nie ma informacji o metodzie badawczej, nie wolno mu wywnioskować, że badanie było eksperymentalne tylko dlatego, że tytuł brzmi naukowo.

### POKAZUJĘ — przykład wymyślonego abstraktu

```text
The paper discusses potential uses of generative AI in academic
libraries and identifies challenges related to privacy and access.
```

### MÓWIĘ
Możemy przypisać temat bibliotek akademickich, generatywnej AI i prywatności. Nie wiemy natomiast, czy przeprowadzono ankietę, wywiady, eksperyment czy przegląd systematyczny. Tych informacji nie ma w przytoczonym fragmencie.

### LAB — prompt

```text
Przypisz do każdego dokumentu maksymalnie trzy kategorie z podanego
słownika. Podaj ID, kategorię, dosłowny fragment uzasadnienia,
metodę badawczą tylko jeśli jest jawnie opisana, oraz flagę
DO_WERYFIKACJI, jeżeli tekst nie wystarcza do decyzji.
Nie wymyślaj metod, wyników, autorów ani cytowań. Zwróć tabelę.
Nazwy klastrów zaproponuj osobno na podstawie terminów i próbki
rzeczywistych dokumentów. Wskaż alternatywną nazwę, jeśli jest zasadna.
```

### MÓWIĘ
Proszę teraz w parach niezależnie sklasyfikować pięć dokumentów. Następnie porównamy Państwa klasyfikację z wynikiem GPT. Nie uznajemy z góry żadnej z nich za prawdę referencyjną. Chcemy zobaczyć, gdzie są rozbieżności i dlaczego powstały.

[10 minut pracy i dyskusja.]

### PIĄTE DNO
Nazwanie klastra jest aktem interpretacji. Nazwa „AI w edukacji” może obejmować inną część rzeczywistości niż nazwa „automatyzacja oceny studentów”. Ten sam zbiór tekstów można przeczytać z różnych perspektyw. Dobra klasyfikacja powinna ujawniać, według jakich zasad powstała.

### PUENTA
Najbardziej niebezpiecznym wynikiem klasyfikacji nie jest etykieta „nie wiem”. Jest nim piękna, przekonująca etykieta bez podstawy w dokumencie.

## SLAJD 16 | Macierz dokument–termin
**12:25–12:45 | 20 minut**

### MÓWIĘ
Teraz pokażę Państwu operację, która stoi za wieloma mapami pojęć. Bierzemy dokumenty i terminy. Każdy wiersz odpowiada publikacji, każda kolumna pojęciu. W komórce zapisujemy jeden, jeśli termin wystąpił w dokumencie, oraz zero, jeśli nie wystąpił w analizowanym polu. Oczywiście dokument bez danych o słowach kluczowych nie powinien być bezrefleksyjnie uznany za dokument, w którym wszystkie pojęcia nie występują.

Weźmy dwie publikacje. Pierwsza zawiera A i B, druga A i C. Zapiszmy to na tablicy.

### POKAZUJĘ — tablica

```text
X =          A B C
Dokument 1   1 1 0
Dokument 2   1 0 1

XᵀX =   A B C
A       2 1 1
B       1 1 0
C       1 0 1
```

### MÓWIĘ
Mnożenie macierzy transponowanej przez macierz pierwotną daje nam współwystępowania. Na przekątnej mamy liczbę dokumentów, w których pojawia się termin. Poza przekątną mamy liczbę dokumentów, w których wystąpiła para terminów. A wystąpiło dwa razy, B raz, C raz. A z B raz, A z C raz, B z C ani razu.

### CIEKAWOSTKA — MÓWIĘ
Analiza współwystępowania słów nie jest wynalazkiem generatywnej AI. Callon, Courtial, Turner i Bauin opisali podejście co-word analysis już w 1983 roku [3]. Dzisiejsze środowisko programistyczne sprawia, że możemy odtwarzać i modyfikować podobne idee praktycznie na zajęciach.

### LAB
Proszę dodać trzeci dokument z B i C. Zanim uruchomimy kod, policzmy ręcznie nową macierz. Czy potrafimy przewidzieć każdą komórkę?

```python
import numpy as np
X_small = np.array([[1, 1, 0], [1, 0, 1], [0, 1, 1]], dtype='int64')
print(X_small.T @ X_small)
# [[2 1 1], [1 2 1], [1 1 2]]
```

[Uczestnicy tworzą własny przykład czterech dokumentów i sprawdzają macierz.]

### PIĄTE DNO
A i B mogą wystąpić w jednej publikacji dlatego, że autor dowodzi związku między nimi. Mogą też wystąpić dlatego, że autor temu związkowi zaprzecza. Binarna macierz współwystępowania tego nie rozróżnia. Widzimy ślad relacji językowej, nie jej sens logiczny.

### PUENTA
Macierz jest precyzyjna w tym, co liczy. Nie jest wszechwiedząca w tym, czego nie reprezentuje.

## SLAJD 17 | Mapa współwystępowania
**12:45–13:15 | 30 minut**

### MÓWIĘ
Z macierzy przejdziemy do grafu. Węzłem jest termin. Między dwoma terminami rysujemy krawędź, jeśli współwystępują w dokumentach według przyjętej reguły. Waga krawędzi odpowiada liczbie wspólnych dokumentów albo innej jawnie zdefiniowanej mierze.

Spójrzmy na mapę z syntetyku. Widzimy między innymi grupę z pojęciami związanymi z bibliotekami cyfrowymi i otwartą nauką, grupę związaną z etyką AI oraz grupę związaną z analityką uczenia. Widzimy też połączenia pomiędzy nimi. Nie oznacza to jeszcze, że odkryliśmy rzeczywiste środowiska naukowe. Analizujemy wygenerowany zbiór demonstracyjny.

Do wykrywania społeczności używamy metody Louvain. Szuka ona podziału, który zwiększa modularność, czyli w przybliżeniu pozwala odróżnić grupy o dużej liczbie połączeń wewnętrznych względem przyjętego modelu odniesienia. Metoda nie odczytuje znaczenia nazw pojęć. Patrzy na strukturę i wagi połączeń.

### CIEKAWOSTKA — MÓWIĘ
Metoda Louvain została opisana w 2008 roku przez Blondela i współautorów [4]. To przykład, jak matematyka sieci pozwala analizować bardzo duże układy, niezależnie od tego, czy węzłami są ludzie, strony internetowe, czy terminy naukowe.

### POKAZUJĘ — demonstracja NetworkX

```python
import networkx as nx
G = nx.Graph()
G.add_weighted_edges_from([('A','B',5), ('A','C',2), ('B','C',1),
                           ('C','D',1), ('D','E',5), ('E','F',4), ('D','F',4)])
communities = nx.community.louvain_communities(G, weight='weight', seed=42)
print(communities)
H = nx.Graph()
H.add_nodes_from(G.nodes)
H.add_weighted_edges_from((u,v,d['weight']) for u,v,d in G.edges(data=True)
                          if d['weight'] >= 2)
print(list(nx.connected_components(H)))
```

### MÓWIĘ
Podnosimy próg z jednego do dwóch. Znika część krawędzi, w tym połączenie między C i D. Graf rozpada się na składowe, chociaż pierwotne dane nie zmieniły się ani o jeden rekord. Zmieniło się nasze kryterium widoczności relacji.

### LAB
Proszę stworzyć mapę przy dwóch lub trzech progach współwystępowania. Zapiszcie liczbę węzłów, liczbę krawędzi, liczbę składowych i ustawienia algorytmu. Obejrzyjcie, które terminy znikają i które połączenia okazują się wrażliwe na zmianę progu. Jeżeli ograniczacie liczbę węzłów, zapiszcie regułę selekcji.

[15 minut pracy i porównanie map.]

### PIĄTE DNO
Mapa jest rezultatem dwóch różnych procesów: konstrukcji grafu i jego wizualizacji. Nawet przy identycznym grafie algorytm rozmieszczania węzłów może dać inne położenia. Nie wolno interpretować każdej odległości na ekranie jako fizycznie mierzalnej odległości między dziedzinami.

### PUENTA
Zanim zachwycimy się mapą, zapytajmy, ile innych map moglibyśmy narysować z tych samych danych.

## SLAJD 18 | Miary grafowe: co właściwie liczymy?
**13:15–13:35 | 20 minut**

### MÓWIĘ
W sieci możemy mierzyć różne rodzaje znaczenia strukturalnego. Stopień węzła mówi, z iloma innymi węzłami jest połączony. Siła to suma wag jego krawędzi. Betweenness, czyli centralność pośrednictwa, mówi, w jakim stopniu węzeł leży na najkrótszych ścieżkach między innymi węzłami.

Wyobraźmy sobie dwa silnie połączone zespoły badawcze oraz jedno pojęcie, które łączy je ze sobą. To pojęcie nie musi być najczęstsze ani mieć najwięcej bezpośrednich sąsiadów. Może jednak mieć wysokie pośrednictwo, ponieważ wiele dróg pomiędzy grupami przechodzi właśnie przez nie.

Jeżeli waga krawędzi wynosi dziesięć i oznacza silny związek, algorytm najkrótszych ścieżek traktujący ją jako koszt może uznać tę krawędź za kosztowną, czyli mało atrakcyjną. Dlatego dla dodatnich wag będących siłą związku możemy przyjąć koszt jeden podzielony przez wagę. Jest to wybór modelowy, a nie uniwersalne prawo natury.

### POKAZUJĘ — kod

```python
for u,v,d in G.edges(data=True):
    d['cost'] = 1 / d['weight']
print(dict(G.degree()))
print(dict(G.degree(weight='weight')))
print(nx.betweenness_centrality(G, weight='cost'))
```

### LAB
Proszę wskazać po trzy najwyżej notowane węzły według stopnia, siły i pośrednictwa. Czy rankingi są takie same? Jeśli nie, spróbujmy wyjaśnić różnicę na grafie. Następnie przeliczmy centralność po zmianie progu.

[10 minut pracy; poproś o wskazanie pojęcia łącznikowego.]

### DRUGIE DNO
Współwystępowanie dwóch bardzo popularnych terminów może być wysokie nawet bez wyjątkowej relacji. Dlatego obok surowej wagi warto rozważyć miary znormalizowane. Przykładowo indeks Jaccarda dzieli liczbę wspólnych dokumentów przez liczbę dokumentów zawierających przynajmniej jeden z terminów. Dla A występującego w 100, B w 20 i wspólnej części 10 otrzymamy 10/110, czyli około 0,091.

### PIĄTE DNO
Centralność jest właściwością węzła w zdefiniowanej sieci. Nie jest automatycznie miarą jakości, wpływu, autorytetu ani przyczynowości.

### PUENTA
Nie istnieje jedno uniwersalne centrum wiedzy. Istnieją różne definicje centralności i każda odpowiada na inne pytanie.

## SLAJD 19 | Sieć współautorstwa
**13:35–13:55 | 20 minut**

### MÓWIĘ
Zmiana jednostki analizy zmienia sens całej mapy. Teraz węzłem będzie autor, a krawędź będzie oznaczała wspólną publikację. Waga może oznaczać liczbę wspólnych publikacji. Najpierw musimy jednak poprawnie odczytać pole autorów i ustalić tożsamość osób.

Dwa zapisy nazwiska mogą dotyczyć tej samej osoby. Dwie osoby mogą mieć identyczne nazwisko i inicjał. Jeżeli mamy wiarygodny identyfikator autora, możemy go wykorzystać, ale także identyfikatory źródłowe mogą wymagać kontroli. Jeżeli dzielimy pole po przecinku, a przecinek oddziela nazwisko od imienia, możemy niechcący stworzyć graf fragmentów nazwisk.

Na slajdzie widzimy sieć autorów syntetycznych. Kolorowe grupy pokazują strukturę powiązań w tym konkretnym grafie. Nie można z niej wyciągać wniosków o realnej współpracy konkretnych naukowców.

### POKAZUJĘ — prosty przypadek

```text
Publikacja 1: A, B, C
Publikacja 2: A, B
Publikacja 3: C, D
```

### MÓWIĘ
A z B współpublikowali dwa razy. A z C, B z C oraz C z D po jednym razie. Węzeł C łączy D z pozostałą częścią sieci. W pełnym liczeniu jeden artykuł z dziesięcioma autorami wytwarza czterdzieści pięć par. Przy bardzo dużych zespołach pojedyncza publikacja może więc znacząco wpłynąć na graf. Istnieją też metody liczenia ułamkowego, w których wkład dużego zespołu jest normalizowany według jawnej reguły.

### LAB
Proszę sprawdzić separator autorów i stworzyć graf na podstawie unikalnych autorów w dokumencie. Porównajcie liczbę autorów oraz krawędzi z dwoma progami. Jeśli dostępne są identyfikatory, oceńcie, czy występują rozbieżności między nimi i etykietami nazwisk.

[10 minut pracy.]

### PIĄTE DNO
Współautorstwo jest obserwowalnym śladem współpracy, ale nie wyczerpuje jej znaczenia. Ludzie mogą wymieniać wiedzę, wspólnie projektować badania i nie występować razem w publikacjach. Mogą także znaleźć się na tej samej liście autorów bez bezpośredniego kontaktu. Graf dokumentuje określony rodzaj relacji, nie całą relację społeczną.

### PUENTA
Nie każda krawędź jest przyjaźnią. Nie każdy brak krawędzi jest brakiem współpracy.

## SLAJD 20 | Mapa GPT kontra mapa VOSviewer
**13:55–14:15 | 20 minut**

### MÓWIĘ
Przeprowadzimy eksperyment, a nie konkurs piękności. Chcemy porównać mapę uzyskaną z własnego kodu przygotowanego z pomocą GPT z mapą w VOSviewer. Żeby porównanie miało sens, musimy użyć tego samego korpusu, tej samej jednostki analizy, zgodnych progów, reguł normalizacji nazw i sposobów liczenia.

Najpierw sprawdzamy liczby: węzły, krawędzie, wagi i składowe. Następnie sprawdzamy, czy te same relacje mają te same wartości. Dopiero potem porównujemy układ przestrzenny i społeczności. Programy mogą stosować różne metody normalizacji, klasteryzacji i rozmieszczania węzłów. Różnice w obrazach nie są jeszcze dowodem błędu któregokolwiek programu.

### LAB — MÓWIĘ
Proszę wybrać jedną z map i przygotować tabelę porównawczą. Zapiszcie również, których ustawień nie udało się dokładnie dopasować. Jeśli VOSviewer jest niedostępny, porównajcie dwie konfiguracje własnego kodu i oznaczcie to jako zastępczy eksperyment, nie jako porównanie z VOSviewer.

| Kryterium | Python | VOSviewer | Zgodność / przyczyna różnicy |
|---|---|---|---|
| Jednostka i korpus | | | |
| Liczenie i normalizacja | | | |
| Progi | | | |
| Węzły i krawędzie | | | |
| Przykładowe wagi | | | |
| Społeczności i składowe | | | |
| Czas i odtwarzalność | | | |

[12 minut pracy.]

### DRUGIE DNO
Przewaga własnego kodu nie polega na tym, że wynik zawsze będzie lepszy. Polega na możliwości sformułowania innego eksperymentu, zapisania parametrów i ponownego wykonania go w przyszłości.

### PIĄTE DNO
Jeżeli dwie poprawnie wykonane metody prowadzą do innych obrazów, może to być szczególnie interesujący rezultat. Zamiast pytać tylko, który obraz jest prawdziwy, warto zapytać, jaką właściwość zbioru ujawnia każda metoda i które wnioski są odporne na zmianę reprezentacji.

### PUENTA
Prawdziwa wartość porównania nie polega na znalezieniu zwycięzcy. Polega na ustaleniu, co pozostaje prawdziwe niezależnie od narzędzia. Po przerwie do naszych map dołożymy czas.

**14:15–15:00 | PRZERWA OBIADOWA**

---
# BLOK III — STUDIUM PRZYPADKU

## SLAJD 21 | Emerging topics: liczby kontra udziały
**15:00–15:20 | 20 minut**

### MÓWIĘ
Do tej pory budowaliśmy mapę, która jest obrazem określonego zbioru. Teraz chcemy sprawdzić, jak ten obraz zmienia się w czasie. Chcemy poszukać emerging topics, czyli kandydatów na wyłaniające się tematy badawcze. Nie wystarczy jednak znaleźć słowa, które zaczęło pojawiać się częściej.

Na slajdzie mamy dwa okna czasowe. Starsze obejmuje lata 2022 i 2023 oraz 204 publikacje. Nowsze obejmuje 2024 i 2025 oraz 242 publikacje. Termin prompt engineering pojawił się w jedenastu publikacjach w pierwszym oknie i w trzydziestu pięciu w drugim. To duży wzrost liczby bezwzględnej, ale cały korpus również urósł.

Dzielimy zatem jedenaście przez dwieście cztery. Otrzymujemy około 5,39 procent. Trzydzieści pięć przez dwieście czterdzieści dwa to około 14,46 procent. Różnica wynosi 9,07 punktu procentowego. Nie dziewięć procent. Dziewięć punktów procentowych. Względna zmiana udziału wynosi około 168 procent. Obie miary mogą być użyteczne, pod warunkiem że wiemy, o czym mówią.

### POKAZUJĘ — paradoks rosnącej liczby

| Okno | Publikacje ogółem | Publikacje z terminem | Udział |
|---|---:|---:|---:|
| Starsze | 100 | 20 | 20% |
| Nowsze | 500 | 50 | 10% |

### MÓWIĘ
Zobaczcie, co się stało. Liczba artykułów dotyczących tematu wzrosła z dwudziestu do pięćdziesięciu. Wzrost o sto pięćdziesiąt procent. A udział tematu spadł o połowę. Jeżeli analizujemy tylko liczbę artykułów, możemy ogłosić rozkwit tematu, który w badanym korpusie względnie traci znaczenie.

### LAB
Proszę policzyć dla każdego terminu liczbę dokumentów w obu oknach, liczebność okien, udziały i różnicę w punktach procentowych. Ustalcie jawny minimalny próg liczebności, na przykład pięć wystąpień w nowszym oknie jako próg demonstracyjny, i sprawdźcie, co zmieni jego podniesienie. Osobno oznaczcie przypadki, w których w starszym oknie udział był zerowy. Nie dzielimy przez zero, żeby uzyskać sensacyjny procent wzrostu.

[10 minut pracy. Sprawdź, czy denominator jest zgodny z regułą pokrycia keywords i czy okna mają porównywalną długość.]

### DRUGIE DNO
Wzrost może wynikać ze zmiany nazwy istniejącego problemu. To, że nowe słowo zaczyna się pojawiać, nie znaczy jeszcze, że wcześniej nie istniało opisywane przez nie zjawisko. Warto sprawdzić synonimy, starsze abstrakty i wcześniejszą terminologię.

### PIĄTE DNO
Prawdziwie nowy kierunek może ujawnić się nie przez wzrost pojedynczego terminu, ale przez pojawienie się nowych relacji między starymi pojęciami. Wyobraźmy sobie, że dwa od dawna znane pojęcia zaczynają regularnie występować razem. To może być bardziej interesujący sygnał niż moda na pojedyncze słowo. Może, ale potrzebujemy dokumentów i dowodów, żeby to rozstrzygnąć.

### PUENTA
Nie szukamy najgłośniejszych słów. Szukamy zmian w strukturze wiedzy, które warto dalej zbadać.

## SLAJD 22 | Regresja: trend nie jest wyrocznią
**15:20–15:30 | 10 minut**

### MÓWIĘ
Możemy teraz zadać pytanie, czy wzrost liczby publikacji ma regularną strukturę. Najprostszy model to regresja liniowa. Zmienna X to rok, zmienna y to liczba rekordów w eksporcie w danym roku. Model dopasowuje prostą, która minimalizuje sumę kwadratów błędów na danych treningowych.

Ale modelu nie oceniamy na podstawie tego, jak dobrze opisuje dane, które już widział. Trenujemy na wcześniejszych latach, testujemy na późniejszych. Nie losujemy lat pomiędzy zbiorami, bo chcemy symulować sytuację, w której przyszłość jeszcze nie była znana. Cztery lata to zbyt mało, by przeprowadzić sensowny test w konfiguracji przyjętej w tej prezentacji. To nie jest uniwersalny zakaz dopasowywania prostej do czterech punktów.

Porównamy model z baseline, czyli prostym punktem odniesienia. Możemy przyjąć, że przez cały okres testowy prognozujemy ostatnią znaną wartość z treningu. Jeżeli skomplikowany model nie potrafi pobić takiego punktu odniesienia, nie mamy powodu uznać go za praktycznie użyteczny w tym teście.

### POKAZUJĘ

```text
Prognozy:  100, 120, 140
Obserwacje: 90, 130, 140
Błędy bezwzględne: 10, 10, 0
MAE = 20 / 3 = 6,67
```

### MÓWIĘ
MAE, mean absolute error, mówi nam, o ile rekordów średnio mylił się model w sensie błędu bezwzględnego. Nie określa kierunku błędu. Dlatego warto obejrzeć również poszczególne lata i reszty.

### PIĄTE DNO
Regresja opisuje zależność w obserwowanych danych. Nie wie, że może zmienić się polityka indeksowania, pojawić przełom technologiczny albo nastąpić zmiana finansowania badań. Ekstrapolacja zakłada pewną ciągłość świata. A świat nie ma obowiązku tego założenia respektować.

### PUENTA
Model trendu nie jest maszyną do poznawania przyszłości. Jest sprawdzalną hipotezą o tym, co się stanie, jeżeli określona regularność się utrzyma.

## SLAJD 23 | Wynik regresji na syntetyku
**15:30–15:40 | 10 minut**

### MÓWIĘ
Na slajdzie widzimy konkretny rezultat dla zbioru syntetycznego. Model został wytrenowany na latach 2015–2022, a następnie przetestowany na latach 2023–2025. Nachylenie wynosi 8,17 rekordu na rok. To znaczy, że dopasowana prosta wzrasta przeciętnie o nieco ponad osiem rekordów przy przesunięciu się o rok.

Średni błąd bezwzględny regresji wynosi 2,25, a prostego punktu odniesienia 16,67. W tym konkretnym teście liniowy model wypada lepiej. Nie mamy jednak podstaw, żeby powiedzieć, że w świecie nauki liczba publikacji będzie rosła o osiem każdego roku. To rezultat syntetycznego trendu i trzech lat testowych.

### POKAZUJĘ — schemat wykonania

```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error
# annual: tabela z kolumnami year i count, jeden wiersz na rok
train = annual.query('2015 <= year <= 2022').sort_values('year')
test = annual.query('2023 <= year <= 2025').sort_values('year')
model = LinearRegression().fit(train[['year']], train['count'])
pred = model.predict(test[['year']])
baseline = np.repeat(train['count'].iloc[-1], len(test))
print(model.coef_[0])
print(mean_absolute_error(test['count'], pred))
print(mean_absolute_error(test['count'], baseline))
```

[Sprawdź, czy tabela zawiera komplet wymaganych lat, a brak roku nie został bezpodstawnie wypełniony zerem. Nie obiecuj identycznych wartości dla innego zbioru.]

### LAB
Proszę uruchomić analogiczny test na swoim zbiorze, jeśli dysponujecie wystarczającym zakresem lat. Zapiszcie prognozy i obserwacje dla każdego roku. Jeżeli nie macie wystarczających danych, zapiszcie w raporcie, że testu nie da się rzetelnie przeprowadzić.

[5 minut demonstracji lub pracy.]

### DRUGIE DNO
Dobre wyniki na syntetyku mogą być konsekwencją sposobu, w jaki syntetyk został wygenerowany. Jeżeli generator tworzył liniowy wzrost z małym szumem, sukces regresji nie jest szczególnie zaskakujący. Testuje nasz warsztat, nie teorię rozwoju nauki.

### PUENTA
Zawsze pytamy nie tylko, jaki błąd popełnił model, ale także na jakim świecie nauczył się go nie popełniać.

## SLAJD 24 | Od mapy do bazy literaturowej
**15:40–15:55 | 15 minut**

### MÓWIĘ
Mapa jest ciekawa, ale nie może być ostatnim produktem. Chcę, żebyśmy wrócili do konkretnych publikacji. Wybierzmy jeden rosnący temat i spróbujmy przygotować bazę dziesięciu kandydatów do dalszej lektury. Nie wybieramy wyłącznie dziesięciu najczęściej cytowanych, ponieważ nowsze prace miały mniej czasu na gromadzenie cytowań.

Ustalamy reguły selekcji: trafność względem pytania, aktualność, różnorodność perspektyw i możliwość sprawdzenia źródła. Zachowujemy identyfikator, tytuł, rok, DOI, źródło i uzasadnienie wyboru. Jeśli DOI brakuje, oznaczamy to i korzystamy z innego identyfikatora. Nie pozwalamy GPT uzupełnić brakującego DOI na podstawie podobieństwa tytułu.

Jeżeli interesują nas potencjalni partnerzy, wracamy do autorów i afiliacji. Aktualna afiliacja może różnić się od tej podanej w publikacji. To, że autor występuje w podobnym obszarze badań, nie oznacza, że jest gotowy do współpracy. Jest kandydatem, nie potwierdzonym partnerem.

### LAB — polecenie
Proszę przygotować tabelę dziesięciu kandydatów z własnego, dozwolonego zbioru. Każde uzasadnienie musi odwoływać się do konkretnej treści dokumentu. Jeśli pracujecie na syntetyku, opisujcie je jako rekordy ćwiczeniowe, nie prawdziwe publikacje do cytowania. W przypadku rzeczywistych dokumentów sprawdźcie metadane przynajmniej w źródle bibliograficznym, a dla najważniejszych również w publikacji, jeśli macie dostęp.

| ID | Tytuł | Rok | DOI / inny ID | Źródło | Uzasadnienie | Weryfikacja |
|---|---|---|---|---|---|---|
| | | | | | | |

[10 minut pracy; sprawdź dwa wybrane uzasadnienia.]

### PIĄTE DNO
Najciekawsza literatura może znajdować się na peryferiach mapy. Artykuł łączący dwie słabo połączone dziedziny może otworzyć nowy problem. Ale peryferyjność może też wynikać z ubogich metadanych. Musimy wrócić do tekstu, żeby poznać różnicę.

### PUENTA
Mapa nie zastępuje czytania. Daje nam inteligentniejszy sposób wyboru tego, co warto przeczytać.

## SLAJD 25 | Gdzie GPT daje przewagę?
**15:55–16:05 | 10 minut**

### MÓWIĘ
Po tym, co dzisiaj zrobiliśmy, chciałbym zapytać, gdzie faktycznie pojawia się przewaga GPT. Nie sprowadzałbym jej do tego, że model potrafi w kilkanaście zdań opowiedzieć o pliku. Ważniejsze jest to, że może pomóc zaprojektować metodę, napisać kod, zmienić parametr, wygenerować raport i powtórzyć procedurę na kolejnym zbiorze.

Ale tę przewagę trzeba zmierzyć. Zdefiniujmy zadanie, porównajmy czas wykonania, zgodność z ręcznym obliczeniem i możliwość odtworzenia. Uwzględnijmy czas poprawiania błędów. Jeżeli model w minutę wygenerował kod, który później naprawiamy przez godzinę, nie możemy zapisać tylko tej pierwszej minuty.

### LAB
Proszę porównać jedną czynność w dwóch wariantach: ręcznie lub w narzędziu specjalistycznym oraz z pomocą GPT i kodu. Zapiszcie czas do pierwszego poprawnego rezultatu, liczbę błędów wymagających poprawy, ustawienia oraz to, czy inna osoba może wykonać analizę bez Państwa pomocy.

[6 minut; jeżeli zadanie jest dłuższe, zanotujcie wynik częściowy, bez deklarowania zwycięzcy.]

### DRUGIE DNO
Automatyzacja mnoży zarówno poprawne procedury, jak i błędne założenia. Ręczny błąd może dotyczyć jednego wiersza, a błąd w zautomatyzowanej regule może dotknąć wszystkich plików. Skala jest zarazem przewagą i ryzykiem.

### PIĄTE DNO
Największa zmiana może polegać nie na tym, że szybciej wykonamy znany eksperyment, lecz na tym, że będziemy mogli przeprowadzić eksperymenty, które wcześniej były zbyt pracochłonne. To różnica między oszczędnością czasu a rozszerzeniem przestrzeni możliwych pytań.

### PUENTA
Nie mierzmy inteligencji narzędzia liczbą wygenerowanych stron. Mierzmy ją jakością nowych, weryfikowalnych pytań i poprawnych rezultatów.

## SLAJD 26 | Pięć zespołów, pięć pytań
**16:05–16:40 | 35 minut**

### MÓWIĘ — otwarcie projektu
Teraz Państwo przejmują rolę projektantów badania. Każdy zespół dostanie jedno pytanie. Nie oczekuję kompletnej publikacji naukowej w pół godziny. Oczekuję małego, uczciwego eksperymentu, który ma źródło, metodę, wynik i ograniczenie.

Mamy pięć obszarów: AI w edukacji, biblioteki cyfrowe, naukometrię, odpowiedzialną AI i wyszukiwanie semantyczne. Proszę korzystać z przygotowanych wcześniej wyników audytu, czyszczenia i mapowania, zamiast budować wszystko od zera. Każdy zespół ma oddać mapę, kandydatów na emerging topics, dziesięć rekordów literaturowych oraz krótki raport. Jeżeli nie uda się czegoś ukończyć, proszę to oznaczyć jako brak, a nie udawać wynik.

### PYTANIA DLA ZESPOŁÓW — MÓWIĘ

**Zespół pierwszy, AI w edukacji:** Czy wraz z rosnącą obecnością generatywnej AI zmienia się struktura tematów związanych z ocenianiem, wynikami uczenia i zaangażowaniem studentów? Proszę odróżnić wzrost terminologii od dowodu skuteczności edukacyjnej.

**Zespół drugi, biblioteki cyfrowe:** Jakie pojęcia łączą biblioteki cyfrowe z otwartą nauką, metadanymi i wyszukiwaniem informacji? Proszę wskazać potencjalne terminy pomostowe oraz sprawdzić ich wrażliwość na próg.

**Zespół trzeci, naukometria:** Czy ranking najważniejszych pojęć jest stabilny przy zmianie miary z częstości na siłę lub pośrednictwo w grafie? Proszę porównać co najmniej dwa rankingi.

**Zespół czwarty, odpowiedzialna AI:** Czy udział terminów dotyczących prywatności, etyki, wyjaśnialności i biasu zmienia się między dwoma oknami czasowymi? Proszę nie utożsamiać większej liczby publikacji z większą odpowiedzialnością systemów.

**Zespół piąty, wyszukiwanie semantyczne:** Czy grupowanie tekstów na podstawie TF-IDF ujawnia wspólną strukturę tematów związanych z wyszukiwaniem, grafami wiedzy i bibliotekami? Proszę sprawdzić alternatywną liczbę klastrów i wskazać co najmniej jeden dokument graniczny.

### LAB — organizacja 35 minut
- 16:05–16:10: przydział pytań, ustalenie jednostki i metody.
- 16:10–16:25: wykorzystanie wcześniejszych wyników i dodatkowe obliczenie.
- 16:25–16:30: przygotowanie raportu i listy publikacji.
- 16:30–16:40: pięć prezentacji po dwie minuty (wynik, dowód, ograniczenie).

### MÓWIĘ — podczas pracy, po około 10 minutach
Proszę zatrzymać na moment analizę i sprawdzić, czy macie odpowiedź na trzy pytania. Co dokładnie mierzycie? Jaki jest mianownik? Co mogłoby zmienić Wasz wniosek? Jeśli nie potraficie na nie odpowiedzieć, to jest dobry moment, żeby poprawić metodę, zanim powstanie raport.

### MÓWIĘ — przed prezentacjami
Każdy zespół ma dwie minuty. Pierwsze zdanie: jakie pytanie postawiliście. Drugie: co wynika z obliczeń. Trzecie: czego nie możecie na tej podstawie stwierdzić. Pokażcie jeden wykres i jedną liczbę kontrolną. Na koniec powiedzcie, jakie kolejne badanie byłoby potrzebne.

### KARTA OCENY — dla prowadzącego (proponowana, nie ze slajdu)

| Obszar | 0–2 pkt |
|---|---|
| Źródło, zakres i licencja | |
| Poprawność obliczeń i kontrola | |
| Czytelność mapy i jawne parametry | |
| Interpretacja i ograniczenia | |
| Odtwarzalność oraz dokumentacja | |
| **Razem** | **/10** |

### PIĄTE DNO — po prezentacjach
Proszę zwrócić uwagę, że pięć zespołów mogło pracować na podobnych danych, a mimo to otrzymać pięć różnych narracji. To nie musi oznaczać sprzeczności. Pytania, jednostki i metody były inne. W nauce różne odpowiedzi mogą być uzasadnione, jeśli jasno powiemy, na jakie pytania odpowiadają.

### PUENTA
Badacz nie jest osobą, która zawsze znajduje efekt. Badacz jest osobą, która potrafi odróżnić efekt od własnego oczekiwania.

## SLAJD 27 | Repozytorium jako dziennik badań
**16:40–16:52 | 12 minut**

### MÓWIĘ
Chcę teraz, żebyśmy potraktowali repozytorium nie jako miejsce na pliki, lecz jako dziennik eksperymentu. Wyobraźcie sobie, że wracacie do tego projektu za sześć miesięcy. Macie mapę i kilka tabel. Czy potraficie powiedzieć, z którego eksportu powstały, jakiego progu użyliście i jaką wersję algorytmu uruchomiliście?

README powinien wyjaśnić cel oraz sposób uruchomienia analizy. Plik requirements.txt powinien zawierać używane biblioteki i ich wersje. Notebooki pokazują kolejność operacji. Katalog src może zawierać funkcje wielokrotnego użycia, a docs opis źródła, decyzji i ograniczeń. Dane prywatne oraz wyniki pozostawiamy lokalnie zgodnie z przyjętymi zasadami.

### POKAZUJĘ — przykładowa struktura

```text
science-mapping/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_audit.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_nlp_networks.ipynb
│   └── 05_trends.ipynb
├── src/
├── docs/
│   ├── methodology.md
│   └── data_provenance.md
├── data/
│   ├── synthetic/
│   └── private/        # lokalnie
└── outputs/            # lokalnie
```

```gitignore
data/private/
outputs/
.env
.ipynb_checkpoints/
```

### MÓWIĘ
Sam gitignore nie usuwa plików, które wcześniej trafiły do historii repozytorium. Przed udostępnieniem trzeba sprawdzić również zawartość notebooków, ich zapisane wyniki, metadane, klucze API i historię zmian. Nie publikujemy danych chronionych przez pomyłkę tylko dlatego, że kod jest publiczny.

### LAB
Proszę stworzyć minimalny README: co analizujemy, jak uruchomić kod, jakie są parametry, czego nie udostępniamy i jakie ograniczenia ma metoda. Następnie poproście osobę z innego zespołu, aby na podstawie tego opisu wskazała, czy potrafiłaby powtórzyć eksperyment.

[6 minut pracy. Nie wymagaj publicznej publikacji repozytorium.]

### PIĄTE DNO
Odtwarzalność jest formą pamięci instytucjonalnej. Pracownik może odejść, system może zostać zmieniony, a plik przestać się otwierać. Jeżeli zachowamy procedurę, parametry i źródła, część wiedzy przestaje zależeć od pamięci jednej osoby.

### PUENTA
Najcenniejszym produktem analizy nie musi być wykres. Może być możliwość ponownego zbudowania tego wykresu i sprawdzenia, co się stanie po zmianie założeń.

## SLAJD 28 | Nie kończymy na odpowiedzi.
**16:52–17:00 | 8 minut**

### MÓWIĘ — finał
Chciałbym wrócić do pierwszego pytania dzisiejszego dnia. Mieliśmy plik publikacji. Mieliśmy tytuły, autorów, abstrakty, cytowania i słowa kluczowe. Co z tym zrobiliśmy?

Najpierw zakwestionowaliśmy jakość danych. Potem zdefiniowaliśmy, czym jest rekord i czym jest termin. Zamieniliśmy tekst na liczby, liczby na macierze, macierze na grafy. Wprowadziliśmy czas, wybraliśmy kandydatów na nowe kierunki i wróciliśmy do dokumentów. Za każdym razem próbowaliśmy odpowiedzieć również na pytanie, czego nasza metoda nie potrafi zobaczyć.

Chciałbym, żeby Państwo zapamiętali jedną rzecz. Mapa nauki nie jest nauką. Jest modelem fragmentu nauki, zbudowanym przy pomocy określonej reprezentacji, na określonych danych, przy określonych założeniach. Może być bardzo wartościowa. Może też być myląca. Jej wartość poznawcza zależy między innymi od tego, czy potrafimy wyjaśnić sposób jej powstania i granice jej interpretacji.

Sztuczna inteligencja nie zwalnia nas z myślenia. Przeciwnie, obniża koszt wykonania wielu operacji i podnosi znaczenie decyzji o tym, które operacje warto wykonywać. Jeżeli możemy w krótkim czasie zbudować dziesięć różnych map, to kompetencją nie jest już samo narysowanie jednej z nich. Kompetencją staje się wiedza, kiedy każda z tych map ma sens.

### PYTAM — zamknięcie dnia
Co dzisiaj zmieniło się w Państwa rozumieniu analizy literatury? Proszę, żeby każdy powiedział jedno zdanie: co potrafi zrobić inaczej niż przed tym szkoleniem, albo jakie pytanie chciałby teraz zbadać.

[3–4 minuty na odpowiedzi. Jeżeli trzeba, poproś o zapisanie zdania na kartce.]

### PIĄTE DNO — zakończenie, wolniej
Jest pewien paradoks. Im więcej informacji potrafimy przetworzyć, tym wyraźniej widzimy, jak istotna jest umiejętność rozróżniania informacji od wiedzy, zależności od przyczynowości i odpowiedzi od dowodu.

Nie chodzi o to, żeby maszyna powiedziała nam, co mamy wiedzieć. Chodzi o to, żeby dzięki niej móc zobaczyć coś, czego wcześniej nie dostrzegaliśmy, a następnie mieć odwagę poddać to w wątpliwość.

### PUENTA — ostatnie zdania
W kolejnej części szkolenia wrócimy do porównania narzędzi i zaawansowanych map. Dzisiaj zbudowaliśmy fundament: pytanie, dane, kod, wynik i weryfikację.

Odpowiedź kończy rozmowę. Dobre pytanie rozpoczyna badanie.

Dziękuję Państwu.

---

# ANEKS A | Gdy na sali pojawia się trudne pytanie

**Czy GPT może wykonać za nas cały przegląd systematyczny?**

Może wspomagać poszczególne etapy, ale przegląd systematyczny wymaga protokołu, udokumentowanego wyszukiwania, kryteriów kwalifikacji, weryfikacji dokumentów i odpowiedniej oceny jakości. Nie utożsamiałbym raportu wygenerowanego z abstraktów z przeglądem systematycznym.

**Czy cytowania oznaczają jakość?**

Cytowania są śladem uwagi naukowej. Na ich liczbę wpływa wiek artykułu, dziedzina, rodzaj publikacji oraz zakres bazy. Praca może być cytowana także w celu krytyki. Liczba cytowań nie jest automatycznie miarą prawdziwości ani jakości.

**Czy możemy porównywać cytowania z dwóch baz?**

Możemy, jeśli jawnie określimy źródła, daty i zakresy indeksowania. Nie należy zakładać, że liczby z różnych baz są identyczną miarą obserwowaną w identycznym zbiorze dokumentów.

**Czy GPT może uzupełnić brakujące metadane?**

Może pomóc znaleźć i zweryfikować metadane w rzeczywistym źródle, jeżeli ma do niego dostęp. Nie może ich po prostu wygenerować i potraktować jako faktów. Każde uzupełnienie powinno mieć źródło i datę weryfikacji.

**Czy da się odkrywać luki badawcze za pomocą map?**

Da się wskazać kandydatów na luki. Brak połączenia może wynikać z ograniczeń zapytania, źródła, czasu, języka lub sposobu konstrukcji grafu. Dopiero dodatkowe wyszukiwanie i lektura pozwalają ocenić, czy luka rzeczywiście istnieje.

**Która metoda jest lepsza: TF-IDF czy embeddingi?**

To zależy od zadania i korpusu. TF-IDF daje przejrzystą reprezentację leksykalną, embeddingi mogą wychwytywać podobieństwa przy odmiennym słownictwie. Porównałbym je na ręcznie sprawdzonej próbce i ocenił stabilność wyników.

**Czy algorytm odkrywa temat, czy go wymyśla?**

Algorytm znajduje strukturę według matematycznej definicji podobieństwa lub powiązania. Badacz interpretuje tę strukturę jako temat. To nie jest dowolna fantazja, ale też nie jest bezpośredni dostęp do obiektywnego podziału nauki. Interpretację należy uzasadnić dokumentami.

**Czy AI halucynuje również w analizie danych?**

Model może błędnie opisać dane, napisać niepoprawny kod lub zadeklarować wykonanie operacji, której nie wykonał. Dlatego żądamy rzeczywistego wykonania, artefaktów i kontroli liczbowych. Nawet rzeczywiście wykonany kod wymaga weryfikacji.

# ANEKS B | Awaryjny zestaw danych na tablicę

Gdy uczestnicy nie mają dostępu do plików lub środowiska, użyj tych sześciu całkowicie fikcyjnych rekordów. Są przeznaczone do ręcznego liczenia, nie do odtworzenia wyników z prezentacji.

| ID | Rok | Autorzy | Keywords | Cytowania |
|---|---:|---|---|---:|
| D1 | 2022 | A; B | AI; privacy | 10 |
| D2 | 2023 | A; C | AI; education | 0 |
| D3 | 2023 | D | open science; metadata | brak |
| D4 | 2024 | B; C | AI; prompt engineering | 2 |
| D5 | 2025 | C; D | education; prompt engineering | 1 |
| D6 | 2025 | D; E | open science; metadata | brak |

**MÓWIĘ:** Mamy sześć rekordów i cztery znane liczby cytowań. Suma wynosi trzynaście, średnia trzy i jedna czwarta, mediana półtora. Termin prompt engineering w starszym oknie występuje w zero na trzy dokumenty, a w nowszym w dwóch na trzy. Zmiana wynosi około 66,67 punktu procentowego. Proszę zbudować graf pojęć, graf autorów i wskazać, dlaczego te wartości nie są dowodem na realny trend naukowy.

**Kontrola dla prowadzącego:** AI występuje w 3 dokumentach; education, prompt engineering, open science i metadata w 2; privacy w 1. Krawędź open science–metadata ma wagę 2, pozostałe cztery zaobserwowane pary po 1. Sieć współautorstwa ma krawędzie A–B, A–C, B–C, C–D i D–E o wadze 1. Przy tak małym zbiorze regresja i ocena klastrów nie mają wartości jako wiarygodna analiza trendów.

# ANEKS C | Źródła ciekawostek i podstawa scenariusza

**Źródło główne:** dostarczona prezentacja PowerPoint, slajdy 1–28 wraz z notatkami prelegenta. Dane 951/937, wykresy, okna czasowe i wyniki regresji pochodzą z niej; nie są wynikami nowego wykonania kodu na pliku CSV. Rozkład minut dla pojedynczych slajdów, przykłady, ćwiczenia, karta oceny, pogłębienia metodologiczne i metafory zostały dodane na potrzeby prowadzącego.

Ciekawostki historyczne zweryfikowane w źródłach:

1. Garfield, E. (1955). *Citation Indexes for Science: A New Dimension in Documentation through Association of Ideas*. Science, 122(3159), 108–111. https://doi.org/10.1126/science.122.3159.108
2. Anscombe, F. J. (1973). *Graphs in Statistical Analysis*. The American Statistician, 27(1), 17–21. Opis zestawu: https://search.r-project.org/R/refmans/datasets/html/anscombe.html
3. Callon, M., Courtial, J.-P., Turner, W. A., & Bauin, S. (1983). *From translations to problematic networks: An introduction to co-word analysis*. Social Science Information. https://doi.org/10.1177/053901883022002003
4. Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). *Fast unfolding of communities in large networks*. Journal of Statistical Mechanics: Theory and Experiment, P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008

---
**Koniec scenariusza.**
