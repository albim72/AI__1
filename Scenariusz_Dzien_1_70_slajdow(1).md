# MAPOWANIE NAUKI — Dzień 1 | scenariusz prowadzącego
8 grudnia 2026 • Biblioteka UŁ, sala 23 • dr Marcin Albiniak

## Organizacja
Oferta Comarch z 02.12.2026: 2+3+2 h dydaktyczne plus 15 i 45 min przerw. Mail organizacyjny 04.12 podaje 9:00–16:00; wyjaśnij różnicę. Plan zakłada 9:00–17:00, PRE w bloku pierwszym. Jeśli organizator wymaga zakończenia o 16:00, ustal formalnie harmonogram i nie uznawaj 360 minut za 420. Lista obecności; PRE przed częścią merytoryczną: https://e-profesor.comarch.pl/zadania/course/view.php?id=387 (gość). POST po całym kursie.

## Przygotowanie techniczne
1. Otwórz https://inter.lib.uni.lodz.pl/alt_zasoby/; wybierz Scopus i WoS z właściwej kolumny. Potwierdź aktywację czasowego konta; nie zakładaj dostępu do API. Poproś o legalne przykładowe eksporty, gdy dostęp nie działa.
2. Sprawdź VOSviewer desktop https://www.vosviewer.com/download oraz ChatGPT z analizą danych. W razie ograniczeń instalacji użyj notebooka lub grafiki. Nie używaj cudzych danych logowania.
3. Rozpakuj paczkę. Do AI używaj syntetycznego CSV lub danych, których licencja dopuszcza transfer. Nie wgrywaj eksportów subskrypcyjnych bez zgody.
4. Zapisuj każdy eksport do osobnego folderu raw; osobno cleaned i results. Przygotuj 5 par. Uczestnik A operuje, B prowadzi dziennik; zamiana ról w połowie.

## Rozkład minutowy
| Czas | Cel | Działanie |
|---|---|---|
| 9:00–9:20 | Start | Bio, agenda, cele, PRE |
| 9:20–9:50 | Wstęp do AI | Modele, ChatGPT, narzędzia, LAB 00 |
| 9:50–10:40 | Fundamenty mapowania | Pojęcia, graf, pięć typów map i interpretacja |
| 10:40–11:00 | LAB 01 | Graf na kartce |
| 11:00–11:15 | Przerwa | |
| 11:15–11:45 | Bazy | Dostęp, źródła, strategia |
| 11:45–12:30 | LAB 02 | Scopus, eksport |
| 12:30–13:15 | LAB 03 | WoS, eksport, porównanie |
| 13:15–13:45 | API | OpenAlex i Crossref |
| 13:45–14:15 | LAB 04 | Audyt w ChatGPT |
| 14:15–15:00 | Przerwa | |
| 15:00–15:25 | VOSviewer | Import i mapa |
| 15:25–16:00 | LAB 05 | Progi i stabilność |
| 16:00–16:30 | AI | Interpretacja i weryfikacja |
| 16:30–16:50 | LAB 06 | Mini-projekt w parach |
| 16:50–17:00 | Podsumowanie | Zachowanie plików na jutro |

## Instrukcja krok po kroku do demonstracji
**Scopus:** Advanced Search → TITLE-ABS-KEY(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*")) → filtr lat 2020–2026, Article/Review → zapisz liczbę i datę → zbadaj 10 rekordów → zaznacz 100–300 wyników (np. pierwsze po wybranym i zapisanym sortowaniu) → Export CSV → zaznacz wszystkie potrzebne pola, w tym references jeśli dostępne → zapisz surowy plik. Jeśli limit jest mniejszy, użyj partii. Nie zmieniaj pliku źródłowego.

**Web of Science:** Core Collection → Advanced Search → TS=(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*")) → zapisz wybrane indeksy → analogiczne filtry i próbka → Export Plain Text → Full Record and Cited References → sprawdź pola AU, TI, DI, PY, DE, CR. Porównaj 5 DOI ze Scopus. Zakresy TS i TITLE-ABS-KEY różnią się; nie nazywaj wyszukiwań idealnie identycznymi.

**OpenAlex:** https://openalex.org/ → Works → wpisz generative AI higher education → wybierz lata; API: https://api.openalex.org/works?search=generative%20AI%20higher%20education&per_page=5 ; jeśli wymagany klucz, postępuj wg https://help.openalex.org/api/authentication/ . Pokaż JSON i pola id, doi, display_name, publication_year, cited_by_count, referenced_works. Nie ujawniaj klucza. Crossref: https://api.crossref.org/works?query=generative%20AI&rows=5 .

**VOSviewer:** Create → Create a map based on bibliographic data → Read data from bibliographic database files → wybierz format odpowiadający surowemu plikowi → Co-occurrence → Author keywords → Full counting → minimum occurrences 3 lub 5 → sprawdź listę → Finish. Zapisz mapę i zrzut. Powtórz z innym progiem. Dla map citation, bibliographic coupling, co-citation potrzebne są listy referencji; jeśli brak, wybierz co-occurrence. Nazwy przycisków mogą się różnić z wersją. W razie problemu z eksportem użyj notebooka; otwórz parę plików vos_map_5.txt i vos_network_5.txt przez Open → VOSviewer map and network files. Możesz także użyć https://app.vosviewer.com/ i opcji Open. Format zgodny z dokumentacją; aplikacji nie testowano lokalnie. To gotowa sieć, a nie eksport Scopus.

**AI:** załaduj korpus_syntetyczny.csv do ChatGPT; prompt: „Wykonaj audyt w Pythonie, wyświetl rozmiar tabeli, braki i kandydatów na duplikaty po normalizacji tytułów. Nie uzupełniaj brakujących DOI ani cytowań. Zaproponuj słownik afiliacji; pokaż rekordy do zatwierdzenia. Wygeneruj raport przed/po”. Następnie poproś o tabelę węzłów i krawędzi, graf oraz 3 obserwacje z dowodem liczbowym, 2 hipotezy i ograniczenia. Porównaj z notebookiem.

## Kryteria i klucze
LAB 01: XY/XZ/YZ współcytowanie po 1; AB/AC/BC sprzężenie po 1. LAB 02/03: pełne zapytanie, data, filtry, liczba wyników, format i próbka; brak jednego poprawnego N. LAB 04: 124 wiersze, 4 kopie; 120 po deduplikacji tytułów; 124 brakujące DOI; po jednym braku year, affiliation, keywords, cited_by oraz references (pierwszy rekord nie ma referencji w korpusie). LAB 05: zapis progów, jednostek, liczby węzłów, interpretacja znikających elementów; notebook liczy próg wag krawędzi, VOSviewer próg wystąpień terminów (to różne parametry). LAB 06: ocena 0–2 za pytanie, odtwarzalność, mapę, interpretację i ograniczenia; maks. 10.


## Procedura awaryjna: VOSviewer bez Scopus i WoS
1. Rozpakuj ZIP. Uruchom VOSviewer lub https://app.vosviewer.com/.
2. Wybierz Open → VOSviewer map and network files; wskaż `vos_map_5.txt` i `vos_network_5.txt`.
3. Przejdź do Network, Overlay (Avg. pub. year) i Density; zmień zestaw na pary z końcówką 2 i 10. To zmienia próg wagi krawędzi, nie próg częstości słowa.
4. Gdy aplikacja nie działa, otwórz `mapa.png` albo uruchom `01_mapowanie_nauki.ipynb` w Colab. W Colab wgraj CSV do panelu plików; uruchom komórki od góry, ostatnia komórka Crossref opcjonalna.
5. Do AI używaj tylko syntetycznych danych lub danych dopuszczonych licencją.

**Klucz wyników offline:**

| Próg krawędzi | Węzły | Krawędzie | Klastry |
|---:|---:|---:|---:|
| 2 | 17 | 56 | 3 |
| 5 | 17 | 56 | 3 |
| 10 | 17 | 47 | 3 |



**Dodatkowy blok AI:** około 30 minut w ramach pierwszych 120 minut (skrócić wykład teoretyczny, nie przerwy ani ćwiczenia). Bio przyjęto na podstawie dotychczasowych informacji zawodowych; zweryfikuj przed wyświetleniem.

## Scenariusz mówiony: wszystkie 70 slajdów

### 01. MAPOWANIE NAUKI
**Blok czasowy:** 09:00–09:20

**Powiedz:** „Witam Państwa. Przez cztery dni będziemy przechodzić od wyszukiwania literatury do odkrywania struktury nauki. Dziś każdy z nas zbuduje pierwszą mapę. Nie oceniamy ludzi na podstawie pojedynczych wskaźników; uczymy się zadawać dobre pytania i sprawdzać odpowiedzi.”

**Pokaż i wykonaj:**

Od informacji bibliograficznej do kartografii wiedzy

Powitaj grupę. Wyjaśnij: to warsztat metodologiczny, nie ranking ludzi.

- Biblioteka Uniwersytetu Łódzkiego • 8 grudnia 2026
- Dzień 1 / 4 • dr Marcin Albiniak
- Potęga dydaktyki • Comarch

### 02. Dr Marcin Albiniak
**Blok czasowy:** 09:00–09:20

Powiedz: Z wykształcenia jestem fizykiem, a naukowo zajmuję się AI. Łączę matematykę, informatykę i praktykę projektowania systemów. Państwo wnoszą doświadczenie bibliotekarskie, ja warsztat obliczeniowy. Będziemy wspólnie łączyć oba podejścia. Nie czytaj każdego punktu. (2 min)

### 03. Agenda: cztery dni, 28 godzin
**Blok czasowy:** 09:00–09:20

Powiedz: Dwa pierwsze dni stacjonarnie, kolejne dwa zdalnie. Każdy dzień ma trzy bloki 2+3+2 godziny. Dziś fundamenty, jutro przetwarzanie i NLP, w czwartek narzędzia i wizualizacja, w piątek bezpieczeństwo i projekt. (2 min)

### 04. Dzisiejsza agenda
**Blok czasowy:** 09:00–09:20

Powiedz: dzisiaj od podstaw AI przejdziemy przez pięć map i źródła, następnie zrobimy własną mapę. PRE przed nauczaniem. Przerwy 11:00–11:15 i 14:15–15:00. Plan do 17:00 wynika z oferty; potwierdzić z organizatorem, bo mail podaje 16:00. (1 min)

### 05. Co Państwo będą umieli?
**Blok czasowy:** 09:00–09:20

Powiedz: Po kursie uczestnik nie tylko obsługuje program, lecz umie dobrać metodę do pytania, odtworzyć wynik i wytłumaczyć ograniczenia. Zapytaj o doświadczenie z AI przez podniesienie ręki. (1 min)

### 06. PRE-TEST
**Blok czasowy:** 09:00–09:20

**Powiedz:** „Zaczynamy od testu wejściowego. Nie korzystamy teraz z pomocy AI; chcemy poznać punkt startu. Po teście wrócimy do wspólnej pracy.”

**Pokaż i wykonaj:**

Pomiar początkowy, nie egzamin

9:00–9:20; obecność, test, oczekiwania; POST dopiero po całym szkoleniu.

- Otwórz e-profesor.comarch.pl/zadania/course/view.php?id=387
- Zaloguj się jako gość zgodnie z instrukcją
- Nie omawiaj klucza przed testem

### 07. Czym jest sztuczna inteligencja?
**Blok czasowy:** 09:20–09:50

Powiedz: AI jest pojęciem szerszym niż GPT. Uczenie maszynowe to jedna z rodzin AI, a generatywne modele mogą tworzyć nowe treści. Zapytaj: które narzędzia już spotkali Państwo w bibliotece? (2 min)

### 08. AI, ML, DL i modele językowe
**Blok czasowy:** 09:20–09:50

Powiedz: zagnieżdżenie jest uproszczone dla współczesnych neuronowych LLM. AI obejmuje też metody symboliczne. Deep learning używa wielowarstwowych sieci; LLM to duże modele językowe, często transformerowe. (2 min)

### 09. Jak powstaje model językowy?
**Blok czasowy:** 09:20–09:50

Powiedz: model nie przechowuje uporządkowanej bazy wszystkich zdań. Uczy się wzorców i generuje odpowiedzi. Rozróżnij trening od inferencji. (2 min)

### 10. Token, kontekst i następny krok
**Blok czasowy:** 09:20–09:50

Powiedz: token to fragment tekstu, nie zawsze słowo. Model dostaje kontekst i wyznacza rozkład prawdopodobieństwa następnego tokenu; wielokrotnie powtarza proces. Liczby na slajdzie są wyłącznie ilustracją. Nie są wynikiem pomiaru modelu. (3 min)

### 11. Które modele i narzędzia?
**Blok czasowy:** 09:20–09:50

Powiedz: nie robimy rankingu wersji modeli. Porównujemy zadania, dostęp do źródeł, pracę z plikami, ograniczenia i zasady ochrony danych. ChatGPT jest aplikacją, GPT rodziną modeli. (2 min)

### 12. Pierwsze 3 minuty w ChatGPT
**Blok czasowy:** 09:20–09:50

Pokaż na żywo chatgpt.com, wpisz polecenie i wyślij. Uczestnicy wykonują to samo. Zwróć uwagę, że odpowiedź różni się między sesjami. Nie zakładaj, że wszyscy mają konto płatne; w razie braku dostępu jedna osoba demonstruje. (4 min)

### 13. Anatomia dobrego polecenia
**Blok czasowy:** 09:20–09:50

Powiedz: najpierw cel, potem kontekst i dane, na końcu format oraz kryteria. Poproś o porównanie prostego polecenia z precyzyjnym. Nie traktuj roli eksperta jako gwarancji prawdy. (3 min)

### 14. GPT może korzystać z narzędzi
**Blok czasowy:** 09:20–09:50

Powiedz: samo wygenerowanie kodu nie oznacza, że kod został wykonany. Pokaż plus przy polu rozmowy; załącz tylko korpus syntetyczny. Polecenie: wykonaj Python, podaj liczbę rekordów, braki i wykres lat, pokaż kod. Funkcje zależą od konta. (3 min)

### 15. Gdzie GPT może się pomylić?
**Blok czasowy:** 09:20–09:50

Powiedz: model może brzmieć pewnie, nawet gdy się myli. Pokaż różnicę między twierdzeniem popartym konkretnym rekordem i hipotezą. Poproś o sprawdzenie jednego odsyłacza. (2 min)

### 16. Bezpieczna praca z AI w bibliotece
**Blok czasowy:** 09:20–09:50

Powiedz: subskrypcja nie oznacza automatycznie prawa do transferu do zewnętrznego modelu. W razie wątpliwości użyj lokalnego VOSviewer lub syntetycznego zbioru. (2 min)

### 17. LAB 00 / Od pytania do strategii
**Blok czasowy:** 09:20–09:50

Instrukcja: 1. Uczestnik A wpisuje pytanie. 2. B kontroluje odpowiedź. 3. Poproś GPT o trzy warianty zapytania Scopus, wyjaśnienie AND/OR oraz kryteria włączenia. 4. Nie proś o wymyślone cytowania. 5. Zapisz zapytanie i jedną rzecz do sprawdzenia. Rozwiązanie przykładowe: TITLE-ABS-KEY(("generative AI" OR ChatGPT) AND "higher education"). (5 min)

### 18. KARTOGRAFIA WIEDZY (plansza wizualna)
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Nauka jest siecią, nie katalogiem.”

**Pokaż i wykonaj:** Zapytaj: które elementy tej ilustracji mogą odpowiadać publikacjom, a które relacjom? To metafora, nie prawdziwy wynik bibliometryczny.

### 19. Nauka ma topografię
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Proszę spojrzeć na sieć. Co można odczytać bez legendy? Czy wielki węzeł oznacza najważniejszą pracę? Nie wiemy, dopóki nie ustalimy jednostki i miary. Właśnie od tego zaczyna się mapowanie.”

**Pokaż i wykonaj:**

Publikacje to punkty. Relacje tworzą krajobraz.

Pokaż mapę przykładową, zapytaj co można odczytać bez legendy.

- Kto z kim pracuje?
- Jakie idee pojawiają się razem?
- Jakie prace tworzą wspólny fundament?

### 20. Trzy akty dzisiejszego dnia
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Dziś mamy trzy etapy: najpierw język relacji, następnie pozyskanie i przygotowanie danych, wreszcie mapa i jej interpretacja. Zapisujemy ustawienia, aby móc odtworzyć wynik.”

**Pokaż i wykonaj:**

420 minut pracy dydaktycznej

Przerwy 15 i 45 min dodatkowo. Potwierdź godziny z organizatorem.

- 120 min • podstawy i typy map
- 180 min • źródła, eksport i czyszczenie
- 120 min • VOSviewer i interpretacja AI

### 21. Co naprawdę mapujemy?
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Jeśli doktorant zapyta o najważniejszych autorów w danej dziedzinie, nie wystarczy wskazać najczęściej cytowanych. Najpierw doprecyzujmy: chodzi o współpracę, wpływ, czy tematykę?”

**Pokaż i wykonaj:**

Nie istnieje jedna mapa nauki.

Poproś uczestników o przykład pytania od doktoranta.

- Jednostka: publikacja, autor, instytucja, termin
- Relacja: cytuje, współtworzy, współwystępuje
- Granica: baza, zapytanie, okres, typ dokumentu

### 22. Bibliometria ≠ naukometria
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Bibliometria dotyczy dokumentów i ich mierzalnych cech, naukometria szerzej bada działalność naukową. Science mapping pozwala przejść od zliczeń do relacji. To nie jest automatyczny ranking wartości nauki.”

**Pokaż i wykonaj:**

Miara zależy od pytania badawczego.

Zwróć uwagę, że duża liczba cytowań nie jest automatycznie jakością.

- Bibliometria: ilościowa analiza dokumentów i ich relacji
- Naukometria: ilościowa analiza nauki jako systemu
- Science mapping: struktura i dynamika relacji

### 23. Anatomia grafu
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Narysujmy trzy punkty i dwie krawędzie. Jeżeli A cytuje B, kierunek ma znaczenie. Gdy A i B współtworzą artykuł, relacja jest symetryczna. Waga odpowiada zdefiniowanej liczbie zdarzeń.”

**Pokaż i wykonaj:**

G = (V, E), gdzie V to węzły, a E to krawędzie.

Na tablicy narysuj trzy węzły. Wprowadź graf skierowany i nieskierowany.

- Węzeł: autor, praca lub termin
- Krawędź: zdefiniowany typ relacji
- Waga: liczba albo siła relacji

### 24. Pięć podstawowych map
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Te pięć map jest odpowiedzią na pięć różnych pytań. Za moment rozłożymy każdą na czynniki pierwsze. Najważniejsze jest ustalenie, co oznacza węzeł i co oznacza krawędź.”

**Pokaż i wykonaj:**

Jedno pytanie, jeden właściwy rodzaj relacji.

Każdy typ rozwiniesz osobno.

- Cytowania i współcytowania
- Sprzężenie bibliograficzne
- Współautorstwo i współwystępowanie

### 25. PIĘĆ PERSPEKTYW (plansza wizualna)
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Pięć rodzajów relacji bibliometrycznych”

**Pokaż i wykonaj:** Porównaj pięć paneli. Dla współcytowania i sprzężenia użyj następnych dokładnych diagramów ze strzałkami. Wyróżniona relacja jest nieskierowana; ilustracja ma charakter schematyczny.

### 26. 01 / Cytowania
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Jeżeli A cytuje B, rysuję A → B. Cytowanie nie musi oznaczać aprobaty. Liczba cytowań przychodzących nie informuje, jakie źródła A cytuje.”

**Pokaż i wykonaj:**

A cytuje B: kierunek ma znaczenie.

Wskaż, że cytowanie może być krytyczne; nie oznacza aprobaty.

- Węzły = publikacje
- Krawędź A → B = A cytuje B
- Pytanie: jaki jest przepływ odniesień?

### 27. 02 / Współcytowania
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Gdy A cytuje X i Y, między X i Y powstaje współcytowanie. Każda kolejna praca cytująca oba źródła podnosi wagę. Możemy w ten sposób badać wspólne zaplecze intelektualne.”

**Pokaż i wykonaj:**

Dwie prace są wspólnie cytowane przez trzecią.

Związek zależy od późniejszych publikacji i może narastać.

- A cytuje X oraz Y
- X–Y: jedna jednostka współcytowania
- Pytanie: jakie prace stanowią wspólne zaplecze?

### 28. 03 / Sprzężenie bibliograficzne
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Teraz odwracamy perspektywę. A i B mają X w swojej bibliografii. Łączymy A i B. Im więcej wspólnych referencji, tym większa waga sprzężenia.”

**Pokaż i wykonaj:**

Dwie prace odwołują się do wspólnego źródła.

Porównaj z odwróconą logiką współcytowania.

- A i B cytują X
- A–B: jedna jednostka sprzężenia
- Pytanie: które prace korzystają ze wspólnej literatury?

### 29. 04 / Współautorstwo
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Jeśli pięć osób tworzy jedną publikację, w pełnym liczeniu powstaje dziesięć par współautorów. Ułamkowe liczenie zmniejsza dominację wielkich zespołów. To wybór metodologiczny, nie detal graficzny.”

**Pokaż i wykonaj:**

Wspólny artykuł tworzy relację autorów.

Pełne liczenie i ułamkowe: publikacja wieloautorska ma inny wpływ.

- Węzły = autorzy, instytucje, kraje
- Waga = liczba wspólnych publikacji
- Pytanie: gdzie są mosty współpracy?

### 30. 05 / Współwystępowanie
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „W każdym rekordzie wyznaczamy pary unikalnych słów kluczowych. Jeśli AI i assessment występują w trzech rekordach, waga tej relacji to trzy. Współwystępowanie nie oznacza synonimii.”

**Pokaż i wykonaj:**

Terminy spotykają się w tym samym rekordzie.

Nie myl współwystępowania z tożsamością semantyczną.

- Węzły = słowa kluczowe lub terminy
- Waga = liczba wspólnych rekordów
- Pytanie: jakie tematy układają się w klastry?

### 31. Metryki sieci
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Degree liczy sąsiadów, strength sumuje wagi, a betweenness opisuje pośrednictwo w ścieżkach. Dla wag oznaczających siłę przed obliczeniem ścieżek trzeba zdefiniować odległość. Most nie musi być największym węzłem.”

**Pokaż i wykonaj:**

Wielkość węzła i siła powiązania to różne rzeczy.

Na przykładzie trzech klastrów wskaż węzeł łączący obszary.

- Degree: liczba sąsiadów
- Strength: suma wag krawędzi
- Betweenness: pośrednictwo w ścieżkach

### 32. Jak czytać mapę?
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Rozmiar zależy od wybranej wagi. Kolor w widoku network oznacza klaster, w overlay może oznaczać rok. Odległość jest przybliżonym odwzorowaniem relacji; osie nie mają zwykle jednostek.”

**Pokaż i wykonaj:**

Kolor, rozmiar i odległość wymagają legendy.

Wyjaśnij że osie układu sieci zwykle nie mają jednostek.

- Rozmiar: wybrana miara węzła
- Kolor: klaster albo wartość overlay
- Odległość: przybliżona relacja w układzie

### 33. Pułapka: duży ≠ ważny
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Powiedz:** „Nowe prace miały mniej czasu na cytowania. Bazy nie indeksują wszystkiego identycznie. Mały węzeł nie oznacza mało wartościowego badania; może wynikać z filtra lub pokrycia bazy.”

**Pokaż i wykonaj:**

Metryka to ślad aktywności, nie wyrok.

Pytanie: czy izolowany temat jest nieistotny, czy źle wyszukany?

- Cytowania zależą od wieku i dyscypliny
- Bazy mają różne pokrycie języków i źródeł
- Progi i normalizacja zmieniają obraz

### 34. LAB 01 / Graf na kartce
**Blok czasowy:** 10:40–11:00

**Powiedz:** „Rozdaję Państwu pierwszy przykład. Najpierw rysujemy strzałki, następnie tworzymy dwie odrębne sieci. Po dziesięciu minutach porównamy wyniki.”

**Pokaż i wykonaj:**

20 min • pięć par

Klucz: współcytowania XY, XZ, YZ po 1; sprzężenia AB, AC, BC po 1.

- A cytuje X,Y; B cytuje X,Z; C cytuje Y,Z
- Wyznacz współcytowania i sprzężenia bibliograficzne
- Zapisz listę krawędzi oraz ich wagi

### 35. Od pytania do mapy
**Blok czasowy:** 10:40–11:00

**Powiedz:** „Zanim wejdziemy do bazy, ustalamy pytanie, kryteria i źródło. Graf powstaje później. Po przerwie przećwiczymy cały łańcuch na danych.”

**Pokaż i wykonaj:**

Mapa zaczyna się przed eksportem.

Zakończ blok 1; 11:00–11:15 przerwa.

- Pytanie → strategia wyszukiwania
- Korpus → czyszczenie → graf
- Wizualizacja → interpretacja → walidacja

### 36. 02 / ŹRÓDŁA DANYCH
**Blok czasowy:** 11:15–11:45

**Powiedz:** „Przechodzimy od teorii do danych. Baza naukowa to wybór z rzeczywistości, a nie jej kompletna kopia. Za chwilę zobaczymy, jak ten wybór wpływa na wyniki.”

**Pokaż i wykonaj:**

Metadane nie są neutralnym obrazem rzeczywistości.

11:15–14:15.

- Scopus i Web of Science
- OpenAlex, Crossref, PubMed
- Zasady jakości i legalnego użycia

### 37. EKOSYSTEM DANYCH NAUKOWYCH (plansza wizualna)
**Blok czasowy:** 11:15–11:45 (bez wydłużania bloku)

**Powiedz:** „Od źródeł do analiz”

**Pokaż i wykonaj:** Wskaż po lewej publikacje, autorów, instytucje i identyfikatory. Po prawej rozkłady oraz grafy. Zapytaj, co tracimy, jeżeli zabraknie cytowanych źródeł.

### 38. Mapa ekosystemu danych
**Blok czasowy:** 11:15–11:45

**Powiedz:** „Scopus i WoS są indeksami bibliograficznymi. Crossref pomaga identyfikować publikacje, ORCID osoby, ROR instytucje. Repozytorium i indeks to różne role.”

**Pokaż i wykonaj:**

Indeksy, rejestry identyfikatorów i repozytoria.

Podkreśl, że Crossref i OpenAlex nie są równoważne Scopus.

- Indeksy: Scopus, WoS, OpenAlex, PubMed
- Identyfikatory: Crossref / DOI, ORCID, ROR
- Repozytoria: arXiv, Zenodo, Europe PMC

### 39. Dostęp przez UŁ
**Blok czasowy:** 11:15–11:45

**Powiedz:** „Najpierw weryfikujemy uprawnienia. Konto trenera ma być czasowe. Jeśli nie działa, nie obchodzimy zabezpieczeń: korzystamy z zatwierdzonego eksportu lub otwartego korpusu.”

**Pokaż i wykonaj:**

Najpierw sprawdź uprawnienia biblioteczne.

Mail 7.12: czasowe uprawnienia po aktywacji; nie potwierdzono indywidualnego logowania.

- inter.lib.uni.lodz.pl/alt_zasoby/
- W sieci UŁ wybierz dostęp z sieci; poza nią ścieżkę zdalną
- Jeśli konto nie działa: poproś o eksport, nie o cudze hasło

### 40. Jeden temat, dwie bazy
**Blok czasowy:** 11:15–11:45

**Powiedz:** „Przyjmijmy temat generatywnej AI w szkolnictwie wyższym i bibliotekach. Ograniczamy zakres lat i typ publikacji. Zapisujemy także sposób sortowania i wybór próby.”

**Pokaż i wykonaj:**

Generatywna AI w szkolnictwie wyższym i bibliotekach.

Dyskusja: wpływ sortowania, zakresu i niepełnego 2026.

- Zakres: 2020–2026, artykuły i przeglądy
- Zachowaj datę, filtr, typ bazy i pełne zapytanie
- Pobierz próbkę 100–300 rekordów według jawnej reguły

### 41. Scopus / wyszukiwanie
**Blok czasowy:** 11:45–12:30

**Powiedz:** „Otwieram Advanced Search. Wklejam zapytanie ze slajdu. Operator OR rozszerza słownik, AND łączy dwa obszary. Następnie zawężam lata i typ dokumentu.”

**Pokaż i wykonaj:**

Advanced document search

11:45–12:30. Jeśli parser nie obsłuży zapytania, podziel na frazy i połącz w UI.

- TITLE-ABS-KEY(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*"))
- Filtr lat 2020–2026 i typ Article / Review
- Zapisz liczbę wyników oraz kryteria

### 42. Scopus / analiza wyników
**Blok czasowy:** 11:45–12:30

**Powiedz:** „Zobaczmy rozkłady wyników po latach i źródłach. Otwórzmy dziesięć tytułów: ile naprawdę dotyczy naszego pytania? Duża liczba wyników nie gwarantuje trafności.”

**Pokaż i wykonaj:**

Zanim pobierzesz, spójrz na rozkład.

Nie porównuj cytowań bez uwzględnienia wieku rekordów.

- Analyze search results: lata i źródła
- Sprawdź autorów, afiliacje i dziedziny
- Przejrzyj 10 rekordów i oceń trafność

### 43. Scopus / eksport
**Blok czasowy:** 11:45–12:30

**Powiedz:** „Wybieram próbę, następnie Export CSV i zaznaczam potrzebne kategorie metadanych. Sprawdzam, czy są referencje. Zapisuję surowy plik oddzielnie i nie nadpisuję go.”

**Pokaż i wykonaj:**

Zachowaj surowy plik przed modyfikacją.

Dla map cytowań, sprzężeń i współcytowań potrzebne są referencje.

- Zaznacz próbkę → Export → CSV
- Zaznacz metadane, abstrakty, keywords, afiliacje i references jeśli dostępne
- Zapisz scopus_raw.csv; odnotuj ograniczenia eksportu

### 44. LAB 02 / Scopus
**Blok czasowy:** 11:45–12:30

**Powiedz:** „Teraz w parach powtórzcie wyszukiwanie i usuńcie z zapytania alternatywę ChatGPT. Zapiszcie różnicę w liczbie oraz oceńcie trafność. Nie zakładamy z góry wartości liczbowej.”

**Pokaż i wykonaj:**

45 min wraz z pokazem

W parach jedna osoba operuje, druga dokumentuje.

- Wykonaj zapytanie i porównaj wariant bez ChatGPT
- Zapisz liczbę wyników i 10 ocen trafności
- Wyeksportuj próbkę, sprawdź dostępność references

### 45. Web of Science / wyszukiwanie
**Blok czasowy:** 12:30–13:15

**Powiedz:** „W WoS wybieram Core Collection i wyszukiwanie zaawansowane. TS obejmuje między innymi Keywords Plus, więc nie jest identyczne z TITLE-ABS-KEY. Zapisujemy indeksy i filtry.”

**Pokaż i wykonaj:**

Core Collection • Advanced Search

TS obejmuje m.in. Keywords Plus; nie jest identyczne z TITLE-ABS-KEY.

- TS=(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*"))
- Filtr 2020–2026, Article / Review
- Zapisz wybrane indeksy i liczbę wyników

### 46. Web of Science / eksport
**Blok czasowy:** 12:30–13:15

**Powiedz:** „Eksportuję pełny rekord i cytowane źródła jako Plain Text. Otwieram plik w edytorze: AU to autorzy, TI tytuł, PY rok, DI DOI, DE słowa kluczowe, CR referencje.”

**Pokaż i wykonaj:**

Pełny rekord oraz cytowane źródła.

12:30–13:15. Pokaż pola AU, TI, PY, DI, DE, CR w pliku tekstowym.

- Export → Plain Text File
- Record Content: Full Record and Cited References
- Zapisz wos_raw.txt; przy limitach użyj partii bez nakładania

### 47. LAB 03 / porównanie baz
**Blok czasowy:** 12:30–13:15

**Powiedz:** „Porównajmy pięć DOI. Jeśli DOI nie występuje w drugiej bazie, sprawdźmy także tytuł. Różne liczby nie dowodzą, że jedna baza jest błędna.”

**Pokaż i wykonaj:**

Dwie bazy, dwa obrazy tego samego tematu.

Nie sumuj wyników bez deduplikacji; brak w bazie nie oznacza braku publikacji.

- Porównaj liczebność, lata i 10 tytułów
- Sprawdź 5 DOI w obu bazach
- Zapisz co różni zakres i sposób indeksowania

### 48. OpenAlex / otwarty graf nauki
**Blok czasowy:** 13:15–13:45

**Powiedz:** „OpenAlex to otwarty graf nauki. Otwieram wyszukiwarkę, potem małe zapytanie API. JSON pozwala pobierać metadane do Pythona. Klucz, jeśli potrzebny, pochodzi z własnego konta i nie pokazujemy go na ekranie.”

**Pokaż i wykonaj:**

Przejście od interfejsu do API.

13:15–13:45. Podstawowe zapytania mogą działać bez klucza; konto/klucz zależy od limitów.

- openalex.org • wyszukiwarka publiczna
- api.openalex.org/works • search, filter, per_page
- Klucz i limity zgodnie z help.openalex.org/api/authentication/

### 49. Crossref / DOI jako kotwica
**Blok czasowy:** 13:15–13:45

**Powiedz:** „W Crossref pokazuję pole DOI i metadane wydawcy. Jeśli lista reference jest pusta lub nieobecna, nie możemy uznać, że publikacja nie cytuje niczego.”

**Pokaż i wykonaj:**

Metadane rejestrowane przez wydawców.

Otwórz URL w przeglądarce; JSON nie jest plikiem CSV do bezpośredniego importu Scopus.

- api.crossref.org/works?query=generative%20AI&rows=5
- Pola: DOI, title, author, issued, reference
- Brak references nie oznacza braku bibliografii w publikacji

### 50. Inne źródła otwarte
**Blok czasowy:** 13:15–13:45

**Powiedz:** „PubMed i Europe PMC są użyteczne przy biomedycynie, arXiv przy preprintach. ORCID oraz ROR pomagają rozróżniać jednostki, ale nie każdy rekord ma te identyfikatory.”

**Pokaż i wykonaj:**

Dobierz źródło do dyscypliny.

Zwróć uwagę na licencje i różny charakter rekordów.

- PubMed / Europe PMC: biomedycyna
- arXiv: preprinty, AI i fizyka
- ORCID / ROR: rozróżnianie osób i instytucji

### 51. Schemat danych
**Blok czasowy:** 13:15–13:45

**Powiedz:** „W tabeli potrzebujemy tytułu, identyfikatora, autorów i słów kluczowych. W zależności od analizy również referencji. Cited by to liczba, references to lista; nie są zamienne.”

**Pokaż i wykonaj:**

Co musi znaleźć się w tabeli?

Cited by to liczba przychodzących cytowań, references to lista wychodzących.

- ID, DOI, tytuł, rok, źródło
- Autorzy, afiliacje, słowa kluczowe, abstrakt
- Cited references oraz cytowania (różne pola!)

### 52. OD CHAOSU DO STRUKTURY (plansza wizualna)
**Blok czasowy:** 13:15–13:45 (bez wydłużania bloku)

**Powiedz:** „Jakość mapy zaczyna się od jakości danych.”

**Pokaż i wykonaj:** Poproś o znalezienie trzech problemów w lewej części. Wyjaśnij, że podobne nazwiska nie wystarczą do utożsamienia autorów; AI proponuje dopasowanie, człowiek zatwierdza.

### 53. Deduplikacja nie jest kosmetyką
**Blok czasowy:** 13:45–14:15

**Powiedz:** „Nie usuwamy wszystkiego, co wygląda podobnie. Najpierw normalizujemy DOI, potem szukamy kandydatów według tytułu i roku. W realnej bazie sprawdzamy wersje i niejednoznaczne dopasowania.”

**Pokaż i wykonaj:**

Jedna praca w dwóch bazach może stać się dwoma węzłami.

Nie łącz preprintu i wersji wydawcy automatycznie.

- DOI: lowercase, usuń https://doi.org/ i spacje
- Bez DOI: tytuł + rok jako kandydat do weryfikacji
- Zachowaj źródła, log i decyzje łączenia

### 54. Normalizacja i NLP
**Blok czasowy:** 13:45–14:15

**Powiedz:** „Słownik normalizacji powinien być udokumentowany. AI może zasugerować, że GenAI i generative AI odpowiadają sobie w tym kontekście. Człowiek sprawdza, czy nie gubimy znaczenia.”

**Pokaż i wykonaj:**

Porządkuj nazwy, nie usuwaj znaczeń.

Wprowadź słownik; AI jedynie proponuje, człowiek zatwierdza.

- GenAI → generative AI (zweryfikowana reguła)
- U. Przykładowy A → Uniwersytet Przykładowy A
- ORCID / ROR + kontrola konfliktów nazw

### 55. LAB 04 / audyt danych w AI
**Blok czasowy:** 13:45–14:15

**Powiedz:** „Otwieramy syntetyczny CSV. Proszę najpierw policzyć braki i duplikaty, a dopiero później zaproponować poprawki. Nie wypełniamy brakujących DOI wymyślonymi wartościami.”

**Pokaż i wykonaj:**

30 min • korpus syntetyczny

13:45–14:15. Klucz: 124 wiersze, 4 celowe duplikaty, po jednym braku roku, afiliacji, keywords i cited_by; wszystkie DOI puste celowo.

- Wczytaj korpus_syntetyczny.csv i policz braki
- Wskaż kandydatów na duplikaty oraz warianty nazw
- Wyeksportuj raport jakości; nie wymyślaj brakujących pól

### 56. Prompt: audyt, nie fantazja
**Blok czasowy:** 13:45–14:15

**Powiedz:** „Prompt nie jest dowodem. Żądam kodu Python, tabeli przed i po oraz listy decyzji. Sprawdzam, czy liczby zgadzają się z rzeczywistym plikiem.”

**Pokaż i wykonaj:**

Model wspiera pracę, ale nie jest źródłem faktów.

Pokaż różnicę między obliczeniami a opisem językowym. 14:15–15:00 przerwa.

- Użyj wyłącznie załączonego pliku i kodu Python.
- Podaj liczby przed/po, reguły i rekordy do ręcznej decyzji.
- Nie uzupełniaj DOI, autorów ani cytowań bez źródła.

### 57. 03 / PIERWSZA MAPA
**Blok czasowy:** 15:00–15:25

**Powiedz:** „Po przerwie wykonamy pierwszą mapę. Będziemy oglądać nie tylko obraz, ale także ustawienia i dane wejściowe. Każda zmiana progu zmienia widoczny fragment sieci.”

**Pokaż i wykonaj:**

Od wierszy danych do struktury relacji.

15:00–17:00.

- VOSviewer • sieć współwystępowania
- Eksperyment z progami
- Interpretacja człowieka i AI

### 58. VOSviewer / przygotowanie
**Blok czasowy:** 15:00–15:25

**Powiedz:** „Uruchamiam VOSviewer. Wybieram Create, mapę na podstawie danych bibliograficznych, następnie format bazy i oryginalny eksport. Jeśli nie mamy eksportu, otwieramy gotową sieć szkoleniową jako map/network.”

**Pokaż i wykonaj:**

Wersja desktop • vosviewer.com/download

Jeśli brak aplikacji, użyj notebooka lub wcześniej wygenerowanej mapy.

- Uruchom aplikację zgodnie z systemem i polityką IT
- Create → map based on bibliographic data
- Wybierz Web of Science lub Scopus i wskaż oryginalny eksport

### 59. VOSviewer / parametry
**Blok czasowy:** 15:00–15:25

**Powiedz:** „Wybieram Co-occurrence, Author keywords i Full counting. Ustawiam minimum trzy lub pięć wystąpień. Sprawdzam liczbę wybranych terminów i dopiero wtedy kończę kreator.”

**Pokaż i wykonaj:**

Każda decyzja jest częścią metody.

Jeżeli próbka jest mała, obniż próg. Nie wybieraj terminów tylko pod estetykę.

- Analysis: Co-occurrence; Unit: Author keywords
- Counting: Full counting na pierwszy pokaz
- Minimum occurrences: 3 lub 5; wybierz terminy i Finish

### 60. VOSviewer / trzy widoki
**Blok czasowy:** 15:00–15:25

**Powiedz:** „Network pozwala obejrzeć klastry, Overlay pokazuje wybraną dodatkową zmienną, Density zagęszczenie elementów. Zawsze wskazuję legendę; kolory w różnych widokach znaczą co innego.”

**Pokaż i wykonaj:**

Jeden graf, różne pytania.

W overlay kolory nie oznaczają klastrów; pokaż legendę.

- Network: społeczności i relacje
- Overlay: np. średni rok publikacji
- Density: koncentracja węzłów i wag

### 61. Korpus szkoleniowy / mapa
**Blok czasowy:** 15:00–15:25

**Powiedz:** „Ta mapa została obliczona z danych syntetycznych. Nie jest mapą rzeczywistej dyscypliny. Wyjaśnijmy: węzeł to termin, jego wielkość zależy od częstości, krawędź od współwystąpienia.”

**Pokaż i wykonaj:**

Mapa rzeczywiście obliczona z danych syntetycznych.

To nie jest wynik realnego badania ani mapa z VOSviewer.

- Węzły = terminy; rozmiar = częstość
- Krawędzie = współwystąpienia ≥ 5
- Kolor = społeczność wyznaczona algorytmem

### 62. LAB 05 / próg i stabilność
**Blok czasowy:** 15:25–16:00

**Powiedz:** „Porównamy progi 2, 5 i 10. W VOSviewer próg wystąpień dotyczy terminów; w gotowych sieciach offline próg dotyczy wag krawędzi. Nie utożsamiajmy tych operacji.”

**Pokaż i wykonaj:**

35 min • wykonaj co najmniej dwie mapy

15:25–16:00. Na danych syntetycznych w notebooku zmieniaj próg krawędzi 2/5/10.

- Zmień próg wystąpień 2 → 5 → 10, zapisuj liczby
- Porównaj największe węzły i elementy znikające
- Zapisz ustawienia oraz zrzuty widoków

### 63. Człowiek kontra AI
**Blok czasowy:** 16:00–16:30

**Powiedz:** „Najpierw interpretacja człowieka: trzy obserwacje. Potem model językowy otrzymuje tabelę dowodów. Sprawdźmy, co rzeczywiście wynika z liczb, a co jest jedynie hipotezą.”

**Pokaż i wykonaj:**

Interpretacja musi wynikać z danych.

16:00–16:30. Nie przesyłaj licencjonowanych eksportów bez zgody.

- Człowiek: trzy obserwacje bez AI
- AI: opis na podstawie tabeli węzłów i krawędzi
- Weryfikacja: która teza ma dowód, która jest hipotezą?

### 64. CZŁOWIEK I AI (plansza wizualna)
**Blok czasowy:** 16:00–16:30 (bez wydłużania bloku)

**Powiedz:** „Algorytm liczy. Model proponuje. Badacz weryfikuje.”

**Pokaż i wykonaj:** Zadaj pytanie, czy sam wygląd mapy daje podstawę do nazwania klastra. Poproś o dane liczbowe i rekordy źródłowe. Grafika jest wizją współpracy, nie wynikiem pomiaru.

### 65. Prompt: interpretacja mapy
**Blok czasowy:** 16:00–16:30

**Powiedz:** „Proszę model o obserwację, dowód, hipotezę i sposób weryfikacji. Jeśli pojawi się twierdzenie o trendzie, musimy sprawdzić dane w czasie; statyczna mapa go nie dowodzi.”

**Pokaż i wykonaj:**

Zaproś model do roli sceptycznego analityka.

Zadaj dodatkowe pytanie: jak wynik zmieniłby się przy innej bazie?

- Podaj 3 obserwacje z dowodami liczbowymi.
- Zaproponuj 2 hipotezy i sposób ich sprawdzenia.
- Nie przypisuj przyczynowości ani jakości naukowej na podstawie grafu.

### 66. LAB 06 / mini-projekt
**Blok czasowy:** 16:30–16:50

**Powiedz:** „Każda para wybiera jedno pytanie z dostępnego korpusu. Macie przygotować mapę, trzy obserwacje, ograniczenie i następny krok. Nie zaczynamy od zera; korzystamy z danych przygotowanych wcześniej.”

**Pokaż i wykonaj:**

20 min • pięć zespołów po dwie osoby

16:30–16:50. Wykorzystaj już pobrane lub syntetyczne dane.

- Wybierz temat: edukacja, biblioteki, etyka, NLP lub współpraca
- Jedno pytanie, jeden korpus, jedna mapa
- 60 sekund: obserwacja, dowód, ograniczenie, następny krok

### 67. Co musi zawierać raport?
**Blok czasowy:** 16:30–16:50

**Powiedz:** „Odtwarzalność to zapis źródła, zapytania, daty, filtrów, reguł czyszczenia i parametrów. Inny analityk powinien móc zrozumieć, jak powstał wynik.”

**Pokaż i wykonaj:**

Minimalny protokół odtwarzalności.

Poproś każdą parę o uzupełnienie jednej strony raportu.

- Baza, data, zapytanie, zakres i N
- Reguły czyszczenia, jednostka, progi, liczenie
- Mapa, 3 obserwacje, ograniczenia i dane do weryfikacji

### 68. Jutro / Data science i AI
**Blok czasowy:** 16:50–17:00

**Powiedz:** „Dziś stworzyliśmy pierwszą mapę, jutro zajmiemy się bardziej zaawansowanym przetwarzaniem danych i klasyfikacją. Proszę zachować surowe pliki, ustawienia i raport.”

**Pokaż i wykonaj:**

Dziś stworzyliśmy mapę. Jutro badamy jej mechanizm.

16:50–17:00. Zapisz pliki na dzień 2, podsumuj i odnotuj obecność.

- Eksploracja i transformacja danych
- NLP, klasyfikacja, klasteryzacja
- Emerging topics i budowanie bazy literaturowej

### 69. BIBLIOTEKA JAKO KARTOGRAFIA NAUKI (plansza wizualna)
**Blok czasowy:** 16:50–17:00 (bez wydłużania bloku)

**Powiedz:** „Od informacji do odkrywania struktury wiedzy”

**Pokaż i wykonaj:** Zakończ pytaniem: jak taką analizę wykorzystać w konsultacji dla doktoranta? Poproś o jeden praktyczny pomysł. To ilustracja koncepcyjna, nie mapa świata oparta na danych.

### 70. Źródła i narzędzia
**Blok czasowy:** 16:50–17:00

**Powiedz:** „Tutaj znajdują się linki do dokumentacji. Zachęcam do dalszego eksperymentowania, ale zawsze z zapisem metody. Dziękuję za wspólną pracę.”

**Pokaż i wykonaj:**

Dokumentacja do samodzielnej pracy

Materiały źródłowe: formularz oferty Comarch 02.12.2026 i mail BUŁ 07.12.2026.

- BUŁ: inter.lib.uni.lodz.pl/alt_zasoby/ • VOSviewer: vosviewer.com/features
- OpenAlex: help.openalex.org/api/ • Crossref: crossref.org/documentation/retrieve-metadata/rest-api/
- Scopus: scopus.com • WoS: webofscience.com • Bibliometrix: bibliometrix.org


## Źródła
- Formularz_oferty_MN_02.12.2026.docx, s. 1–3 (Comarch).
- Mail Agnieszki Karaś z 04.12.2026 i Aleksandry Brzozowskiej z 07.12.2026.
- https://inter.lib.uni.lodz.pl/alt_zasoby/
- https://www.vosviewer.com/features
- https://help.openalex.org/api/
- https://www.crossref.org/documentation/retrieve-metadata/rest-api/

- https://app.vosviewer.com/docs/file-types/map-and-network-file-type/
- https://help.openalex.org/api/authentication/
- https://researchguides.uic.edu/bibliometrics/vosviewer
