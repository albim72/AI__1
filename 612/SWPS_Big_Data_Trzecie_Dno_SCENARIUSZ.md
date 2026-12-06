# SWPS | Big Data & Data Science
## Dane mają trzecie dno
### Pełny scenariusz wykładu dla prowadzącego
**25 slajdów | 6 grudnia 2026 | dr Marcin Albiniak**

**Proponowany czas:** 70 minut, wraz z pytaniami i dyskusją. Przy szybszym prowadzeniu można skrócić przykłady i mini-audyt.

Przykłady instytucjonalne są fikcyjne. Wykład ma charakter edukacyjny, nie stanowi porady prawnej ani klinicznej. Przed realnym wdrożeniem wymagane są ocena konkretnego celu, aktualnych przepisów, umów i ryzyka oraz konsultacje z właściwymi specjalistami.

## Jak korzystać
Czytaj tekst w sekcji „Powiedz” wprost lub wykorzystaj go jako gotowy skrypt. Wskazówki w kursywie określają kolejność działań na slajdzie. Podane czasy uwzględniają krótkie pytania do grupy.

---

## Slajd 01. Dane mają trzecie dno
**Czas:** 2 min | **Blok:** 01 / PERSPEKTYWA

**Na ekranie:** Big Data & Data Science • od rekordu do odpowiedzialności

### Krok 1. Pokaż i wskaż

*Wskaż kolejno trzy poziomy. Zatrzymaj się na najgłębszym.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Na dzisiejszych zajęciach wykonaliśmy coś, co jest typowym początkiem pracy data scientista. Mieliśmy pięćdziesiąt tysięcy rekordów, wartości brakujące, duplikaty, błędy i model. Potrafiliśmy zbudować pipeline i policzyć metryki. Ale teraz chciałbym Państwa zaprosić do świata, w którym dane nie są przygotowanym zbiorem do ćwiczeń. W którym ktoś te dane wytwarza, ktoś odpowiada za ich ochronę, a ktoś inny ponosi konsekwencje decyzji modelu.

Spójrzmy na tę górę lodową. Nad powierzchnią widzimy kod i wynik. Pod powierzchnią znajdują się znaczenie danych oraz warunki ich legalnego i odpowiedzialnego wykorzystania. To właśnie jest trzecie dno. Najbardziej interesujące problemy zaczynają się wtedy, kiedy technicznie potrafimy coś zrobić, ale nie wiemy jeszcze, czy mamy do tego prawo, czy wynik ma sens i czy nie zaszkodzi człowiekowi. Nie będę dziś przedstawiał prawa jako przeszkody. Pokażę je jako jeden z parametrów architektury systemu.

### Krok 3. Zamknij slajd

**Powiedz:** Nie wystarczy umieć policzyć. Trzeba wiedzieć, co wolno policzyć i co z tego wynika.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 02. Trzy pytania, zanim uruchomimy model
**Czas:** 2 min | **Blok:** 01 / PERSPEKTYWA

**Na ekranie:** Dane technicznie poprawne mogą być semantycznie fałszywe i prawnie niedostępne.

### Krok 1. Pokaż i wskaż

*Zapytaj: które z tych pytań najczęściej pomijają zespoły techniczne?*

### Krok 2. Powiedz (tekst do wygłoszenia)

Zanim zaczniemy pracować nad modelem, proponuję zadać trzy pytania. Pierwsze brzmi: czy możemy? Czy potrafimy połączyć tabele, odczytać format i wykonać obliczenia? Drugie brzmi: czy rozumiemy? Co dokładnie oznacza kolumna, kto i kiedy ją wypełnił, czy brak jest przypadkowy, czy odzwierciedla sposób działania instytucji? Trzecie pytanie brzmi: czy wolno? Czy uprawnienie do odczytu danych obejmuje nasz konkretny cel, czy możemy je przekazać dostawcy i czy zakres jest niezbędny?

Wyobraźmy sobie bazę zawierającą wyniki badań laboratoryjnych. Administrator techniczny może mieć możliwość wykonania zapytania do całej bazy. To nie znaczy, że każdy projekt analityczny ma prawo wykorzystać wszystkie rekordy. Z kolei poprawne upoważnienie nie gwarantuje, że stężenia zostały zapisane w porównywalnych jednostkach. Te trzy pytania są niezależne. Proszę zapamiętać prostą regułę: możliwość techniczna nie jest uprawnieniem, uprawnienie nie jest dowodem jakości, a jakość nie jest jeszcze dowodem użyteczności.

### Krok 3. Zamknij slajd

**Powiedz:** Każda z trzech odpowiedzi musi być pozytywna. Żadna nie zastępuje pozostałych.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 03. Dzisiejsze laboratorium: co mówi wynik?
**Czas:** 3 min | **Blok:** 01 / PERSPEKTYWA

**Na ekranie:** Rzeczywiste obliczenia na syntetycznym zbiorze medycznym • wspólny test

### Krok 1. Pokaż i wskaż

*Wskaż różnicę B–A, następnie zapytaj, czy wybraliby model tylko po AUC.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Wróćmy na chwilę do dzisiejszego notebooka. Mieliśmy cztery modele: klasyfikator naiwny przewidujący klasę większościową, wariant A z podstawową imputacją, wariant B z czyszczeniem i imputacją oraz wariant C z flagami braków. Każdy wariant A, B i C wykorzystywał to samo drzewo decyzyjne, te same hiperparametry i ten sam podział na zbiory. Po deduplikacji zostało czterdzieści dziewięć tysięcy pięćset rekordów, w tym dziewięć tysięcy dziewięćset w teście.

Spójrzmy na ROC-AUC. Różnica pomiędzy B a A wynosi około siedmiu tysięcznych. C wypadł minimalnie gorzej od B. To nie jest dowód, że bardziej złożone przetwarzanie zawsze przegrywa. Jest to wynik konkretnego eksperymentu. W szpitalu zadałbym jeszcze zupełnie inne pytania: jaki jest koszt przeoczenia ponownej hospitalizacji, czy wynik jest dobrze skalibrowany, czy sprawdzi się w innym szpitalu i czy możemy w ogóle wykorzystać dokumentację w tym celu? Żadna z tych odpowiedzi nie wynika automatycznie z AUC.

### Krok 3. Zamknij slajd

**Powiedz:** B poprawia ROC-AUC względem A o 0,0069. To obserwacja, nie dowód przewagi.

**Podstawa / źródło:** Wyniki lokalnego laboratorium: wyniki.csv (6.12.2026); dane syntetyczne.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 04. Skąd naprawdę przychodzi rekord?
**Czas:** 2 min | **Blok:** 02 / DANE

**Na ekranie:** W przedsiębiorstwie dane są produktem ubocznym procesów.

### Krok 1. Pokaż i wskaż

*Przejdź po strzałkach od lewej do prawej, a potem od modelu do źródła.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W podręczniku rekord wygląda jak element tabeli. W organizacji ma historię. Najpierw wydarza się coś w świecie rzeczywistym. Potem człowiek lub urządzenie rejestruje zdarzenie. System informatyczny nadaje mu strukturę, integracja przenosi je do kolejnej bazy, a na końcu model otrzymuje konkretną cechę. Na każdym etapie może dojść do utraty informacji. Lekarz może wpisać wynik w tekście, urządzenie może wysłać sygnał po czasie, system może zastąpić brak zerem, a ETL może błędnie dopasować klucz.

Dlatego potrzebujemy data lineage, czyli informacji o pochodzeniu oraz kolejnych transformacjach danych. Jeżeli ktoś zapyta, skąd model wziął konkretną wartość, powinniśmy móc wskazać tabelę, wersję, czas pobrania, regułę i odpowiedzialnego za źródło. Nie chodzi o to, aby pamiętać wszystko w głowie. Chodzi o to, aby organizacja potrafiła odtworzyć wynik. Bez takiej ścieżki trudno zarówno naprawić błąd, jak i uzasadnić decyzję przed audytorem.

### Krok 3. Zamknij slajd

**Powiedz:** Lineage: trzeba umieć przejść od predykcji z powrotem do źródła.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 05. NULL nie jest jednym zjawiskiem
**Czas:** 3 min | **Blok:** 02 / DANE

**Na ekranie:** Brak wartości to informacja o procesie, nie tylko o komórce.

### Krok 1. Pokaż i wskaż

*Poproś o trzy przykłady, kiedy zero jest poprawne, a kiedy błędne.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Wróćmy do zer i braków. Dwie identyczne wartości w DataFrame mogą mieć zupełnie inne znaczenie. Zero leków przy wypisie jest możliwe. Zero stężenia glukozy w zwykłym klinicznym zapisie jest sygnałem do weryfikacji. W danych przemysłowych zero prędkości maszyny może być całkowicie prawidłowe, ponieważ maszyna jest wyłączona. W innym systemie zero może być kodem błędu.

Podobnie z NaN. Jeżeli HbA1c nie została zbadana, przyczyna może wiązać się ze stanem pacjenta i decyzją lekarza. Jeżeli wynik zniknął podczas migracji, mamy inny mechanizm. W statystyce odróżniamy MCAR, MAR i MNAR, czyli różne zależności mechanizmu braków od danych obserwowanych i nieobserwowanych. Z samych obserwacji nie zawsze rozstrzygniemy, który mechanizm występuje. Dlatego nie wolno bezrefleksyjnie uzupełniać wszystkich braków medianą. Najpierw pytamy o proces, potem wybieramy metodę i dokumentujemy założenia. Czasem flaga braku pomaga, czasem ujawnia niepożądany skrót modelu, a czasem brak należy pozostawić jako informację.

### Krok 3. Zamknij slajd

**Powiedz:** Zachowuj przyczynę braku, jeśli jest dostępna; nie imputuj wszystkiego automatycznie.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 06. Duże dane nie usuwają małego błędu
**Czas:** 2 min | **Blok:** 02 / DANE

**Na ekranie:** Większa próba zmniejsza niektóre błędy losowe, ale nie naprawia systematycznej selekcji.

### Krok 1. Pokaż i wskaż

*Wskaż zwężające się warstwy; podkreśl, że to schemat, nie dane empiryczne.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Big Data bardzo łatwo prowadzi nas do złudzenia pewności. Jeżeli mamy milion rekordów, możemy odnieść wrażenie, że wynik musi być wiarygodny. Ale milion rekordów może pochodzić z jednej sieci szpitali, jednego typu maszyny lub jednej grupy klientów. Model będzie bardzo dobrze opisywał sposób, w jaki ta instytucja gromadziła dane, a niekoniecznie świat poza nią.

Zobaczmy przykład. Jeśli usuniemy wszystkie rekordy z brakami, możemy usunąć pacjentów, którym rzadziej wykonywano badania. Jeśli będziemy trenować na maszynach pochodzących z jednej linii, nie wiemy, czy model poradzi sobie po wymianie czujnika. Zjawisko nazywamy między innymi błędem selekcji. W praktyce porównujemy populację źródłową z docelową, badamy pokrycie grup i okresów, a także rozkłady błędów w podgrupach. Nie musimy automatycznie zbierać dodatkowych danych wrażliwych. Najpierw ustalamy, jakie sprawdzenie jest potrzebne, możliwe i legalne. Więcej danych nie zastępuje reprezentatywności.

### Krok 3. Zamknij slajd

**Powiedz:** 100 milionów rekordów z jednej procedury nie daje reprezentatywności automatycznie.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 07. Czas jest granicą informacji
**Czas:** 3 min | **Blok:** 02 / DANE

**Na ekranie:** Data leakage: model poznaje odpowiedź, zanim powinien ją znać.

### Krok 1. Pokaż i wskaż

*Wskaż linię t0 i prawą stronę, której model nie może widzieć.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W naszym dzisiejszym zadaniu występowała kolumna status_po_30d. Była dostępna w pliku, ale nie była dostępna w momencie wypisu pacjenta. To idealny przykład data leakage. W trakcie treningu możemy oczywiście znać późniejszy wynik, bo potrzebujemy go jako etykiety. Nie wolno jednak podawać modelowi informacji powstałej po momencie, w którym miałby zostać użyty.

W przemyśle analogiczny błąd występuje wtedy, gdy użyjemy raportu naprawy do przewidywania awarii, która dopiero ma nastąpić. W sprzedaży, gdy znamy status zwrotu przed przewidywaniem zakupu. Czasem wyciek jest subtelniejszy, na przykład przez agregat obliczony z całego miesiąca, chociaż predykcja miała nastąpić w połowie miesiąca. Dlatego oprócz czasu zdarzenia potrzebujemy czasu, kiedy informacja była faktycznie dostępna. Dzielimy dane odpowiednio do celu: czasowo, grupowo lub losowo tylko wtedy, gdy to uzasadnione. Imputację i inne dopasowywane transformacje uczymy wyłącznie na treningu. W praktyce lepszy jest skromniejszy prawdziwy wynik niż imponujący wynik z przyszłości.

### Krok 3. Zamknij slajd

**Powiedz:** Dane z przyszłości mogą służyć do budowy etykiety, lecz nie jako cecha w momencie predykcji.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 08. Data Quality jako brama, nie kosmetyka
**Czas:** 2 min | **Blok:** 02 / DANE

**Na ekranie:** Nie każda anomalia wymaga naprawy. Każda istotna anomalia wymaga decyzji.

### Krok 1. Pokaż i wskaż

*Pokaż trzy stany. Zapytaj, czy anomalia drgań powinna być usunięta.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W projekcie nie chciałbym mieć osobnego notebooka, który raz na zawsze czyści dane, i później nikt nie wie, co się stało. Wolę zdefiniować bramy jakości. Pierwsza sprawdza schemat: czy kolumny istnieją, czy klucze są zgodne, czy typy danych się nie zmieniły. Druga sprawdza semantykę: czy jednostka pomiaru jest poprawna, czy kategorie należą do uzgodnionego słownika, czy reguła zakresu jest uzasadniona. Trzecia sprawdza czas. Czwarta mówi, co robimy, gdy kontrola się nie powiedzie.

Proszę zwrócić uwagę: wartość odstająca nie jest automatycznie błędna. Jeżeli czujnik rejestruje ekstremalne drganie, może to być właśnie awaria, której poszukujemy. Dlatego proponuję trzy stany: pass, warn i fail. Błąd krytyczny zatrzymuje publikację danych lub kieruje je do kwarantanny. Ostrzeżenie uruchamia weryfikację przez właściciela danych. Dla każdej reguły zapisujemy próg, uzasadnienie, liczbę naruszeń oraz sposób działania. Tak preprocessing staje się częścią niezawodności systemu.

### Krok 3. Zamknij slajd

**Powiedz:** PASS → dalszy przepływ  |  WARN → kontrola  |  FAIL → kwarantanna

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 09. RODO: dostęp to nie legalność
**Czas:** 3 min | **Blok:** 03 / PRAWO

**Na ekranie:** Dla danych osobowych najpierw cel i podstawa, potem zakres i zabezpieczenia.

### Krok 1. Pokaż i wskaż

*Rozróżnij art. 6 od art. 9; powiedz, że przykład nie jest opinią prawną.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Zanim wejdziemy w konkretne branże, ustalmy fundament. RODO dotyczy danych osobowych, czyli informacji o osobie zidentyfikowanej lub możliwej do zidentyfikowania. Nie dotyczy automatycznie każdego pomiaru temperatury maszyny, ale jeśli telemetria pozwala zidentyfikować pracownika, sytuacja się zmienia. Zaczynamy od celu: po co zbieramy i przetwarzamy dane? Następnie ustalamy podstawę z artykułu szóstego. W przypadku danych szczególnych, takich jak dane dotyczące zdrowia, potrzebujemy również właściwego wyjątku od zakazu z artykułu dziewiątego.

Nie sprowadzajmy prawa do zgody. W zależności od konkretnego przypadku podstawą może być na przykład obowiązek prawny albo zadanie realizowane w interesie publicznym; nie wybieramy podstawy dowolnie. Badania naukowe mogą korzystać ze szczególnych zasad i zabezpieczeń z artykułu osiemdziesiątego dziewiątego, ale nie jest to samodzielna zgoda na dowolny dostęp. Dochodzą minimalizacja, ograniczenie przechowywania, rozliczalność i odpowiednie bezpieczeństwo. Ustalenie tego należy do administratora, przy wsparciu IOD i prawników. Naszą rolą jako data scientistów jest przełożenie tych wymagań na projekt danych.

### Krok 3. Zamknij slajd

**Powiedz:** Zgoda jest jedną z podstaw, nie uniwersalnym zezwoleniem. Dostęp techniczny to nie upoważnienie.

**Podstawa / źródło:** RODO (UE) 2016/679, art. 4–6, 9, 25, 32, 35, 89.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 10. Szpital: jedna osoba, wiele systemów
**Czas:** 3 min | **Blok:** 03 / MEDYCYNA

**Na ekranie:** Dane kliniczne, rozliczeniowe i badawcze mają różne cele oraz definicje.

### Krok 1. Pokaż i wskaż

*Wskaż sześć systemów wokół pacjenta i omów różnice celu.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W szpitalu bardzo rzadko istnieje jedna idealna baza danych. Mamy system szpitalny i elektroniczną dokumentację, laboratorium, obrazowanie, aptekę, rozliczenia i rejestry badawcze. W każdym systemie pacjent może występować pod innym kluczem, badanie może mieć inny kod, a zdarzenie inny czas. Kody rozliczeniowe służą między innymi do rozliczenia świadczenia, więc nie należy traktować ich bezkrytycznie jako kompletnego obrazu stanu klinicznego.

W praktyce potrzebujemy bezpiecznego mechanizmu powiązania rekordów, słownika jednostek, definicji pobytu i uzgodnienia z personelem klinicznym. Standardy takie jak HL7 FHIR, DICOM czy modele wspólnych danych pomagają w interoperacyjności, lecz same nie gwarantują jakości i nie nadają prawa dostępu. Ponadto lekarz uprawniony do leczenia pacjenta i analityk realizujący projekt badawczy nie mają automatycznie tego samego zakresu dostępu. Dlatego projekt rozpoczyna się od rozmowy z klinicystą, właścicielem systemu, administratorem danych i IOD. Dopiero potem projektujemy ekstrakcję.

### Krok 3. Zamknij slajd

**Powiedz:** Integracja wymaga mapowania pojęć, czasu, uprawnień i tożsamości pacjenta.

**Podstawa / źródło:** Ustawa o prawach pacjenta i RPP, art. 23–27; RODO art. 9, 32.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 11. Przypadek: przewidywanie readmisji
**Czas:** 3 min | **Blok:** 03 / MEDYCYNA

**Na ekranie:** Scenariusz dydaktyczny • 30 dni od wypisu • nie jest projektem klinicznym.

### Krok 1. Pokaż i wskaż

*Zadaj pytanie: czy rekord bez znanej readmisji jest pewnym negatywem?*

### Krok 2. Powiedz (tekst do wygłoszenia)

Wyobraźmy sobie, że chcemy przenieść dzisiejsze ćwiczenie do rzeczywistego szpitala. Pierwsze pytanie nie dotyczy wyboru modelu. Dotyczy definicji etykiety. Czy readmisja oznacza powrót do tego samego szpitala, do dowolnego szpitala, tylko nieplanowaną hospitalizację, czy każdą? Jeżeli pacjent wrócił do innego szpitala, którego danych nie posiadamy, nie możemy automatycznie przypisać mu klasy zero. Brak obserwacji wyniku może prowadzić do błędnego etykietowania.

Następnie pytamy o dostęp do dokumentacji i do danych z innych placówek. W Polsce ustawa o prawach pacjenta określa zasady udostępniania dokumentacji. Nie można założyć, że uprawnienie do jej wglądu zezwala na dowolne trenowanie modeli. Gdy mamy legalny, uzasadniony projekt, sprawdzamy etykiety, okres obserwacji, kalibrację, czułość i skutki pomyłek. Fałszywie ujemny wynik może przeoczyć pacjenta wymagającego wsparcia, a fałszywie dodatni generuje zbędne interwencje. Jeżeli system ma służyć zastosowaniu klinicznemu, oceniamy też jego przeznaczenie i właściwe regulacje. Syntetyczny notebook jest eksperymentem edukacyjnym, nie walidacją medyczną.

### Krok 3. Zamknij slajd

**Powiedz:** Nieobserwowana hospitalizacja ≠ brak hospitalizacji.

**Podstawa / źródło:** Ustawa o prawach pacjenta i RPP, art. 23–27; RODO art. 6, 9, 35; AI Act art. 6.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 12. EHDS: dostęp wtórny pod warunkami
**Czas:** 2 min | **Blok:** 03 / MEDYCYNA

**Na ekranie:** European Health Data Space • rozporządzenie (UE) 2025/327

### Krok 1. Pokaż i wskaż

*Zaznacz, że harmonogram to etapowe stosowanie, nie data pełnej dostępności wszystkich danych.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Warto wspomnieć o Europejskiej Przestrzeni Danych dotyczących Zdrowia, czyli EHDS. Jest to rozporządzenie Unii Europejskiej, które tworzy ramy dostępu do elektronicznych danych zdrowotnych w celu udzielania świadczeń oraz ich wtórnego wykorzystania, na przykład w dopuszczonych badaniach i celach statystycznych. Nie jest to jednak portal, z którego dowolny programista będzie mógł pobrać wszystkie wyniki medyczne.

Zgodnie z harmonogramem rozporządzenia, zasadnicze stosowanie zaczyna się w marcu dwa tysiące dwudziestego siódmego roku, a wiele kluczowych obowiązków wchodzi etapami w dwa tysiące dwudziestym dziewiątym i dwa tysiące trzydziestym pierwszym roku. Niektóre przepisy mają jeszcze dalsze terminy. Na dzień dzisiejszy nie zakładamy, że cała infrastruktura jest dostępna. W reżimie wtórnego użycia liczy się dopuszczalny cel, właściwy organ, odpowiednia procedura lub zezwolenie i bezpieczne środowisko przetwarzania, zależnie od trybu. Wniosek dla data scientista jest bardzo praktyczny: umiejętność pracy tam, gdzie dane pozostają pod kontrolą, będzie coraz ważniejsza niż umiejętność pobrania wszystkiego na własny komputer.

### Krok 3. Zamknij slajd

**Powiedz:** Wtórne użycie to nie otwarte pobieranie baz: dopuszczalny cel, procedura dostępu i bezpieczne środowisko.

**Podstawa / źródło:** EHDS, rozporządzenie (UE) 2025/327, rozdz. IV i art. 105; EUR-Lex.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 13. Fabryka: dane, które mają fizykę
**Czas:** 3 min | **Blok:** 04 / PRZEMYSŁ

**Na ekranie:** OT, IoT i systemy produkcyjne • czujnik nie jest nieomylnym obserwatorem.

### Krok 1. Pokaż i wskaż

*Wskaż różnicę między warstwą OT i biznesową. Podkreśl tryb pracy.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W przemyśle problemy danych nabierają fizycznego znaczenia. Mamy sterowniki PLC, systemy SCADA, historyczne przebiegi pomiarów, systemy MES, ERP oraz dokumentację serwisową. Dane z urządzeń mogą napływać z różnymi częstotliwościami, zegary mogą być rozbieżne, czujnik może być wymieniony, a jednostka zmieniona bez aktualizacji starego eksportu.

Jeżeli model wykrywa nietypowe drgania, musimy wiedzieć, czy maszyna pracuje pod obciążeniem, jest w rozruchu, czy stoi. Brak sygnału nie oznacza automatycznie, że temperatura wynosi zero. Wymiana czujnika może spowodować zmianę rozkładu danych bez rzeczywistej zmiany procesu produkcyjnego. Dlatego wprowadzamy synchronizację czasu, metadane urządzeń, kalibrację i identyfikację trybów pracy. Nie uruchamiamy eksperymentów analitycznych bezpośrednio w sieci sterowania. Zbieramy dane przez uzgodnione interfejsy i, gdzie to właściwe, wykorzystujemy odseparowaną warstwę tylko do odczytu. W przemyśle konsekwencją błędu może być nie tylko zły dashboard, ale też przestój, uszkodzenie sprzętu lub zagrożenie ludzi.

### Krok 3. Zamknij slajd

**Powiedz:** Nie łącz tylko po znaczniku czasu. Rozumiej maszynę, tryb, partię i jednostki.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 14. Data Act: czyje są dane maszyny?
**Czas:** 3 min | **Blok:** 04 / PRZEMYSŁ

**Na ekranie:** Dostęp użytkownika do danych produktu skomunikowanego nie jest nieograniczonym prawem do wszystkiego.

### Krok 1. Pokaż i wskaż

*Porównaj dostęp do telemetrii z dostępem do technologii wytwarzania.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Wyobraźmy sobie, że przedsiębiorstwo kupiło inteligentną linię produkcyjną, a dane urządzenia są dostępne przez system producenta. Pytanie, kto ma prawo do danych, nie zawsze ma prostą odpowiedź. Unijny Data Act, stosowany zasadniczo od dwunastego września dwa tysiące dwudziestego piątego roku, ustanawia reguły dotyczące dostępu do określonych danych produktów skomunikowanych i usług powiązanych. Użytkownik może mieć prawo uzyskać takie dane i, na zasadach rozporządzenia, przekazać je wybranej stronie trzeciej.

Nie oznacza to jednak prawa do wszystkich informacji producenta ani zniesienia tajemnicy przedsiębiorstwa. Zakres danych i warunki udostępnienia trzeba ocenić w konkretnym przypadku. Jeżeli telemetria obejmuje dane osobowe, nadal obowiązuje RODO. Dodatkowo badamy umowy, licencje, bezpieczeństwo i właściwe ograniczenia. Z perspektywy projektu data science warto jeszcze przed zakupem urządzenia ustalić format eksportu, częstotliwość, metadane, dostęp do historii i możliwość korzystania z wyników. Otwarty interfejs może być dla firmy równie ważny jak parametry mechaniczne urządzenia.

### Krok 3. Zamknij slajd

**Powiedz:** Dostęp do telemetrii ≠ prawo do kodu źródłowego, wszystkich danych pochodnych lub cudzych sekretów.

**Podstawa / źródło:** Data Act (UE) 2023/2854, art. 3–6, 50; ustawa o zwalczaniu nieuczciwej konkurencji, art. 11.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 15. Przypadek: awaria, której model nie przewidział
**Czas:** 3 min | **Blok:** 04 / PRZEMYSŁ

**Na ekranie:** Scenariusz: model predykcyjnego utrzymania ruchu po zmianie czujnika.

### Krok 1. Pokaż i wskaż

*Wskaż skok sygnału, zapytaj: awaria łożyska czy zmiana czujnika?*

### Krok 2. Powiedz (tekst do wygłoszenia)

Załóżmy, że zbudowaliśmy model przewidujący awarię łożyska. Przez kilka miesięcy działał dobrze. Następnie dział utrzymania ruchu wymienił czujnik drgań na nowszy. Zmieniła się charakterystyka pomiaru, być może skala albo sposób filtrowania sygnału. Model nadal działa bez błędów technicznych, ale zaczyna generować alarmy. Na wykresie widzimy skok po wymianie sensora. To ilustracja zmiany pomiaru, a nie rzeczywiste dane.

Co robimy? Nie usuwamy automatycznie wszystkich obserwacji powyżej starego progu. Najpierw sprawdzamy metadane urządzenia i log serwisowy. Porównujemy okresy pracy pod podobnym obciążeniem. Sprawdzamy jakość sygnału, rozkłady cech oraz skuteczność modelu, gdy otrzymamy potwierdzone zdarzenia. W razie istotnego ryzyka zatrzymujemy automatyczne działanie, uruchamiamy procedurę zastępczą i przekazujemy sprawę inżynierowi procesu. Dopiero później rozważamy przeliczenie cech lub ponowne uczenie. Wniosek: monitorowanie nie jest tylko zadaniem informatyka. Musi obejmować rzeczywiste zmiany w świecie, który model ma opisywać.

### Krok 3. Zamknij slajd

**Powiedz:** Zmieniono pomiar, niekoniecznie zjawisko. Rejestruj zmiany sprzętu i testuj drift.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 16. Kancelaria: dokument nie jest zbiorem tekstów
**Czas:** 3 min | **Blok:** 05 / PRAWO I ORGANIZACJE

**Na ekranie:** Tajemnica zawodowa, kontekst sprawy, wersje i uprawnienia.

### Krok 1. Pokaż i wskaż

*Zapytaj, czy usunięcie nazwiska z akt rozwiązuje problem tajemnicy zawodowej.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Przejdźmy do kancelarii. To, że dokument ma formę PDF, nie znaczy, że jest zwykłym plikiem tekstowym, który możemy przesłać do dowolnej usługi AI. W Polsce adwokaci i radcowie prawni mają ustawowe obowiązki zachowania tajemnicy zawodowej. Zatem nawet rozwiązanie zgodne z ogólnymi zasadami ochrony danych osobowych może nie spełniać wszystkich warunków dotyczących dokumentów klienta.

Drugim problemem jest czas. Prawo zmienia się, dokumenty mają wersje, orzeczenia bywają uchylane. Model wyszukujący podobne fragmenty musi wiedzieć, do jakiej daty odnosi się pytanie. Trzecim jest jakość OCR. Jeśli system pomyli jedno słowo w klauzuli albo kwotę zobowiązania, podobieństwo semantyczne nas nie uratuje. Rozwiązaniem jest kontrola dokumentu źródłowego, identyfikator sprawy, wersja, zakres dostępu, cytowanie fragmentu i weryfikacja człowieka. Jeżeli budujemy RAG, czyli system wspierany wyszukiwaniem dokumentów, filtr dostępu musi zadziałać przed udostępnieniem fragmentów modelowi. Nie wystarczy ukryć dokumentu w interfejsie, jeśli jego embedding lub treść pozostaje dostępna w wyszukiwaniu.

### Krok 3. Zamknij slajd

**Powiedz:** Publiczny wyrok ≠ prywatne akta klienta. Odpowiedź modelu musi mieć weryfikowalne źródło.

**Podstawa / źródło:** Prawo o adwokaturze, art. 6; ustawa o radcach prawnych, art. 3; RODO art. 5, 28, 32.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 17. Firma: cztery systemy, pięć definicji klienta
**Czas:** 2 min | **Blok:** 05 / PRAWO I ORGANIZACJE

**Na ekranie:** CRM, ERP, HR, poczta i arkusze tworzą sprzeczne obrazy organizacji.

### Krok 1. Pokaż i wskaż

*Poproś o definicję klienta: osoba, konto czy płatnik?*

### Krok 2. Powiedz (tekst do wygłoszenia)

W zwykłej organizacji problem bywa równie poważny jak w szpitalu. Jedna osoba może być leadem w CRM, płatnikiem w ERP, użytkownikiem w sklepie internetowym i zgłaszającym w helpdesku. Czasem te encje są ze sobą powiązane, a czasem nie. Nie można mechanicznie łączyć rekordów po nazwie albo adresie e-mail, ponieważ jedna skrzynka może być wspólna dla wielu osób. Tym bardziej nie powinniśmy automatycznie łączyć danych pracowników z danymi klientów.

Potrzebujemy uzgodnionych definicji biznesowych, zarządzania danymi podstawowymi, czyli master data management, a także zasad rozwiązywania konfliktów. Kto jest źródłem prawdy o adresie? Czy obrót liczymy z faktur, zamówień czy opłaconych transakcji? Czy zwroty są uwzględnione? Dane organizacyjne mogą zawierać dane osobowe, tajemnicę przedsiębiorstwa, warunki kontraktowe i informacje HR. Nawet jeśli firma ma techniczny dostęp do wszystkich systemów, połączenie ich w nowym celu wymaga oceny. Dobre Data Science zaczyna się od ustalenia, co oznacza słowo klient, pracownik, przychód i zdarzenie.

### Krok 3. Zamknij slajd

**Powiedz:** Potrzebne są wspólne definicje, master data, cel przetwarzania i kontrola dostępu.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 18. Kto powinien zobaczyć jakie dane?
**Czas:** 3 min | **Blok:** 06 / OCHRONA

**Na ekranie:** Przykładowa macierz minimalnych uprawnień • nie jest gotowym modelem dla każdej instytucji.

### Krok 1. Pokaż i wskaż

*Porównaj wiersz analityka z wierszem odbiorcy biznesowego.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Dostęp projektujemy w zależności od roli, celu i zakresu odpowiedzialności. Na slajdzie widzimy przykładową macierz, a nie przepis prawa i nie uniwersalną politykę szpitala. Personel operacyjny otrzymuje dostęp w zakresie wykonywanych zadań. Opiekun danych odpowiada za jakość i może posiadać uprawnienia związane z kontrolowanym powiązaniem rekordów. Analityk może pracować na zbiorze przygotowanym do konkretnego projektu bez klucza umożliwiającego ponowną identyfikację. Odbiorcy biznesowemu często wystarczą agregaty.

RBAC oznacza kontrolę dostępu na podstawie ról, a ABAC na podstawie atrybutów, na przykład identyfikatora projektu, oddziału, sprawy czy czasu ważności uprawnienia. Stosujemy zasadę najmniejszych uprawnień, przeglądy dostępów, konta indywidualne i logi. Dodatkowo wyznaczamy osobę odpowiedzialną za zatwierdzanie dostępu i termin jego wygaśnięcia. Administrator systemu nie musi być uprawniony do czytania wszystkich danych tylko dlatego, że utrzymuje infrastrukturę. Warto rozdzielać funkcje i odpowiedzialności. Taka macierz jest praktycznym narzędziem do rozmowy z właścicielem danych i IOD.

### Krok 3. Zamknij slajd

**Powiedz:** RBAC + ABAC + zasada najmniejszych uprawnień; decyzja o dostępie musi mieć właściciela.

**Podstawa / źródło:** RODO art. 5, 25, 29, 32; zasady techniczne RBAC/ABAC jako rekomendacja.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 19. Anonimizacja to nie zamiana nazwiska
**Czas:** 3 min | **Blok:** 06 / OCHRONA

**Na ekranie:** Ochrona tożsamości wymaga oceny możliwości ponownej identyfikacji.

### Krok 1. Pokaż i wskaż

*Podaj przykład rzadkiej kombinacji, bez wykorzystywania prawdziwych danych.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Bardzo częsty błąd polega na tym, że usuwamy imię, nazwisko i PESEL, po czym ogłaszamy dane anonimowymi. Nie jest to wystarczające. Jeżeli zastępujemy identyfikator tokenem i posiadamy informacje pozwalające powiązać go z osobą, mamy typowy przypadek pseudonimizacji. Takie dane pozostają danymi osobowymi w odpowiednim kontekście. Anonimizacja wymaga oceny, czy identyfikacja osoby jest rozsądnie prawdopodobna z uwzględnieniem dostępnych środków, także przez zestawienie z innymi danymi.

Wyobraźmy sobie małą miejscowość, rzadką diagnozę, dokładny wiek i datę przyjęcia. Nawet bez nazwiska kombinacja tych pól może umożliwić identyfikację. Rozwiązania obejmują minimalizację, generalizację, agregację, kontrolę rzadkich kombinacji i bezpieczne środowisko. W bardziej wymagających przypadkach rozważa się prywatność różnicową albo analizę federacyjną, ale każda metoda ma ograniczenia. Dane syntetyczne wygenerowane na podstawie danych rzeczywistych mogą ujawniać informacje, jeśli generator zapamiętał rekordy. Nie należy traktować samej nazwy techniki jako certyfikatu anonimowości. Dzisiejszy zbiór był syntetyczny od początku, co czyni go odpowiednim do dydaktyki, ale nie reprezentuje rzeczywistej populacji.

### Krok 3. Zamknij slajd

**Powiedz:** Pseudonimizowane dane osobowe nadal podlegają RODO. Dane syntetyczne też wymagają oceny ryzyka.

**Podstawa / źródło:** RODO art. 4 pkt 5, motyw 26, art. 5, 25, 32.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 20. Architektura: dane nie muszą podróżować
**Czas:** 3 min | **Blok:** 06 / OCHRONA

**Na ekranie:** Przykładowy pipeline z wydzielonymi strefami i kontrolowanym wyjściem.

### Krok 1. Pokaż i wskaż

*Przejdź przez pięć stref; wskaż klucz i bramę eksportu.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Chciałbym teraz pokazać architekturę, która jest znacznie bliższa temu, co budujemy w organizacjach. Dane trafiają ze źródeł do kontrolowanej strefy surowej. Dostęp jest ograniczony, pochodzenie rejestrowane, a dane odpowiednio szyfrowane. Kolejna strefa zawiera przygotowane dane. Tam wykonujemy testy jakości, mapowanie i pseudonimizację, jeśli jest odpowiednia. Dopiero dalej znajduje się przestrzeń analityczna. Nie każdy analityk potrzebuje pełnej kopii strefy surowej.

W środowisku wymagającym szczególnej ochrony ograniczamy możliwość kopiowania danych na zewnątrz, a wyniki eksportujemy po ocenie ryzyka. Oddzielnie przechowujemy klucz identyfikacyjny, zarządzamy tożsamością, dostępami, tajemnicami technicznymi, logami i retencją. W chmurze sprawdzamy rolę dostawcy, warunki powierzenia przetwarzania, podwykonawców, wykorzystanie danych i ewentualne transfery poza EOG. Lokalna infrastruktura nie jest automatycznie bezpieczna, a chmura nie jest automatycznie zakazana. O bezpieczeństwie decyduje cały model ryzyka i środków. Jeżeli nie wolno wynosić danych, przenosimy obliczenia do danych. To zmienia sposób projektowania systemów analitycznych.

### Krok 3. Zamknij slajd

**Powiedz:** Klucz identyfikacji osobno • MFA • logi • retencja • kopie i odtwarzanie • kontrola dostawcy

**Podstawa / źródło:** RODO art. 25, 28, 32, 44–49; EHDS rozdz. IV (kontekst bezpiecznego środowiska).

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 21. Incydent: co robimy w pierwszej godzinie?
**Czas:** 3 min | **Blok:** 06 / OCHRONA

**Na ekranie:** Scenariusz: analityk udostępnił plik z danymi nieuprawnionemu odbiorcy.

### Krok 1. Pokaż i wskaż

*Wyjaśnij różnicę między planem pierwszej godziny a ustawowym terminem 72 h.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Załóżmy, że analityk omyłkowo przesłał plik z danymi osobowymi do nieuprawnionego odbiorcy. Pierwszy odruch nie powinien polegać na usuwaniu śladów. Ograniczamy dalszy dostęp, na przykład unieważniając link, a następnie zabezpieczamy logi i zapisujemy fakty: co, kiedy, komu i jak udostępniono. Zgłaszamy zdarzenie odpowiedzialnemu zespołowi i administratorowi zgodnie z procedurą. Jeśli działa podmiot przetwarzający, zawiadamia administratora bez zbędnej zwłoki.

Administrator ocenia, czy doszło do naruszenia ochrony danych osobowych i jakie jest ryzyko dla praw i wolności osób. Jeśli zgłoszenie jest wymagane, następuje bez zbędnej zwłoki, w miarę możliwości w ciągu siedemdziesięciu dwóch godzin od stwierdzenia naruszenia. Nie oznacza to, że każde zdarzenie zgłaszamy organowi. Przy wysokim ryzyku może być wymagane także zawiadomienie osób, z uwzględnieniem wyjątków. Naruszenia dokumentujemy. Minuty na slajdzie są przykładowym planem działań, nie terminami ustawowymi. Najważniejsze jest szybkie ograniczenie skutków, zachowanie dowodów i udokumentowana decyzja. Nie próbujemy samodzielnie zastępować zespołu reagowania ani IOD.

### Krok 3. Zamknij slajd

**Powiedz:** RODO: jeśli wymagane, zgłoszenie organowi bez zbędnej zwłoki, w miarę możliwości ≤72 h od stwierdzenia.

**Podstawa / źródło:** RODO art. 33–34.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 22. AI Act: jakość danych staje się obowiązkiem
**Czas:** 3 min | **Blok:** 07 / WDROŻENIE

**Na ekranie:** Nie każdy model jest systemem wysokiego ryzyka. Liczą się przeznaczenie i klasyfikacja.

### Krok 1. Pokaż i wskaż

*Nie podawaj jednej daty dla wszystkich systemów. Zaznacz różne klasy ryzyka.*

### Krok 2. Powiedz (tekst do wygłoszenia)

W AI Act pojawia się bardzo ważna dla nas idea. Dla określonych systemów wysokiego ryzyka wykorzystujących trening na danych artykuł dziesiąty przewiduje wymagania dotyczące jakości i zarządzania zbiorami treningowymi, walidacyjnymi i testowymi. Obejmuje to między innymi adekwatność danych do przeznaczenia, pochodzenie, przygotowanie, potencjalne błędy i ryzyko stronniczości. Nie oznacza to jednak, że każdy notebook z klasyfikatorem jest automatycznie systemem wysokiego ryzyka.

Najpierw identyfikujemy przeznaczenie, rolę organizacji oraz właściwą klasyfikację. Inaczej ocenimy pomocnicze przewidywanie zużycia części, a inaczej system wykorzystywany w kwalifikowaniu do pracy lub w wyrobie medycznym. Terminy stosowania obowiązków są etapowe i podlegały zmianom; należy sprawdzić aktualną wersję skonsolidowaną oraz przepisy sektorowe dla konkretnego zastosowania. Na dzisiejszym wykładzie nie próbujemy dokonać klasyfikacji hipotetycznego produktu. Chcemy zapamiętać, że dokumentowanie zbiorów, uzasadnianie reguł jakości, wykrywanie błędów i nadzór człowieka przestają być wyłącznie dobrą praktyką techniczną w niektórych regulowanych zastosowaniach. RODO i AI Act mogą obowiązywać równolegle; jeden akt nie znosi drugiego.

### Krok 3. Zamknij slajd

**Powiedz:** Art. 10 dotyczy wymagań danych dla określonych systemów wysokiego ryzyka; sprawdź terminy stosowania.

**Podstawa / źródło:** AI Act (UE) 2024/1689, art. 6, 9–15, 113; tekst skonsolidowany z 27.07.2026.

**Przejście:** „Zobaczmy, jak wygląda to w praktyce.”

---

## Slajd 23. Model działa. Czy można mu ufać jutro?
**Czas:** 3 min | **Blok:** 07 / WDROŻENIE

**Na ekranie:** Monitoring obejmuje dane, wyniki, decyzje i kontekst organizacyjny.

### Krok 1. Pokaż i wskaż

*Opowiedz pętlę od danych do decyzji i z powrotem.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Po wdrożeniu zaczyna się kolejny etap projektu. Model może wciąż odpowiadać, chociaż świat, którego dotyczy, zmienił się. Monitoring jakości danych obejmuje braki, schemat, świeżość, zmiany rozkładów i udział nietypowych przypadków. Monitoring modelu obejmuje skuteczność, kalibrację i wyniki w odpowiednich podgrupach, o ile mamy legalny dostęp do potrzebnych danych. Musimy też pamiętać, że prawdziwe etykiety mogą pojawić się z opóźnieniem. W readmisji potrzebujemy trzydziestu dni obserwacji, więc nie policzymy pełnej skuteczności dla wczorajszych wypisów.

Warto obserwować również decyzje i ich skutki. Czy rekomendacje są przyjmowane przez ludzi? Czy pojawiają się skargi, niepotrzebne interwencje albo koszty? Data drift to zmiana rozkładu danych; concept drift oznacza zmianę zależności między cechami a wynikiem. Nie każda zmiana rozkładu oznacza pogorszenie modelu. Ustalamy wcześniej progi ostrzegania, właściciela reakcji, warunki zatrzymania i sposób powrotu do poprzedniego rozwiązania. Ponowne uczenie nie powinno być automatyczną odpowiedzią na każdy alarm. Powinno nastąpić po analizie przyczyny i ponownej walidacji.

### Krok 3. Zamknij slajd

**Powiedz:** Bez informacji zwrotnej o rzeczywistym wyniku nie znamy bieżącej skuteczności modelu.

**Przejście:** „Spróbujmy przełożyć tę zasadę na konkretny problem.”

---

## Slajd 24. Mini-audyt: trzy instytucje, trzy decyzje
**Czas:** 5 min | **Blok:** 08 / SYNTEZA

**Na ekranie:** Ćwiczenie dyskusyjne • Czy uruchomić projekt? Co musi się zmienić?

### Krok 1. Pokaż i wskaż

*Daj 2–3 minuty studentom; potem omów trzy proponowane odpowiedzi.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Na zakończenie chciałbym, żebyśmy przez chwilę stali się zespołem audytowym. Mamy trzy instytucje. Pierwsza to szpital, który chce wyeksportować całą dokumentację do niezatwierdzonej usługi AI. Druga to fabryka, której model korzysta z raportu naprawy powstałego po awarii. Trzecia to kancelaria, w której wszyscy pracownicy mają dostęp do jednego indeksu dokumentów wszystkich klientów. Proszę wybrać jeden scenariusz i odpowiedzieć na trzy pytania: co jest problemem, co minimalnie zmieniliby Państwo w architekturze i jak sprawdzilibyśmy, że zmiana działa? Dajmy sobie chwilę na odpowiedzi.

W pierwszym przypadku wstrzymujemy nieautoryzowany eksport, ustalamy cel, podstawy, zakres, dostawcę i zabezpieczenia. W drugim usuwamy niedostępne w chwili predykcji cechy i przeprowadzamy walidację z prawidłową osią czasu. W trzecim projektujemy dostęp na poziomie sprawy przed wyszukiwaniem i sprawdzamy negatywnymi testami, czy użytkownik nie może uzyskać cudzych fragmentów. W żadnym z przypadków poprawa samej metryki nie jest odpowiedzią. Rozwiązanie wymaga zarówno zmiany technicznej, jak i dowodu, że działa w określonym kontekście.

### Krok 3. Zamknij slajd

**Powiedz:** Zaproponuj minimalną zmianę architektury i dowód, że ryzyko zostało ograniczone.

**Przejście:** „Przejdźmy teraz do kolejnego elementu tej układanki.”

---

## Slajd 25. Osiem pytań przed pierwszym modelem
**Czas:** 3 min | **Blok:** 08 / SYNTEZA

**Na ekranie:** Praktyczna checklista startowa dla dowolnego projektu Big Data & Data Science.

### Krok 1. Pokaż i wskaż

*Przeczytaj osiem pytań powoli; ostatnie zdanie wypowiedz bez pośpiechu.*

### Krok 2. Powiedz (tekst do wygłoszenia)

Chciałbym zakończyć ośmioma pytaniami, które można zabrać do każdego przyszłego projektu. Po pierwsze: jaki jest cel i kto wykorzysta wynik? Po drugie: czy mamy podstawę, uprawnienie i odpowiedni zakres? Po trzecie: skąd pochodzą dane i jakie jest ich znaczenie? Po czwarte: co naprawdę będzie dostępne w momencie predykcji? Po piąte: kogo albo czego brakuje w zbiorze? Po szóste: jak ograniczymy dostęp, kopiowanie i eksport? Po siódme: jak zweryfikujemy jakość oraz rzeczywiste konsekwencje modelu? Po ósme: kto odpowiada za monitorowanie i kto ma prawo zatrzymać system?

W dzisiejszym ćwiczeniu nauczyliśmy się poprawiać dane. To ważne. Jednak w prawdziwej organizacji nie wystarczy, że komórka notebooka wykonała się bez błędu. Musimy potrafić uzasadnić, skąd wziął się wynik, gdzie są jego granice i dlaczego wolno nam go użyć. Wartość Data Science nie polega na tym, że system zawsze ma odpowiedź. Polega także na tym, że potrafimy rozpoznać, kiedy odpowiedź jest niewiarygodna albo nie powinna zostać użyta. To jest dla mnie właśnie trzecie dno pracy z danymi. Dziękuję Państwu.

### Krok 3. Zamknij slajd

**Powiedz:** Najważniejsza umiejętność: potrafić powiedzieć, dlaczego wynik jest wiarygodny, legalny i użyteczny.

---

## Źródła i materiały do dalszej lektury

Stan odniesień prawnych: 6 grudnia 2026 r. W przypadku późniejszego wykorzystania zweryfikuj aktualny tekst skonsolidowany, przepisy sektorowe i terminy stosowania.

- [RODO – rozporządzenie (UE) 2016/679](https://eur-lex.europa.eu/legal-content/PL/TXT/?uri=CELEX%3A32016R0679) – w szczególności art. 4–6, 9, 25, 28–29, 32–35, 44–49 i 89 oraz motyw 26.
- [Ustawa o prawach pacjenta i Rzeczniku Praw Pacjenta](https://eli.gov.pl/api/acts/DU/2024/581/text.html) – dokumentacja medyczna, art. 23–27 (tekst jednolity z 2024 r.; sprawdź późniejsze zmiany).
- [Rzecznik Praw Pacjenta – prawo do dokumentacji medycznej](https://www.gov.pl/web/rpp/prawo-do-dokumentacji-medycznej).
- [EHDS – rozporządzenie (UE) 2025/327](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng) – rozdz. IV i art. 105; [omówienie EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=LEGISSUM%3A5780941).
- [Data Act – rozporządzenie (UE) 2023/2854](https://eur-lex.europa.eu/eli/reg/2023/2854/oj/pol) – art. 3–6 i 50.
- [Ustawa o zwalczaniu nieuczciwej konkurencji – tekst jednolity z 2026 r.](https://eli.gov.pl/eli/DU/2026/85/ogl) – art. 11.
- [Prawo o adwokaturze](https://eli.gov.pl/api/acts/DU/2024/1564/text.html) – art. 6; [ustawa o radcach prawnych](https://eli.gov.pl/api/acts/DU/2024/499/text.html) – art. 3 (teksty jednolite z 2024 r.; sprawdź późniejsze zmiany).
- [AI Act – rozporządzenie (UE) 2024/1689, tekst skonsolidowany z 27.07.2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) – art. 6, 9–15, 113; [omówienie i harmonogram EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=LEGISSUM%3A4762484).
- Materiał własny z laboratorium SWPS: `SWPS_Preprocessing_ROZWIAZANIE_WYKONANE.ipynb`, `wyniki.csv` – dane syntetyczne, wyniki eksperymentu, a nie wyniki kliniczne.

## Ostatnia uwaga dla prowadzącego
W przykładach technicznych zastosowano schematy architektoniczne i hipotetyczne przypadki. Wykres sygnału na slajdzie 15 ma charakter ilustracyjny. Jedynymi liczbowymi wynikami eksperymentu na slajdach są wartości ROC-AUC z dzisiejszego notebooka na slajdzie 3.
