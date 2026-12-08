# MAPOWANIE NAUKI: Dzień 1 | rozszerzony scenariusz prowadzącego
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


> **Jak korzystać:** Każdy slajd zawiera gotową wypowiedź w kolejności do przeczytania lub swobodnego opowiedzenia. Po niej zachowano oryginalne uwagi realizacyjne, zadania i ustawienia. Tekst jest bankiem wypowiedzi: przy krótkich slajdach wybierz najważniejsze zdania, aby nie skracać pracy uczestników. Rozszerzenia dotyczące Pythona i Scopus AI są dodatkami do istniejących slajdów, nie nowymi slajdami. Godziny zachowano z oryginalnego scenariusza; ustal godzinę zakończenia z organizatorem.

### 01. MAPOWANIE NAUKI
**Blok czasowy:** 09:00–09:20

**Mów:**

Dzień dobry Państwu, bardzo się cieszę, że możemy wspólnie pracować w Bibliotece Uniwersytetu Łódzkiego. Przez najbliższe cztery dni będziemy się zajmować nie tylko wyszukiwaniem publikacji, ale przede wszystkim odkrywaniem relacji między nimi. Wyobraźmy sobie, że doktorant przynosi nam listę sześciu tysięcy artykułów i pyta, od czego powinien zacząć.

Samo przekazanie mu tej listy nie rozwiązuje problemu. Chcemy mu pokazać, jakie społeczności badawcze istnieją, jakie tematy się łączą i gdzie szukać punktów wyjścia do własnego projektu. Do tego wykorzystamy klasyczne narzędzia bibliometryczne, sztuczną inteligencję oraz obliczenia.

Nie będzie to kurs programowania ani konkurs na najładniejszą mapę. Naszym celem jest wypracowanie metody, której wyniki można sprawdzić, wyjaśnić i odtworzyć.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Od informacji bibliograficznej do kartografii wiedzy

Powitaj grupę. Wyjaśnij: to warsztat metodologiczny, nie ranking ludzi.

- Biblioteka Uniwersytetu Łódzkiego • 8 grudnia 2026
- Dzień 1 / 4 • dr Marcin Albiniak
- Potęga dydaktyki • Comarch

### 02. Dr Marcin Albiniak
**Blok czasowy:** 09:00–09:20

**Mów:**

Z wykształcenia jestem fizykiem, a mój doktorat dotyczył sztucznej inteligencji. Zajmuję się projektowaniem systemów AI oraz dydaktyką akademicką i szkoleniami dla organizacji. W swojej pracy łączę matematykę, informatykę i analizę złożonych problemów.

Dla mnie najciekawsze pytanie brzmi nie tylko: co potrafi model, ale także: skąd wiemy, że jego wynik jest poprawny? Państwo mają z kolei doświadczenie z informacją naukową, opisem bibliograficznym i potrzebami badaczy. To niezwykle ważne kompetencje, ponieważ żadna biblioteka Pythona sama nie rozstrzygnie, czy dwa podobne rekordy opisują tę samą publikację.

Chciałbym, żebyśmy połączyli Państwa doświadczenie z moim warsztatem obliczeniowym. Nie wymagam od nikogo znajomości kodu na wejściu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: Z wykształcenia jestem fizykiem, a naukowo zajmuję się AI. Łączę matematykę, informatykę i praktykę projektowania systemów. Państwo wnoszą doświadczenie bibliotekarskie, ja warsztat obliczeniowy. Będziemy wspólnie łączyć oba podejścia. Nie czytaj każdego punktu. (2 min)

### 03. Agenda: cztery dni, 28 godzin
**Blok czasowy:** 09:00–09:20

**Mów:**

Szkolenie obejmuje cztery dni. Dwa pierwsze spotkania realizujemy stacjonarnie, dwa kolejne zdalnie. Dzisiaj zajmiemy się podstawami AI, źródłami bibliograficznymi i pierwszym mapowaniem.

Jutro pogłębimy analizę danych, przetwarzanie języka naturalnego oraz metody klasyfikacji i grupowania. W czwartek skoncentrujemy się na narzędziach i wizualizacji, w tym na różnicy pomiędzy relacjami bibliometrycznymi a podobieństwem semantycznym. W piątek połączymy te kompetencje w projekcie oraz omówimy bezpieczeństwo i odpowiedzialność za wyniki.

Każdy dzień będzie wykorzystywał rezultaty poprzedniego, dlatego proszę zachowywać dane i notatki. Agenda przewiduje łącznie 28 godzin zajęć; szczegółową organizację czasu realizujemy zgodnie z ustaleniami z organizatorem.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: Dwa pierwsze dni stacjonarnie, kolejne dwa zdalnie. Każdy dzień ma trzy bloki 2+3+2 godziny. Dziś fundamenty, jutro przetwarzanie i NLP, w czwartek narzędzia i wizualizacja, w piątek bezpieczeństwo i projekt. (2 min)

### 04. Dzisiejsza agenda
**Blok czasowy:** 09:00–09:20

**Mów:**

Dzisiaj najpierw ustalimy wspólny punkt startu, a następnie przejdziemy do modeli językowych. Pokażę, jak zadać pytanie, jak załączyć dane i jak odróżnić odpowiedź tekstową od rzeczywistych obliczeń. Potem poznamy pięć podstawowych rodzajów sieci bibliometrycznych.

Będziemy wyszukiwać publikacje w Scopusie oraz Web of Science, zapiszemy metadane i sprawdzimy ich jakość. Po przerwie przygotujemy pierwszą mapę w VOSviewerze i porównamy jej interpretację z pomocą GPT. Nie musimy od razu tworzyć wielkiego grafu; najpierw chcę, aby każdy rozumiał, skąd bierze się pojedyncza krawędź.

Dwie przewidziane przerwy to 15 i 45 minut; godzinę zakończenia podam zgodnie z potwierdzonym harmonogramem. Na końcu każda para będzie miała własny mały rezultat badawczy.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: dzisiaj od podstaw AI przejdziemy przez pięć map i źródła, następnie zrobimy własną mapę. PRE przed nauczaniem. Przerwy 11:00–11:15 i 14:15–15:00. Plan do 17:00 wynika z oferty; potwierdzić z organizatorem, bo mail podaje 16:00. (1 min)

### 05. Co Państwo będą umieli?
**Blok czasowy:** 09:00–09:20

**Mów:**

Chciałbym, żeby po tym szkoleniu potrafili Państwo zamienić ogólne pytanie naukowe na konkretną procedurę analityczną. Jeśli ktoś pyta o najważniejszych badaczy, będziecie umieli dopytać, czy chodzi o współpracę, wpływ cytowaniowy, czy podobieństwo tematyczne. Będziecie wiedzieli, jakie pola należy wyeksportować z bazy i dlaczego czasami program odmawia stworzenia mapy.

Będziecie potrafili zlecić modelowi wykonanie prostego kodu w Pythonie, bez pisania go od zera. Będziecie także umieli wskazać, czego na podstawie danych nie wolno wnioskować. Proszę teraz podnieść rękę, kto choć raz korzystał z ChatGPT, a następnie kto analizował dane przy jego pomocy.

To pozwoli mi dobrać tempo pracy, a nie ocenić Państwa kompetencje.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: Po kursie uczestnik nie tylko obsługuje program, lecz umie dobrać metodę do pytania, odtworzyć wynik i wytłumaczyć ograniczenia. Zapytaj o doświadczenie z AI przez podniesienie ręki. (1 min)

### 06. PRE-TEST
**Blok czasowy:** 09:00–09:20

**Mów:**

Zanim zaczniemy omawiać zagadnienia merytoryczne, wykonamy krótki test wejściowy. Chodzi o ustalenie, jakie pojęcia są już Państwu znane. Nie będziemy teraz podpowiadać sobie odpowiedzi ani korzystać z AI.

Proszę wejść na adres widoczny na slajdzie i postępować zgodnie z instrukcją logowania. Jeżeli pojawi się problem techniczny, proszę mi to zgłosić, ale nie będziemy obchodzić zabezpieczeń. Nie omawiamy jeszcze poprawnych odpowiedzi, żeby zachować sens pomiaru.

Pod koniec całego szkolenia będzie można porównać wynik z testem końcowym. Po zakończeniu przejdziemy do wspólnego warsztatu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Pomiar początkowy, nie egzamin

9:00–9:20; obecność, test, oczekiwania; POST dopiero po całym szkoleniu.

- Otwórz e-profesor.comarch.pl/zadania/course/view.php?id=387
- Zaloguj się jako gość zgodnie z instrukcją
- Nie omawiaj klucza przed testem

### 07. Czym jest sztuczna inteligencja?
**Blok czasowy:** 09:20–09:50

**Mów:**

Zacznijmy od tego, że sztuczna inteligencja nie powstała razem z ChatGPT. AI to szeroka dziedzina zajmująca się budowaniem systemów realizujących zadania wymagające między innymi wnioskowania, rozpoznawania, przewidywania lub planowania. Przykładem może być klasyfikator dokumentów, system rekomendacji książek albo program rozpoznający tekst na zeskanowanej stronie.

Uczenie maszynowe polega na tym, że system wykorzystuje dane do nauczenia się pewnej zależności, zamiast opierać się wyłącznie na ręcznie zapisanych regułach. Generatywna AI tworzy nowe treści, takie jak tekst, kod czy obrazy. GPT jest przykładem modelu generatywnego, a nie synonimem całej sztucznej inteligencji.

Proszę pomyśleć, które czynności biblioteczne mogłyby skorzystać z klasyfikowania, a które z generowania tekstu. To dwa różne rodzaje zadań i nie zawsze potrzebują tego samego narzędzia.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: AI jest pojęciem szerszym niż GPT. Uczenie maszynowe to jedna z rodzin AI, a generatywne modele mogą tworzyć nowe treści. Zapytaj: które narzędzia już spotkali Państwo w bibliotece? (2 min)

### 08. AI, ML, DL i modele językowe
**Blok czasowy:** 09:20–09:50

**Mów:**

Na slajdzie mamy uproszczoną hierarchię pojęć. Najszerszym obszarem jest AI, obejmująca również metody symboliczne i regułowe. W obrębie uczenia maszynowego mamy na przykład regresję, drzewa decyzyjne, grupowanie oraz sieci neuronowe.

Deep learning wykorzystuje wielowarstwowe sieci neuronowe, które uczą się reprezentacji danych. Duże modele językowe, czyli LLM, są zwykle współczesnymi głębokimi modelami neuronowymi opartymi na architekturze transformera. Model językowy możemy wykorzystać do streszczenia abstraktu, ale prostą medianę cytowań łatwiej i dokładniej policzyć zwykłym programem.

Nie ma powodu, by do każdego zadania używać najbardziej skomplikowanego modelu. Najważniejsza umiejętność polega na dobraniu metody do problemu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: zagnieżdżenie jest uproszczone dla współczesnych neuronowych LLM. AI obejmuje też metody symboliczne. Deep learning używa wielowarstwowych sieci; LLM to duże modele językowe, często transformerowe. (2 min)

### 09. Jak powstaje model językowy?
**Blok czasowy:** 09:20–09:50

**Mów:**

Jak powstaje model językowy? W fazie treningu model otrzymuje ogromne ilości danych i uczy się przewidywać elementy sekwencji. Podczas tego procesu aktualizowane są jego parametry, czyli wartości liczbowe odpowiedzialne za zachowanie sieci.

Nie powstaje w ten sposób uporządkowany katalog wszystkich tekstów, który można przeszukać tak jak Scopus. Pewne fragmenty model może zapamiętać, ale nie daje nam to gwarancji kompletnej ani wiernej pamięci źródeł. Po treningu model można dodatkowo dostosowywać do wykonywania instrukcji i współpracy z narzędziami.

Gdy wysyłamy pytanie, następuje inferencja, czyli użycie wytrenowanego modelu do wygenerowania odpowiedzi. Samo zadanie pytania nie oznacza, że w tej chwili trenujemy model na nowo. To rozróżnienie jest kluczowe, kiedy pytamy AI o najnowszą publikację albo o fakty z konkretnego pliku.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: model nie przechowuje uporządkowanej bazy wszystkich zdań. Uczy się wzorców i generuje odpowiedzi. Rozróżnij trening od inferencji. (2 min)

### 10. Token, kontekst i następny krok
**Blok czasowy:** 09:20–09:50

**Mów:**

Model nie operuje tekstem dokładnie tak, jak człowiek. Tekst zostaje podzielony na tokeny, które mogą odpowiadać słowom, ich fragmentom lub znakom. Na podstawie dotychczasowego kontekstu model wyznacza prawdopodobieństwa kolejnego tokenu i generuje następny element odpowiedzi.

Wyobraźmy sobie zdanie: Biblioteka udostępnia użytkownikom. Możliwe kontynuacje to książki, czasopisma, bazy danych i wiele innych wyrażeń. Liczby pokazane na slajdzie są przykładową ilustracją tego mechanizmu, a nie pomiarem działania konkretnego GPT.

Kontekst obejmuje informacje dostępne modelowi podczas tworzenia odpowiedzi, ale ma ograniczoną pojemność. Nawet przy dużym kontekście model może przeoczyć istotny fragment. Dlatego w analizie naukowej prosimy o wskazanie konkretnych dowodów, a nie tylko o płynny tekst.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: token to fragment tekstu, nie zawsze słowo. Model dostaje kontekst i wyznacza rozkład prawdopodobieństwa następnego tokenu; wielokrotnie powtarza proces. Liczby na slajdzie są wyłącznie ilustracją. Nie są wynikiem pomiaru modelu. (3 min)

### 11. Które modele i narzędzia?
**Blok czasowy:** 09:20–09:50

**Mów:**

Warto rozróżnić model od aplikacji, w której go używamy. GPT to rodzina modeli, natomiast ChatGPT jest środowiskiem pozwalającym rozmawiać z modelami i korzystać z dodatkowych funkcji. Claude i Gemini również oferują środowiska do pracy z modelami, a rodziny takie jak Llama czy Mistral reprezentują inne podejścia i możliwości wdrożeniowe.

Nie będziemy dzisiaj sporządzać rankingu aktualnych wersji. Interesuje nas, czy narzędzie potrafi pracować na plikach, wyszukiwać źródła, wykonywać kod i ujawniać podstawy odpowiedzi. Scopus AI należy rozpatrywać jeszcze inaczej: jego główną zaletą jest powiązanie wyszukiwania i syntezy z zasobem bibliograficznym Scopusa.

Ogólny asystent może być bardziej elastyczny obliczeniowo, lecz nie należy zakładać, że posiada dostęp do subskrypcyjnej bazy. Dostępne funkcje zależą także od konta i konfiguracji, dlatego będziemy je sprawdzać w praktyce.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: nie robimy rankingu wersji modeli. Porównujemy zadania, dostęp do źródeł, pracę z plikami, ograniczenia i zasady ochrony danych. ChatGPT jest aplikacją, GPT rodziną modeli. (2 min)

### 12. Pierwsze 3 minuty w ChatGPT
**Blok czasowy:** 09:20–09:50

**Mów:**

Otworzę teraz ChatGPT i pokażę Państwu pierwszą rozmowę. Na początku wpiszę bardzo proste pytanie: Wyjaśnij mi, czym jest bibliometria. Następnie poproszę o tę samą definicję dla bibliotekarza, który przygotowuje konsultację dla doktoranta.

Zwróćmy uwagę, jak zmienił się język, zakres odpowiedzi i dobór przykładów. Możemy prowadzić dalszą rozmowę i doprecyzowywać polecenie, nie wpisując za każdym razem całej historii. Proszę teraz wykonać oba kroki samodzielnie lub wspólnie z osobą siedzącą obok.

Jeżeli ktoś nie ma dostępu do konta, na tym etapie wystarczy obserwacja demonstracji. Odpowiedzi mogą się różnić, dlatego nie będziemy ich oceniać wyłącznie na podstawie podobieństwa do mojego ekranu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Pokaż na żywo chatgpt.com, wpisz polecenie i wyślij. Uczestnicy wykonują to samo. Zwróć uwagę, że odpowiedź różni się między sesjami. Nie zakładaj, że wszyscy mają konto płatne; w razie braku dostępu jedna osoba demonstruje. (4 min)

### 13. Anatomia dobrego polecenia
**Blok czasowy:** 09:20–09:50

**Mów:**

Dobre polecenie zaczyna się od jasno określonego celu. Następnie podajemy kontekst, czyli informację, dla kogo i po co wykonujemy zadanie. Potem określamy dane oraz ograniczenia, a na końcu oczekiwany format wyniku.

Porównajmy polecenie: Znajdź artykuły o AI, z poleceniem: Zaproponuj strategię wyszukiwania publikacji o generatywnej AI w szkolnictwie wyższym i wyjaśnij operatory logiczne. Drugie polecenie określa rzeczywisty rezultat, czyli strategię, którą sprawdzimy w bazie. Możemy dodatkowo poprosić o trzy warianty: szeroki, zrównoważony i wąski.

Instrukcja Jesteś ekspertem nie zapewnia jednak prawdziwości odpowiedzi. Na końcu dobrze dodać kryteria kontroli, na przykład nie wymyślaj DOI i zaznacz wszystkie założenia.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: najpierw cel, potem kontekst i dane, na końcu format oraz kryteria. Poproś o porównanie prostego polecenia z precyzyjnym. Nie traktuj roli eksperta jako gwarancji prawdy. (3 min)

### 14. GPT może korzystać z narzędzi
**Blok czasowy:** 09:20–09:50

**Mów:**

Teraz pokażę Państwu najważniejszą różnicę między modelem językowym a środowiskiem obliczeniowym. Python to język programowania, w którym możemy opisać konkretne operacje na danych. Biblioteka to zbiór gotowych funkcji, dzięki którym nie musimy od początku pisać wszystkich algorytmów.

NumPy służy do obliczeń na tablicach i macierzach, Pandas do tabel i czyszczenia danych, Matplotlib do wykresów, a NetworkX do analiz grafów. Scikit-learn pozwala między innymi klasyfikować i grupować obiekty, natomiast biblioteka requests może służyć do komunikacji z API. W ChatGPT nie szukamy osobnego pola do wpisywania Pythona: załączamy dopuszczony do użycia plik i prosimy o wykonanie obliczeń w dostępnym narzędziu.

Poproszę teraz o wygenerowanie syntetycznej tabeli wizyt w bibliotece i policzenie średniej długości wizyty przez Pandas. Następnie poproszę o wykres i pokazanie wykonanego kodu. Sam blok kodu na ekranie nie jest jeszcze dowodem wykonania; sprawdzimy konkretne wartości, plik wynikowy i ewentualne komunikaty błędów.

Jeżeli środowisko nie umożliwia obliczeń, kod można uruchomić lokalnie w Jupyterze. Właśnie te same biblioteki wykorzystamy później przy analizie metadanych i mapowaniu nauki.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: samo wygenerowanie kodu nie oznacza, że kod został wykonany. Pokaż plus przy polu rozmowy; załącz tylko korpus syntetyczny. Polecenie: wykonaj Python, podaj liczbę rekordów, braki i wykres lat, pokaż kod. Funkcje zależą od konta. (3 min)

**Demonstracja dodatkowa (opcjonalna, 5–10 min, kosztem części wykładowej):**

```text
Wykonaj rzeczywisty kod Python. Utwórz syntetyczny zbiór 100 wizyt w bibliotece z kolumnami dzień, czas_wizyty_min i cel. Użyj Pandas do podsumowania tabeli, NumPy do obliczenia mediany oraz Matplotlib do wykresu. Pokaż kod, rzeczywiste wyniki i plik CSV. Wyjaśnij funkcję każdej biblioteki.
```

Sprawdź, czy kod został wykonany. Przykład nie wymaga danych czytelników. Jeżeli narzędzie nie jest dostępne, pokaż kod lokalnie lub użyj gotowego notebooka szkoleniowego.

### 15. Gdzie GPT może się pomylić?
**Blok czasowy:** 09:20–09:50

**Mów:**

Model językowy może wygenerować bardzo przekonującą odpowiedź, która nie jest zgodna z rzeczywistością. Nazywamy to często halucynacją. W pracy naukowej szczególnie niebezpieczne są pozornie prawidłowe nazwiska, tytuły, DOI i cytowania.

Nie będziemy sprawdzać odpowiedzi, pytając ten sam model, czy jest pewien. Zamiast tego otworzymy rzeczywisty rekord w bazie lub na stronie wydawcy. Jeśli model podaje liczbę publikacji, sprawdzimy, czy odczytał ją z dostarczonych danych, czy tylko ją zasugerował.

Jeśli podaje interpretację, poprosimy o wskazanie obserwacji, na której się opiera. Nie odrzucamy AI dlatego, że może się pomylić; budujemy procedurę, która pozwala te pomyłki wykrywać.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: model może brzmieć pewnie, nawet gdy się myli. Pokaż różnicę między twierdzeniem popartym konkretnym rekordem i hipotezą. Poproś o sprawdzenie jednego odsyłacza. (2 min)

### 16. Bezpieczna praca z AI w bibliotece
**Blok czasowy:** 09:20–09:50

**Mów:**

Biblioteka pracuje zarówno z informacją publiczną, jak i z informacją objętą ograniczeniami. Nie wszystko, co możemy przeczytać w ramach subskrypcji, możemy automatycznie przesłać do zewnętrznej usługi. Zanim załączymy eksport ze Scopusa albo Web of Science, musimy sprawdzić licencję i zasady instytucji.

Nie przesyłamy także danych czytelników, danych logowania ani kluczy API. Do pierwszych eksperymentów wykorzystamy dane syntetyczne, które sami przygotowaliśmy. Rzeczywiste metadane możemy analizować lokalnie w VOSviewerze lub Pythonie, zgodnie z warunkami dostępu.

Model może pomóc napisać kod na podstawie fikcyjnego schematu kolumn bez otrzymywania właściwych rekordów. To pokazuje, że przydatność AI nie wymaga bezwarunkowego udostępnienia jej wszystkich danych.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Skrót z pierwotnego scenariusza: subskrypcja nie oznacza automatycznie prawa do transferu do zewnętrznego modelu. W razie wątpliwości użyj lokalnego VOSviewer lub syntetycznego zbioru. (2 min)

### 17. LAB 00 / Od pytania do strategii
**Blok czasowy:** 09:20–09:50

**Mów:**

Teraz pierwsze krótkie zadanie w parach. Jedna osoba wpisuje pytanie, druga sprawdza, czy odpowiedź rzeczywiście odpowiada na potrzebę badacza. Tematem jest generatywna AI w szkolnictwie wyższym.

Poproście model o trzy zapytania do Scopusa: szerokie, zrównoważone i wąskie. Niech wyjaśni zastosowanie operatorów AND i OR oraz zaproponuje kryteria włączenia publikacji. Nie potrzebujemy teraz listy cytowań ani wymyślonych wyników.

Zapiszcie wybrane zapytanie i jedną wątpliwość dotyczącą jego składni lub zakresu. Za chwilę w prawdziwej bazie sprawdzimy, jak działa przygotowana strategia. Przykładowy wariant znajdziecie w instrukcji, ale nie musi być jedyną poprawną odpowiedzią.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Instrukcja: 1. Uczestnik A wpisuje pytanie. 2. B kontroluje odpowiedź. 3. Poproś GPT o trzy warianty zapytania Scopus, wyjaśnienie AND/OR oraz kryteria włączenia. 4. Nie proś o wymyślone cytowania. 5. Zapisz zapytanie i jedną rzecz do sprawdzenia. Rozwiązanie przykładowe: TITLE-ABS-KEY(("generative AI" OR ChatGPT) AND "higher education"). (5 min)

### 18. KARTOGRAFIA WIEDZY (plansza wizualna)
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Proszę spojrzeć na tę ilustrację. Możemy potraktować każdy punkt jako artykuł, autora albo pojęcie, zależnie od przyjętej jednostki analizy. Linie reprezentowałyby konkretne relacje pomiędzy tymi obiektami.

Nagle zamiast tysięcy osobnych opisów bibliograficznych widzimy strukturę. To właśnie idea kartografii wiedzy: chcemy zobaczyć, jak elementy nauki są ze sobą powiązane. Ta ilustracja jest metaforą, nie rzeczywistym wynikiem pomiaru.

Żeby przekształcić metaforę w badanie, musimy precyzyjnie zdefiniować węzły, krawędzie i źródło danych.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zapytaj: które elementy tej ilustracji mogą odpowiadać publikacjom, a które relacjom? To metafora, nie prawdziwy wynik bibliometryczny.

### 19. Nauka ma topografię
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Wyobraźmy sobie dwa zbiory po tysiąc publikacji. W pierwszym wszyscy autorzy współpracują w ramach kilku dobrze połączonych grup, w drugim większość prac powstaje niezależnie. Liczba publikacji jest identyczna, ale struktura działalności naukowej zupełnie inna.

Mapa pozwala dostrzec takie różnice. Czy największy punkt na ekranie musi reprezentować najważniejszego badacza? Nie, ponieważ wielkość może oznaczać liczbę publikacji, cytowań albo inną zmienną.

Czy dwie bliskie etykiety dowodzą współpracy? To zależy od definicji relacji i algorytmu rozmieszczenia. Dlatego pierwszym elementem interpretacji zawsze jest legenda oraz opis metody.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Publikacje to punkty. Relacje tworzą krajobraz.

Pokaż mapę przykładową, zapytaj co można odczytać bez legendy.

- Kto z kim pracuje?
- Jakie idee pojawiają się razem?
- Jakie prace tworzą wspólny fundament?

### 20. Trzy akty dzisiejszego dnia
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Dzisiejszą pracę możemy podzielić na trzy etapy. Pierwszy to poznanie języka relacji i zrozumienie, co właściwie chcemy mierzyć. Drugi polega na zgromadzeniu danych oraz sprawdzeniu, czy zawierają potrzebne informacje.

Trzeci to obliczenia, wizualizacja i krytyczna interpretacja. Gdy jeden etap zostanie wykonany źle, następne nie naprawią automatycznie błędu. Piękna mapa z niekompletnych danych nadal pozostanie mapą niekompletnych danych.

Dlatego będziemy zapisywać zapytania, ustawienia eksportu i parametry analizy. Na końcu wrócimy do pierwotnego pytania, aby sprawdzić, czy mapa rzeczywiście na nie odpowiada.

**Notatki realizacyjne (z pierwotnego scenariusza):**

420 minut pracy dydaktycznej

Przerwy 15 i 45 min dodatkowo. Potwierdź godziny z organizatorem.

- 120 min • podstawy i typy map
- 180 min • źródła, eksport i czyszczenie
- 120 min • VOSviewer i interpretacja AI

### 21. Co naprawdę mapujemy?
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Załóżmy, że badacz pyta Państwa, kto jest liderem badań nad AI w edukacji. Możemy potraktować lidera jako osobę z największą liczbą publikacji, największą liczbą cytowań albo łączącą różne zespoły badawcze. Każda z tych definicji może prowadzić do innego wyniku.

Podobnie słowo temat można badać przez słowa kluczowe, abstrakty lub wspólne źródła bibliograficzne. Zanim wybierzemy narzędzie, określimy trzy rzeczy: jednostkę, relację i granicę zbioru. Jednostką może być autor, praca, instytucja lub termin.

Relacją może być cytowanie, współautorstwo albo współwystępowanie. Granice wyznaczą baza, okres, typ dokumentu i zapytanie. Proszę podać przykład rzeczywistego pytania, z którym mógłby przyjść do Państwa doktorant.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Nie istnieje jedna mapa nauki.

Poproś uczestników o przykład pytania od doktoranta.

- Jednostka: publikacja, autor, instytucja, termin
- Relacja: cytuje, współtworzy, współwystępuje
- Granica: baza, zapytanie, okres, typ dokumentu

### 22. Bibliometria ≠ naukometria
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Bibliometria zajmuje się ilościową analizą publikacji oraz ich cech i relacji. Naukometria obejmuje szerzej pomiar działalności naukowej, jej dynamiki i organizacji. Granice tych pojęć w praktyce mogą się nakładać.

Science mapping przesuwa uwagę z samej liczby dokumentów na strukturę zależności między nimi. Na przykład liczba prac danej uczelni to wskaźnik ilościowy, a sieć jej współpracy z innymi uczelniami pokazuje relacje. Oba wyniki mogą być użyteczne, lecz odpowiadają na inne pytania.

Nie należy utożsamiać liczby cytowań z jakością naukową bez uwzględnienia kontekstu dyscypliny i wieku publikacji. Mapowanie może wspierać ocenę sytuacji, ale nie zastępuje eksperckiej oceny dorobku.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Miara zależy od pytania badawczego.

Zwróć uwagę, że duża liczba cytowań nie jest automatycznie jakością.

- Bibliometria: ilościowa analiza dokumentów i ich relacji
- Naukometria: ilościowa analiza nauki jako systemu
- Science mapping: struktura i dynamika relacji

### 23. Anatomia grafu
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Na tablicy narysuję trzy punkty oznaczone A, B i C. W teorii grafów punkty nazywamy węzłami, a linie pomiędzy nimi krawędziami. Jeśli praca A cytuje pracę B, mamy relację skierowaną: od A do B.

Nie możemy automatycznie odwrócić tej strzałki. Jeśli A i B są autorami wspólnego artykułu, relacja współautorstwa jest symetryczna. Do krawędzi możemy przypisać wagę, na przykład liczbę wspólnych publikacji.

Przy trzech wspólnych artykułach waga może wynosić trzy, jeżeli stosujemy pełne liczenie. Python przechowuje taką strukturę jako dane, a NetworkX pozwala obliczać jej własności. Zanim zajmiemy się rysowaniem, musimy zdecydować, co dokładnie reprezentuje każda z tych liczb.

**Notatki realizacyjne (z pierwotnego scenariusza):**

G = (V, E), gdzie V to węzły, a E to krawędzie.

Na tablicy narysuj trzy węzły. Wprowadź graf skierowany i nieskierowany.

- Węzeł: autor, praca lub termin
- Krawędź: zdefiniowany typ relacji
- Waga: liczba albo siła relacji

### 24. Pięć podstawowych map
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Wprowadzimy teraz pięć podstawowych sposobów konstruowania sieci bibliometrycznych. Cytowania pokazują bezpośrednie powiązania między pracami. Współcytowania ujawniają źródła przywoływane razem, a sprzężenie bibliograficzne dokumenty posiadające wspólne referencje.

Współautorstwo bada relacje społeczne, a współwystępowanie opisuje wspólną obecność terminów. Te pięć metod nie jest pięcioma różnymi sposobami kolorowania tego samego grafu. Każda metoda definiuje inny rodzaj danych wejściowych i inne znaczenie krawędzi.

W VOSviewerze wybór rodzaju analizy decyduje o tym, co program będzie obliczał. Za chwilę przejdziemy przez wszystkie przykłady na małych zbiorach, aby mechanizm był zrozumiały bez komputera.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Jedno pytanie, jeden właściwy rodzaj relacji.

Każdy typ rozwiniesz osobno.

- Cytowania i współcytowania
- Sprzężenie bibliograficzne
- Współautorstwo i współwystępowanie

### 25. PIĘĆ PERSPEKTYW (plansza wizualna)
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Na tej planszy możemy zestawić wszystkie pięć perspektyw obok siebie. Proszę zauważyć, że dokument cytujący dwa źródła może prowadzić do kilku odmiennych sposobów reprezentacji. W jednej sieci zachowamy bezpośrednie strzałki do cytowanych prac, w drugiej połączymy te prace ze sobą.

Podobnie dokument z trzema słowami kluczowymi może tworzyć trzy pary terminów. Pytanie do Państwa: która z tych metod najlepiej odpowiadałaby na pytanie o potencjalnych współpracowników? A która na pytanie o wspólną podstawę teoretyczną badań?

Za chwilę sprawdzimy odpowiedzi, rozkładając każdą sieć na pojedyncze relacje.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Porównaj pięć paneli. Dla współcytowania i sprzężenia użyj następnych dokładnych diagramów ze strzałkami. Wyróżniona relacja jest nieskierowana; ilustracja ma charakter schematyczny.

### 26. 01 / Cytowania
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Zaczynamy od cytowania bezpośredniego. Jeśli artykuł A zawiera w bibliografii artykuł B, rysujemy strzałkę A do B. W grafie cytowań liczba strzałek wchodzących może oznaczać liczbę cytujących dokumentów w naszym korpusie.

Nie jest to automatycznie całkowita liczba cytowań indeksowanych przez bazę. Strzałki wychodzące wskazują natomiast źródła cytowane przez dany artykuł. Ważne, że cytowanie może oznaczać wykorzystanie metody, polemikę lub odniesienie historyczne, a nie tylko aprobatę.

Jeżeli mamy jedynie kolumnę Cited by, nie zbudujemy z niej pełnej sieci relacji, ponieważ nie wiemy, które dokumenty cytują które. Potrzebujemy identyfikowalnych relacji referencyjnych. To pierwsza sytuacja, kiedy zakres eksportu decyduje o możliwości wykonania analizy.

**Notatki realizacyjne (z pierwotnego scenariusza):**

A cytuje B: kierunek ma znaczenie.

Wskaż, że cytowanie może być krytyczne; nie oznacza aprobaty.

- Węzły = publikacje
- Krawędź A → B = A cytuje B
- Pytanie: jaki jest przepływ odniesień?

### 27. 02 / Współcytowania
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Współcytowanie patrzy na cytowane źródła z perspektywy późniejszych publikacji. Załóżmy, że artykuł A cytuje X oraz Y. Tworzymy wtedy nieskierowane połączenie między X i Y.

Jeśli artykuł B również cytuje oba źródła, waga tej relacji rośnie do dwóch. Nie wymagamy, aby X i Y cytowały się bezpośrednio. Interesuje nas, czy badacze przywołują je razem.

Taka sieć może pokazać wspólne podstawy intelektualne danego obszaru, ale potrzebuje czasu, żeby nowe publikacje uzyskały cytowania. Pytanie do grupy: co się stanie, jeżeli trzecia praca zacytuje wyłącznie X? Waga pary X i Y się nie zmieni.

To dobry sposób, żeby rozróżnić popularność pojedynczego źródła od siły relacji między źródłami.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Dwie prace są wspólnie cytowane przez trzecią.

Związek zależy od późniejszych publikacji i może narastać.

- A cytuje X oraz Y
- X–Y: jedna jednostka współcytowania
- Pytanie: jakie prace stanowią wspólne zaplecze?

### 28. 03 / Sprzężenie bibliograficzne
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Sprzężenie bibliograficzne odwraca perspektywę współcytowania. Teraz porównujemy dokumenty cytujące, a nie cytowane. Załóżmy, że praca A odwołuje się do X i Y, a praca B do X i Z.

Ponieważ mają wspólną referencję X, ich sprzężenie przy prostym liczeniu wynosi jeden. Jeśli obie prace cytowałyby również Y, wynosiłoby dwa. Ta metoda może być użyteczna przy analizie nowych publikacji, które jeszcze nie zdążyły zebrać cytowań, ale mają bibliografie.

Nie dowodzi jednak, że obie prace mają takie same wnioski. Proszę zapamiętać prostą różnicę: współcytowanie bada to, co jest cytowane razem; sprzężenie bada to, co cytuje wspólne źródła.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Dwie prace odwołują się do wspólnego źródła.

Porównaj z odwróconą logiką współcytowania.

- A i B cytują X
- A–B: jedna jednostka sprzężenia
- Pytanie: które prace korzystają ze wspólnej literatury?

### 29. 04 / Współautorstwo
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Współautorstwo jest najbardziej intuicyjnym typem sieci. Jeżeli Anna, Barbara i Cezary napisali jeden artykuł, otrzymujemy trzy pary współautorów. Przy pięciu autorach takich par będzie dziesięć.

Pełne liczenie dodaje każdej parze jedno zdarzenie współpracy, dlatego wielkie zespoły mogą silnie wpływać na obraz grafu. Metody liczenia ułamkowego zmniejszają ten efekt, przy czym ich dokładna definicja zależy od narzędzia. Musimy także poprawnie rozpoznawać osoby, ponieważ jednakowe nazwisko i inicjały nie wystarczają do potwierdzenia tożsamości.

W praktyce pomagają identyfikatory autorów, ORCID, afiliacje i historia publikacji. Jeśli w naszym eksporcie dostępni są tylko autorzy, taka mapa może być pierwszą metodą, którą VOSviewer pozwoli wykonać. Nie oznacza to, że współautorstwo jest jedyną możliwą analizą całego obszaru.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Wspólny artykuł tworzy relację autorów.

Pełne liczenie i ułamkowe: publikacja wieloautorska ma inny wpływ.

- Węzły = autorzy, instytucje, kraje
- Waga = liczba wspólnych publikacji
- Pytanie: gdzie są mosty współpracy?

### 30. 05 / Współwystępowanie
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Współwystępowanie bada wspólną obecność terminów w zdefiniowanej jednostce, na przykład w rekordzie publikacji. Wyobraźmy sobie artykuł ze słowami AI, education i assessment. Tworzymy trzy pary terminów, a każdej przypisujemy jedno wystąpienie.

Gdy AI i assessment pojawiają się razem w kolejnych dwóch pracach, ich waga rośnie do trzech. Technicznie możemy zbudować binarną macierz dokument–termin, w której jedynka oznacza obecność terminu, i pomnożyć jej transpozycję przez nią samą. Elementy poza przekątną będą wtedy liczbami wspólnych wystąpień.

Przekątna zawiera częstości terminów, a nie krawędzie między różnymi pojęciami. To zadanie można wykonać NumPy i Pandas, a graf narysować w NetworkX. Pamiętajmy, że wspólne występowanie nie oznacza synonimii ani związku przyczynowego.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Terminy spotykają się w tym samym rekordzie.

Nie myl współwystępowania z tożsamością semantyczną.

- Węzły = słowa kluczowe lub terminy
- Waga = liczba wspólnych rekordów
- Pytanie: jakie tematy układają się w klastry?

### 31. Metryki sieci
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Poznaliśmy konstrukcję grafu, teraz zastanówmy się, jak opisać jego strukturę liczbami. Degree, czyli stopień węzła, określa liczbę jego sąsiadów. Strength, czyli siła węzła w grafie ważonym, sumuje wagi połączeń.

Betweenness centrality opisuje udział węzła w najkrótszych ścieżkach pomiędzy innymi węzłami. Badacz może mieć niewiele współpracowników, a mimo to łączyć dwie odrębne grupy. Jeśli wagi oznaczają siłę współpracy, nie należy bez zastanowienia traktować ich jako długości ścieżki; można rozważyć odwrotność dodatniej wagi jako koszt.

Trzeba także zapisać, czy centralność jest normalizowana i czy graf jest skierowany. Program NetworkX może obliczyć te miary, ale my musimy zdefiniować ich sens. Żadna pojedyncza centralność nie jest bezpośrednią miarą jakości naukowca.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Wielkość węzła i siła powiązania to różne rzeczy.

Na przykładzie trzech klastrów wskaż węzeł łączący obszary.

- Degree: liczba sąsiadów
- Strength: suma wag krawędzi
- Betweenness: pośrednictwo w ścieżkach

### 32. Jak czytać mapę?
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Na mapie sieciowej wielkość węzła zwykle odpowiada wybranej wadze obiektu. Grubość linii może przedstawiać siłę relacji. Kolory w widoku klastrów rozróżniają społeczności wykryte przez algorytm, a w widoku nakładkowym mogą kodować rok lub inny wskaźnik.

Bliskość punktów wynika z algorytmu rozmieszczenia i przybliża strukturę powiązań, ale nie jest automatycznie skalą liczbową. Osie pozioma i pionowa najczęściej nie mają samodzielnego znaczenia merytorycznego. Brak widocznej linii może wynikać z filtra wyświetlania, a nie braku relacji w pełnych danych.

Kiedy zobaczycie mapę w artykule, najpierw przeczytajcie podpis i sprawdźcie ustawienia. Dopiero potem próbujcie nazwać jej klastry.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Kolor, rozmiar i odległość wymagają legendy.

Wyjaśnij że osie układu sieci zwykle nie mają jednostek.

- Rozmiar: wybrana miara węzła
- Kolor: klaster albo wartość overlay
- Odległość: przybliżona relacja w układzie

### 33. Pułapka: duży ≠ ważny
**Blok czasowy:** 09:50–10:40 (skrócona demonstracja)

**Mów:**

Jedną z najczęstszych pułapek jest utożsamianie wielkości z ważnością. Praca opublikowana dziesięć lat temu miała więcej czasu na zgromadzenie cytowań niż artykuł opublikowany wczoraj. W różnych dyscyplinach istnieją różne zwyczaje cytowania i wielkości zespołów.

Baza może także lepiej pokrywać czasopisma anglojęzyczne niż lokalne publikacje. Mały węzeł może reprezentować niszowy, nowy albo po prostu słabiej indeksowany obszar. Duży węzeł może wynikać z szerokiego terminu, takiego jak education, który pojawia się w wielu kontekstach.

Nie wolno więc automatycznie usuwać małych węzłów i ogłaszać, że pozostałe reprezentują całą dziedzinę. Przy każdej interpretacji będziemy wskazywać, jaki dobór danych i próg doprowadziły do wyniku.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Metryka to ślad aktywności, nie wyrok.

Pytanie: czy izolowany temat jest nieistotny, czy źle wyszukany?

- Cytowania zależą od wieku i dyscypliny
- Bazy mają różne pokrycie języków i źródeł
- Progi i normalizacja zmieniają obraz

### 34. LAB 01 / Graf na kartce
**Blok czasowy:** 10:40–11:00

**Mów:**

Teraz odkładamy na chwilę komputer. Mamy trzy prace oznaczone A, B, C i trzy cytowane źródła X, Y, Z. Najpierw przepiszcie relacje z karty ćwiczenia jako strzałki.

Następnie zbudujcie sieć współcytowania, łącząc źródła cytowane razem w pojedynczej pracy. W drugim grafie zastosujcie sprzężenie bibliograficzne, czyli połączcie prace mające wspólne źródło. Przy każdej linii zapiszcie wagę wynikającą z liczby wspólnych zdarzeń.

Nie korzystamy jeszcze z GPT, bo chcemy samodzielnie zrozumieć regułę. Po kilku minutach porównamy wyniki i poprosimy AI o obliczenie tej samej macierzy. Jeżeli wynik się różni, nie przyjmujemy automatycznie odpowiedzi programu, lecz sprawdzamy definicję relacji.

**Notatki realizacyjne (z pierwotnego scenariusza):**

20 min • pięć par

Klucz: współcytowania XY, XZ, YZ po 1; sprzężenia AB, AC, BC po 1.

- A cytuje X,Y; B cytuje X,Z; C cytuje Y,Z
- Wyznacz współcytowania i sprzężenia bibliograficzne
- Zapisz listę krawędzi oraz ich wagi

### 35. Od pytania do mapy
**Blok czasowy:** 10:40–11:00

**Mów:**

Mamy już język pozwalający opisać sieć, teraz uporządkujmy całą procedurę. Najpierw formułujemy pytanie badawcze, później ustalamy kryteria doboru publikacji. Wybieramy bazę, zapisujemy zapytanie i określamy zakres lat.

Następnie eksportujemy pola potrzebne do wybranej relacji i sprawdzamy ich kompletność. Dopiero na tym etapie budujemy graf. Wynik interpretujemy w odniesieniu do pierwotnego pytania, a nie w oderwaniu od niego.

Jeżeli obserwacja budzi wątpliwości, możemy wrócić do wcześniejszego etapu, zmienić parametr i porównać wyniki. Po przerwie wykonamy właśnie ten proces na danych bibliograficznych.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Mapa zaczyna się przed eksportem.

Zakończ blok 1; 11:00–11:15 przerwa.

- Pytanie → strategia wyszukiwania
- Korpus → czyszczenie → graf
- Wizualizacja → interpretacja → walidacja

### 36. 02 / ŹRÓDŁA DANYCH
**Blok czasowy:** 11:15–11:45

**Mów:**

Wracamy po przerwie i przechodzimy do rzeczywistych danych. Do tej pory mieliśmy prosty, kontrolowany świat, w którym znaliśmy wszystkie relacje. Teraz będziemy pracować z bazami zawierającymi miliony rekordów, ale żadna z nich nie jest kompletną kopią nauki.

Każdy indeks ma własne zasady doboru źródeł, aktualizacji i opisu dokumentów. Dlatego dwa poprawnie wykonane wyszukiwania mogą dać różne wyniki. Naszym zadaniem jest zachowanie informacji o tym, skąd pochodzi każdy rekord i w jaki sposób trafił do analizy.

Nie zaczniemy od eksportowania wszystkiego, co uda nam się znaleźć. Najpierw sprawdzimy trafność zapytania i kompletność metadanych.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Metadane nie są neutralnym obrazem rzeczywistości.

11:15–14:15.

- Scopus i Web of Science
- OpenAlex, Crossref, PubMed
- Zasady jakości i legalnego użycia

### 37. EKOSYSTEM DANYCH NAUKOWYCH (plansza wizualna)
**Blok czasowy:** 11:15–11:45 (bez wydłużania bloku)

**Mów:**

Na tej ilustracji widzimy ekosystem, w którym informacja przepływa między źródłami, identyfikatorami, narzędziami oraz użytkownikiem. Nie traktujmy jednak tej planszy jako schematu rzeczywiście działającej integracji. Scopus i Web of Science mogą dostarczyć nam rekordy bibliograficzne.

Crossref pomaga łączyć metadane związane z DOI, a ORCID i ROR wspierają identyfikację osób i instytucji. Python może przetwarzać dane, VOSviewer może tworzyć wybrane sieci, a model językowy pomaga projektować i interpretować analizę. Przejścia pomiędzy narzędziami mogą odbywać się przez pliki, ręcznie lub przez dostępne API.

Proszę zwrócić uwagę, że na każdym etapie musimy wiedzieć, jakie uprawnienia mamy do danych. To nie jest jeden wielki system automatycznie udostępniający wszystko każdemu użytkownikowi.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Wskaż po lewej publikacje, autorów, instytucje i identyfikatory. Po prawej rozkłady oraz grafy. Zapytaj, co tracimy, jeżeli zabraknie cytowanych źródeł.

### 38. Mapa ekosystemu danych
**Blok czasowy:** 11:15–11:45

**Mów:**

Zacznijmy od uporządkowania ról poszczególnych źródeł. Scopus oraz Web of Science indeksują publikacje, umożliwiają wyszukiwanie i dostarczają informacji bibliograficznych oraz cytowaniowych w zakresie swoich zasobów. Repozytorium może natomiast udostępniać teksty lub inne obiekty badawcze, a nie tylko ich opisy.

Crossref umożliwia wyszukiwanie metadanych powiązanych z DOI. ORCID dostarcza identyfikatorów badaczy, a ROR identyfikatorów organizacji badawczych. OpenAlex reprezentuje powiązania między pracami, autorami, instytucjami i innymi elementami ekosystemu nauki.

W praktyce możemy korzystać z kilku takich źródeł naraz, ale wtedy musimy określić reguły łączenia rekordów. Proszę podać przykład sytuacji, w której sam tytuł publikacji nie wystarczy do jednoznacznego jej rozpoznania.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Indeksy, rejestry identyfikatorów i repozytoria.

Podkreśl, że Crossref i OpenAlex nie są równoważne Scopus.

- Indeksy: Scopus, WoS, OpenAlex, PubMed
- Identyfikatory: Crossref / DOI, ORCID, ROR
- Repozytoria: arXiv, Zenodo, Europe PMC

### 39. Dostęp przez UŁ
**Blok czasowy:** 11:15–11:45

**Mów:**

Teraz pokażę Państwu, jak korzystać z dostępu zapewnianego przez bibliotekę. Otwieramy stronę zasobów elektronicznych UŁ i wybieramy właściwą ścieżkę dostępu. Przy pracy spoza sieci uczelni może być potrzebne uwierzytelnienie przez rozwiązanie instytucjonalne.

Dostęp do samej bazy i możliwość eksportowania wyników to niekoniecznie te same uprawnienia; eksport może wymagać dodatkowego konta użytkownika. Nie udostępniamy sobie haseł ani nie próbujemy omijać ograniczeń. Jeżeli ktoś nie uzyska dostępu, pracuje z drugą osobą albo korzysta z przygotowanego zbioru szkoleniowego.

Sprawdzamy również, czy dostęp do Scopus AI jest aktywny dla naszego konta, ponieważ sam dostęp do Scopusa nie przesądza o dostępności wszystkich modułów. Pamiętajmy, że dostęp do interfejsu nie oznacza automatycznie dostępu do API ani zgody na przekazywanie danych do zewnętrznych usług.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Najpierw sprawdź uprawnienia biblioteczne.

Mail 7.12: czasowe uprawnienia po aktywacji; nie potwierdzono indywidualnego logowania.

- inter.lib.uni.lodz.pl/alt_zasoby/
- W sieci UŁ wybierz dostęp z sieci; poza nią ścieżkę zdalną
- Jeśli konto nie działa: poproś o eksport, nie o cudze hasło

### 40. Jeden temat, dwie bazy
**Blok czasowy:** 11:15–11:45

**Mów:**

Ustalimy teraz wspólny temat, żeby wyniki poszczególnych par można było sensownie porównać. Interesuje nas zastosowanie generatywnej sztucznej inteligencji w szkolnictwie wyższym i bibliotekach akademickich. Zapisujemy dwa zbiory pojęć: pierwszy dotyczy generatywnej AI i modeli językowych, drugi edukacji wyższej lub bibliotek.

W pierwotnym scenariuszu przyjęliśmy lata 2020–2026 oraz typy Article i Review. Możemy zrobić także osobny wariant dla lat 2023–2026, ale zapisujemy go jako inną kwerendę, a nie cichą zmianę kryteriów. Zdecydujemy, czy pobieramy wszystkie dostępne rekordy w granicach uprawnień, czy próbę o określonej wielkości.

W przypadku próby zapisujemy także sposób sortowania, ponieważ pierwsze 200 najnowszych prac to nie to samo co pierwsze 200 najczęściej cytowanych. Na końcu będziemy wiedzieć, z jakiego dokładnie zbioru powstała mapa.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Generatywna AI w szkolnictwie wyższym i bibliotekach.

Dyskusja: wpływ sortowania, zakresu i niepełnego 2026.

- Zakres: 2020–2026, artykuły i przeglądy
- Zachowaj datę, filtr, typ bazy i pełne zapytanie
- Pobierz próbkę 100–300 rekordów według jawnej reguły

### 41. Scopus / wyszukiwanie
**Blok czasowy:** 11:45–12:30

**Mów:**

Otwieram Scopus i przechodzę do wyszukiwania zaawansowanego. Wkleję zapytanie ze slajdu: TITLE-ABS-KEY(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*")). TITLE-ABS-KEY wskazuje pola tytułu, abstraktu i słów kluczowych, w których chcemy wyszukiwać.

Operator OR pozwala uwzględnić alternatywne określenia tego samego obszaru, natomiast AND wymaga powiązania obu obszarów. Nawiasy określają kolejność logiczną, a znak gwiazdki umożliwia objęcie wariantów wyrazu zgodnie z regułami wyszukiwarki. Teraz ustawiam przewidziane filtry i zapisuję rzeczywistą liczbę rezultatów oraz datę.

Warto porównać tę metodę z Scopus AI: tam pytamy językiem naturalnym, na przykład o główne trendy generatywnej AI w szkolnictwie wyższym. Otrzymana synteza i cytowane źródła mogą pomóc dopracować słownik wyszukiwawczy, ale nie są automatycznie identycznym korpusem jak wynik naszej kwerendy. Do odtwarzalnej mapy zachowujemy więc jawne zapytanie bibliograficzne oraz jego parametry.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Advanced document search

11:45–12:30. Jeśli parser nie obsłuży zapytania, podziel na frazy i połącz w UI.

- TITLE-ABS-KEY(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*"))
- Filtr lat 2020–2026 i typ Article / Review
- Zapisz liczbę wyników oraz kryteria

**Demonstracja dodatkowa Scopus AI (jeśli moduł jest dostępny):**

```text
What are the main research trends, emerging topics, interdisciplinary connections and research gaps in generative artificial intelligence in higher education between 2023 and 2026?
```

Powiedz: „Sprawdźmy odnośniki do publikacji, a jeśli dostępna jest mapa pojęć, zobaczmy, co opisuje. Nie utożsamiamy tej mapy z siecią obliczoną z naszego eksportu.” To rozszerzenie nie zastępuje udokumentowanej kwerendy w Scopus.

### 42. Scopus / analiza wyników
**Blok czasowy:** 11:45–12:30

**Mów:**

Mamy wyniki, ale nie zaczynamy jeszcze eksportu. Najpierw oglądamy rozkład publikacji według lat, źródeł i innych dostępnych kategorii. Zwróćmy uwagę, że ostatni rok może być niepełny, a indeksowanie części publikacji może następować z opóźnieniem.

Następnie otwieramy dziesięć rekordów i sprawdzamy, czy faktycznie dotyczą naszego problemu badawczego. Jeśli w tytule pojawia się AI, ale publikacja dotyczy wyłącznie szkolnictwa podstawowego, może to być wynik zbyt szerokiej strategii. Ocena dziesięciu rekordów jest kontrolą orientacyjną, a nie pełnym oszacowaniem trafności całego zbioru.

Możemy poprosić Scopus AI o propozycje pokrewnych pojęć, następnie sami sprawdzić, czy warto dodać je do kwerendy. Nie będziemy jednak traktować listy tematów wygenerowanej przez AI jako dowodu, że wszystkie te tematy dominują w naszym korpusie. Najważniejsze jest udokumentowanie decyzji, zanim zobaczymy gotowy graf.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zanim pobierzesz, spójrz na rozkład.

Nie porównuj cytowań bez uwzględnienia wieku rekordów.

- Analyze search results: lata i źródła
- Sprawdź autorów, afiliacje i dziedziny
- Przejrzyj 10 rekordów i oceń trafność

### 43. Scopus / eksport
**Blok czasowy:** 11:45–12:30

**Mów:**

Teraz zaznaczam wybrany zestaw rekordów i przechodzę do eksportu. Wybieram CSV, ponieważ jest to format tabelaryczny, który można później analizować między innymi w Pandas i w odpowiednim trybie importu VOSviewera. Musimy świadomie wybrać kategorie metadanych: autorów, tytuły, lata, identyfikatory, słowa kluczowe, afiliacje i abstrakty, jeśli są potrzebne i dostępne.

Do analiz cytowań, współcytowań oraz sprzężenia nie wystarczy sama liczba Cited by; potrzebna jest odpowiednia informacja o referencjach. Po pobraniu otwieram kopię pliku lub podgląd tekstowy i sprawdzam nagłówek, liczbę rekordów oraz obecność danych w potrzebnych kolumnach. Jeżeli interfejs ogranicza wielkość eksportu, możemy pracować na partiach, zgodnie z licencją i bez obchodzenia limitów.

Zapisuję plik w folderze raw i nie zmieniam go. Jeśli VOSviewer później wyszarzy część analiz, w pierwszej kolejności sprawdzimy format oraz zawartość eksportu, zamiast reinstalować program. Plik subskrypcyjny pozostaje lokalnie, dopóki nie potwierdzimy prawa do przekazania go zewnętrznemu modelowi.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zachowaj surowy plik przed modyfikacją.

Dla map cytowań, sprzężeń i współcytowań potrzebne są referencje.

- Zaznacz próbkę → Export → CSV
- Zaznacz metadane, abstrakty, keywords, afiliacje i references jeśli dostępne
- Zapisz scopus_raw.csv; odnotuj ograniczenia eksportu

### 44. LAB 02 / Scopus
**Blok czasowy:** 11:45–12:30

**Mów:**

Teraz wykonajcie wyszukiwanie samodzielnie w parach. Jedna osoba odpowiada za obsługę Scopusa, druga zapisuje dokładną kwerendę, filtry i liczbę rezultatów. Następnie usuńcie z pierwszej grupy wyrażeń alternatywę ChatGPT, zachowując pozostałe warunki.

Porównajcie wynik z pierwotną kwerendą. Zastanówcie się, czy zmiana liczby wyników idzie w parze ze zmianą ich trafności; samo zmniejszenie zbioru nie oznacza poprawy. Wybierzcie próbkę i zapiszcie ją w osobnym pliku CSV, tak aby nie nadpisać pierwszego eksportu.

Zapiszcie sposób doboru próby i sprawdźcie, czy występują pola niezbędne do wybranej analizy. Dla każdej pary poprawny wynik może być inny ze względu na dostęp, filtry i moment wyszukiwania. Ocenimy nie tylko wynik liczbowy, lecz także jakość dokumentacji.

**Notatki realizacyjne (z pierwotnego scenariusza):**

45 min wraz z pokazem

W parach jedna osoba operuje, druga dokumentuje.

- Wykonaj zapytanie i porównaj wariant bez ChatGPT
- Zapisz liczbę wyników i 10 ocen trafności
- Wyeksportuj próbkę, sprawdź dostępność references

### 45. Web of Science / wyszukiwanie
**Blok czasowy:** 12:30–13:15

**Mów:**

Przechodzimy teraz do Web of Science. Wybieram Core Collection i wyszukiwanie zaawansowane, zapisując zakres dostępnych indeksów. Wprowadzam analogiczne zapytanie z użyciem pola TS.

TS oznacza wyszukiwanie tematyczne i obejmuje między innymi Keywords Plus, dlatego jego zakres nie jest dokładnie taki sam jak TITLE-ABS-KEY w Scopusie. Staramy się utrzymać porównywalny przedział lat i typy publikacji. Nie oczekujemy jednak, że obie bazy zwrócą identyczną liczbę rekordów.

Przy rozbieżności najpierw sprawdzamy zakres indeksowania, definicje pól i filtry. Możemy również porównać kilka konkretnych publikacji, zamiast wyłącznie zestawiać sumy. W ten sposób odróżnimy różnice wynikające z metodologii od ewentualnego błędu wyszukiwania.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Core Collection • Advanced Search

TS obejmuje m.in. Keywords Plus; nie jest identyczne z TITLE-ABS-KEY.

- TS=(("generative AI" OR "large language model*" OR ChatGPT) AND ("higher education" OR "academic librar*"))
- Filtr 2020–2026, Article / Review
- Zapisz wybrane indeksy i liczbę wyników

### 46. Web of Science / eksport
**Blok czasowy:** 12:30–13:15

**Mów:**

W Web of Science wybieram eksport w formacie Plain Text i, jeśli jest dostępny, zakres Full Record and Cited References. Nie konwertujemy na siłę tego pliku do CSV, ponieważ VOSviewer może odczytywać odpowiedni format źródłowy bezpośrednio. Otworzę teraz kopię eksportu w zwykłym edytorze tekstu.

Zobaczymy, że poszczególne linie mają znaczniki identyfikujące pola rekordu. AU oznacza autorów, TI tytuł, PY rok publikacji, DI DOI, DE słowa kluczowe autora, a CR cytowane referencje. Brak pola CR nie oznacza automatycznie braku bibliografii w publikacji.

Może wynikać z wybranego eksportu, pokrycia bazy lub niekompletnych metadanych. Zapisujemy surowy plik oddzielnie i odnotowujemy, jaki wariant eksportu wybraliśmy. To będzie ważne przy porównaniu możliwości mapowania w obu źródłach.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Pełny rekord oraz cytowane źródła.

12:30–13:15. Pokaż pola AU, TI, PY, DI, DE, CR w pliku tekstowym.

- Export → Plain Text File
- Record Content: Full Record and Cited References
- Zapisz wos_raw.txt; przy limitach użyj partii bez nakładania

### 47. LAB 03 / porównanie baz
**Blok czasowy:** 12:30–13:15

**Mów:**

Teraz chcę, żeby każda para porównała pięć publikacji w obu bazach. Najpierw wybierzcie DOI z jednego zbioru i spróbujcie odnaleźć je w drugim. Jeśli DOI nie ma w rekordzie lub wyszukiwanie go nie zwraca, użyjcie tytułu, roku oraz danych autorów.

Nie uznawajcie automatycznie podobnego tytułu za potwierdzenie tożsamości dokumentu. Zapiszcie, które rekordy udało się potwierdzić, których nie znaleziono, a które pozostają niejednoznaczne. Sprawdźcie również, czy ten sam artykuł ma w obu bazach identyczną liczbę cytowań.

Różnice mogą wynikać z zakresu indeksowanych dokumentów i czasu aktualizacji. Nie wyciągamy na podstawie pięciu przykładów wniosku, że jedna baza jest ogólnie lepsza. Celem jest zrozumienie, jak dobór źródła może zmienić późniejszą mapę.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Dwie bazy, dwa obrazy tego samego tematu.

Nie sumuj wyników bez deduplikacji; brak w bazie nie oznacza braku publikacji.

- Porównaj liczebność, lata i 10 tytułów
- Sprawdź 5 DOI w obu bazach
- Zapisz co różni zakres i sposób indeksowania

### 48. OpenAlex / otwarty graf nauki
**Blok czasowy:** 13:15–13:45

**Mów:**

OpenAlex jest kolejnym źródłem danych o strukturze nauki. Możemy korzystać z interfejsu wyszukiwania, ale interesująca jest również możliwość komunikacji programowej przez API. API to określony sposób, w jaki jeden program może poprosić drugi o dane.

Pokażę małe zapytanie o pięć rekordów; jeżeli wymagane jest uwierzytelnienie, użyjemy własnego uprawnionego dostępu zgodnie z dokumentacją. Odpowiedź w formacie JSON składa się z pól, wartości, list i obiektów. Odszukamy identyfikator pracy, DOI, tytuł, rok, liczbę cytowań i listę referencji, o ile są dostępne.

W Pythonie można przetworzyć taki obiekt do tabeli za pomocą standardowej obsługi JSON oraz Pandas. Nie musimy teraz pobierać tysięcy rekordów: pięć wystarczy, żeby zobaczyć mechanizm. Jeśli dostęp nie działa, pokażę przykładową strukturę JSON offline i wyraźnie oznaczę ją jako przykład, nie jako aktualną odpowiedź serwera.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Przejście od interfejsu do API.

13:15–13:45. Podstawowe zapytania mogą działać bez klucza; konto/klucz zależy od limitów.

- openalex.org • wyszukiwarka publiczna
- api.openalex.org/works • search, filter, per_page
- Klucz i limity zgodnie z help.openalex.org/api/authentication/

### 49. Crossref / DOI jako kotwica
**Blok czasowy:** 13:15–13:45

**Mów:**

Crossref jest szczególnie ważny, gdy pracujemy z identyfikatorami DOI oraz metadanymi publikacji. DOI pozwala powiązać rekordy odnoszące się do tego samego zidentyfikowanego obiektu, nawet jeśli ich formaty opisu są nieco odmienne. Otworzę przykładowe małe zapytanie i pokażę pole DOI, tytuł, informacje o wydawcy oraz dostępne referencje.

Nie wszystkie pola są kompletne w każdym rekordzie, ponieważ zakres metadanych zależy między innymi od informacji przekazanych do systemu. Pusta lista reference nie daje nam podstawy do twierdzenia, że autor niczego nie cytował. Możemy odpytać Crossref o konkretny DOI, aby zweryfikować metadane, a nie prosić model językowy o ich odgadnięcie.

W Pythonie zapisujemy uzyskane dane wraz z informacją o źródle i dacie pobrania. Takie podejście jest przydatne podczas deduplikacji oraz weryfikacji cytowań wygenerowanych przez AI.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Metadane rejestrowane przez wydawców.

Otwórz URL w przeglądarce; JSON nie jest plikiem CSV do bezpośredniego importu Scopus.

- api.crossref.org/works?query=generative%20AI&rows=5
- Pola: DOI, title, author, issued, reference
- Brak references nie oznacza braku bibliografii w publikacji

### 50. Inne źródła otwarte
**Blok czasowy:** 13:15–13:45

**Mów:**

Nie istnieje jedna baza idealna dla wszystkich dyscyplin. PubMed i Europe PMC są szczególnie przydatne w obszarze biomedycyny, natomiast arXiv udostępnia preprinty w szeregu dziedzin, między innymi fizyce i informatyce. Preprint i recenzowana wersja artykułu mogą mieć ze sobą związek, ale nie należy automatycznie uznawać ich za ten sam rekord analityczny.

ORCID może pomóc odróżniać badaczy o takich samych nazwiskach, a ROR wspiera normalizację nazw organizacji. Nie każdy rekord ma jednak takie identyfikatory, a sam ich brak nie oznacza błędu. Dobierając źródło, uwzględniamy pytanie, dyscyplinę, zakres oraz warunki wykorzystania danych.

Przy łączeniu kilku baz musimy zachować pochodzenie metadanych i spójne zasady identyfikacji. W przeciwnym razie większa liczba źródeł może zwiększyć liczbę błędów zamiast poprawić jakość analizy.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Dobierz źródło do dyscypliny.

Zwróć uwagę na licencje i różny charakter rekordów.

- PubMed / Europe PMC: biomedycyna
- arXiv: preprinty, AI i fizyka
- ORCID / ROR: rozróżnianie osób i instytucji

### 51. Schemat danych
**Blok czasowy:** 13:15–13:45

**Mów:**

Spójrzmy teraz na dane jak na tabelę, którą będzie analizować Python. Jeden wiersz reprezentuje dokument, a kolumny przechowują jego cechy. Do identyfikacji przydaje się DOI albo identyfikator źródłowy, do analizy czasu potrzebujemy roku, a do współautorstwa listy autorów.

Do mapy terminów wykorzystamy słowa kluczowe, a do sieci referencyjnych odpowiednie listy cytowanych prac. Kolumna Cited by jest liczbą, natomiast References może zawierać wiele wartości powiązanych z konkretnymi dokumentami. Te dwa pola nie są wzajemnie zamienne.

Pandas pozwala sprawdzić liczbę wierszy, nazwy kolumn, typy danych oraz braki. Jeżeli w pojedynczej komórce znajduje się kilku autorów rozdzielonych separatorem, musimy poprawnie rozdzielić ich listę przed budową grafu. Zanim poprosimy AI o analizę, powinniśmy jej przekazać opis schematu, zamiast zakładać, że odgadnie znaczenie każdej kolumny.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Co musi znaleźć się w tabeli?

Cited by to liczba przychodzących cytowań, references to lista wychodzących.

- ID, DOI, tytuł, rok, źródło
- Autorzy, afiliacje, słowa kluczowe, abstrakt
- Cited references oraz cytowania (różne pola!)

### 52. OD CHAOSU DO STRUKTURY (plansza wizualna)
**Blok czasowy:** 13:15–13:45 (bez wydłużania bloku)

**Mów:**

Ta ilustracja pokazuje przejście od nieuporządkowanych informacji do zdefiniowanej struktury. W prawdziwych danych spotkamy różne warianty nazw instytucji, brakujące lata, puste identyfikatory i podobne tytuły. Poproszę Państwa o wskazanie trzech przykładów problemów jakościowych, które mogą wpłynąć na mapę.

Jeżeli jedna uczelnia występuje pod trzema nazwami, algorytm może utworzyć trzy osobne węzły zamiast jednego. Jeżeli natomiast pochopnie połączymy dwie różne osoby o podobnym nazwisku, utworzymy fałszywe relacje współpracy. Sztuczna inteligencja może proponować kandydatów do normalizacji, ale nie powinna samodzielnie rozstrzygać wszystkich niejednoznaczności.

Dlatego zapisujemy osobno dane surowe, dane oczyszczone i dziennik zmian. Jakość mapy jest pochodną zarówno jakości źródła, jak i decyzji podjętych podczas przygotowania danych.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Poproś o znalezienie trzech problemów w lewej części. Wyjaśnij, że podobne nazwiska nie wystarczą do utożsamienia autorów; AI proponuje dopasowanie, człowiek zatwierdza.

### 53. Deduplikacja nie jest kosmetyką
**Blok czasowy:** 13:45–14:15

**Mów:**

Deduplikacja nie polega na skasowaniu wszystkiego, co wygląda podobnie. Zaczynamy od normalizacji istniejących DOI, usuwając zbędne spacje i ujednolicając zapis prefiksu. Rekordy z tym samym prawidłowym DOI mogą być kandydatami do połączenia, ale sprawdzamy także zgodność pozostałych danych.

Kiedy DOI brakuje, porównujemy znormalizowane tytuły, lata i autorów. Podobieństwo tekstowe jest wskazówką, nie ostatecznym dowodem. Preprint, wersja konferencyjna i późniejsza publikacja czasopismowa mogą mieć bardzo podobne tytuły, a jednak reprezentować różne obiekty.

Zastanówmy się, czy dla naszego pytania traktujemy je osobno, czy łączymy na poziomie wersji jednej pracy, i zapiszmy tę regułę. W wyniku chcemy otrzymać nie tylko oczyszczony zbiór, ale także tabelę wskazującą, które rekordy połączyliśmy i dlaczego. Pandas pozwala łatwo pokazać liczbę rekordów przed i po, lecz odpowiedzialność za przyjętą regułę pozostaje po naszej stronie.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Jedna praca w dwóch bazach może stać się dwoma węzłami.

Nie łącz preprintu i wersji wydawcy automatycznie.

- DOI: lowercase, usuń https://doi.org/ i spacje
- Bez DOI: tytuł + rok jako kandydat do weryfikacji
- Zachowaj źródła, log i decyzje łączenia

### 54. Normalizacja i NLP
**Blok czasowy:** 13:45–14:15

**Mów:**

Normalizacja dotyczy również słownictwa. GenAI oraz generative AI mogą w określonym korpusie oznaczać to samo, ale powinniśmy tę decyzję świadomie zatwierdzić. Przekształcenie wszystkich terminów do małych liter lub usunięcie nadmiarowych spacji jest prostą operacją techniczną.

Łączenie pojęć na podstawie znaczenia jest już decyzją semantyczną. NLP, czyli przetwarzanie języka naturalnego, obejmuje między innymi tokenizację, analizę terminów, reprezentację tekstu i podobieństwo semantyczne. Model językowy może przygotować propozycję słownika, na przykład wskazać prawdopodobne synonimy.

Nie możemy jednak bez sprawdzenia połączyć pojęć AI literacy i digital literacy, ponieważ ich zakresy nie muszą być identyczne. Podobnie nazwy instytucji weryfikujemy z użyciem identyfikatorów lub wiarygodnych źródeł. W końcowym raporcie zachowamy zarówno pierwotne wartości, jak i zaakceptowane reguły normalizacji.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Porządkuj nazwy, nie usuwaj znaczeń.

Wprowadź słownik; AI jedynie proponuje, człowiek zatwierdza.

- GenAI → generative AI (zweryfikowana reguła)
- U. Przykładowy A → Uniwersytet Przykładowy A
- ORCID / ROR + kontrola konfliktów nazw

### 55. LAB 04 / audyt danych w AI
**Blok czasowy:** 13:45–14:15

**Mów:**

Teraz przejdziemy do kontrolowanego audytu danych w ChatGPT. W tym zadaniu korzystamy z korpusu syntetycznego, a nie z pliku subskrypcyjnego. Załączcie plik korpus_syntetyczny.csv i poproście o wykonanie kodu Python z wykorzystaniem Pandas.

Najpierw interesuje nas liczba wierszy, kolumny, liczba brakujących wartości i kandydaci na duplikaty. Dopiero po pokazaniu tych wyników model może zaproponować reguły naprawy. Niech wygeneruje tabelę przed i po oraz listę rekordów, które wymagają decyzji człowieka.

Jeżeli DOI brakuje, zostawiamy brak, a nie generujemy prawdopodobnie wyglądającego identyfikatora. Sprawdzimy również, czy po deduplikacji nie zniknęły prawidłowe rekordy. Na końcu zapiszcie raport jakości i ewentualny oczyszczony plik pod nową nazwą.

Zmienimy się rolami: osoba, która dotąd obsługiwała komputer, niech teraz skontroluje odpowiedź modelu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

30 min • korpus syntetyczny

13:45–14:15. Klucz: 124 wiersze, 4 celowe duplikaty, po jednym braku roku, afiliacji, keywords i cited_by; wszystkie DOI puste celowo.

- Wczytaj korpus_syntetyczny.csv i policz braki
- Wskaż kandydatów na duplikaty oraz warianty nazw
- Wyeksportuj raport jakości; nie wymyślaj brakujących pól

### 56. Prompt: audyt, nie fantazja
**Blok czasowy:** 13:45–14:15

**Mów:**

Chcę teraz pokazać różnicę pomiędzy proszeniem AI o opinię o danych a zlecaniem jej audytu. Jeśli napiszę tylko: Popraw ten plik, model może zastosować założenia, których nie widzę. Jeśli natomiast określę konkretne reguły oraz wymagane tabele wynikowe, mam możliwość sprawdzenia procesu.

Poproszę o wykonany kod Python, a nie o sam opis tego, co należałoby zrobić. Następnie zażądam liczby rekordów przed i po każdej operacji oraz listy usuwanych wierszy. Model ma zaznaczyć miejsca, w których potrzebuje decyzji użytkownika.

Nie wolno mu uzupełniać DOI, cytowań ani autorów bez źródła. Porównamy odpowiedź z kluczem dla naszego kontrolowanego zbioru, a nie z wyobrażeniem, że ładny raport musi być poprawny. Po przerwie wykorzystamy tak przygotowany sposób myślenia do analizy sieci.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Model wspiera pracę, ale nie jest źródłem faktów.

Pokaż różnicę między obliczeniami a opisem językowym. 14:15–15:00 przerwa.

- Użyj wyłącznie załączonego pliku i kodu Python.
- Podaj liczby przed/po, reguły i rekordy do ręcznej decyzji.
- Nie uzupełniaj DOI, autorów ani cytowań bez źródła.

### 57. 03 / PIERWSZA MAPA
**Blok czasowy:** 15:00–15:25

**Mów:**

Przed przerwą zajmowaliśmy się pozyskiwaniem i jakością danych. Teraz przekształcimy te dane w mapę relacji. Zaczniemy od VOSviewera, bo pozwala wykonywać wiele analiz bibliometrycznych bez pisania programu.

Potem przyjrzymy się temu samemu rodzajowi problemu od strony Python i GPT. Nie oczekujemy, że wszystkie narzędzia stworzą identyczne obrazy, ponieważ mogą inaczej normalizować relacje, grupować węzły i rozmieszczać je na ekranie. Interesuje nas zgodność definicji, danych i wartości, a nie identyczny kolor czy położenie punktu.

Przy każdym eksperymencie zapiszemy, jakie ustawienia wybraliśmy. To umożliwi odróżnienie rzeczywistej zmiany struktury od efektu zmiany parametru.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Od wierszy danych do struktury relacji.

15:00–17:00.

- VOSviewer • sieć współwystępowania
- Eksperyment z progami
- Interpretacja człowieka i AI

### 58. VOSviewer / przygotowanie
**Blok czasowy:** 15:00–15:25

**Mów:**

Uruchamiam VOSviewer na komputerze zgodnie z zasadami instalacji obowiązującymi w bibliotece. Wybieram Create, a następnie Create a map based on bibliographic data. Teraz wskazuję, że chcę odczytać dane z pliku bazy bibliograficznej.

Wybieram właściwy format, na przykład Scopus lub Web of Science, i wskazuję oryginalny eksport. To ważne, ponieważ zwykły CSV przygotowany w Excelu nie musi mieć struktury oczekiwanej przez program. Jeżeli kreator pozwoli mi wybrać tylko współautorstwo, sprawdzę, czy w pliku rzeczywiście znajdują się słowa kluczowe oraz referencje i czy import je rozpoznaje.

Wtedy mogę wykonać dostępną mapę współautorstwa, a brakujące analizy zademonstrować na odpowiednim zbiorze. Jeśli instalacja lub dostęp zawiedzie, użyjemy wcześniej przygotowanej sieci szkoleniowej albo notebooka offline. Wyraźnie odróżnimy wynik rzeczywistego importu Scopusa od gotowej syntetycznej sieci.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Wersja desktop • vosviewer.com/download

Jeśli brak aplikacji, użyj notebooka lub wcześniej wygenerowanej mapy.

- Uruchom aplikację zgodnie z systemem i polityką IT
- Create → map based on bibliographic data
- Wybierz Web of Science lub Scopus i wskaż oryginalny eksport

### 59. VOSviewer / parametry
**Blok czasowy:** 15:00–15:25

**Mów:**

W kreatorze wybieram Co-occurrence, jeśli eksport zawiera odpowiednie słowa kluczowe. Jednostką analizy są Author keywords, czyli słowa kluczowe przypisane przez autorów. Na pierwszy pokaz stosuję Full counting, żeby interpretacja liczby wspólnych wystąpień była bardziej intuicyjna.

Ustawiam minimalną liczbę wystąpień terminu na trzy lub pięć, zależnie od wielkości i jakości zbioru. Próg ten ogranicza listę terminów dopuszczonych do analizy, a nie bezpośrednio minimalną wagę krawędzi. Sprawdzam, ile elementów spełnia warunek, i przeglądam proponowaną listę.

Jeśli dostępne jest tylko współautorstwo, wybieram Authors i ustalam minimalną liczbę publikacji autora, nie próg słów kluczowych. Nie dobieram progu wyłącznie po to, aby obraz wyglądał imponująco. Na końcu zapisuję metodę liczenia, próg i wybór ewentualnej największej spójnej składowej, jeśli taki wybór się pojawi.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Każda decyzja jest częścią metody.

Jeżeli próbka jest mała, obniż próg. Nie wybieraj terminów tylko pod estetykę.

- Analysis: Co-occurrence; Unit: Author keywords
- Counting: Full counting na pierwszy pokaz
- Minimum occurrences: 3 lub 5; wybierz terminy i Finish

### 60. VOSviewer / trzy widoki
**Blok czasowy:** 15:00–15:25

**Mów:**

VOSviewer przedstawia sieć w kilku widokach, a każdy z nich odpowiada na nieco inne pytanie. Network Visualization pokazuje strukturę relacji oraz klastry, których kolory są oznaczeniami grup. Overlay Visualization pozwala pokolorować elementy według wybranej dodatkowej zmiennej, na przykład średniego roku publikacji, jeżeli taka informacja jest dostępna.

Kolor żółty w tym widoku nie musi oznaczać tego samego co żółty w widoku klastrów. Zawsze odczytujemy legendę. Density Visualization uwydatnia koncentrację elementów i ich wag w określonych obszarach mapy.

Zwiększenie rozmiaru etykiet czy zmiana skali wyświetlania nie musi oznaczać zmiany danych ani algorytmu klasteryzacji. Poproszę Państwa o opisanie jednej rzeczy, która jest dobrze widoczna w każdym z widoków, i jednej rzeczy, której nie można stamtąd wywnioskować. Dzięki temu nauczymy się wybierać wizualizację zgodnie z pytaniem, a nie wyłącznie ze względu na estetykę.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Jeden graf, różne pytania.

W overlay kolory nie oznaczają klastrów; pokaż legendę.

- Network: społeczności i relacje
- Overlay: np. średni rok publikacji
- Density: koncentracja węzłów i wag

### 61. Korpus szkoleniowy / mapa
**Blok czasowy:** 15:00–15:25

**Mów:**

Na tym slajdzie mamy sieć zbudowaną na kontrolowanych danych syntetycznych. Nie jest to mapa rzeczywistych publikacji ze Scopusa i nie została przedstawiona jako rezultat VOSviewera. Węzły reprezentują terminy, ich rozmiary odpowiadają częstości występowania, a krawędzie przedstawiają wspólne wystąpienia o wadze co najmniej pięć.

Kolory wynikają z algorytmu wykrywania społeczności użytego w obliczeniach. Ponieważ znamy dane, możemy odtworzyć wynik w Pythonie. Pandas rozdziela słowa kluczowe, następnie tworzymy pary terminów z każdego dokumentu i sumujemy ich wystąpienia.

NetworkX buduje graf, a Matplotlib pozwala go narysować. Możemy poprosić GPT o wykonanie tego kodu na naszym syntetycznym pliku oraz o zapisanie tabel węzłów i krawędzi. Jeżeli wynik różni się od VOSviewera, sprawdzimy, czy oba narzędzia liczą te same relacje i stosują porównywalne filtry.

Sama różnica w rozmieszczeniu punktów nie wystarcza, żeby stwierdzić błąd.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Mapa rzeczywiście obliczona z danych syntetycznych.

To nie jest wynik realnego badania ani mapa z VOSviewer.

- Węzły = terminy; rozmiar = częstość
- Krawędzie = współwystąpienia ≥ 5
- Kolor = społeczność wyznaczona algorytmem

### 62. LAB 05 / próg i stabilność
**Blok czasowy:** 15:25–16:00

**Mów:**

Teraz wykonamy eksperyment dotyczący stabilności mapy. W VOSviewerze zmienimy minimalną liczbę wystąpień terminu, na przykład z dwóch na pięć, a następnie na dziesięć, jeśli liczebność zbioru na to pozwala. Za każdym razem zapisujemy liczbę wybranych węzłów, liczbę połączeń oraz liczbę klastrów, jeśli są dostępne.

Jeżeli analizujemy współautorów, zmieniamy odpowiedni próg liczby publikacji, a nie wystąpień słowa kluczowego. W notebooku szkoleniowym wykonamy osobny eksperyment z progiem wagi krawędzi, czyli usuwaniem słabszych relacji. Tych dwóch operacji nie można utożsamiać: jedna wybiera elementy według częstości, druga wybiera połączenia według siły.

Porównamy, które grupy są widoczne w obu wariantach, a które znikają. Nie będziemy wybierać najlepszego wyniku wyłącznie dlatego, że ma mniej punktów i jest czytelniejszy. Zapiszcie co najmniej dwie wersje mapy wraz z ustawieniami i jednym zdaniem o wpływie progu na interpretację.

**Notatki realizacyjne (z pierwotnego scenariusza):**

35 min • wykonaj co najmniej dwie mapy

15:25–16:00. Na danych syntetycznych w notebooku zmieniaj próg krawędzi 2/5/10.

- Zmień próg wystąpień 2 → 5 → 10, zapisuj liczby
- Porównaj największe węzły i elementy znikające
- Zapisz ustawienia oraz zrzuty widoków

### 63. Człowiek kontra AI
**Blok czasowy:** 16:00–16:30

**Mów:**

Teraz celowo odłożymy na moment model językowy. Chcę, żeby każda para samodzielnie zapisała trzy obserwacje wynikające z mapy. Obserwacja może dotyczyć liczby klastrów, wielkości węzła albo istnienia określonego połączenia, o ile znamy jego znaczenie.

Następnie przygotujemy tabelę dowodów, na przykład nazwy węzłów, wagi i przypisania do klastrów. Na danych dopuszczonych do przekazania poprosimy GPT o interpretację tej samej tabeli. Możemy również porównać ją z wynikiem Claude, jeśli uczestnicy mają dostęp do takiego narzędzia.

Sprawdzimy, czy model rozpoznaje te same obserwacje i czy nie dodaje informacji, których nie ma w danych. Jeżeli nazwie klaster obszarem etyki, zapytamy, które terminy lub publikacje uzasadniają taką etykietę. Naszym celem nie jest pokonanie modelu, lecz zbudowanie procedury, w której interpretacja jest kontrolowalna.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Interpretacja musi wynikać z danych.

16:00–16:30. Nie przesyłaj licencjonowanych eksportów bez zgody.

- Człowiek: trzy obserwacje bez AI
- AI: opis na podstawie tabeli węzłów i krawędzi
- Weryfikacja: która teza ma dowód, która jest hipotezą?

### 64. CZŁOWIEK I AI (plansza wizualna)
**Blok czasowy:** 16:00–16:30 (bez wydłużania bloku)

**Mów:**

Podsumujmy teraz podział ról człowieka i AI. Algorytm obliczeniowy wykonuje zdefiniowaną operację na dostarczonych danych. Model językowy może pomóc zaprojektować tę operację, opisać wynik i zasugerować nowe pytania.

Badacz sprawdza poprawność danych, metody oraz wniosków. Jeżeli model interpretuje klaster, powinien otrzymać nie tylko obraz, ale także nazwy elementów, wartości i w miarę potrzeby odpowiednie źródła. Sam kolor punktów nie daje podstaw do stwierdzenia, że grupa zajmuje się określoną dyscypliną.

Proszę zastanowić się, na którym etapie najbardziej potrzebne jest doświadczenie bibliotekarza. Ta plansza jest ilustracją współpracy, a nie pomiarem skuteczności AI. Najlepszy rezultat otrzymamy, kiedy każdy element procesu ma wyraźnie określoną odpowiedzialność.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zadaj pytanie, czy sam wygląd mapy daje podstawę do nazwania klastra. Poproś o dane liczbowe i rekordy źródłowe. Grafika jest wizją współpracy, nie wynikiem pomiaru.

### 65. Prompt: interpretacja mapy
**Blok czasowy:** 16:00–16:30

**Mów:**

Przy interpretacji mapy zastosujemy prompt, który wymusza oddzielenie obserwacji od hipotez. Poproszę model o trzy stwierdzenia oparte na konkretnych liczbach z tabeli, a nie na ogólnej wiedzy o dyscyplinie. Następnie poproszę o dwie hipotezy, które mogłyby tłumaczyć obserwowaną strukturę.

Do każdej hipotezy model ma podać sposób jej weryfikacji oraz dodatkowe dane, których potrzebuje. Jeżeli stwierdzi, że dany obszar dynamicznie rośnie, musi wykazać to danymi z kolejnych lat, a nie wyłącznie wielkością węzła w statycznej sieci. Jeżeli nazwie autora kluczowym pomostem, poproszę o odpowiednią miarę centralności i wyjaśnienie sposobu jej obliczenia.

Możemy następnie zapytać, jak wnioski mogłyby się zmienić przy innej bazie, innym okresie lub innym progu. Pamiętajmy, że taka odpowiedź jest propozycją krytycznej analizy, a nie automatycznym dowodem naukowym. Na końcu sami zdecydujemy, które twierdzenia włączymy do raportu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zaproś model do roli sceptycznego analityka.

Zadaj dodatkowe pytanie: jak wynik zmieniłby się przy innej bazie?

- Podaj 3 obserwacje z dowodami liczbowymi.
- Zaproponuj 2 hipotezy i sposób ich sprawdzenia.
- Nie przypisuj przyczynowości ani jakości naukowej na podstawie grafu.

### 66. LAB 06 / mini-projekt
**Blok czasowy:** 16:30–16:50

**Mów:**

Przechodzimy do ostatniego ćwiczenia, w którym połączymy wszystkie elementy dzisiejszego dnia. Pracujemy w pięciu parach, a każda wybierze jedno pytanie z już dostępnego korpusu. Możecie zbadać na przykład edukację, biblioteki, etykę, NLP albo współpracę naukową.

Określcie jednostkę analizy i relację, która najlepiej odpowiada na pytanie. Wykorzystajcie wcześniej pobrane dane albo zbiór syntetyczny, żeby nie tracić czasu na budowę nowego korpusu. Przygotujcie jedną mapę, trzy obserwacje, przynajmniej jedno ograniczenie i propozycję kolejnego kroku.

Jeśli używacie modelu, zapiszcie polecenie i sprawdźcie przynajmniej jeden jego wniosek. Na koniec każda para ma około minuty, aby powiedzieć, co zbadała, co faktycznie wynika z danych i czego jeszcze nie wiadomo. Nie oceniamy projektów za liczbę węzłów, tylko za zgodność metody z pytaniem oraz rzetelność interpretacji.

**Notatki realizacyjne (z pierwotnego scenariusza):**

20 min • pięć zespołów po dwie osoby

16:30–16:50. Wykorzystaj już pobrane lub syntetyczne dane.

- Wybierz temat: edukacja, biblioteki, etyka, NLP lub współpraca
- Jedno pytanie, jeden korpus, jedna mapa
- 60 sekund: obserwacja, dowód, ograniczenie, następny krok

### 67. Co musi zawierać raport?
**Blok czasowy:** 16:30–16:50

**Mów:**

Każda analiza naukowa powinna zostawić po sobie ślad, który umożliwia jej zrozumienie i w miarę możliwości odtworzenie. Zapisujemy nazwę bazy, datę wyszukiwania, pełne zapytanie, filtry i liczbę otrzymanych wyników. Jeżeli wybraliśmy próbkę, podajemy jej wielkość oraz sposób selekcji.

Następnie opisujemy reguły deduplikacji i normalizacji, jednostkę analizy, sposób liczenia, progi i wykorzystany program. Warto zapisać także wersję narzędzia, a w przypadku własnego kodu zachować skrypt i ustawienia losowości, jeśli mają znaczenie. Raport powinien zawierać mapę wraz z legendą oraz obserwacje odwołujące się do danych.

Jeżeli AI pomagała w analizie, dokumentujemy jej rolę i sposób weryfikacji. Ostatnim elementem są ograniczenia oraz wskazanie, jakie dodatkowe informacje byłyby potrzebne. Taki raport może być krótki, ale nie może sprowadzać się do samego zrzutu ekranu.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Minimalny protokół odtwarzalności.

Poproś każdą parę o uzupełnienie jednej strony raportu.

- Baza, data, zapytanie, zakres i N
- Reguły czyszczenia, jednostka, progi, liczenie
- Mapa, 3 obserwacje, ograniczenia i dane do weryfikacji

### 68. Jutro / Data science i AI
**Blok czasowy:** 16:50–17:00

**Mów:**

Dzisiejszy dzień miał doprowadzić nas od pytania badawczego do pierwszej mapy. Zaczęliśmy od modeli językowych i poznaliśmy różnicę pomiędzy generowaniem odpowiedzi a wykonywaniem obliczeń. Następnie zdefiniowaliśmy relacje bibliometryczne, przećwiczyliśmy pozyskiwanie metadanych i zbadaliśmy wpływ parametrów na wynik.

Jutro przejdziemy głębiej do Data Science, czyli eksploracji, transformacji oraz analizy danych. Będziemy zajmować się również przetwarzaniem tekstu, klasyfikacją, grupowaniem oraz rozpoznawaniem tematów. Proszę zachować pliki źródłowe, kopie po czyszczeniu, ustawienia map i wszystkie notatki.

Nie usuwajcie nieudanych prób, jeżeli dokumentują ważny problem, ponieważ mogą stać się punktem wyjścia do kolejnej demonstracji. Jeśli ktoś nie zdołał ukończyć mapy, zachowajmy informację, na którym etapie wystąpił problem. Dzięki temu jutro nie będziemy zaczynać od początku.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Dziś stworzyliśmy mapę. Jutro badamy jej mechanizm.

16:50–17:00. Zapisz pliki na dzień 2, podsumuj i odnotuj obecność.

- Eksploracja i transformacja danych
- NLP, klasyfikacja, klasteryzacja
- Emerging topics i budowanie bazy literaturowej

### 69. BIBLIOTEKA JAKO KARTOGRAFIA NAUKI (plansza wizualna)
**Blok czasowy:** 16:50–17:00 (bez wydłużania bloku)

**Mów:**

Chciałbym zakończyć część merytoryczną pytaniem o przyszłość biblioteki akademickiej. Tradycyjnie biblioteka pomaga użytkownikowi dotrzeć do właściwej informacji. Mapowanie nauki daje możliwość dodatkowego wsparcia: pokazania, jak ta informacja jest powiązana z innymi elementami literatury.

W konsultacji dla doktoranta możemy pomóc rozpoznać społeczności badawcze, kluczowe terminy i możliwe kierunki dalszego wyszukiwania. Nie oznacza to zastąpienia wiedzy eksperckiej automatyczną mapą ani wyznaczania tematu doktoratu przez model. Oznacza to rozszerzenie warsztatu o narzędzia, które pozwalają lepiej zobaczyć strukturę problemu.

Proszę teraz każdego z Państwa o jeden konkretny pomysł wykorzystania dzisiejszych metod w codziennej pracy. Ta ilustracja jest wizją takiej roli biblioteki, a nie rzeczywistą mapą nauki. Najważniejszy w tym procesie pozostaje człowiek, który potrafi zamienić dane w uzasadnione pytanie i odpowiedzialnie zinterpretować odpowiedź.

**Notatki realizacyjne (z pierwotnego scenariusza):**

Zakończ pytaniem: jak taką analizę wykorzystać w konsultacji dla doktoranta? Poproś o jeden praktyczny pomysł. To ilustracja koncepcyjna, nie mapa świata oparta na danych.

### 70. Źródła i narzędzia
**Blok czasowy:** 16:50–17:00

**Mów:**

Na ostatnim slajdzie pozostawiam Państwu adresy dokumentacji oraz narzędzi, z których dziś korzystaliśmy. Zachęcam, aby sprawdzać dokumentację zwłaszcza wtedy, gdy program zmienia interfejs lub pojawiają się wątpliwości dotyczące znaczenia parametrów. W razie problemu z bazą zaczynamy od weryfikacji dostępu oraz eksportu, a w razie problemu z analizą od sprawdzenia danych i definicji relacji.

Pamiętajcie Państwo o zapisie zapytań i ustawień, a także o warunkach wykorzystania danych. Proszę teraz upewnić się, że pliki są zapisane lokalnie w uporządkowany sposób i że raport każdej pary nie zaginął. Test końcowy przewidziany jest po całym szkoleniu, więc dzisiaj nie zamykamy jeszcze pomiaru kompetencji.

Dziękuję za wspólną pracę, pytania i gotowość do eksperymentowania. Jutro przejdziemy od gotowych narzędzi do bardziej samodzielnego projektowania analiz.

**Notatki realizacyjne (z pierwotnego scenariusza):**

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
