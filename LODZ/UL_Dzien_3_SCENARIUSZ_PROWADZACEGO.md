# OD MAPY DO DOWODU
## Uniwersytet Łódzki · Mapowanie nauki · Dzień III
### Scenariusz prowadzącego, zdanie po zdaniu

**Prowadzący:** Marcin Albiniak  
**Prezentacja:** `UL_Dzien_3_OD_MAPY_DO_DOWODU_PREMIUM.pptx`  
**Zakres:** wszystkie 36 slajdów, trzy laboratoria, projekt zespołowy i dyskusja.  
**Data na prezentacji:** 10 grudnia 2026 r. (zachowana bez zmian).

> **Jak korzystać:** tekst pod nagłówkiem „Powiedz” jest gotową wypowiedzią prowadzącego. Akapity „Pokaż i zrób” są instrukcjami scenicznymi, a nie tekstem do odczytania. Odpowiedzi kontrolne podano dla prowadzącego. Czasy są propozycją organizacyjną, w minutach zegarowych; dostosuj je do przerw i faktycznego wymiaru zajęć. Wszystkie grafy i liczby oznaczone w prezentacji jako syntetyczne są przykładami dydaktycznymi, a nie wynikami pomiaru Scopus.

## Plan dnia

| Blok | Slajdy | Czas |
|---|---:|---:|
| Narzędzia i konstrukcja mapy | 1–13 | 120 min |
| Interpretacja grafów, AI i odporność wniosków | 14–31 | 180 min |
| Projekt, obrona i podsumowanie | 32–36 | 120 min |
| Łącznie, bez przerw | 36 | 420 min |

Laboratoria są wliczone w czas bloków. Przy krótszych zajęciach ogranicz demonstracje narzędzi i czas prezentacji zespołów, ale zachowaj eksperyment retencji oraz rozróżnienie między obserwacją a hipotezą. Przygotuj eksport bibliograficzny, Python z pandas, opcjonalnie NetworkX i matplotlib, oraz dostęp do VOSviewer. Nie zakładaj, że wszystkie pola zostały wyeksportowane. Pliki danych należy dostarczyć oddzielnie; ten scenariusz ich nie zastępuje.

---

# BLOK I. NARZĘDZIA I FUNDAMENTY

## Slajd 01. Od mapy do dowodu
**Cel:** rozpocząć od pytania o wiarygodność wizualizacji.  
**Czas:** 5 min.

### Powiedz

„Dzień dobry Państwu. Przez poprzednie zajęcia zajmowaliśmy się gromadzeniem i analizą danych o publikacjach. Dzisiaj zrobimy coś, co jest znacznie trudniejsze niż wygenerowanie wykresu: spróbujemy obronić wniosek, który z wykresu wyprowadzamy.

Proszę spojrzeć na grafikę otwierającą. Widzimy sieć, strukturę, skupiska i relacje. Nasz umysł niemal natychmiast zaczyna szukać w nich znaczenia. Jeżeli mapa jest estetyczna, uporządkowana i podpisana fachowymi terminami, łatwo przypisać jej większą wiarygodność, niż rzeczywiście posiada.

Ale czy mapa może być jednocześnie piękna i metodologicznie błędna? Oczywiście. Wystarczy, że skonstruowaliśmy ją na niewłaściwie dobranym zbiorze, źle zdefiniowaliśmy relację albo usunęliśmy rekordy istotne dla analizowanego zjawiska.

Dzisiaj nie będziemy traktować sztucznej inteligencji jako maszyny do produkowania odpowiedzi. Będziemy traktować ją jako partnera w formułowaniu i sprawdzaniu hipotez. Partnera, którego odpowiedzi wymagają kontroli. Naszym celem jest przejście od obrazu do dowodu: od atrakcyjnej reprezentacji danych do wniosku, którego pochodzenie można odtworzyć.”

### Pokaż i zrób
Wskaż sieć na slajdzie. Zaznacz, że jest schematem. Zadaj pytanie: „Co musiałbym Państwu pokazać, żebyście zaufali tej mapie?”. Zbierz trzy odpowiedzi: dane, metoda, parametry lub źródło.

### Przejście
„Zobaczmy, co dzieje się, gdy pozornie niewinna decyzja dotycząca danych zmienia całą mapę.”

## Slajd 02. Nie każda mapa mówi prawdę
**Cel:** pokazać wpływ selekcji na reprezentację.  
**Czas:** 5 min.

### Powiedz

„Po lewej stronie mamy ilustrację mapy z pełniejszego korpusu. Po prawej widzimy schemat mapy po zastosowaniu filtra kompletności. Zwróćcie Państwo uwagę, że pewna część struktury przestaje być widoczna.

Czy zniknął obszar badawczy? Nie wiemy. Wiemy jedynie, że nie widzimy go w drugiej reprezentacji. To bardzo istotna różnica. Mapa nie jest bezpośrednim obrazem całej nauki. Jest obrazem tego fragmentu nauki, który został objęty bazą, zapytaniem, eksportem i kolejnymi decyzjami analitycznymi.

Wyobraźmy sobie, że analizujemy nową dziedzinę, w której duża część publikacji to materiały konferencyjne. Jeżeli z jakiegoś powodu ich abstrakty są słabiej dostępne, filtr wymagający abstraktu może częściej usuwać właśnie tę grupę. Nie usuwamy wtedy losowych punktów. Możemy systematycznie zmieniać proporcje tematów.

Nie twierdzę, że w rzeczywistych danych zawsze zachodzi taki mechanizm. Te dwie grafiki są ilustracją możliwości. Naszym zadaniem jest sprawdzić, czy taka sytuacja występuje w konkretnym zbiorze. I to właśnie odróżnia interpretację naukową od opowiadania historii na podstawie obrazka.”

### Pokaż i zrób
Zasłoń na chwilę lewą mapę i poproś o opis prawej. Odsłoń obie i zapytaj, które wcześniejsze interpretacje wymagają zmiany. Oczekiwana odpowiedź: brak widocznego klastra nie dowodzi braku zjawiska.

### Przejście
„Aby nie dać się oszukać własnym narzędziom, podzielimy dzisiejszy dzień na trzy etapy.”

## Slajd 03. Dziś: trzy bloki, jeden cel
**Cel:** ustalić rezultat zajęć.  
**Czas:** 3 min.

### Powiedz

„W pierwszej części będziemy pracować z instrumentami mapowania nauki. Zobaczymy, jak powstają sieci w VOSviewer, jak można wykorzystać Bibliometrix i do czego przydaje się CiteSpace. Nie chodzi mi o zapamiętanie wszystkich przycisków. Chodzi o zrozumienie, co każde narzędzie rzeczywiście oblicza.

W drugiej części wejdziemy głębiej. Pokażę Państwu, w jaki sposób z macierzy danych powstaje graf, jak interpretować centralność, co robią embeddingi i dlaczego dwuwymiarowa projekcja może wprowadzić nas w błąd. Wykorzystamy też model językowy do analizy klastrów, ale będziemy od niego wymagać śladu dowodowego. Następnie sprawdzimy odporność wyniku na sposób traktowania braków danych.

Ostatnia część należy do Państwa. Każdy zespół przygotuje miniaturowe studium naukometryczne i spróbuje obronić swój wynik przed pozostałymi uczestnikami.

Na koniec nie chcę otrzymać wyłącznie mapy. Chcę otrzymać mapę wraz ze źródłem danych, parametrami analizy, wnioskiem i ograniczeniami. Jeżeli któregoś z tych elementów zabraknie, mamy atrakcyjny materiał wizualny, ale niekompletny rezultat badawczy.”

### Pokaż i zrób
Wskaż kolejno trzy bloki. Podaj faktyczne godziny przerw zgodnie z organizacją zajęć. Zapowiedz, że wyniki laboratoriów zostaną wykorzystane w projekcie.

### Przejście
„Zanim zbudujemy pierwszą sieć, odpowiedzmy na pytanie, jaki rodzaj rzeczywistości chcemy odwzorować.”

## Slajd 04. Trzy warstwy rzeczywistości naukowej
**Cel:** odróżnić strukturę społeczną, intelektualną i konceptualną.  
**Czas:** 7 min.

### Powiedz

„Nauka nie posiada jednej struktury. Możemy obserwować ją przynajmniej z trzech różnych perspektyw. Pierwszą jest struktura społeczna. Interesuje nas, kto z kim publikuje, które instytucje współpracują i jakie kraje pojawiają się w afiliacjach.

Druga perspektywa to struktura intelektualna. Tutaj pytamy, na jakich pracach opiera się literatura, które publikacje są cytowane razem i jakie źródła łączą różne dokumenty. Badamy pewien zapis przepływu wiedzy, choć samo cytowanie nie musi oznaczać aprobaty ani wpływu w sensie przyczynowym.

Trzecia perspektywa jest konceptualna. Pytamy, o czym są publikacje. Możemy badać słowa kluczowe, tytuły, abstrakty oraz podobieństwo semantyczne tekstów.

Weźmy dwóch badaczy pracujących nad rozpoznawaniem chorób za pomocą AI. Mogą nigdy nie napisać wspólnego artykułu i nie cytować się wzajemnie, a mimo to ich prace mogą być bardzo bliskie tematycznie. W sieci współautorstwa nie zobaczymy między nimi krawędzi. W sieci podobieństwa treści możemy ją zobaczyć.

Nie ma w tym sprzeczności. Każda sieć odpowiada na inne pytanie. Najpierw definiujemy pytanie, dopiero później wybieramy relację.”

### Pokaż i zrób
Poproś o przyporządkowanie pytań: „Które uczelnie publikują razem?”, „Jakie prace są wspólnym fundamentem dziedziny?”, „Jakie tematy występują w literaturze?”. Odpowiedzi: społeczna, intelektualna, konceptualna.

### Przejście
„Skoro potrafimy wybrać warstwę, przyjrzyjmy się elementom, z których budujemy mapę.”

## Slajd 05. Anatomia grafu
**Cel:** nauczyć czytania legendy i rozróżniania znaczeń wizualnych.  
**Czas:** 7 min.

### Powiedz

„Graf jest strukturą składającą się z węzłów i krawędzi. Węzłem może być publikacja, autor, uczelnia lub termin. Krawędź oznacza zdefiniowaną przez nas relację między dwoma węzłami. Jeżeli przypisujemy krawędzi wartość liczbową, mówimy o wadze.

Na tej ilustracji wielkość węzła odpowiada umownie częstości wystąpień, a kolor wskazuje przynależność do klastra. Ale nie istnieje uniwersalna zasada, zgodnie z którą czerwony zawsze oznacza medycynę, a duży punkt zawsze oznacza wysoką liczbę cytowań. To legenda konkretnej mapy określa znaczenie tych cech.

Odległość między punktami może odzwierciedlać pewną formę bliskości, jednak układ jest także wynikiem algorytmu rozmieszczenia. Nie wolno automatycznie interpretować odległości mierzonej linijką jako wartości podobieństwa.

Zwróćcie Państwo uwagę na miejsca, w których skupiska są ze sobą połączone. Taki węzeł może być kandydatem na most pomiędzy obszarami badań. Ale jest to dopiero hipoteza. Być może łącznikiem jest pojęcie ogólne, które występuje w bardzo różnych kontekstach.

Pierwsza zasada czytania grafów brzmi więc: zanim zinterpretujesz kolor, rozmiar lub linię, przeczytaj legendę i ustal sposób konstrukcji sieci.”

### Pokaż i zrób
Wskaż pojedynczy węzeł, krawędź, klaster i połączenie między klastrami. Zapytaj, czy większy węzeł oznacza lepszą publikację. Odpowiedź: nie, bez definicji miary nie wiadomo, co oznacza.

### Przejście
„Teraz zobaczymy, jak zmiana samej definicji krawędzi tworzy cztery różne światy.”

## Slajd 06. Cztery relacje, cztery mapy
**Cel:** poprawnie odróżniać współcytowanie i sprzężenie bibliograficzne.  
**Czas:** 8 min.

### Powiedz

„Współautorstwo jest najprostsze do intuicyjnego zrozumienia. Jeżeli Anna i Bartosz są autorami tej samej publikacji P, możemy połączyć ich krawędzią. Waga może wzrastać wraz z liczbą wspólnych publikacji, zależnie od przyjętej metody liczenia.

Współwystępowanie dotyczy terminów. Jeżeli słowa X i Y występują w tym samym dokumencie, tworzymy relację między nimi. Nie dowodzi to, że jedno zjawisko powoduje drugie. Informuje nas, że oba pojawiają się we wspólnej jednostce analizy.

Przechodzimy do dwóch relacji, które są bardzo często mylone. Jeżeli publikacja P cytuje zarówno A, jak i B, to A i B są współcytowane. Obie znajdują się w bibliografii tego samego późniejszego dokumentu.

Sprzężenie bibliograficzne działa w odwrotnym układzie. Mamy dwie publikacje A i B, które odwołują się do tego samego źródła P. Łączymy je ze względu na wspólne pozycje w ich bibliografiach.

Współcytowanie może się zmieniać, gdy pojawiają się kolejne publikacje cytujące daną parę. Sprzężenie konkretnej pary przy ustalonych listach referencji opiera się na wspólnych źródłach tych prac. Obie relacje potrzebują wiarygodnych danych o referencjach. Jeżeli eksport ich nie zawiera, nie możemy udawać, że zbudowaliśmy kompletną sieć cytowań.”

### Pokaż i zrób
Na tablicy narysuj P → A i P → B, a następnie A → P i B → P. Poproś uczestników o nazwanie obu układów. Zwróć uwagę, że graf współcytowania jest innym grafem niż skierowana sieć cytowań.

### Przejście
„Mając zdefiniowane relacje, możemy świadomie wybrać oprogramowanie.”

## Slajd 07. Trzy instrumenty badawcze
**Cel:** dobrać narzędzie do pytania, a nie odwrotnie.  
**Czas:** 7 min.

### Powiedz

„VOSviewer jest szczególnie przydatny, gdy chcemy konstruować i eksplorować sieci bibliometryczne. Możemy zobaczyć klastry, analizować połączenia i oglądać tę samą strukturę w różnych trybach wizualizacji.

Bibliometrix jest środowiskiem analizy bibliometrycznej w języku R. Biblioshiny umożliwia korzystanie z wielu jego funkcji przez interfejs graficzny. Przydaje się między innymi wtedy, gdy interesuje nas struktura tematyczna, charakterystyka korpusu lub ewolucja tematów w czasie.

CiteSpace pozwala analizować strukturę literatury i jej zmiany w czasie. Szczególnie interesujące są mechanizmy wykrywania okresów zwiększonej intensywności uwagi poświęconej określonym elementom.

Czy któreś z tych narzędzi jest najlepsze? To pytanie nie ma sensu bez określenia zadania. Jeżeli potrzebuję mapy współwystępowania słów kluczowych, wybór może być inny niż wtedy, gdy interesuje mnie ewolucja tematyczna lub zmiana dynamiki cytowań.

Python traktujemy natomiast jako środowisko kontroli i odtwarzalności. W nim możemy sprawdzić dane wejściowe, jawnie zdefiniować filtry, obliczyć mianowniki i powtórzyć analizę. Nie przeciwstawiamy narzędzi graficznych kodowi. Łączymy ich możliwości.”

### Pokaż i zrób
W razie dostępności otwórz zainstalowany VOSviewer. Pozostałe narzędzia pokaż tylko w zakresie faktycznie dostępnego środowiska; nie deklaruj demonstracji wykonanej na żywo, jeśli nie możesz jej wykonać. Nazwy funkcji i menu mogą zależeć od wersji.

### Przejście
„Zaczniemy od konkretnego procesu: zbudowania mapy na podstawie eksportu bibliograficznego.”

## Slajd 08. Od eksportu do sieci
**Cel:** przeprowadzić uczestników przez wybór danych, relacji i progu.  
**Czas:** 10 min.

### Powiedz

„Pierwszy etap to eksport. Zanim otworzymy plik w programie, sprawdźmy, co rzeczywiście zawiera. Czy mamy tytuły? Czy mamy słowa kluczowe autorów? Czy mamy słowa indeksowane? Czy dostępne są referencje? Nazwa bazy nie gwarantuje obecności wszystkich tych pól.

W VOSviewer przechodzimy do tworzenia mapy na podstawie danych bibliograficznych, wybieramy plik w obsługiwanym formacie, a następnie rodzaj analizy. Na potrzeby demonstracji interesuje nas współwystępowanie słów kluczowych. Jeśli program oferuje wybór różnych jednostek analizy, zapisujemy, którą wybraliśmy.

Kolejnym krokiem jest próg. Przyjmijmy demonstracyjnie pięć wystąpień. Oznacza to, że termin musi spełnić warunek minimalnej liczby wystąpień, aby mógł zostać uwzględniony w dalszej selekcji. Nie jest to magiczna liczba ani norma naukowa.

Gdy pojawi się mapa, nie zaczynamy od komentowania kolorów. Najpierw zapisujemy ustawienia, liczbę terminów, ewentualne ograniczenie do połączonej części sieci oraz sposób liczenia, jeżeli jest dostępny. Dopiero teraz analizujemy strukturę.

Jeżeli chcemy połączyć różne warianty tego samego pojęcia, możemy wykorzystać słownik ujednolicający, ale decyzję o połączeniu terminów musimy udokumentować.”

### Pokaż i zrób
Demonstracja: Create → dane bibliograficzne → plik → co-occurrence → odpowiednia jednostka Keywords → próg 5. Nazwy mogą się różnić. Jeśli brakuje obsługiwanych słów kluczowych, wybierz alternatywę i zapisz zmianę. Nie wymuszaj importu niezgodnego formatu.

### Przejście
„Mamy już jedną sieć. Zobaczmy teraz, ile różnych informacji można z niej wydobyć.”

## Slajd 09. Jedna sieć. Trzy sposoby widzenia
**Cel:** odróżnić network, overlay i density.  
**Czas:** 7 min.

### Powiedz

„Pierwsza wizualizacja to widok sieciowy. Widzimy węzły, relacje oraz klastry oznaczone kolorami. Ten tryb jest dobry do badania struktury połączeń i przynależności do grup.

Drugi tryb to widok nakładkowy, czyli overlay. Tutaj kolor może przedstawiać dodatkową zmienną, na przykład średni rok publikacji dokumentów powiązanych z terminem. Może również kodować inną dostępną miarę. Przed interpretacją musimy sprawdzić skalę kolorów i definicję tej zmiennej.

Jeżeli termin ma kolor odpowiadający późniejszemu średniemu rokowi, nie oznacza to automatycznie, że pojawił się po raz pierwszy właśnie wtedy. Nie oznacza też, że jest innowacyjny. Mówimy o konkretnej statystyce dla konkretnego zestawu dokumentów.

Trzeci widok pokazuje gęstość. Intuicyjnie wskazuje obszary, w których skupiają się elementy sieci i ich wagi. Jasny obszar może przyciągać uwagę, ale nie musi być najbardziej wartościowym kierunkiem badawczym.

Te trzy grafiki są schematami sposobów widzenia, a nie rzeczywistymi zrzutami programu. Jeżeli mamy dostęp do VOSviewer, przełączymy teraz tryby na naszej mapie i sprawdzimy, jak zmienia się sposób odczytywania tej samej struktury.”

### Pokaż i zrób
Przełącz widoki rzeczywistej mapy. Poproś o jedną obserwację z każdego trybu. Zapytaj, czy kolor z overlay można interpretować tak samo jak kolor klastra. Odpowiedź: nie.

### Przejście
„A co, jeśli zmienimy nie sposób patrzenia, lecz warunek obecności punktu na mapie?”

## Slajd 10. Próg selekcji zmienia mapę
**Cel:** wprowadzić kontrolowany test wrażliwości.  
**Czas:** 8 min.

### Powiedz

„Proszę spojrzeć na trzy schematy. W każdym wariancie zmieniamy minimalną liczbę wystąpień terminu: najpierw dwa, następnie pięć, a później dziesięć. Wszystkie pozostałe ustawienia powinny pozostać możliwie niezmienione.

W niższym progu mamy szansę zachować rzadziej występujące terminy. Może to ujawnić nisze, ale może też zwiększyć liczbę przypadkowych lub niejednoznacznych połączeń. Wyższy próg upraszcza sieć i koncentruje uwagę na częstszych terminach, lecz może usunąć ważne, młode obszary.

Nie chcę, żebyście Państwo wybrali najładniejszą mapę. Chcę, żebyście porównali mapy. Ile węzłów pozostało? Ile klastrów otrzymaliśmy? Czy główne grupy zachowują podobny skład? Czy termin łączący dwa obszary nadal jest obecny?

Jeżeli wynik zachowuje się podobnie w kilku rozsądnych wariantach, mamy argument na rzecz jego odporności. Jeżeli zmienia się radykalnie, nie musimy go odrzucać, ale musimy opisać jego zależność od parametrów.

To jest zasada, którą będziemy stosować przez cały dzień. Zmiana jednego parametru, kontrola pozostałych i porównanie rezultatów.”

### Pokaż i zrób
Zapisz na tablicy tabelę: próg, liczba węzłów, liczba klastrów, obecność kluczowego terminu, uwagi. Uzupełnij tylko rzeczywiście otrzymane wyniki. Grafiki slajdu nie stanowią danych do tej tabeli.

### Przejście
„Teraz oddaję Państwu narzędzia. Zbudujecie pierwszą mapę samodzielnie.”

## Slajd 11. LAB 01 — pierwsza mapa z własnych danych
**Cel:** wytworzyć odtwarzalną mapę i porównać dwa warianty.  
**Czas:** 35 min (5 min instrukcja, 22 min praca, 8 min omówienie).

### Powiedz

„Będziemy pracować w parach. Każda para wybiera dostępny eksport z poprzednich zajęć lub własny zbiór publikacji. Pierwsza osoba odpowiada za obsługę programu, druga za protokół badawczy. W połowie pracy możecie zamienić się rolami.

Najpierw zapiszcie źródło danych, datę eksportu, zakres lat i liczbę rekordów. Sprawdźcie, jakie pola naprawdę macie do dyspozycji. Następnie zbudujcie sieć współwystępowania słów kluczowych. Jeżeli nie jest to możliwe, uzasadnijcie wybór alternatywnej relacji, na przykład współautorstwa.

Wybierzcie dwa sensowne progi. Zapiszcie wszystkie istotne ustawienia. Obejrzyjcie mapę w co najmniej dwóch dostępnych widokach. Przygotujcie trzy obserwacje, przy czym przynajmniej jedna powinna dotyczyć różnicy pomiędzy wariantami, a nie tylko kształtu pierwszej mapy.

Ważne: nie zapisujcie zdania «AI jest głównym kierunkiem rozwoju nauki», jeżeli jedyną przesłanką jest duży węzeł na mapie słów kluczowych. Zapiszcie, że w danym korpusie i przy danych ustawieniach termin AI posiada określoną częstość lub pozycję.

Na koniec odpowiedzcie na najtrudniejsze pytanie: które dokumenty nie uczestniczyły w konstrukcji mapy i dlaczego? Jeżeli nie potraficie wskazać wszystkich rekordów, zapiszcie, czego nie udało się ustalić.”

### Pokaż i zrób

1. Rozdaj lub wskaż plik wejściowy; nie zakładaj, że wszyscy mają identyczne dane.
2. Po 10 minutach sprawdź poprawność relacji i jednostki analizy.
3. Po 20 minutach przypomnij o zapisaniu obu konfiguracji.
4. Zbierz po jednym przykładzie stabilnego i niestabilnego elementu mapy.

**Rezultat:** dwie mapy lub dwa zapisane warianty, parametry, trzy obserwacje i lista wyłączeń albo jawna informacja, że jej nie udało się odtworzyć.

### Przejście
„Otrzymaliśmy mapy relacji. Teraz zobaczmy, jak można oceniać pozycję całych tematów.”

## Slajd 12. Mapa strategiczna tematów
**Cel:** poprawnie interpretować cztery ćwiartki diagramu tematycznego.  
**Czas:** 9 min.

### Powiedz

„Mapa strategiczna tematów przedstawia klastry w dwóch wymiarach. Na osi poziomej mamy centralność, czyli w tym ujęciu stopień powiązania tematu z innymi tematami. Na osi pionowej mamy gęstość, która opisuje wewnętrzną spójność klastra. Są to względne charakterystyki zależne od korpusu i metody.

Prawa górna ćwiartka zawiera tematy silnie powiązane z innymi obszarami, a jednocześnie wewnętrznie rozwinięte. Określa się je jako tematy motoryczne. Lewa górna ćwiartka obejmuje tematy wewnętrznie spójne, ale słabiej połączone z resztą struktury. Mogą to być obszary specjalistyczne lub niszowe.

Prawa dolna ćwiartka jest kojarzona z tematami bazowymi: mają silniejsze połączenia z otoczeniem, ale słabszą wewnętrzną spójność. Szczególnie ciekawa jest lewa dolna ćwiartka. Często opisujemy ją jako tematy wschodzące lub zanikające.

Proszę zauważyć słowo «lub». Na podstawie pojedynczej mapy nie rozstrzygniemy, czy temat dopiero się rozwija, czy właśnie traci znaczenie. Potrzebujemy informacji o czasie, porównywalnych okresach i składzie dokumentów.

Etykiety ćwiartek pomagają formułować pytania, ale nie zastępują dowodu. Nazwy klastrów sprawdzamy w dokumentach, a nie tylko w dominującym słowie.”

### Pokaż i zrób
Wskaż każdą ćwiartkę. Zapytaj: „Klaster znajduje się w lewej dolnej części. Czy inwestowalibyście w ten temat na podstawie samej mapy?”. Oczekiwana odpowiedź: najpierw potrzebujemy danych o dynamice, pokryciu i treści.

### Przejście
„Skoro statyczna mapa nie rozstrzyga dynamiki, dodajmy wymiar czasu.”

## Slajd 13. Nauka ma puls
**Cel:** wyjaśnić znaczenie sygnałów nagłego wzrostu zainteresowania.  
**Czas:** 9 min.

### Powiedz

„Nauka zmienia się w czasie. Jedne pojęcia pojawiają się, inne zmieniają znaczenie, jeszcze inne wracają po latach w nowych kontekstach. CiteSpace jest jednym z narzędzi, które pomagają analizować taką dynamikę.

Na slajdzie widzimy schemat okresów zwiększonej uwagi poświęconej kilku tematom AI. To nie jest rzeczywisty wynik analizy CiteSpace, lecz ilustracja tego, jak można myśleć o zmianach natężenia zainteresowania.

Burst detection, czyli wykrywanie nagłych wzrostów, oznacza algorytmiczne identyfikowanie okresów podwyższonej intensywności sygnału. Nie jest równoznaczne z dowolnym wykresem rosnącym z roku na rok. To także nie jest metoda przewidywania przyszłości.

Co może wywołać taki wzrost? Rzeczywista innowacja, nowe finansowanie, zmiana nazewnictwa, moda badawcza, włączenie nowych źródeł do bazy albo zmiana zakresu naszego zapytania. Sama intensywność sygnału nie rozstrzyga przyczyny.

Gdy znajdziemy ciekawy okres, przechodzimy do dokumentów. Sprawdzamy, co autorzy faktycznie badali, które źródła odpowiadają za wzrost i czy sygnał pozostaje widoczny po uwzględnieniu liczebności całego korpusu. Odpowiedzialny badacz nie myli wykrycia sygnału z wyjaśnieniem mechanizmu.”

### Pokaż i zrób
Wskaż na osi czasu różne odcinki. Zapytaj, czy wzrost liczby artykułów o temacie z 20 do 40 oznacza wzrost jego udziału, jeśli liczba wszystkich publikacji wzrosła ze 100 do 400. Odpowiedź: nie; udział spada z 20% do 10%.

### Przejście
„Przechodzimy teraz od obsługi narzędzi do matematyki, która stoi za ich rezultatami.”

---
# BLOK II. INTERPRETACJA, AI I PRÓBA ODPORNOŚCI

## Slajd 14. Graf to model
**Cel:** rozdzielić dane, model relacji i wizualizację.  
**Czas:** 2 min.

### Powiedz

„Chcę, żebyście Państwo zapamiętali jedno zdanie: graf nie jest przedmiotem, który znaleźliśmy w przyrodzie. Graf jest modelem, który skonstruowaliśmy. Najpierw wybraliśmy korpus, następnie jednostki analizy, zdefiniowaliśmy relację, nadaliśmy jej wagi, a na końcu zdecydowaliśmy, jak narysować rezultat.

Każda z tych decyzji może zmienić wynik. Dwie osoby analizujące ten sam zbiór mogą otrzymać różne grafy, jeśli inaczej zdefiniują podobieństwo lub uwzględnią odmienne kategorie dokumentów. Nawet przy identycznej strukturze krawędzi dwa algorytmy rozmieszczenia węzłów mogą stworzyć inne obrazy.

Nie oznacza to, że wszystkie interpretacje są równie dobre. Oznacza to, że dobra interpretacja musi zawierać informację, jak skonstruowano model. Zobaczmy teraz mechanizm, który można odtworzyć za pomocą zwykłej macierzy.”

### Pokaż i zrób
Wskaż słowa „GRAF TO MODEL”. Rozróżnij na tablicy: dane → relacja → graf → układ wizualny → interpretacja.

## Slajd 15. Macierz dokument–termin
**Cel:** pokazać matematyczne pochodzenie wag krawędzi.  
**Czas:** 7 min.

### Powiedz

„Po lewej stronie mamy cztery dokumenty i cztery terminy. Jedynka oznacza, że dany termin występuje w dokumencie, a zero oznacza, że w tym przykładzie nie występuje. To macierz binarna. Nie mierzymy liczby powtórzeń słowa w tekście, tylko obecność lub nieobecność.

Spójrzmy na pierwszy dokument. Występują w nim AI i NLP. W drugim mamy AI i medycynę. Trzeci zawiera NLP, medycynę i etykę. Czwarty łączy medycynę z etyką.

Gdy pomnożymy macierz transponowaną X przez X, otrzymamy macierz współwystępowania. Każdy element poza przekątną informuje, w ilu dokumentach dana para terminów wystąpiła razem. AI i NLP spotykają się w jednym dokumencie. Medycyna i etyka pojawiają się wspólnie w dwóch dokumentach, P3 i P4. Dlatego ich krawędź ma wagę dwa.

Na przekątnej przed jej wyzerowaniem znajdują się częstości poszczególnych terminów: dwa, dwa, trzy i dwa. W prostym grafie bez pętli własnych ustawiamy przekątną na zero. To właśnie macierz widoczna po prawej stronie.

Ważne jest, żebyśmy nie mylili współwystępowania z zależnością przyczynową. Dwa terminy mogą występować razem dlatego, że autorzy porównują je krytycznie, a nie dlatego, że reprezentują jedno zjawisko.”

### Pokaż i zrób
Wskaż kolumny Med i Etyka. Oblicz ręcznie: `0×0 + 1×0 + 1×1 + 1×1 = 2`. Następnie pokaż krótki kod demonstracyjny:

```python
import numpy as np
X = np.array([[1, 1, 0, 0],
              [1, 0, 1, 0],
              [0, 1, 1, 1],
              [0, 0, 1, 1]])
W = X.T @ X
np.fill_diagonal(W, 0)
print(W)
```

Oczekiwany wynik dla powyższych danych (wyliczony z definicji):

```text
[[0 1 1 0]
 [1 0 1 1]
 [1 1 0 2]
 [0 1 2 0]]
```

Zapytaj: „Ile wynosi waga AI–Etyka?”. Odpowiedź: 0. Nie dowodzi to, że pojęcia nigdy nie są powiązane poza tym korpusem.

### Przejście
„Skoro potrafimy policzyć krawędzie, możemy zadać pytanie, które węzły pełnią szczególne funkcje.”

## Slajd 16. Centralność: trzy różne definicje ważności
**Cel:** wyjaśnić degree, strength, betweenness i PageRank.  
**Czas:** 6 min.

### Powiedz

„Jeżeli zapytam, który punkt grafu jest najważniejszy, nie podałem jeszcze wystarczająco precyzyjnego pytania. Ważność może oznaczać kilka odmiennych własności.

Degree, czyli stopień węzła, opisuje liczbę jego bezpośrednich sąsiadów. W sieci ważonej możemy dodatkowo obliczyć strength, czyli sumę wag krawędzi. To nie jest ta sama miara. Węzeł może mieć dwóch sąsiadów i bardzo silne połączenia, podczas gdy inny ma dziesięciu sąsiadów i słabe relacje.

Betweenness, czyli centralność pośrednictwa, bada udział węzła w najkrótszych ścieżkach pomiędzy innymi węzłami. Taka miara może pomóc zidentyfikować kandydatów na mosty między społecznościami.

PageRank uwzględnia nie tylko fakt posiadania połączeń, lecz także strukturę powiązań w sieci. W sieci skierowanej znaczenie ma kierunek krawędzi. Cytowanie pracy przez inne prace nie jest tym samym co cytowanie tych prac przez nią.

Mamy jeszcze techniczną pułapkę. W naszej sieci duża waga oznacza silne podobieństwo lub wiele wspólnych dokumentów. W algorytmach najkrótszych ścieżek waga często jest interpretowana jako koszt. Jeżeli użyjemy jej bezpośrednio, możemy nieświadomie sprawić, że silne połączenie będzie traktowane jako dłuższa droga. Jednym z możliwych rozwiązań dla dodatnich wag jest koszt równy odwrotności wagi. Wybór transformacji trzeba uzasadnić.

Żadna z tych miar nie jest automatycznie wskaźnikiem jakości badacza.”

### Pokaż i zrób
Wróć do macierzy ze slajdu 15: Med ma trzech sąsiadów i strength 4, NLP ma trzech sąsiadów i strength 3. Zapytaj, dlaczego identyczny stopień nie oznacza identycznej siły połączeń.

### Przejście
„Przyjrzyjmy się teraz węzłowi, który może być mały, ale strukturalnie bardzo interesujący.”

## Slajd 17. Most, którego nie widać w rankingu cytowań
**Cel:** rozpoznać węzeł pomostowy bez nadinterpretacji.  
**Czas:** 4 min.

### Powiedz

„Na tym schemacie mamy dwie duże społeczności i węzeł łączący je ze sobą. Zwróćcie Państwo uwagę, że ten węzeł nie musi być duży. Może mieć tylko dwóch bezpośrednich sąsiadów, ale leżeć na wielu ścieżkach pomiędzy grupami.

Wyobraźmy sobie publikację, która przenosi metodę stosowaną w fizyce do analizy obrazów medycznych. Może mieć mniej cytowań niż klasyczne prace z każdej z tych dziedzin, ale odgrywać istotną rolę w strukturze skonstruowanej przez nas sieci.

Czy możemy na tej podstawie ogłosić, że odnaleźliśmy interdyscyplinarnego geniusza? Nie. Musimy sprawdzić, co znajduje się w publikacjach tego węzła. Jeżeli węzłem jest termin, warto sprawdzić, czy nie ma on dwóch odmiennych znaczeń w różnych dziedzinach. Na przykład słowo «network» może oznaczać sieć neuronową, sieć społeczną albo infrastrukturę telekomunikacyjną.

Następnie zmieniamy próg i sprawdzamy, czy most nadal jest widoczny. Jeżeli znika po niewielkiej zmianie ustawień, odnotowujemy to jako ograniczenie. Most jest propozycją interpretacji struktury, a nie gotową oceną znaczenia naukowego.”

### Pokaż i zrób
Wskaż węzeł MOST. Zapytaj, co stałoby się z połączeniami na tym schemacie po jego usunięciu. Następnie przypomnij, że w realnym grafie należy policzyć efekt, a nie zakładać rozpad sieci.

### Przejście
„Do tej pory badaliśmy przede wszystkim relacje zapisane w metadanych. Teraz spróbujemy wykorzystać treść publikacji.”

## Slajd 18. Znaczenie jest czymś więcej niż słowem
**Cel:** wprowadzić embeddingi i podobieństwo cosinusowe.  
**Czas:** 5 min.

### Powiedz

„W klasycznym podejściu leksykalnym porównujemy słowa lub ich reprezentacje liczbowe. Jednak dwa teksty mogą opisywać podobne zjawisko bez używania tych samych wyrażeń. Embedding pozwala reprezentować tekst w postaci wektora liczb.

Zaczynamy od danych wejściowych. Możemy wykorzystać tytuł, abstrakt albo inne dostępne fragmenty. Jeżeli abstraktu nie ma, musimy wiedzieć, czy w naszym eksperymencie porównujemy sam tytuł z pełnym abstraktem. To są różne ilości informacji i może to wpływać na wynik.

Następnie wybieramy model embeddingowy. Model przetwarza tekst na reprezentację wielowymiarową. Nie jest to zestaw ręcznie opisanych cech, takich jak jedna współrzędna dla medycyny, a druga dla fizyki. Znaczenie reprezentacji zależy od sposobu wytrenowania modelu.

Jedną z popularnych miar porównywania wektorów jest podobieństwo cosinusowe. Dzielimy iloczyn skalarny wektorów przez iloczyn ich norm. Porównujemy kierunki wektorów, a nie tylko ich długości. Dla wektorów niezerowych wynik matematycznie należy do przedziału od minus jeden do jeden.

Wysokie podobieństwo według modelu jest przesłanką do sprawdzenia treści, nie dowodem identyczności pojęć. Zapisujemy nazwę modelu, sposób przygotowania tekstu, język oraz przyjęte reguły budowania krawędzi.”

### Pokaż i zrób
Zapisz `cos(u,v) = (u·v) / (||u|| ||v||)`. Narysuj dwa wektory o zbliżonym kierunku i dwa prostopadłe. Podkreśl, że rysunek ilustruje matematykę, a nie wynik działania modelu na konkretnym abstrakcie.

### Przejście
„Zobaczmy konkretny przypadek, w którym liczba wspólnych słów nie wystarcza.”

## Slajd 19. Wspólne słowa kontra wspólny sens
**Cel:** odróżnić podobieństwo leksykalne od semantycznego.  
**Czas:** 4 min.

### Powiedz

„Mamy dwa przykładowe tytuły. Pierwszy dotyczy sieci neuronowych w diagnostyce chorób. Drugi mówi o głębokim uczeniu w predykcji klinicznej. W ich dosłownym brzmieniu występuje niewiele wspólnych tokenów, a jednak możemy podejrzewać, że oba odnoszą się do zastosowań AI w medycynie.

Nie znaczy to, że prace realizują identyczne cele. Diagnostyka może dotyczyć rozpoznawania aktualnej choroby, a predykcja kliniczna może dotyczyć przewidywania przyszłego wyniku leczenia. Dopiero abstrakty i treść pozwolą nam zweryfikować zakres podobieństwa.

Model embeddingowy może uchwycić pewne związki, które nie są oczywiste w prostym porównaniu słów. Nadal może się jednak mylić, szczególnie przy terminologii specjalistycznej, wieloznaczności lub różnicach językowych.

Możemy również skonstruować sytuację odwrotną. Dwa teksty używają słowa «transformer». Jeden dotyczy modelu językowego, drugi transformatora energetycznego. Wspólne słowo nie musi oznaczać wspólnego sensu.

Nie podaję Państwu wartości podobieństwa dla tych tytułów, ponieważ nie uruchomiliśmy obliczenia embeddingów. To świadomie pozostawiona luka, nie liczba do zgadnięcia.”

### Pokaż i zrób
Poproś o jeszcze jeden przykład terminu wieloznacznego. Możliwe przykłady: model, agent, attention, inference. Poproś o podanie kontekstów, które pozwolą je rozróżnić.

### Przejście
„Jeśli nasze teksty reprezentujemy w setkach wymiarów, pojawia się nowe pytanie: jak pokazać je na dwuwymiarowym ekranie?”

## Slajd 20. Wielowymiarowy świat na kartce papieru
**Cel:** wyjaśnić ograniczenia projekcji PCA, UMAP i t-SNE.  
**Czas:** 5 min.

### Powiedz

„Nie potrafimy bezpośrednio zobaczyć przestrzeni składającej się z setek wymiarów. Możemy jednak zredukować ją do dwóch lub trzech wymiarów, aby uzyskać wizualizację. Na slajdzie widzimy syntetyczną chmurę punktów, która ilustruje ideę takiej projekcji.

PCA jest metodą liniową, która poszukuje kierunków opisujących możliwie dużą część wariancji danych. t-SNE kładzie duży nacisk na zachowanie relacji sąsiedztwa. UMAP wykorzystuje strukturę sąsiedztw i optymalizację reprezentacji niskowymiarowej. Każda metoda ma inne założenia i inne kompromisy.

Wizualizacja może rozdzielić punkty, które w pierwotnej przestrzeni nie tworzą aż tak wyraźnych grup. Może również ścisnąć obszary o zróżnicowanej strukturze. Szczególnie ostrożnie interpretujmy globalne odległości pomiędzy klastrami w t-SNE oraz wielkości i odstępy grup w projekcjach nieliniowych.

Co robimy zamiast zachwycać się kolorowymi wyspami? Zmieniamy parametry, a w metodach losowych również ziarno losowe, i sprawdzamy stabilność obrazu. Porównujemy sąsiadów w przestrzeni oryginalnej z sąsiadami na mapie. W miarę możliwości weryfikujemy przypisanie do grup w samych tekstach.

Pusta przestrzeń pomiędzy dwiema wyspami nie jest automatycznie luką badawczą. Może wynikać z właściwości projekcji.”

### Pokaż i zrób
Wskaż dwa odległe skupiska. Zadaj pytanie: „Czy mogę powiedzieć, że w nauce nie istnieją publikacje na styku tych obszarów?”. Odpowiedź: nie, trzeba zbadać korpus, przestrzeń źródłową, pokrycie bazy i metodę.

### Przejście
„Mamy reprezentację tematów. Teraz możemy poprosić model językowy o pomoc w ich interpretacji.”

## Slajd 21. Model językowy w laboratorium
**Cel:** ustalić granice delegowania pracy analitycznej do AI.  
**Czas:** 4 min.

### Powiedz

„Model językowy może być bardzo użyteczny, kiedy mamy kilkadziesiąt abstraktów i chcemy znaleźć wspólne wątki. Może zaproponować nazwę klastra, wyodrębnić główne koncepcje albo pomóc nam sformułować pytanie badawcze.

Ale istnieje zasadnicza różnica między tym, że model potrafi napisać wiarygodnie brzmiący tekst, a tym, że posiada dowody na przedstawione twierdzenie. Dlatego wymagamy od niego identyfikatorów konkretnych rekordów i wskazania fragmentów materiału, na których opiera interpretację.

Jeżeli dokument nie zawiera DOI, model nie może po prostu uzupełnić tego pola prawdopodobnym identyfikatorem. Jeżeli brakuje cytowań, nie może ich odtworzyć na podstawie prestiżu czasopisma. Jeżeli nie uruchomiono kodu, model nie może deklarować wykonania obliczeń.

Zawsze sprawdzamy, czy model otrzymał dane, czy tylko opis danych. To są dwie odmienne sytuacje. W pierwszej może pomóc analizować przekazany materiał. W drugiej może zaproponować metodę, ale nie powinien twierdzić, że poznał wynik.

I jeszcze jedna rzecz: zanim wyślemy dane do zewnętrznej usługi, sprawdzamy, czy pozwalają na to warunki licencji, zasady uczelni oraz wymagania ochrony danych.”

### Pokaż i zrób
Zapytaj: „Jeśli AI wskaże numer DOI, którego nie było w materiale, co robimy?”. Odpowiedź: traktujemy go jako niezweryfikowaną informację, sprawdzamy w wiarygodnym źródle lub pozostawiamy brak zgodnie z zasadami analizy.

### Przejście
„Zamiast liczyć na dobrą wolę modelu, zapiszemy wymagania w instrukcji.”

## Slajd 22. Prompt, który wymusza ślad dowodowy
**Cel:** nauczyć konstrukcji promptu audytowalnego.  
**Czas:** 5 min.

### Powiedz

„Ten prompt zaczyna się od ograniczenia źródeł. Pracuj wyłącznie na przekazanej tabeli klastrów i abstraktach. W ten sposób ustalamy, na jakim materiale model może opierać odpowiedź.

Następnie wymagamy nazwy roboczej klastra, trzech przesłanek i identyfikatorów rekordów. Nie prosimy o chwytliwy tytuł. Prosimy o propozycję etykiety, którą można skonfrontować z dokumentami. Identyfikatory muszą pochodzić z wejścia i musimy je potem sprawdzić.

Kolejne polecenie oddziela obserwację, interpretację, hipotezę i ograniczenie. Obserwacja może brzmieć: w ośmiu przekazanych abstraktach występuje motyw klasyfikacji obrazów. Interpretacja: klaster prawdopodobnie dotyczy automatycznej diagnostyki obrazowej. Hipoteza: być może ten obszar rozwija się szybciej od innych. Ograniczenie: nie mamy danych z kilku porównywalnych okresów.

Ważne jest także dopuszczenie odpowiedzi: brak podstaw do rozstrzygnięcia. To nie jest porażka modelu. Jest to często jedyna odpowiedź zgodna z materiałem.

Na końcu prosimy o test, który może podważyć interpretację. Chcemy modelu, który pomaga nam również znaleźć kontrargumenty, a nie tylko uzasadnia pierwszą odpowiedź. Sam prompt nie gwarantuje prawdziwości wyniku. Dlatego teraz sprawdzimy jego działanie.”

### Tekst do skopiowania

```text
Pracuj wyłącznie na przekazanej tabeli klastrów i abstraktach.
Dla każdego klastra podaj: nazwę roboczą, 3 przesłanki i identyfikatory rekordów.
Rozdziel: obserwacje, interpretacje, hipotezy i ograniczenia.
Nie uzupełniaj brakujących DOI, cytowań ani abstraktów.
Jeśli materiał nie uzasadnia wniosku, napisz: brak podstaw do rozstrzygnięcia.
Na końcu zaproponuj test, który może podważyć Twoją interpretację.
```

### Pokaż i zrób
Wyświetl prompt. Wskaż osobno zakres źródeł, wymagany format, zakaz wymyślania oraz test podważający. Zwróć uwagę, że model może zignorować instrukcję, dlatego potrzebna jest weryfikacja każdego przytoczonego identyfikatora.

### Przejście
„Teraz człowiek i AI otrzymają ten sam materiał. Zobaczymy, jak różnią się ich interpretacje.”

## Slajd 23. LAB 02 — nazwij klaster, obroń etykietę
**Cel:** porównać jakość argumentacji człowieka i AI.  
**Czas:** 40 min (5 min przygotowanie, 10 min analiza samodzielna, 10 min AI, 10 min weryfikacja, 5 min dyskusja).

### Powiedz

„Każda para otrzyma od ośmiu do dwunastu tytułów lub abstraktów należących do jednego klastra. Każdy rekord musi mieć identyfikator. Jeżeli pracujemy tylko na tytułach, zapiszcie to jako ograniczenie. Nie wprowadzajcie do modelu materiału, którego nie możecie legalnie udostępnić.

Pierwsza osoba nadaje klastrowi nazwę bez korzystania z AI. Ma zapisać trzy argumenty, wskazać dokumenty, które je wspierają, i zaznaczyć dokumenty, które nie pasują do proponowanej etykiety. Druga osoba wykorzystuje prompt z poprzedniego slajdu. Na tym etapie nie podpowiadamy sobie wzajemnie nazw. Chcemy otrzymać dwie możliwie niezależne propozycje.

Następnie porównujecie wyniki. Czy człowiek i model zauważyli tę samą strukturę? Czy model wskazał rekordy, które naprawdę istnieją? Czy powołuje się na ich rzeczywistą treść? Czy któraś interpretacja nie jest zbyt szeroka albo zbyt wąska?

Nie rozstrzygamy sporu głosowaniem. Rozstrzygamy go na podstawie dokumentów. Możecie pozostać przy dwóch etykietach, jeżeli obie są dobrze uzasadnione i materiał nie pozwala wybrać jednej. Najważniejszy jest zapis uzasadnienia.

Na zakończenie chcę usłyszeć od każdej pary jedno zdanie: jaka obserwacja mogłaby sprawić, że zmienilibyście proponowaną nazwę klastra?”

### Pokaż i zrób

| Element | Człowiek | AI | Weryfikacja |
|---|---|---|---|
| Nazwa robocza | ... | ... | ... |
| Trzy argumenty | ... | ... | ... |
| ID dokumentów | ... | ... | istnieją i pasują? |
| Dokumenty niepasujące | ... | ... | ... |
| Ograniczenie | ... | ... | ... |
| Test podważający | ... | ... | ... |

Po 20 minutach przypomnij o nieweryfikowaniu cytatów przez samo ponowne pytanie AI. Należy wrócić do materiału. Jeżeli uczestnicy nie mają dostępu do modelu, druga osoba wykonuje niezależną analizę ręczną; zapisz zmianę wariantu ćwiczenia.

**Rezultat:** jedna lub dwie obronione etykiety, porównanie argumentów i jawny opis ograniczeń.

### Przejście
„Sprawdziliśmy interpretację tego, co znalazło się na mapie. Teraz zajmiemy się tym, czego na niej nie ma.”

## Slajd 24. Czego nie widać?
**Cel:** wprowadzić mechanizm selekcji i brakujące dane.  
**Czas:** 2 min.

### Powiedz

„Dotychczas analizowaliśmy węzły, które znalazły się na naszych mapach. Najbardziej interesujące pytanie może jednak dotyczyć węzłów, których w ogóle nie uwzględniliśmy.

W analizie danych mamy bardzo silną pokusę uporządkowania zbioru. Puste komórki wyglądają nieestetycznie, utrudniają obliczenia i często powodują błędy programów. Najłatwiej byłoby usunąć wszystkie niepełne rekordy. Ale łatwość obliczenia nie jest argumentem metodologicznym.

Brak danych nie musi być informacją o samym zjawisku. Może być informacją o sposobie jego obserwacji, indeksowania lub eksportowania. Dlatego będziemy badać nie tylko wartości, które posiadamy, ale również strukturę wartości, których nie posiadamy.

Za chwilę pokażę Państwu przykład, w którym jedna linia kodu może odwrócić sens całego badania.”

### Pokaż i zrób
Zrób krótką pauzę przy zdaniu o jednej linii kodu. Nie przedstawiaj każdego braku jako dowodu systematycznej selekcji: to hipoteza do zbadania.

## Slajd 25. Zero, NULL, brak pola
**Cel:** rozróżnić znaną wartość zerową, wartość nieznaną i stany referencji.  
**Czas:** 5 min.

### Powiedz

„Zacznijmy od pięciu rekordów i ich liczby cytowań: zero, dwa, osiem, dziesięć i wartość nieznana. Ile rekordów mamy? Pięć. Ile znanych wartości cytowań? Cztery. Zero jest znaną wartością i dlatego uczestniczy w obliczeniu średniej.

Suma znanych wartości wynosi dwadzieścia. Dzielimy dwadzieścia przez cztery, a nie przez pięć. Średnia znanych cytowań wynosi pięć. Po uporządkowaniu znanych liczb otrzymujemy zero, dwa, osiem i dziesięć. Mediana to średnia dwóch środkowych wartości: dwa plus osiem, podzielone przez dwa, czyli również pięć.

Gdybym zastąpił nieznaną wartość zerem, otrzymałbym średnią cztery oraz medianę dwa. Zmieniłem wynik nie dlatego, że dowiedziałem się czegoś nowego o publikacjach, lecz dlatego, że narzuciłem brakującej wartości konkretne znaczenie.

Z referencjami mamy jeszcze inny problem. Lista może być dostępna i zawierać pozycje, może być potwierdzona jako pusta albo może być niedostępna. Pusta komórka w eksporcie nie musi pozwalać nam odróżnić ostatnich dwóch stanów. Musimy znać semantykę źródła i zachować jawny status.

Zero cytowań też nie oznacza, że publikacja jest bezwartościowa. Oznacza określoną wartość w danym źródle i chwili obserwacji.”

### Pokaż i zrób
Zapisz na tablicy:

| Miara | Nieznana wartość pozostaje brakiem | Nieuprawnione zastąpienie zerem |
|---|---:|---:|
| Rekordy | 5 | 5 |
| Znane wartości źródłowe | 4 | 4 |
| Liczby użyte w obliczeniu | 4 | 5 |
| Suma | 20 | 20 |
| Średnia | 5 | 4 |
| Mediana | 5 | 2 |

Zapytaj, czy można ustalić średnią rzeczywistą dla całej piątki. Odpowiedź: bez poznania nieznanej wartości lub jawnych założeń nie można jej obliczyć dokładnie.

### Przejście
„Teraz sprawdzimy, czy braki mają podobną częstość w różnych grupach publikacji.”

## Slajd 26. Braki nie rozkładają się przypadkowo
**Cel:** analizować braki według grup, bez pochopnego rozpoznawania mechanizmu.  
**Czas:** 5 min.

### Powiedz

„Na slajdzie widzimy przykładową macierz odsetków braków. Każdy wiersz odpowiada innej kombinacji roku i obszaru tematycznego. Każda kolumna odpowiada innemu polu metadanych. Dane są syntetyczne, a ich zadaniem jest pokazanie mechanizmu.

W 2022 roku odsetki braków DOI i abstraktów w obu grupach są podobne. W 2025 roku sytuacja się zmienia. W grupie emerging_AI brakuje siedemdziesięciu procent DOI i osiemdziesięciu procent abstraktów. W grupie tematów bazowych braki są znacznie rzadsze.

Co się stanie, jeżeli zaczniemy wymagać DOI lub abstraktu od wszystkich dokumentów? Proporcjonalnie usuniemy dużo większą część nowego obszaru niż tematów bazowych. Wynik może odzwierciedlać kompletność metadanych, a nie rzeczywistą dynamikę literatury.

W statystyce rozróżniamy mechanizmy MCAR, MAR i MNAR. W uproszczeniu: braki mogą być niezależne od obserwowanych i nieobserwowanych danych, mogą zależeć od innych zaobserwowanych cech albo mogą zależeć od informacji niedostępnej nawet po uwzględnieniu danych obserwowanych. Samo stwierdzenie różnic między grupami nie dowodzi mechanizmu MNAR. Może natomiast podważać założenie o całkowicie losowym rozkładzie braków.

Dlatego zaczynamy od tabeli liczebności i odsetków. Grupujemy dane według roku, tematu i typu źródła. Nie diagnozujemy mechanizmu bez odpowiednich przesłanek.”

### Pokaż i zrób
Wskaż wiersz „2025 · emerging”. Poproś o porównanie 70% i 12% braków DOI. Wyjaśnij, że odsetki nie informują o nakładaniu się braków w różnych polach. Bez danych rekordowych nie wolno wyprowadzać liczby pełnych przypadków przez dodawanie odsetków.

### Przejście
„Zobaczmy teraz liczby, w których selekcja rzeczywiście zmienia kierunek obserwowanego trendu.”

## Slajd 27. Eksperyment: znikający obszar badań
**Cel:** policzyć odwrócenie trendu po filtrze kompletności.  
**Czas:** 6 min.

### Powiedz

„To jest najważniejszy eksperyment dzisiejszego dnia. Mamy sztucznie skonstruowany korpus złożony ze stu dokumentów w 2022 roku i stu dokumentów w 2025 roku. Celowo utrzymujemy takie same liczebności wyjściowe, aby mechanizm był przejrzysty.

W pierwszym roku dwadzieścia dokumentów należy do nowej tematyki. Udział wynosi dwadzieścia procent. W drugim roku mamy czterdzieści takich dokumentów na sto. Udział rośnie do czterdziestu procent. Różnica wynosi dodatnie dwadzieścia punktów procentowych.

Teraz zostawmy wyłącznie pełne przypadki. W 2022 roku pozostaje siedemdziesiąt dokumentów, wśród nich czternaście należących do nowego obszaru. Czternaście podzielone przez siedemdziesiąt daje nadal dwadzieścia procent.

W 2025 roku pozostaje czterdzieści pięć dokumentów, wśród których tylko cztery dotyczą nowej tematyki. Cztery podzielone przez czterdzieści pięć to około osiem przecinek dziewięć procent. Różnica pomiędzy latami wynosi teraz minus jedenaście przecinek jeden punktu procentowego.

Mamy ten sam korpus wyjściowy. Przed filtrowaniem obserwujemy wzrost udziału, po filtrowaniu obserwujemy spadek. Oba obliczenia są arytmetycznie poprawne. Odpowiadają jednak na różne pytania, ponieważ zmieniliśmy populację, której dotyczą.

Nie wyciągam stąd wniosku, że każdy filtr jest zły. Wyciągam wniosek, że filtr zmienia przedmiot analizy i musi być oceniany w odniesieniu do pytania badawczego.”

### Pokaż i zrób
Najpierw pokaż tylko górny wariant, poproś o interpretację, a potem odsłoń lub wskaż dolny.

- Wszystkie poprawne: `40/100 − 20/100 = 0,20`, czyli +20,0 p.p.
- Pełne przypadki: `4/45 − 14/70 ≈ −0,1111`, czyli −11,1 p.p.
- Różnica między oszacowaniami zmiany: około 31,1 p.p.

Zapytaj, czy po zastosowaniu filtra możemy powiedzieć, że cała dziedzina zanika. Odpowiedź: nie; opisujemy udział w wyselekcjonowanym podzbiorze, którego skład istotnie się zmienił.

### Przejście
„Sprawdźmy, co dzieje się nie przy jednym, lecz przy czterech różnych warunkach selekcji.”

## Slajd 28. Cztery reguły selekcji. Cztery odpowiedzi
**Cel:** porównywać liczniki, mianowniki i kierunek wniosku.  
**Czas:** 6 min.

### Powiedz

„W pierwszej regule wykorzystujemy wszystkie rekordy poprawne względem pytania o udział tematu. Potrzebujemy roku i ustalonej etykiety tematycznej. Brak DOI nie musi uniemożliwiać uwzględnienia rekordu w takim zestawieniu.

W drugiej regule wymagamy DOI. W 2022 roku mamy osiemnaście dokumentów emerging_AI na dziewięćdziesiąt zachowanych, czyli dwadzieścia procent. W 2025 roku mamy dwanaście na sześćdziesiąt pięć, czyli około osiemnaście przecinek czterdzieści sześć procent. Zamiast wzrostu otrzymujemy niewielki spadek.

W trzeciej regule wymagamy abstraktu. W pierwszym roku szesnaście na osiemdziesiąt daje dwadzieścia procent. W drugim osiem na pięćdziesiąt pięć daje około czternaście przecinek pięćdziesiąt pięć procent. Spadek jest większy.

Czwarta reguła to pełne przypadki. Czternaście na siedemdziesiąt oraz cztery na czterdzieści pięć. Otrzymujemy największy spadek w naszym eksperymencie.

Proszę zwrócić uwagę na mianowniki. Z każdym filtrem zmienia się nie tylko liczba publikacji z interesującego nas tematu, lecz także liczba wszystkich zachowanych dokumentów. Bez mianownika procent jest niemal pozbawiony kontekstu.

Jeżeli cztery uzasadnione warianty prowadzą do różnych wniosków, nie wybieramy tego, który najlepiej pasuje do naszej narracji. Raportujemy zależność rezultatu od reguły selekcji i wyjaśniamy, która reguła odpowiada głównemu pytaniu.”

### Pokaż i zrób

| Reguła | Udział 2022 | Udział 2025 | Zmiana (p.p.) |
|---|---:|---:|---:|
| Wszystkie poprawne | 20/100 = 20,00% | 40/100 = 40,00% | +20,0 |
| Wymagany DOI | 18/90 = 20,00% | 12/65 = 18,46% | −1,5 |
| Wymagany abstrakt | 16/80 = 20,00% | 8/55 = 14,55% | −5,5 |
| Pełne przypadki | 14/70 = 20,00% | 4/45 = 8,89% | −11,1 |

Obliczaj zmianę na pełnej precyzji i dopiero potem zaokrąglaj. Uwaga: zmiana o 20 p.p. nie jest zmianą względną o 20%; przejście z 20% do 40% odpowiada wzrostowi względnemu o 100%.

### Przejście
„Teraz odwróćmy perspektywę. Zamiast pytać, jaki jest udział tematu po selekcji, zapytajmy, kto został usunięty.”

## Slajd 29. Retencja: kto naprawdę znika?
**Cel:** wykryć różnicową retencję grup.  
**Czas:** 5 min.

### Powiedz

„Retencja to udział rekordów, które przetrwały filtr, w odniesieniu do liczebności swojej grupy przed zastosowaniem tego filtra. Tutaj mianownik jest inny niż przy obliczaniu udziału tematu. To kluczowa różnica.

W 2022 roku mamy osiemdziesiąt dokumentów bazowych. Po filtrze pozostaje pięćdziesiąt sześć. Retencja wynosi siedemdziesiąt procent. Nowy obszar posiada dwadzieścia dokumentów, z których pozostaje czternaście. Retencja również wynosi siedemdziesiąt procent. Filtr zachowuje identyczny odsetek obu grup, dlatego proporcja się nie zmienia.

W 2025 roku sytuacja wygląda inaczej. Z sześćdziesięciu dokumentów bazowych pozostaje czterdzieści jeden, czyli około sześćdziesiąt osiem przecinek trzy procent. Z czterdziestu dokumentów emerging_AI pozostają tylko cztery, czyli dziesięć procent.

W nowym obszarze tracimy więc trzydzieści sześć z czterdziestu dokumentów. Nie dlatego, że wykazaliśmy ich niską jakość. W naszym syntetycznym przykładzie nie spełniają one warunku kompletności.

To pozwala wyjaśnić, dlaczego obserwowany udział nowej tematyki po filtracji maleje. Selekcja jest różnicowa. Nie rozstrzygamy jednak na tej podstawie, dlaczego w rzeczywistych danych wystąpiłyby braki. Mogłyby mieć wiele przyczyn, które należy dopiero zbadać.”

### Pokaż i zrób
Wskaż cztery paski retencji. Zapisz dwa wzory:

- Udział tematu po filtrze = liczba zachowanych publikacji tematycznych / wszystkie zachowane publikacje w roku.
- Retencja grupy = liczba zachowanych publikacji grupy / liczba publikacji tej grupy przed filtrem.

Zapytaj: „Jaka jest różnica retencji grup w 2025 roku?”. Odpowiedź: około 58,3 p.p. (68,3% minus 10%).

### Przejście
„Właśnie poznali Państwo mechanizm na kontrolowanym przykładzie. Teraz sprawdźcie, co wynika z rzeczywistych danych, które macie przed sobą.”

## Slajd 30. LAB 03 — audyt braków i próba odporności
**Cel:** wykonać audyt na pliku CSV, nie na przykładach z prezentacji.  
**Czas:** 60 min (5 min instrukcja, 10 min audyt, 15 min segmentacja, 20 min testy, 10 min raport).

### Powiedz

„To ćwiczenie będzie małym audytem badawczym. Pracujemy na pliku `publikacje_braki.csv`, jeżeli został Państwu udostępniony, lub na własnym eksporcie Scopus. Nie przepisujemy wyników ze slajdów. One ilustrowały mechanizm na danych syntetycznych. Wasze wyniki mogą wyglądać inaczej i to jest całkowicie prawidłowe.

Najpierw wczytujemy plik i sprawdzamy liczbę wierszy, nazwy kolumn, typy wartości i przykładowe rekordy. Nie usuwamy globalnie niepełnych wierszy. Sprawdzamy, jak zapisano brak: czy to rzeczywisty NULL, pusty napis, spacje, specjalny symbol, czy tekstowa etykieta. Nie traktujemy zera cytowań jako braku.

Następnie liczymy braki w każdej kolumnie. Chcę zobaczyć licznik i mianownik, nie tylko procent. Kolejny krok to podział na grupy według roku, tematu oraz typu źródła. Jeżeli wasze dane nie zawierają etykiety tematycznej, najpierw ustalacie klasyfikację, zapisujecie jej definicję i sprawdzacie, czy można porównać lata. Nie tworzycie losowych etykiet po to, żeby ćwiczenie wyszło.

Teraz cztery reguły: wszystkie rekordy poprawne dla pytania badawczego, wymagany DOI, wymagany abstrakt i pełne przypadki w określonym zestawie pól. Dla każdej reguły podajecie, ile rekordów zachowano w 2022 i 2025 roku, ile z nich należy do emerging_AI oraz jaki jest udział tematu. Następnie obliczacie różnicę w punktach procentowych.

Na końcu obliczacie retencję według roku i tematu. Jeżeli w danej grupie nie ma żadnego rekordu wyjściowego albo żadnego zachowanego, nie zamieniacie nieokreślonej miary na zero. Oznaczacie ją jako brak podstaw do obliczenia, jeśli mianownik wynosi zero.

Wyniki zapisujecie jako CSV i wykres PNG. Raport dzielicie na fakty, interpretacje i ograniczenia. Nie macie obowiązku wykazać odwrócenia trendu. Macie obowiązek uczciwie wykazać, czy taki efekt wystąpił.”

### Pokaż i zrób

1. Ustal, czy plik jest syntetyczny czy rzeczywisty, oraz czy zawiera `year`, `topic`, `doi`, `abstract`, `citations` i pole typu źródła. W razie innych nazw przygotuj jawne mapowanie kolumn.
2. Sprawdź duplikaty oraz niepoprawne lata i etykiety. Wyjaśnij ewentualne wykluczenia przed testem; zachowaj ich liczbę.
3. Wykonaj audyt braków globalnie i w segmentach. Rozdziel braki cytowań od znanych zer; statusy referencji rozróżnij tylko na podstawie danych i dokumentacji.
4. Zbuduj cztery maski logiczne na tym samym zbiorze bazowym. Porównaj liczebności oraz udziały bez nadpisywania danych.
5. Zapisz wyniki, retencję i wykres. Weryfikuj, czy licznik nie przekracza mianownika i czy po filtrze liczebność nie rośnie.

**Co oddają uczestnicy:** `audyt_brakow.csv`, `porownanie_regul.csv`, `retencja.csv`, `udzial_tematu.png`, skrypt lub notebook, krótki raport Markdown.

**Pytania kontrolne w trakcie:**

- Czy sprawdziliście, że pusty ciąg znaków jest rozpoznany jako brak?
- Czy w mianowniku znanych cytowań pozostawiliście wartości zerowe?
- Czy wszystkie reguły wykorzystują ten sam wyjściowy korpus?
- Czy definicja pełnego przypadku jest jawna?
- Czy zmiana dotyczy udziału w korpusie, czy udowodnionej zmiany w całej nauce?

### Przejście
„Pokażę teraz fragment kodu, który pozwala skontrolować najważniejszą część tego eksperymentu.”

## Slajd 31. Python: kod, który można skontrolować
**Cel:** omówić kod ze slajdu linia po linii i pokazać bezpieczniejszy wariant.  
**Czas:** 9 min (można pokazać na początku pracy w LAB 03, zachowując łączny czas bloku).

### Powiedz

„Nie zaczynamy od polecenia dropna. Zaczynamy od definicji tego, co jest rekordem poprawnym dla naszego pytania. Jeżeli badamy udział tematu w określonym roku, musimy mieć poprawny rok i znaną, zweryfikowaną kategorię tematyczną. Brak DOI nie musi oznaczać, że nie wiemy, do jakiej kategorii należy publikacja.

Pierwsza linia tworzy słownik reguł. Maska all zawiera wartości logiczne True dla wszystkich rekordów w przygotowanym zbiorze bazowym. Maska doi sprawdza obecność DOI. Maska abstract sprawdza obecność abstraktu. Maska complete wymaga obecności trzech wskazanych pól. To operacyjna definicja pełnego przypadku w tym przykładzie, a nie uniwersalna definicja kompletnej publikacji.

Pętla przechodzi przez wszystkie cztery reguły. Za każdym razem filtrujemy ten sam zbiór danych i wybieramy dwa analizowane lata. Nie filtrujemy wyniku poprzedniej iteracji.

Następnie groupby grupuje rekordy według roku. Funkcja size zwraca liczbę zachowanych rekordów. Druga agregacja liczy wystąpienia etykiety emerging_AI. Dzielimy licznik przez mianownik i otrzymujemy udział.

Jeżeli zbiór po filtrze jest pusty dla jednego roku, zwykłe groupby nie zwróci wiersza dla tego roku. Dlatego w rozszerzonej wersji jawnie odtwarzamy listę analizowanych lat. Liczebność może być zerowa, ale udział pozostaje nieokreślony, jeśli mianownik jest zerowy.

Chcę, żebyście Państwo widzieli, co wykonuje każda instrukcja. Kod ma być dowodem metody, a nie zaklęciem wygenerowanym przez model językowy.”

### Pokaż i zrób — rozszerzenie do demonstracji

Poniższy szablon rozwija kod ze slajdu. Zakłada jawne, wcześniej zweryfikowane etykiety `base` i `emerging_AI`; dopasuj je do rzeczywistego pliku. Zastąp nazwy braków tylko wtedy, gdy są udokumentowane. Kod nie odtwarza brakujących metadanych i nie został tu wykonany na pliku uczestników, którego nie dostarczono wraz z prezentacją.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt

FILE = Path('publikacje_braki.csv')
YEARS = [2022, 2025]
TOPICS = ['base', 'emerging_AI']  # dostosuj do rzeczywistych etykiet
REQUIRED = ['year', 'topic', 'doi', 'abstract', 'citations']
raw = pd.read_csv(FILE)
missing_cols = set(REQUIRED) - set(raw.columns)
if missing_cols:
    raise ValueError(f'Brak wymaganych kolumn: {sorted(missing_cols)}')

# Normalizacja pustych ciągów znaków; bez zastępowania zer brakami.
df = raw.copy().replace(r'^\s*$', pd.NA, regex=True)
df['topic'] = df['topic'].astype('string').str.strip()
year_num = pd.to_numeric(df['year'], errors='coerce')
cit_num = pd.to_numeric(df['citations'], errors='coerce')
invalid_year = df['year'].notna() & year_num.isna()
invalid_cit = df['citations'].notna() & (
    cit_num.isna() | cit_num.lt(0) | cit_num.mod(1).ne(0)
)
print('Nierozpoznane lata:', int(invalid_year.sum()))
print('Nieprawidłowe cytowania:', int(invalid_cit.sum()))
print('Znane zero cytowań:', int(cit_num.eq(0).sum()))

# Nie nadpisuj oryginalnych wartości; osobne maski walidacyjne.
# Raport braków dotyczy wartości po normalizacji pustych napisów.
audit = pd.DataFrame({'n_missing': df.isna().sum(), 'n_total': len(df)})
audit['missing_pct'] = audit['n_missing'] / audit['n_total'].replace(0, float('nan')) * 100
audit.to_csv('audyt_brakow.csv', encoding='utf-8-sig')

# Rekordy poprawne dla konkretnego pytania (rok i temat).
valid = year_num.isin(YEARS) & df['topic'].isin(TOPICS)
base = df.loc[valid].copy()
base['year'] = year_num.loc[valid].astype(int)
print('Poza zakresem lub bez poprawnej etykiety:', int((~valid).sum()))

# W razie dostępności dodaj faktyczną kolumnę typu źródła.
group_cols = ['year', 'topic']
if 'source_type' in base.columns:
    group_cols.append('source_type')
segment = (base.groupby(group_cols, dropna=False, observed=True)[['doi', 'abstract', 'citations']]
           .agg(lambda s: s.isna().sum()))
segment['n_total'] = base.groupby(group_cols, dropna=False, observed=True).size()
for c in ['doi', 'abstract', 'citations']:
    segment[c + '_missing_pct'] = segment[c] / segment['n_total'] * 100
segment.to_csv('audyt_segmentow.csv', encoding='utf-8-sig')

# DOI oznacza obecność pola, a nie niezależne potwierdzenie poprawności DOI.
rules = {
    'all': pd.Series(True, index=base.index),
    'doi': base['doi'].notna(),
    'abstract': base['abstract'].notna(),
    'complete': base['doi'].notna() & base['abstract'].notna()
                & base['citations'].notna() & ~invalid_cit.loc[base.index]
}

# Każdy filtr stosujemy niezależnie do tego samego korpusu bazowego.
records, retention = [], []
idx = pd.MultiIndex.from_product([YEARS, TOPICS], names=['year', 'topic'])
original = base.groupby(['year', 'topic']).size().reindex(idx, fill_value=0)
for name, mask in rules.items():
    selected = base.loc[mask]
    result = (selected.groupby('year')['topic']
              .agg(n='size', k=lambda x: x.eq('emerging_AI').sum())
              .reindex(YEARS, fill_value=0))
    result['share_pct'] = 100 * result['k'] / result['n'].replace(0, float('nan'))
    result['rule'] = name
    result['delta_pp_2025_vs_2022'] = result.loc[2025, 'share_pct'] - result.loc[2022, 'share_pct']
    result.index.name = 'year'
    records.append(result.reset_index())
    kept = selected.groupby(['year', 'topic']).size().reindex(idx, fill_value=0)
    rt = pd.DataFrame({'n_before': original, 'n_after': kept})
    rt['retention_pct'] = 100 * rt['n_after'] / rt['n_before'].replace(0, float('nan'))
    rt['rule'] = name
    retention.append(rt.reset_index())
    assert (result['k'] <= result['n']).all()
    assert (rt['n_after'] <= rt['n_before']).all()

comparison = pd.concat(records, ignore_index=True)
retention_df = pd.concat(retention, ignore_index=True)
comparison.to_csv('porownanie_regul.csv', index=False, encoding='utf-8-sig')
retention_df.to_csv('retencja.csv', index=False, encoding='utf-8-sig')
print(comparison.to_string(index=False))
print(retention_df.to_string(index=False))

# Gdy mianownik jest zerowy, na wykresie nie zastępujemy braku zerem.
ax = comparison.pivot(index='rule', columns='year', values='share_pct').reindex(rules).plot.bar()
ax.set_ylabel('Udział emerging_AI (%)')
ax.set_xlabel('Reguła selekcji')
ax.set_title('Odporność wniosku na regułę selekcji')
plt.xticks(rotation=0)
plt.tight_layout()
plt.savefig('udzial_tematu.png', dpi=180, bbox_inches='tight')
plt.close()
```

**Uwagi metodyczne:** w kodzie rozszerzonym nieprawidłowe cytowania wykluczono tylko w wariancie `complete`. Jest to dodatkowa, jawna decyzja walidacyjna względem uproszczonego kodu slajdu. Raport segmentów opisuje braki, a nie wszystkie błędy wartości. Jeżeli dostępny jest status referencji, należy opracować jego osobną tabelę zgodnie z semantyką źródła. Puste lub nieprawidłowe DOI nie są tu weryfikowane zewnętrznie. Jeśli celem jest analiza wyłącznie obecności pól, usuń warunek `~invalid_cit` i odnotuj zmianę. Przy braku lat 2022 lub 2025 zastosuj uzasadnione okresy porównania i dostosuj kod.

### Przejście
„Mamy już metodę, liczby i narzędzia do kontroli. Teraz spróbujemy połączyć je w samodzielny projekt badawczy.”

---
# BLOK III. PROJEKT I OBRONA WYNIKU

## Slajd 32. Zbuduj mini-studium naukometryczne
**Cel:** połączyć narzędzia, metodę, weryfikację i interpretację.  
**Czas:** 80 min (10 min instrukcja i organizacja, 60 min praca zespołów, 10 min przygotowanie do obrony).

### Powiedz

„Ostatnia część naszego szkolenia jest poświęcona samodzielnemu badaniu. Nie oczekuję wielkiego raportu, kilkudziesięciu wykresów ani skomplikowanego modelu. Oczekuję jednego dobrze zdefiniowanego pytania, dwóch wariantów analizy i audytu tego, co uzyskaliście.

Zespół A zajmuje się dynamiką tematu. Wybiera temat, definiuje dwa porównywalne okresy i oblicza jego udział w korpusie. Następnie sprawdza, czy wynik zależy od sposobu traktowania brakujących metadanych. Chcę zobaczyć zarówno udziały, jak i retencję grup.

Zespół B bada współpracę lub strukturę połączeń. Buduje graf o jasno określonej relacji, identyfikuje potencjalny most i sprawdza, czy obserwacja zachowuje się podobnie po zmianie progu. Jeżeli most znika, próbuje wyjaśnić przyczynę na podstawie danych. Nie musi dowodzić jego trwałości za wszelką cenę.

Zespół C zajmuje się strukturą konceptualną. Wybiera klaster, porównuje etykietę nadaną przez człowieka z etykietą zaproponowaną przez model językowy i sprawdza ich zgodność z dokumentami. Poszukuje również dokumentów, których żadna z etykiet dobrze nie opisuje.

Każdy zespół przedstawia źródło danych, metodę, wynik, najważniejsze ograniczenie i kolejny test. Wynik może być pozytywny, negatywny lub niejednoznaczny. Brak rozstrzygnięcia nie obniża oceny, jeśli potraficie go uzasadnić. Nie chcemy dziś produkować sztucznych odkryć. Chcemy wytworzyć dobrze udokumentowaną wiedzę o analizowanym materiale.”

### Pokaż i zrób
Jeżeli grupa liczy 10 osób, podziel ją na zespoły 3, 3 i 4. W każdym zespole przydziel role: operator danych, analityk metodologiczny, krytyk wyniku, a w czteroosobowym również osoba odpowiedzialna za dokumentację i prezentację. Role mogą się zmieniać.

**Minimalny rezultat zespołu:**

| Element | Wymaganie |
|---|---|
| Pytanie | Jedno pytanie, na które pozwalają odpowiedzieć dostępne dane |
| Korpus | Źródło, data, zapytanie, zakres, liczebność |
| Wariant A | Podstawowa mapa lub podstawowe obliczenie |
| Wariant B | Zmiana jednego parametru lub niezależna interpretacja |
| Audyt | Retencja, stabilność, dokumenty źródłowe lub inny test właściwy dla zadania |
| Wniosek | Jedno zdanie ograniczone do tego, co wykazano |
| Ograniczenia | Co najmniej jedno konkretne ograniczenie i test, który może je zbadać |

**Interwencje prowadzącego:** po 15 minutach zweryfikuj pytania, po 35 minutach obejrzyj pierwszy wariant, po 55 minutach poproś o zapisanie ograniczeń. Nie podawaj zespołom gotowego wniosku. Jeżeli nie mają danych do zamierzonego pytania, pomóż zawęzić jego zakres zamiast uzupełniać dane fikcją.

### Przejście
„Zanim zaczniemy obronę, pokażę Państwu prosty schemat, który pozwala uniknąć największego błędu w interpretacji.”

## Slajd 33. Od obserwacji do twierdzenia
**Cel:** zbudować hierarchię uzasadnienia wniosku.  
**Czas:** 10 min.

### Powiedz

„Zwróćmy uwagę na cztery poziomy. Pierwszy to dane. Na przykład w 2025 roku czterdzieści spośród stu analizowanych dokumentów zaklasyfikowaliśmy do emerging_AI. To konkretna informacja, pod warunkiem że klasyfikacja jest poprawna i korpus został określony.

Drugi poziom to obserwacja. Jeśli w porównywalnym korpusie z 2022 roku udział wynosił dwadzieścia procent, możemy powiedzieć, że w analizowanym materiale wzrósł z dwudziestu do czterdziestu procent. Musimy wyraźnie zaznaczyć, że mówimy o wybranym korpusie.

Trzeci poziom to hipoteza. Być może w dyscyplinie wzrosło zainteresowanie tym zagadnieniem. To już jest interpretacja wykraczająca poza samą arytmetykę. Wymaga sprawdzenia, czy korpus jest odpowiednią reprezentacją badanej dyscypliny i czy nie zmieniły się warunki gromadzenia danych.

Czwarty poziom to test. Możemy powtórzyć analizę w innej bazie, zbadać zmianę pokrycia czasopism, porównać retencję lub sprawdzić, czy klasyfikacja tematyczna jest stabilna. Test powinien być tak dobrany, by w razie niezgodnego wyniku rzeczywiście podważał naszą hipotezę.

Największy błąd polega na przeskoczeniu od liczby bezpośrednio do twierdzenia o świecie. Czterdzieści dokumentów w korpusie nie dowodzi samo przez się, że cała światowa nauka zmieniła kierunek. To różne poziomy wypowiedzi.

Podczas prezentacji zespołów będę więc pytać: które zdanie jest obserwacją, które jest interpretacją, a które hipotezą? Jeżeli nie potraficie ich rozdzielić, zmodyfikujcie sposób przedstawienia wyniku.”

### Pokaż i zrób
Podaj uczestnikom zdanie: „AI wypiera tradycyjne metody badawcze”. Poproś o przeredagowanie go na zdanie ograniczone do konkretnego materiału. Przykład poprawnej formy: „W analizowanym korpusie udział dokumentów z etykietą AI wzrósł z X% do Y%; bez kontroli pokrycia i retencji nie można stwierdzić, że tradycyjne metody są wypierane w całej dyscyplinie”. X i Y należy zastąpić rzeczywistymi obliczeniami, nie wartościami wymyślonymi.

### Przejście
„Właśnie w ten sposób będziemy oceniać Państwa projekty.”

## Slajd 34. Rubryka oceny projektu
**Cel:** przeprowadzić transparentną ocenę i krótką obronę zespołów.  
**Czas:** 15 min (po 5 min na zespół: 3 min prezentacja, 2 min pytania).

### Powiedz

„Każdy projekt ocenimy według pięciu kryteriów. Za każde można otrzymać zero, jeden lub dwa punkty. Zero oznacza brak danego elementu, jeden oznacza element obecny, ale niekompletny, a dwa oznaczają realizację kryterium w sposób pozwalający skontrolować wynik.

Pierwsze kryterium dotyczy korpusu. Czy wiemy, skąd pochodzą dane, kiedy zostały pobrane, jakie zapytanie zastosowano i jaki okres obejmują?

Drugie dotyczy metody. Czy potrafimy odtworzyć konstrukcję grafu lub obliczenia? Czy znamy jednostki analizy, relację, progi i ustawienia?

Trzecie kryterium to wynik. Czy mapa jest czytelna, a liczby mają właściwe mianowniki? Czy rozumiemy, co pokazuje kolor, rozmiar i oś wykresu?

Czwarte dotyczy odporności. Czy zespół rzeczywiście porównał co najmniej dwa warianty? Czy sprawdził retencję, stabilność lub wiarygodność interpretacji w sposób odpowiedni dla swojego pytania?

Piąte kryterium to interpretacja. Czy wnioski wynikają z przedstawionych dowodów? Czy ograniczenia są konkretne i czy kolejny test mógłby dostarczyć informacji, której brakuje?

Maksymalnie można uzyskać dziesięć punktów. Nie będę przyznawać dodatkowych punktów za najbardziej efektowną grafikę ani odejmować za to, że hipoteza się nie potwierdziła. Dobrze udokumentowany brak potwierdzenia może być znacznie lepszym wynikiem niż spektakularne twierdzenie bez dowodu.”

### Pokaż i zrób

| Kryterium | 0 pkt | 1 pkt | 2 pkt |
|---|---|---|---|
| Korpus | brak informacji | częściowy opis | źródło, data, zapytanie i zakres |
| Metoda | nieznana | część ustawień | odtwarzalne ustawienia i definicje |
| Wynik | nieczytelny lub bez podstaw | częściowy opis | czytelny, z liczbami i legendą |
| Odporność | brak testu | test niepełny | porównanie i wyjaśnienie różnic |
| Interpretacja | nieuzasadnione twierdzenia | ograniczenia ogólne | dowody, konkretne ograniczenia i następny test |

Po każdej prezentacji zadaj jedno pytanie związane z najsłabszym punktem metody. Przykłady:

- Zespół A: „Która grupa straciła największą część rekordów?”
- Zespół B: „Czy ten sam most istnieje przy innym progu i co dokładnie reprezentuje?”
- Zespół C: „Który dokument stanowi najsilniejszy kontrargument wobec etykiety?”

Zapisz wynik od 0 do 10. Rubryka służy ćwiczeniu i informacji zwrotnej; nie jest formalną skalą ocen UŁ, o ile nie została tak ustanowiona.

### Przejście
„Każdy z Państwa może tę samą procedurę wykorzystać później we własnym badaniu. Zostawię Państwu minimalną listę kontrolną.”

## Slajd 35. Publikowalna mapa: minimalny standard
**Cel:** utrwalić zasady odtwarzalności i dokumentowania decyzji.  
**Czas:** 10 min.

### Powiedz

„Kiedy przygotowujemy mapę do artykułu, raportu lub rozprawy, jej odtwarzalność nie jest dodatkiem. Jest częścią wyniku. Osoba, która nie uczestniczyła w naszej analizie, powinna rozumieć, w jaki sposób powstała.

Zaczynamy od bazy danych i daty eksportu. Bazy ulegają zmianom, dlatego późniejszy eksport może zawierać inną liczbę rekordów. Zapisujemy pełne zapytanie, zakres lat i zastosowane filtry. Samo stwierdzenie, że analizę wykonano na podstawie Scopus, jest niewystarczające.

Następnie opisujemy braki. Pokazujemy, ile dokumentów nie spełniało warunków analizy, jakie pola były niedostępne i czy retencja różniła się między grupami. Zapisujemy definicję relacji, jednostkę analizy, progi oraz istotne ustawienia programu.

Zachowujemy kod, wersje narzędzi, konfigurację i ziarna losowe tam, gdzie mają znaczenie. Jeśli wykorzystaliśmy AI, dokumentujemy nazwę modelu lub dostępną identyfikację wersji, prompt, przekazany materiał i sposób weryfikacji odpowiedzi. Nie gwarantuje to uzyskania identycznej odpowiedzi modelu w przyszłości, ale poprawia przejrzystość procesu.

Wyjaśniamy, jak nadano etykiety klastrom. Pokazujemy przynajmniej jeden test odporności. I wreszcie sprawdzamy, czy możemy udostępnić dane zgodnie z licencją oraz zasadami uczelni. Jeśli nie wolno udostępnić surowego eksportu, nadal możemy w dopuszczalnym zakresie opublikować kod, parametry, definicje i zagregowane wyniki.

W dokumentacji szczególnie ważne są decyzje o wykluczeniu danych. To, co usunęliśmy, może mieć dla interpretacji takie samo znaczenie jak to, co zachowaliśmy.”

### Pokaż i zrób
Poproś uczestników, aby porównali swój projekt z poniższą listą. Każdy zaznacza elementy, które już posiada, oraz jeden brak, który powinien uzupełnić przed wykorzystaniem wyniku w publikacji.

- [ ] Baza danych, data i format eksportu.
- [ ] Pełne zapytanie, okres, typy dokumentów i kryteria selekcji.
- [ ] Liczebność przed i po filtracji, powody wyłączeń, audyt braków i retencja.
- [ ] Jednostka analizy, definicja krawędzi, metoda liczenia i normalizacji.
- [ ] Parametry klasteryzacji, rozmieszczenia i projekcji; wersje narzędzi.
- [ ] Kod lub zapis ustawień; model i prompt, jeśli użyto AI.
- [ ] Dowody dla etykiet, identyfikatory źródłowe i ograniczenia.
- [ ] Porównanie wariantów i test podważający.
- [ ] Warunki licencyjne, ochrona danych i zakres możliwego udostępnienia.

### Przejście
„Na koniec wrócimy do pytania, którym rozpoczęliśmy dzisiejsze zajęcia.”

## Slajd 36. Mapa jest początkiem pytania
**Cel:** zakończyć szkolenie mocną syntezą i dyskusją.  
**Czas:** 5 min.

### Powiedz

„Na początku zapytałem Państwa, czy piękna mapa może nas oszukać. Dzisiaj zobaczyliśmy, że atrakcyjność obrazu nie jest miarą poprawności metody. Widzieliśmy, jak ten sam korpus może tworzyć różne grafy. Widzieliśmy, jak po zmianie jednego progu znika część struktury. Widzieliśmy, że podobieństwo semantyczne i podobieństwo słów nie są tym samym. I zobaczyliśmy, że filtr kompletności może odwrócić kierunek obserwowanego trendu.

Jeżeli miałbym zostawić Państwu jedną zasadę, brzmiałaby ona następująco: nie pytajcie wyłącznie, co pokazuje mapa. Pytajcie, jakie decyzje sprawiły, że pokazuje właśnie to.

Sztuczna inteligencja rozszerza nasze możliwości analityczne. Potrafi pomóc nam dostrzec strukturę w ogromnej liczbie dokumentów, zaproponować interpretację, wygenerować kod i wskazać nowe pytania. Nie zwalnia nas jednak z odpowiedzialności za prawdziwość twierdzeń.

Mapa nauki nie jest końcem badania. Jest miejscem, w którym badanie nabiera nowych pytań. Najcenniejsza mapa nie pokazuje tylko tego, co wiemy. Pokazuje, czego nie potrafimy jeszcze dowieść.

Chciałbym, żeby każdy z Państwa pomyślał teraz o swoim własnym obszarze badań. Co musiałoby się wydarzyć, abyście zmienili zdanie na temat wniosku, który uważacie dziś za prawdziwy? Jakie dane, jaki eksperyment lub jaka zmiana metody mogłyby go podważyć?

To pytanie jest ważniejsze niż znajomość dowolnego programu. Programy będą się zmieniać. Odpowiedzialność za wniosek pozostanie po stronie badacza.

Dziękuję Państwu za wspólne trzy dni pracy.”

### Pokaż i zrób
Pozostaw slajd finałowy na ekranie. Po pytaniu o podważenie wniosku odczekaj kilka sekund. Pozwól uczestnikom podać własne przykłady. Nie odpowiadaj za nich. Na końcu wskaż dokumentację narzędzi i zachęć do zachowania wyników ćwiczeń.

---

# Aneks prowadzącego

## A. Pytania awaryjne na dyskusję

| Pytanie | Odpowiedź lub kierunek dyskusji |
|---|---|
| Czy największy klaster jest najważniejszy? | Nie. Wielkość zależy od miary, korpusu i metody grupowania. |
| Czy publikacja bez DOI jest błędna? | Nie. DOI nie musi być nadany, może też być niedostępny w eksporcie. |
| Czy zero cytowań oznacza brak znaczenia? | Nie. To znana liczba w określonym źródle i czasie. |
| Czy brak referencji oznacza brak bibliografii? | Nie zawsze. Należy odróżnić potwierdzoną pustą listę od niedostępności danych. |
| Czy bliskie punkty na UMAP dowodzą identyczności pojęć? | Nie. Sprawdź podobieństwo w przestrzeni źródłowej i treść. |
| Czy można uznać odpowiedź AI za dowód? | Nie bez weryfikacji danych, obliczeń i źródeł. |
| Czy usuwanie braków jest zawsze błędem? | Nie. Bywa uzasadnione dla konkretnej miary, ale wymaga jawnego kryterium i kontroli skutków. |
| Czy zanik trendu po filtrze dowodzi zaniku dziedziny? | Nie. Wniosek dotyczy wyselekcjonowanego podzbioru. |
| Czy różne wyniki oznaczają, że analiza jest nieudana? | Nie. Różnice mogą być najważniejszą informacją o wrażliwości metody. |
| Czy macierz braków dowodzi MNAR? | Nie. Wymaga to dodatkowych założeń i informacji. |

## B. Wzór raportu końcowego do skopiowania

```markdown
# Mini-studium naukometryczne

## Pytanie badawcze

## Źródło, zakres i liczebność korpusu

## Definicja jednostki, relacji i parametrów

## Wariant A: metoda i wynik

## Wariant B: metoda i wynik

## Audyt braków / retencja / stabilność

## Fakty (zweryfikowane obserwacje)

## Interpretacja

## Hipoteza i test, który może ją podważyć

## Ograniczenia

## Kod, ustawienia, wersje narzędzi i źródła
```

## C. Dokumentacja wskazana w prezentacji

- VOSviewer: <https://www.vosviewer.com/> oraz <https://app.vosviewer.com/docs/>
- Bibliometrix: <https://www.bibliometrix.org/>
- CiteSpace: <https://citespace.podia.com/>
- OpenAlex: <https://help.openalex.org/data/works/>

Adresy przeniesiono z prezentacji; nie były w tym opracowaniu ponownie sprawdzane online. Interfejsy i możliwości programów zależą od wersji i dostępnych danych.

## D. Ważne informacje o materiale

Scenariusz opracowano na podstawie tekstu wszystkich 36 slajdów i notatek prowadzącego w dostarczonym PowerPoincie. Propozycje wypowiedzi, czasów, pytań, ćwiczeń i rozszerzony kod to autorskie rozwinięcia dydaktyczne. Nie zmieniano samego pliku PPTX. Rzeczywisty plik danych do laboratoriów nie stanowił załącznika do tej prośby, dlatego scenariusz nie zawiera zmyślonych wyników z niego. Przykłady liczbowe ze slajdów są syntetyczne. Datę pozostawiono zgodną z prezentacją, nie z datą sporządzenia scenariusza.
