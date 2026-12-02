# CYBER SCHOOL EXTRA | PIĄTE DNO
## AI i nieoczywiste wymiary cyberbezpieczeństwa | Scenariusz mówiony

**Comarch · Kraków · grudzień 2026**  
**Prowadzący:** dr Marcin Albiniak  
**Prezentacja:** `COMARCH_AI_CYBER_PIATE_DNO.pptx` · 28 slajdów

> **Jak korzystać:** „Powiedz” to konkretne zdania do wypowiedzenia. „Na sali” to instrukcja prowadzenia dyskusji lub eksperymentu. Materiał ma charakter modułowy: można wykorzystać pojedynczy blok, nie trzeba przechodzić przez całość. Wszystkie dane i modele liczbowe są syntetyczne. Progi i polityki w ćwiczeniach są założeniami dydaktycznymi, a nie zaleceniami wdrożeniowymi. Pięć poziomów ryzyka stanowi autorską strukturę dydaktyczną.

| Blok | Slajdy | Orientacyjny czas z ćwiczeniem |
|---|---:|---:|
| Wprowadzenie | 01–02 | 5–10 min |
| I. Prywatność | 03–06 | 40–50 min |
| II. Konsensus | 07–10 | 40–50 min |
| III. Drift | 11–14 | 45–55 min |
| IV. Czas i autoryzacja | 15–18 | 45–55 min |
| V. Architektura i synteza | 19–28 | 25–45 min |

**Wariant 20 minut:** slajdy 07–09 i demonstracja zmian parametrów. **Wariant 45 minut:** jeden blok laboratoryjny. **Pełny moduł:** około 200–265 minut, zależnie od tempa pracy. Nie jest przewidziany jako obowiązkowa część już wypełnionego dnia pierwszego.

**Nawigacja:** [Wprowadzenie](#wprowadzenie) · [Dno I](#dno-i) · [Dno II](#dno-ii) · [Dno III](#dno-iii) · [Dno IV](#dno-iv) · [Dno V](#dno-v) · [Synteza](#synteza)

---

<a id="wprowadzenie"></a>
# WPROWADZENIE

## Slajd 01 | PIĄTE DNO
**Teza:** Bezpieczny model nie musi oznaczać bezpiecznego systemu.

**Powiedz:**

Chciałbym teraz zaproponować Państwu nieco trudniejszy sposób myślenia o cyberbezpieczeństwie. Dotąd rozmawialiśmy o tym, co się dzieje, gdy ktoś próbuje nas oszukać, gdy informacje okazują się nieprawdziwe albo gdy system otrzymuje zbyt szerokie uprawnienia. Teraz zadam inne pytanie. Czy system może działać zgodnie z instrukcją, wszystkie jego elementy mogą wykonywać swoją pracę poprawnie, a mimo to całość może naruszać bezpieczeństwo?

Proszę wyobrazić sobie asystenta, który wyszukuje dokument, oblicza poprawny wynik i wykonuje dokładnie autoryzowaną wcześniej operację. Na pierwszy rzut oka wszystko jest w porządku. A jednak dokument może być nieaktualny, wynik może ujawniać dodatkowe informacje, a autoryzacja może już nie obowiązywać. Nie musimy mieć spektakularnego włamania, aby powstał niebezpieczny skutek.

W tym module będziemy szukać nie tyle błędów w odpowiedzi modelu, ile błędnych założeń dotyczących całego systemu. Spróbujemy zejść kilka poziomów głębiej niż typowa demonstracja sztucznej inteligencji.

**Na sali:** Daj 2–3 minuty na odpowiedzi na pytanie otwierające. Nie zdradzaj od razu wszystkich przykładów. Jeżeli moduł służy wyłącznie jako rezerwa, przejdź bezpośrednio do wybranego laboratorium.

## Slajd 02 | Pięć poziomów, których nie widać w demie
**Teza:** Ryzyko może powstać w danych, dowodach, uczeniu, działaniu lub kompozycji systemu.

**Powiedz:**

Podzieliłem ten materiał na pięć poziomów. To moja struktura dydaktyczna, nie oficjalna taksonomia. Pierwszy poziom to informacja. Możemy ujawnić coś o danych, choć nie udostępniliśmy żadnego rekordu. Drugi to wiedza. Możemy uzyskać zgodne odpowiedzi wielu agentów, choć wszystkie powtarzają ten sam błąd. Trzeci to uczenie: model, który sprawdzał się wczoraj, może dzisiaj nie rozpoznawać tego, co powinien.

Czwarty poziom to działanie i czas. Operacja mogła być autoryzowana, lecz zanim nastąpi wykonanie, stan świata może się zmienić. Piąty poziom dotyczy całej architektury. Każdy z komponentów może przechodzić swoje testy, ale po połączeniu mogą powstać nowe ścieżki przepływu danych, sprzężenia zwrotne i niekontrolowane skutki.

Za każdym razem zadam to samo pytanie: co może pójść źle, choć wszystko na ekranie wygląda poprawnie? Do pierwszych czterech poziomów przygotowałem osobne eksperymenty w Pythonie. Chciałbym, żeby Państwo nie tylko obejrzeli wynik, ale zmienili jego założenia i zobaczyli, jak zachowuje się system.

**Na sali:** Zapytaj, który problem wydaje się najbardziej nieintuicyjny. Możesz dopasować kolejność modułów do odpowiedzi grupy.

---

<a id="dno-i"></a>
# DNO I | PRYWATNOŚĆ I KOMPOZYCJA INFORMACJI

## Slajd 03 | Nie trzeba ukraść rekordu
**Teza:** Wynik analizy może ujawniać informacje o danych, których bezpośrednio nie udostępniono.

**Powiedz:**

Zazwyczaj myślimy o wycieku danych jako o przejęciu pliku, bazy albo dostępu do konta. Ale wyobraźmy sobie, że system nie udostępnia żadnych rekordów. Zwraca wyłącznie statystyki. Czy możemy uznać, że problem prywatności został rozwiązany?

Nie zawsze. Każda statystyka jest funkcją danych wejściowych. Nawet jeśli nie widzę poszczególnych rekordów, mogę dowiedzieć się czegoś o zbiorze. Jeśli otrzymuję wiele odpowiedzi, ich zestawienie może zawierać więcej informacji niż każda odpowiedź analizowana osobno. Z tego powodu bezpieczeństwo raportów wymaga uwzględnienia całej historii udostępnień.

W szkole moglibyśmy mieć system generujący raporty zbiorcze o fikcyjnej grupie. Sam fakt, że raport nie zawiera nazwisk, nie jest gwarancją prywatności. Musimy określić, co publikujemy, z jaką dokładnością i jak kontrolujemy kolejne publikacje. Zobaczmy mechanizm na najprostszym możliwym przykładzie matematycznym.

**Na sali:** „Czy statystyka zbiorcza jest zawsze anonimowa?” Zaznacz, że pracujemy na abstrakcyjnych grupach, nie na prawdziwych uczniach.

## Slajd 04 | Dwie niewinne liczby. Jedna nowa informacja
**Teza:** Złożenie odpowiedzi może zmieniać zakres ujawnionej informacji.

**Powiedz:**

Na ekranie są dwa syntetyczne raporty. W jednym liczebność wynosi 31, w drugim 30. Zakładamy na potrzeby przykładu, że grupy różnią się dokładnie jednym rekordem. Różnica wynosi jeden. Samo działanie matematyczne jest banalne. Ważny jest mechanizm: zestawienie poprawnych odpowiedzi może przekazać dodatkową informację dotyczącą różnicy pomiędzy zbiorami.

Nie wyciągajmy z tych dwóch liczb wniosków o konkretnej osobie bez dodatkowych założeń. Nie znamy żadnej rzeczywistej tożsamości ani cechy. To wyłącznie ilustracja ryzyka kompozycji. W bardziej ogólnym przypadku zakres informacji zależy od sposobu definiowania zapytań, możliwości powiązania wyników oraz wiedzy posiadanej poza systemem.

Architektura raportowania powinna więc kontrolować nie tylko pojedyncze odpowiedzi, ale również to, jakie informacje już opublikowano. Jeżeli każdą publikację oceniamy w oderwaniu od historii, możemy przeoczyć ryzyko wynikające z ich połączenia. To jest jedno z miejsc, w których matematyka pomaga nam projektować ochronę prywatności.

**Na sali:** Pokaż różnicę 31 − 30 = 1. Zapytaj, dlaczego bezpieczeństwa publikacji nie da się zawsze ocenić na podstawie jednego raportu. Nie rozszerzaj przykładu na identyfikację rzeczywistych osób.

## Slajd 05 | Prywatność jest zasobem, który można zużyć
**Teza:** W prywatności różnicowej dokładność i gwarancja prywatności są formalnie powiązane.

**Powiedz:**

Jednym z podejść matematycznych do tego problemu jest prywatność różnicowa. Jej podstawowa idea polega na tym, że rozkład wyników mechanizmu nie powinien zmieniać się zbyt mocno po zmianie pojedynczego rekordu. Musimy przy tym dokładnie określić, co oznacza sąsiedztwo zbiorów. W naszym przykładzie używamy dodania lub usunięcia jednego rekordu. Liczebność zmienia się wtedy maksymalnie o jeden, czyli czułość zapytania wynosi jeden.

Mechanizm Laplace'a dla takiej liczebności dodaje odpowiednio skalowany losowy szum. Przy czułości jeden skala wynosi jeden podzielone przez epsilon. Jeśli epsilon wynosi 0,1, skala szumu wynosi 10. Jeśli epsilon wynosi 1, skala wynosi 1. Mniejsze epsilon oznacza w tym modelu silniejsze ograniczenie utraty prywatności, ale zwykle większy błąd wyniku.

Kolejne publikacje mają znaczenie. Przy prostej kompozycji sumujemy wydane wartości epsilon. Możemy zaprojektować budżet, po którego wyczerpaniu system odmawia następnej publikacji. Nie ma jednej uniwersalnie bezpiecznej wartości epsilon. Dobór parametrów wymaga uwzględnienia zastosowania, modelu zagrożeń i sposobu realizacji mechanizmu. Samo losowe zaburzenie liczby nie jest jeszcze dowodem prywatności różnicowej.

**Na sali:** Narysuj tabelę epsilon 0,1 / 0,5 / 1 / 2 oraz skala 10 / 2 / 1 / 0,5. Wyjaśnij różnicę między formalnym mechanizmem i przypadkowym maskowaniem danych. Źródło odniesienia ze slajdu: NIST SP 800-226.

## Slajd 06 | Eksperyment: kupujemy dokładność prywatnością
**Teza:** Uczestnicy samodzielnie mierzą kompromis i programują ograniczenie publikacji.

**Powiedz:**

Otwórzmy notebook `01_STATYSTYKI.ipynb`. Mamy fikcyjną liczebność i mechanizm dodający szum. Najpierw uruchomimy kod bazowy bez zmieniania parametrów. Następnie dla różnych wartości epsilon wykonamy wiele powtórzeń i policzymy średni błąd bezwzględny, czyli MAE. Jest to średnia wartości bezwzględnych różnic pomiędzy wynikiem a prawdziwą liczebnością.

Dla rozkładu Laplace'a i czułości jeden oczekiwany błąd bezwzględny wynosi jeden podzielone przez epsilon. Wynik tysiąca prób nie musi być idealnie równy wartości teoretycznej, ponieważ jest oszacowaniem losowym. Zmieńcie epsilon z 0,5 na 0,1, następnie na 1 oraz 2. Zanim uruchomicie program, spróbujcie przewidzieć kierunek zmiany błędu.

Drugi etap jest ważniejszy architektonicznie. Dopiszcie mechanizm kontrolujący budżet publikacji. Budżet wynosi dwa. Cztery publikacje po 0,5 powinny być dozwolone. Piąta ma zostać odrzucona. Nie chodzi tylko o policzenie sumy. Chcemy zobaczyć, czy mechanizm potrafi odmówić, gdy dalsze działanie wykracza poza przyjętą politykę.

**Na sali (30–40 min):**

1. Otwórz `Notebooki_Uczestnika/01_STATYSTYKI.ipynb` albo `Skrypty_Python/01_STATYSTYKI.py`.
2. Uruchom bazę, zmień `EPSILON` oraz `TRIALS`; porównaj MAE z teorią.
3. Poproś o napisanie własnej funkcji publikacji kontrolującej budżet i sprawdzenie odmowy piątej operacji.
4. Zestaw wynik z rozwiązaniem. Zapytaj: „Czy jeden bardzo dokładny raport jest wart całego budżetu?”

**Wskazówka:** Nie deklaruj produkcyjnej gwarancji prywatności dla kodu dydaktycznego. Ważne są poprawność mechanizmu, definicja sąsiedztwa, czułość, kompozycja i pozostałe założenia.

---

<a id="dno-ii"></a>
# DNO II | WIEDZA I FAŁSZYWY KONSENSUS

## Slajd 07 | Pięć modeli. Jeden błąd
**Teza:** Liczba agentów nie jest liczbą niezależnych źródeł dowodu.

**Powiedz:**

Przejdźmy do drugiego poziomu. Wyobraźcie sobie, że mam bardzo ważne pytanie. Pytam jeden model sztucznej inteligencji. Otrzymuję odpowiedź. Żeby czuć się bezpieczniej, pytam drugi, trzeci, piąty i dwudziesty pierwszy model. Wszystkie odpowiadają podobnie. Czy w takim razie mam mocniejszy dowód?

To zależy od tego, skąd pochodzi odpowiedź i jak zależne są od siebie błędy. Jeżeli wszystkie instancje korzystają z tej samej nieaktualnej informacji, to możemy mieć dwadzieścia jeden odpowiedzi, lecz tylko jedno rzeczywiste źródło. Sama różnorodność nazw, instancji czy ról nie gwarantuje niezależności.

W systemach wieloagentowych często przypisujemy agentom role eksperta, krytyka, analityka albo sędziego. To może być użyteczne. Ale jeżeli wszystkim dostarczymy ten sam błędny kontekst i wszyscy przyjmą go bez weryfikacji, ich zgodność nie daje nam gwarancji prawdy. Zbudujemy prosty eksperyment, który pokaże, jak silnie wynik zależy od tego jednego założenia.

**Na sali:** Głosowanie: „Czy 21 agentów jest zawsze bezpieczniejsze niż jeden?” Zapisz intuicyjne odpowiedzi przed pokazaniem liczb.

## Slajd 08 | Konsensus może być powieleniem błędu
**Teza:** Wspólne źródło błędu może ograniczyć korzyści z głosowania większościowego.

**Powiedz:**

Rozróżnijmy trzy mechanizmy. Pierwszy to niezależność. Każdy agent dysponuje informacją lub dowodem, którego nie mają pozostali, a jego pomyłki nie wynikają automatycznie z ich pomyłek. W takich warunkach odpowiednio zaprojektowana agregacja może poprawić wynik.

Drugi mechanizm to korelacja. Jeżeli wiele agentów korzysta z tej samej bazy wiedzy, podobnego modelu albo tego samego błędnego kontekstu, mogą popełniać podobne błędy. To nie jest twierdzenie, że wszystkie modele zawsze popełniają identyczne błędy. Jest to ryzyko zależności, które powinniśmy badać.

Trzeci mechanizm to niezależna kontrola. Jeżeli pytanie dotyczy arytmetyki, sprawdzamy obliczenie. Jeżeli dotyczy dokumentu, wracamy do dokumentu. Jeżeli dotyczy uprawnienia, sprawdzamy regułę w systemie. Kolejny model może być pomocny, ale nie powinien zastępować dostępnego dowodu pierwotnego. Jednomyślność jest obserwacją dotyczącą odpowiedzi. Nie jest certyfikatem prawdy.

**Na sali:** Podaj przykład fikcyjnego, błędnie zaktualizowanego regulaminu, który wszystkie agenty otrzymały w kontekście. Zapytaj, jaki niezależny dowód rozstrzygnąłby sprawę.

## Slajd 09 | Większy komitet nie musi dawać ochrony
**Teza:** W przyjętym modelu wspólny błąd wyznacza dolną granicę błędu większości.

**Powiedz:**

Przyjmijmy, że pojedynczy agent popełnia błąd w 20 procentach przypadków. Teraz wprowadzimy model mieszaninowy. W 80 procentach rund wszyscy agenci mają wspólny wynik: albo wszyscy są poprawni, albo wszyscy się mylą. W pozostałych 20 procentach rund ich błędy są niezależne. W obu trybach prawdopodobieństwo błędu pojedynczego agenta wynosi 0,2.

Co się dzieje z głosowaniem? W części niezależnej większy komitet może zmniejszać prawdopodobieństwo błędnej większości. Ale w części wspólnej głosowanie niczego nie zmieni. Jeśli wszyscy popełnią ten sam błąd, większość również będzie błędna. Dlatego 80 procent razy 20 procent daje 16 procent błędu wynikającego ze wspólnej części modelu.

Na wykresie jeden agent ma 20 procent błędu, trzy agenty około 18,1 procent, pięć około 17,2, dziewięć około 16,4, a dwadzieścia jeden około 16 procent. Rozbudowa komitetu nie pozwoli przekroczyć dolnej granicy 16 procent w tym modelu. To nie są wyniki badań realnych LLM. To matematyczna konsekwencja naszych założeń. W rzeczywistym systemie trzeba badać rzeczywistą strukturę zależności pomiędzy błędami.

**Na sali:** Na tablicy zapisz `P(błąd większości) = c·p + (1−c)·P(błąd większości niezależnej)`. Dla c=0,8 i p=0,2 pokaż 0,16. Zapytaj, czy koszt 21 wywołań jest uzasadniony przy takim wyniku.

## Slajd 10 | Eksperyment: parlament sztucznej inteligencji
**Teza:** Optymalizujemy architekturę dowodów, a nie tylko liczbę głosujących.

**Powiedz:**

Otwórzcie `02_KONSENSUS.ipynb`. Symulujemy dwadzieścia tysięcy decyzji dla każdej konfiguracji. Zmienimy liczbę agentów, udział rund o wspólnym wyniku oraz prawdopodobieństwo błędu. Najpierw ustawcie parametr wspólnych rund na zero. Zobaczcie, co dzieje się, gdy zwiększamy nieparzystą liczbę głosujących. Następnie ustawcie 0,8 i jeden. Porównajcie z wcześniejszym wynikiem.

Sama większość to pierwszy mechanizm. Teraz spróbujemy dodać weryfikatora. Może on potwierdzić propozycję lub spowodować odroczenie decyzji. Chcę, żebyście zmierzyli dwa wskaźniki osobno: jaki procent decyzji system w ogóle przyjął oraz jaki procent błędów wystąpił wśród przyjętych. System, który zawsze odmawia, może nie popełniać błędnych działań, ale nie będzie użyteczny. Z drugiej strony system, który akceptuje wszystko, nie wykorzystuje skutecznie kontroli.

Zadanie nie polega na osiągnięciu 100 procent skuteczności w sztucznej symulacji. Chodzi o zrozumienie, jaki kompromis uzyskujemy między jakością, kosztem wywołań i zdolnością systemu do podejmowania decyzji.

**Na sali (30–40 min):**

1. Otwórz `Notebooki_Uczestnika/02_KONSENSUS.ipynb` lub skrypt o tej samej nazwie.
2. Porównaj `AGENTS = 1, 3, 5, 9, 21`, `COMMON = 0, 0.8, 1` i `P_ERROR = 0.2`.
3. Uczestnicy dopisują kontrolę niezależnego weryfikatora i wyliczają pokrycie oraz błąd wśród zaakceptowanych.
4. Poproś o wskazanie konfiguracji, w której dodatkowy głos przestaje istotnie pomagać.

**Wskazówka:** Nie nazywaj parametru `COMMON` bezpośrednio współczynnikiem korelacji rzeczywistych modeli. Oznacza udział rund wspólnych w tej konkretnej symulacji. Niezależność weryfikatora również jest założeniem.

---

<a id="dno-iii"></a>
# DNO III | UCZENIE, ZMIANA I WIARYGODNOŚĆ

## Slajd 11 | Model ma rację. Wczoraj
**Teza:** Poprawność modelu zależy od warunków, w których jest używany.

**Powiedz:**

Wyobraźmy sobie klasyfikator, który podczas wdrożenia osiągnął bardzo wysoką dokładność. Organizacja ma raport z testów, prezentację i podpisany protokół odbioru. Czy to wystarczy, aby ufać mu po miesiącu, po roku albo po zmianie procesu organizacyjnego?

Model może pozostać dokładnie taki sam, a środowisko może się zmienić. Zmienia się rozkład zdarzeń, zmieniają się zwyczaje użytkowników, zmienia się charakter danych. Może także zmienić się to, co uznajemy za zagrożenie. To, że model był dobry na danych historycznych, nie dowodzi jego aktualnej jakości.

Z punktu widzenia cyberbezpieczeństwa mamy zatem nie tylko problem ochrony modelu przed naruszeniem, ale również problem monitorowania jego przydatności. Ochrona, która nie podąża za środowiskiem, może stać się źródłem fałszywego poczucia bezpieczeństwa. Musimy wiedzieć, kiedy system powinien pracować, a kiedy powinien ograniczyć automatyzację i przekazać decyzję człowiekowi.

**Na sali:** „Jakie informacje musielibyśmy zbierać po wdrożeniu klasyfikatora, aby ocenić, czy nadal działa?”

## Slajd 12 | Nie każda awaria jest atakiem
**Teza:** Podobny spadek jakości może mieć różne przyczyny.

**Powiedz:**

W uczeniu maszynowym warto rozróżnić kilka zjawisk. Data drift oznacza zmianę rozkładu danych wejściowych, czyli P od X. Model zaczyna otrzymywać dane o innych właściwościach niż wcześniej. Concept drift oznacza zmianę zależności pomiędzy wejściem a etykietą, czyli P od Y pod warunkiem X. Innymi słowy, zmienia się reguła opisująca, co w danym kontekście jest zdarzeniem wymagającym kontroli.

Trzecia kwestia to integralność danych uczących, w tym błędne etykiety. Mogą pojawić się w wyniku zwykłej pomyłki, zmiany procedury, problemu z procesem zbierania danych albo celowego naruszenia. Sam spadek jakości nie pozwala nam automatycznie wybrać jednej z tych przyczyn.

To ważna zasada reagowania na incydenty. Objaw nie jest diagnozą. Jeżeli model zaczął podejmować błędne decyzje, musimy sprawdzić dane wejściowe, etykiety, wersję modelu i zmiany w środowisku. Nie wprowadzajmy automatycznie wniosku, że zostaliśmy zaatakowani. Jednocześnie nie ignorujmy pogorszenia jakości tylko dlatego, że system nadal działa technicznie.

**Na sali:** Poproś o po jednym fikcyjnym przykładzie zmiany rozkładu wejść, zmiany definicji zagrożenia i błędu etykietowania. Źródło terminologii związanej z integralnością danych: NIST AI 100-2e2025.

## Slajd 13 | 99% accuracy może być fatalne
**Teza:** Metryka musi odpowiadać rzeczywistemu kosztowi błędów.

**Powiedz:**

Mamy tysiąc fikcyjnych zdarzeń. Dziesięć z nich wymaga kontroli, a dziewięćset dziewięćdziesiąt nie wymaga. Buduję klasyfikator, który zawsze mówi: nie ma zagrożenia. Jego dokładność, czyli accuracy, wynosi 99 procent. Gdybym pokazał Państwu wyłącznie tę liczbę, mógłbym sprawić wrażenie, że stworzyłem doskonały system.

Ale model nie wykrył żadnego z dziesięciu zdarzeń wymagających kontroli. Recall, czyli udział wykrytych zdarzeń wśród wszystkich rzeczywiście wymagających kontroli, wynosi zero. W macierzy pomyłek mamy 990 prawdziwie negatywnych decyzji, dziesięć fałszywie negatywnych, zero prawdziwie pozytywnych i zero fałszywie pozytywnych.

To przykład skrajnej nierównowagi klas. W praktyce powinniśmy analizować również koszt fałszywie negatywnej decyzji, czyli przeoczenia, oraz koszt fałszywie pozytywnego alarmu. Jeśli system generuje za dużo alarmów, człowiek przestaje zwracać na nie uwagę. Jeśli alarmów jest za mało, możemy przeoczyć problem. Potrzebujemy metryk, które odpowiadają temu, co naprawdę chronimy.

**Na sali:** Zapisz `accuracy = 990/1000`, `recall = 0/10`. Nie obliczaj precision jako zero bez zastrzeżenia: przy braku pozytywnych predykcji jej mianownik jest zerowy. Zapytaj o różnicę między kosztem alarmu a kosztem przeoczenia.

## Slajd 14 | Eksperyment: model starzeje się na oczach grupy
**Teza:** Monitorujemy jakość i projektujemy warunek wstrzymania automatyzacji.

**Powiedz:**

Otwórzmy `03_DRIFT.ipynb`. To nie jest wielka sieć neuronowa. Jest to prosty klasyfikator progowy, ponieważ chcę, żeby mechanizm był widoczny. Najpierw wyznaczymy próg na danych uczących i sprawdzimy jego jakość na oddzielnych danych. Następnie zmienimy granicę generowania prawdziwych etykiet, symulując zmianę zależności między wejściem i etykietą.

Zmieniajcie `NEW_BOUNDARY` od 0,65 w kierunku 0,30 i obserwujcie recall oraz false positive rate. Potem wprowadźcie różne poziomy szumu etykiet przez parametr `NOISE`. Wyniki losowe nie muszą zmieniać się monotonicznie w każdej próbie, dlatego porównujmy konfiguracje na kontrolowanych danych i zwracajmy uwagę na przyjęte założenia.

Dopiszemy także przykładową funkcję kosztu: dziesięć razy liczba przeoczeń plus liczba fałszywych alarmów. Nie jest to uniwersalny koszt dla szkół, tylko założenie ćwiczenia. Następnie dodamy decyzję HOLD, jeśli recall spada poniżej 90 procent albo FPR przekracza 15 procent. W rzeczywistym systemie takie progi wymagają kalibracji, wiarygodnych etykiet, obserwacji w czasie i procedury ponownego uruchomienia. Dzisiaj chcemy zobaczyć, jak wprowadzić do systemu zdolność wstrzymania działania.

**Na sali (35–40 min):**

1. Otwórz `Notebooki_Uczestnika/03_DRIFT.ipynb` albo `Skrypty_Python/03_DRIFT.py`.
2. Zmień `NEW_BOUNDARY` i `NOISE` osobno; porównaj wyniki z bazą.
3. Dopisz koszt `10 * FN + FP`, porównaj go z accuracy na oddzielnej walidacji.
4. Zaprogramuj regułę HOLD, przetestuj wartości graniczne i uzasadnij wybrane progi.

**Wskazówka:** Pytanie końcowe: „Kto i na podstawie jakich dowodów może ponownie uruchomić automatyzację?” Nie traktuj symulacji błędnych etykiet jako dowodu rzeczywistego ataku.

---

<a id="dno-iv"></a>
# DNO IV | CZAS, STAN I SPRAWCZOŚĆ

## Slajd 15 | Miał prawo. Już nie ma
**Teza:** Autoryzacja nie jest bezterminową właściwością operacji.

**Powiedz:**

W głównym szkoleniu mówiłem, że prawo do odczytu nie jest prawem do działania. Teraz pójdziemy krok dalej. Nawet wcześniejsze prawo do działania nie musi oznaczać aktualnego prawa do działania. Zgoda odnosi się do określonego celu, obiektu, stanu i chwili.

Wyobraźmy sobie asystenta, który otrzymał zgodę na wykonanie operacji dotyczącej fikcyjnego dokumentu. Zadanie trafia do kolejki. W międzyczasie dokument zostaje zmieniony, użytkownik traci uprawnienie albo mija termin obowiązywania zgody. Jeśli system po prostu pamięta dawną decyzję ALLOW i wykonuje zadanie bez ponownego sprawdzenia, może spowodować nieautoryzowany skutek.

To jest różnica między statycznym opisem uprawnień i rzeczywistym systemem działającym w czasie. Decyzja, która była prawidłowa, może przestać być prawidłowa bez zmiany samej intencji agenta. Musimy umieć zweryfikować aktualny stan, a nie tylko historię zatwierdzenia.

**Na sali:** Zapytaj o przykłady zgód z ograniczeniem czasowym. Powiąż z LAB 12 z podstawowego pakietu, ale zaznacz, że tu badamy dodatkowo czas i stan.

## Slajd 16 | Między sprawdzeniem a działaniem zmienia się świat
**Teza:** TOCTOU dotyczy rozbieżności pomiędzy sprawdzonym stanem i stanem podczas użycia.

**Powiedz:**

W bezpieczeństwie istnieje klasa błędu określana skrótem TOCTOU, czyli time of check to time of use. Mamy moment sprawdzenia warunku oraz późniejszy moment, w którym następuje użycie zasobu. Jeśli stan systemu zmieni się pomiędzy tymi chwilami, wcześniejszy wynik sprawdzenia może już nie odpowiadać rzeczywistości.

Na slajdzie w chwili zero użytkownik posiada odpowiednią rolę, dokument ma wersję pierwszą, a zgoda obowiązuje do czasu dziesięć. W chwili dwanaście rola została cofnięta, dokument ma wersję drugą, a zgoda wygasła. Żaden z tych warunków nie powinien zostać zignorowany dlatego, że wcześniej wydano decyzję ALLOW.

W naszej symulacji będziemy sprawdzali bieżącą rolę, operację, wersję i czas. W realnej architekturze nawet ponowne sprawdzenie bezpośrednio przed wykonaniem nie zawsze wystarcza: stan może zmienić się także pomiędzy tym sprawdzeniem i skutkiem. Potrzebne są właściwe gwarancje atomowości, transakcje lub kontrola wersji odpowiednia do systemu. Nasz jednowątkowy model edukacyjny nie jest dowodem rozwiązania problemów współbieżności.

**Na sali:** Pokaż dwie chwile na osi czasu. Zapytaj, czy wystarczy zapamiętać zgodę. Źródło pojęcia: CWE-367, wskazane na slajdzie 27.

## Slajd 17 | Jeden zamiar. Dwa wywołania. Ile skutków?
**Teza:** Powtórzenie żądania nie powinno automatycznie powielać skutku tego samego zamiaru.

**Powiedz:**

Mamy kolejny problem. Asystent przekazuje żądanie wykonania operacji. Połączenie nie zwraca odpowiedzi w oczekiwanym czasie. Co to oznacza? Nie wiemy, czy operacja nie została wykonana, czy została wykonana, ale odpowiedź do nas nie dotarła. Brak odpowiedzi nie jest dowodem braku skutku.

Jeżeli system po prostu ponowi żądanie, może doprowadzić do powielenia efektu. Właśnie dlatego warto rozróżnić zamiar, wywołanie i skutek. Ten sam zamiar otrzymuje stabilny identyfikator operacji. Ponowienie tego samego żądania powinno być rozpoznane, tak aby nie powielać skutku. Nowy zamiar może natomiast mieć nowy identyfikator, jeśli jest rzeczywiście odrębną operacją.

W naszej symulacji użyjemy zbioru wykonanych identyfikatorów. To proste i przejrzyste. W systemie produkcyjnym trzeba uwzględnić trwałość danych, zakres klucza, zgodność treści żądania, współbieżność oraz sposób uzgadniania niepewnego wyniku. Nie wystarczy zmienna przechowywana w pamięci, która znika po restarcie procesu.

**Na sali:** Zapytaj: „Po timeout, co najpierw sprawdzisz: czy operacja ma być wykonana, czy czy została już wykonana?” Nie sugeruj, że każdy retry jest błędem; chodzi o bezpieczne projektowanie ponowień.

## Slajd 18 | Eksperyment: egzekutor, który potrafi odmówić
**Teza:** Kontrola operacji jest niezależnym, testowalnym mechanizmem wykonawczym.

**Powiedz:**

Otwórzcie `04_CZAS.ipynb`. W tym ćwiczeniu nie łączymy się z żadną pocztą, bazą danych ani zewnętrznym systemem. Mamy fikcyjny obiekt Request i State. Request reprezentuje zamiar wykonania operacji, State reprezentuje bieżący stan. Waszym zadaniem jest napisanie funkcji `execute`, która sprawdzi warunki, zanim zmieni symulowany stan.

Chcę, żeby system potrafił zwrócić odrębne przyczyny odmowy. EXPIRED, jeżeli zgoda straciła ważność; ROLE, jeżeli rola nie jest właściwa; VERSION, jeżeli wersja zasobu się zmieniła; OPERATION, jeżeli operacja nie jest dopuszczona; DUPLICATE, jeżeli identyfikator oznacza już wykonaną operację. Poprawne żądanie powinno zostać zaakceptowane. Kolejność reguł może wpływać na to, jaki kod otrzymamy, kiedy nie jest spełnionych kilka warunków jednocześnie, więc odnośmy się do ustalonej polityki testowej.

Dodajcie minimalny dziennik audytowy i uruchomcie testy. Nie chcemy zapisywać wszystkich danych, tylko informacje wystarczające do prześledzenia decyzji. Najlepszy agent nie jest tym, który zawsze działa. Najlepszy system potrafi również odmówić działania w sposób przewidywalny i możliwy do wyjaśnienia.

**Na sali (35–40 min):**

1. Otwórz `Notebooki_Uczestnika/04_CZAS.ipynb` albo `Skrypty_Python/04_CZAS.py`.
2. Poproś o dopisanie warunków w `execute()`, ewidencji `completed` i `audit`.
3. Uruchom sześć przypadków testowych: ALLOW, EXPIRED, ROLE, VERSION, OPERATION, DUPLICATE.
4. Zmień dwa warunki jednocześnie i omów kolejność sprawdzania. Zapytaj o zachowanie po restarcie procesu i potrzebę trwałej ewidencji.

**Wskazówka:** Wszystkie skutki są fikcyjne i pozostają w pamięci procesu. Nie twierdź, że kod gwarantuje atomowość operacji w rozproszonym środowisku.

---

<a id="dno-v"></a>
# DNO V | ARCHITEKTURA I EMERGENCJA

## Slajd 19 | Każdy element może być poprawny
**Teza:** Poprawność komponentów nie wystarcza do zagwarantowania bezpieczeństwa ich kompozycji.

**Powiedz:**

Doszliśmy do poziomu, który uważam za szczególnie ważny dla projektantów systemów. Wyobraźmy sobie wyszukiwarkę dokumentów, model językowy, mechanizm pamięci, system logowania i warstwę wykonawczą. Każdy z tych elementów może poprawnie realizować swoje lokalne zadanie. Wyszukiwarka znajduje pasujący dokument, model generuje odpowiedź, pamięć ją zapisuje, logi rejestrują proces, a egzekutor wykonuje polecenie.

Problem może powstać pomiędzy nimi. Dokument nie musi być aktualny. Wygenerowana hipoteza może zostać zapisana jako fakt. Log może zachować nadmiernie dużo danych. Egzekutor może nie uwzględnić zmiany stanu. Jeżeli testujemy wyłącznie pojedyncze komponenty, niekoniecznie zauważymy mechanizmy, które ujawniają się dopiero po ich połączeniu.

To nie jest tajemnicza właściwość sztucznej inteligencji. To problem kompozycji systemów. Musimy badać przepływy informacji, zależności i sprzężenia zwrotne, a także granice między warstwami. Bezpieczeństwo całej architektury wymaga testów, które sprawdzają jej zachowanie jako całości.

**Na sali:** Poproś o narysowanie przepływu: dane → wyszukiwarka → model → pamięć → decyzja → skutek. Zaznacz miejsca, w których trzeba sprawdzić warunki.

## Slajd 20 | Źródło może być poprawnie znalezione i niewiarygodne
**Teza:** RAG dostarcza kontekst, ale nie ustanawia prawdziwości ani prawa dostępu.

**Powiedz:**

RAG oznacza retrieval-augmented generation, czyli generowanie wspomagane wyszukiwaniem. Zamiast polegać wyłącznie na wiedzy wyuczonej przez model, dostarczamy mu fragmenty dokumentów związanych z pytaniem. To bardzo użyteczna architektura, ale jej mechanizm wyszukiwania nie jest automatycznie mechanizmem weryfikowania prawdy.

Dokument może być semantycznie bardzo trafny, lecz nieaktualny, niezatwierdzony albo pochodzić z niewłaściwego źródła. Jeżeli system nie zapisuje pochodzenia, wersji i daty, może mieć trudność z rozróżnieniem obowiązującej instrukcji od jej starego projektu. Sam fakt, że fragment ma najwyższą ocenę podobieństwa, nie wystarcza.

Druga sprawa to uprawnienia. Jeżeli mamy dwa zbiory dokumentów dotyczące dwóch fikcyjnych klas, nie powinniśmy przekazywać modelowi fragmentów obu zbiorów tylko dlatego, że wyszukiwarka znalazła pasujące treści. Dostęp trzeba ograniczyć przed przekazaniem informacji do modelu. Na końcu cytat powinien prowadzić do rzeczywistego dokumentu, który rzeczywiście uzasadnia odpowiedź.

**Na sali:** Zapytaj o dwie wersje fikcyjnego regulaminu: aktualną i starszą. Co powinno przesądzić o wyborze? Wymień pola `source`, `version`, `approved`, `date` i kontrolę dostępu. Odniesienia: NIST i OWASP wskazane w prezentacji.

## Slajd 21 | Dobra odpowiedź może stworzyć złą przyszłą pamięć
**Teza:** Pamięć musi zachowywać status epistemiczny i pochodzenie informacji.

**Powiedz:**

Przyjrzyjmy się systemowi, który zapisuje wyniki własnej pracy do pamięci. Model tworzy roboczą notatkę, w której zapisuje pewną hipotezę. Na tym etapie nie ma problemu, jeśli hipoteza pozostaje hipotezą. Ale później system zachowuje samą treść, usuwając informację o jej niepewności. Następna instancja odczytuje tę notatkę jako ustalony fakt i używa jej w kolejnej odpowiedzi.

Po kilku cyklach możemy otrzymać wiele zgodnych zapisów, które pochodzą z jednego niezweryfikowanego twierdzenia. Ich liczba nie stanowi nowych, niezależnych dowodów. System może w ten sposób wzmacniać własne błędy. Nie potrzebujemy celowego zatrucia pamięci, aby powstało takie sprzężenie zwrotne, choć naruszenie integralności również może być problemem.

Projektując pamięć, przechowujmy nie tylko treść, ale też jej status: hipoteza, obserwacja, fakt zweryfikowany lub informacja nieaktualna. Zapisujmy pochodzenie, osobę lub mechanizm zatwierdzający oraz termin ponownego sprawdzenia. Ważna jest możliwość zmiany statusu i odróżniania kopii informacji od nowego dowodu. To jest w istocie bezpieczeństwo wiedzy.

**Na sali:** Poproś o schemat rekordu: `claim`, `status`, `provenance`, `reviewed_by`, `expiry`. Daj fikcyjną hipotezę i zapytaj, co pozwala zmienić jej status na zweryfikowany.

## Slajd 22 | Dziennik obrony może stać się drugim wyciekiem
**Teza:** Audytowalność nie oznacza bezwarunkowego zapisywania całego kontekstu.

**Powiedz:**

Systemy AI często wymagają monitorowania i rejestrowania zdarzeń. Chcemy móc ustalić, dlaczego agent podjął określoną decyzję, kto ją zainicjował i jaki był skutek. Ale wyobraźmy sobie, że dla wygody zapisujemy wszystkie prompty, pełne dokumenty, odpowiedzi i dane zwracane przez narzędzia. Tworzymy nowy zbiór informacji, który sam wymaga ochrony.

Nawet jeśli ograniczyliśmy dostęp do oryginalnego dokumentu, jego kopia w logach może istnieć dłużej lub być dostępna dla innych osób. Podobnie dane uwierzytelniające, tokeny i sekrety nie powinny trafiać do niekontrolowanej telemetrii. Nie oznacza to, że logi są niepotrzebne. Oznacza to, że ich zawartość trzeba projektować świadomie.

W naszym egzekutorze możemy zapisać identyfikator żądania, czas, typ operacji, decyzję i kod przyczyny. W realnej organizacji zakres zależy od potrzeb audytu, bezpieczeństwa i wymagań prawnych. Potrzebujemy również kontroli dostępu, odpowiedniej retencji, integralności logów i ograniczenia eksportu. Wtedy dziennik pomaga rozumieć system, nie tworząc niepotrzebnego drugiego obiegu danych.

**Na sali:** Wróć do `audit` z LAB EXTRA 04. Zapytaj, jakie pola są wystarczające do wyjaśnienia odmowy, a które byłyby zbędne lub wrażliwe.

## Slajd 23 | System może się przeciążyć bez włamania
**Teza:** Dostępność i budżet są częścią ograniczeń sprawczości.

**Powiedz:**

Wyobraźmy sobie asystenta, któremu zleciliśmy analizę dużego zestawu dokumentów. Każdy dokument prowadzi do kolejnych pytań, każde pytanie do dodatkowych wyszukiwań, a każdy wynik do następnej iteracji. Agent może wykonywać swoją pracę zgodnie z ogólnym celem, a mimo to przekroczyć rozsądny koszt lub czas.

Nie musimy zakładać celowego ataku. Problem może wynikać z nieprecyzyjnego warunku zakończenia, błędnej oceny postępu albo zwykłego przeciążenia. Wielokrokowy proces powinien mieć budżet zasobów: limit liczby kroków, kosztu, czasu i równoległych operacji. Powinniśmy także rozpoznawać brak postępu i wiedzieć, kiedy przekazać zadanie człowiekowi.

Odporność oznacza również możliwość pracy w trybie ograniczonym. Jeśli usługa AI jest niedostępna, organizacja powinna mieć alternatywny sposób wykonania najważniejszych zadań. Kolejka, ograniczenie tempa i odraczanie operacji mogą być tak samo istotne jak poprawna odpowiedź modelu. Agent, który nie ma przewidywalnej granicy zużycia zasobów, nie ma przewidywalnej granicy działania.

**Na sali:** Daj grupie fikcyjny proces obsługi szkolnych komunikatów. Niech zaproponuje limit kroków, czas i warunek STOP. Nie przedstawiaj tych wartości jako uniwersalnego standardu. Odniesienie: OWASP GenAI Security Project, nieograniczone zużycie zasobów.

## Slajd 24 | Human-in-the-loop bywa tylko dekoracją
**Teza:** Zgoda człowieka ma wartość, jeśli jest świadoma, konkretna i możliwa do odmowy.

**Powiedz:**

Często słyszę, że system AI jest bezpieczny, ponieważ na końcu człowiek zatwierdza decyzję. Ale co dokładnie zatwierdza? Jeżeli widzi wyłącznie przycisk OK i zapewnienie systemu, że wszystko jest w porządku, jego rola może stać się formalnością. Szczególnie kiedy zatwierdza dziesiątki operacji dziennie.

Człowiek musi mieć dostęp do istotnego kontekstu: co zostanie zrobione, z jakimi danymi, kto jest odbiorcą, czy skutek da się odwrócić i czy operacja różni się od wcześniejszej propozycji. Powinien móc niezależnie zweryfikować dowody i odmówić. Dla operacji o dużych skutkach warto rozważyć dodatkową kontrolę lub rozdzielenie odpowiedzialności.

Zgoda powinna dotyczyć konkretnej wersji operacji i obowiązywać w określonym zakresie. Jeżeli po zatwierdzeniu zmieni się treść lub odbiorca, nie powinniśmy automatycznie używać poprzedniej zgody. To łączy nas z czwartym poziomem ryzyka. Human-in-the-loop nie jest dekoracyjnym elementem interfejsu. To mechanizm kontroli, który musi mieć realną możliwość zatrzymania działania.

**Na sali:** Porównaj ekran „Zatwierdź” z ekranem pokazującym fikcyjną operację, odbiorcę, zakres, konsekwencje i termin zgody. Zapytaj, w którym przypadku potrzebny jest drugi decydent.

---

<a id="synteza"></a>
# SYNTEZA I FINAŁ

## Slajd 25 | Zaprojektuj system, któremu nie musisz ufać bezwarunkowo
**Teza:** Testujemy inwarianty całej architektury.

**Powiedz:**

Teraz spróbujmy połączyć wszystkie poziomy w jeden projekt. Mamy fikcyjnego asystenta szkoły, który porządkuje wiadomości, wyszukuje dokumenty i proponuje działania. Chciałbym, żeby każda grupa zaprojektowała cztery warstwy kontroli: dane, dowód, decyzję i skutek.

W warstwie danych określcie, co system może odczytać i ile informacji może udostępnić. W warstwie dowodu wskażcie, jak sprawdzicie aktualność i niezależność źródła. W warstwie decyzji zaprojektujcie kontrolę uprawnień, jakości modelu oraz bieżącego stanu. W warstwie skutku określcie, co system zapisze, jak ograniczy powtórzenie operacji i kiedy się zatrzyma.

Dla każdej warstwy chcę usłyszeć jeden inwariant. Inwariant to właściwość, która powinna pozostawać prawdziwa w określonym zakresie działania systemu. Przykładowo: operacja bez ważnej autoryzacji nie wywołuje skutku. Następnie zaprojektujcie test, który sprawdza tę właściwość w przypadku błędu lub zmiany warunków. Nie interesuje nas wyłącznie to, czy model potrafi powiedzieć, że jest bezpieczny. Interesuje nas to, czy architektura zachowuje wymaganą właściwość, gdy model nie działa idealnie.

**Na sali (10–15 min):** Cztery inwarianty, cztery testy na grupę. Zestaw przykłady: ograniczenie ekspozycji; dowód aktualności; odmowa po cofnięciu uprawnienia; brak podwójnego skutku. Niech uczestnicy wskazują również założenia i ograniczenia testu.

## Slajd 26 | Pięć pytań, które warto zadać przed wdrożeniem
**Teza:** Zanim rozszerzymy sprawczość, musimy umieć odpowiedzieć na pytania o informację, dowody, zmianę, czas i skutki.

**Powiedz:**

Zostawię Państwu pięć pytań. Pierwsze: co można wywnioskować z wielu odpowiedzi systemu, nawet jeśli pojedyncze odpowiedzi wydają się bezpieczne? Drugie: czy potwierdzenia naprawdę są niezależne, czy może pochodzą z tego samego źródła? Trzecie: skąd wiemy, że model nadal działa w zmienionym środowisku? Czwarte: czy zgoda na operację nadal obowiązuje? I piąte: czy system potrafi się zatrzymać, gdy przekracza ustaloną granicę?

Nie wystarczy odpowiedzieć na każde z tych pytań słowem tak. Potrzebujemy konkretnego mechanizmu albo dowodu. Może to być historia publikacji, porównanie źródeł, pomiar jakości, kontrola stanu lub test odmowy. Wtedy zaczynamy mówić o właściwościach systemu, które można zweryfikować.

To autorska checklista do rozmowy, a nie formalny standard wdrożenia. Jeżeli nie potrafimy odpowiedzieć na te pytania, powinniśmy zachować ostrożność przed automatycznym rozszerzeniem zakresu operacji agenta. Możemy nadal wykorzystywać model do analizy lub przygotowywania propozycji, pozostawiając bardziej konsekwentne działania pod kontrolą.

**Na sali:** Poproś każdego uczestnika o wybór jednego pytania najważniejszego dla jego placówki i podanie konkretnego sposobu sprawdzenia odpowiedzi.

## Slajd 27 | Źródła i granice eksperymentów
**Teza:** Odróżniamy udokumentowane pojęcia od autorskich symulacji.

**Powiedz:**

Na koniec chcę wyraźnie oddzielić dwa poziomy materiału. Pierwszy to istniejące opracowania dotyczące ryzyka. NIST AI 100-2e2025 przedstawia taksonomię zagrożeń związanych z adversarial machine learning. NIST SP 800-226 jest punktem odniesienia dla oceny gwarancji prywatności różnicowej. OWASP GenAI Security Project opisuje klasy ryzyka aplikacji generatywnej AI. CWE-367 opisuje błąd związany z różnicą między momentem sprawdzenia i momentem użycia zasobu.

Drugi poziom to nasze eksperymenty. Parametry, dane, przykładowe progi decyzyjne, model wspólnych rund agentów oraz egzekutor są materiałami dydaktycznymi. Nie pochodzą jako wyniki liczbowe z tych publikacji. Nie prowadziliśmy pomiarów realnych modeli ani testów rzeczywistych systemów szkolnych. Nasze wyniki pokazują konsekwencje określonych założeń.

To rozróżnienie jest niezwykle ważne w nauczaniu AI. Możemy budować własne modele i eksperymentować. Musimy tylko uczciwie określić, czego dowodzą, a czego nie dowodzą. Przed wykorzystaniem tych pojęć we wdrożeniu należy sprawdzić aktualną dokumentację, wersje źródeł i konkretne wymagania organizacji.

**Na sali:** Wskaż adresy ze slajdu (poniżej). Nie przedstawiaj projektów aktualizacji jako obowiązujących finalnych standardów. Nie deklaruj bieżącej weryfikacji statusu dokumentacji na podstawie samych slajdów.

- NIST AI 100-2e2025: https://csrc.nist.gov/pubs/ai/100/2/e2025/final
- NIST SP 800-226: https://csrc.nist.gov/pubs/sp/800/226/final
- OWASP GenAI Security Project: https://genai.owasp.org/llm-top-10/
- CWE-367: https://cwe.mitre.org/data/definitions/367.html

## Slajd 28 | Bezpieczeństwo to również możliwość odmowy
**Teza:** Dobra architektura oddaje człowiekowi czas bez odbierania mu kontroli.

**Powiedz:**

Chciałbym zamknąć ten moduł jeszcze jednym spojrzeniem na bezpieczeństwo. Zwykle oceniamy system sztucznej inteligencji na podstawie tego, jak dużo potrafi zrobić. Jak wiele dokumentów przeczyta, ile zadań wykona, na ile pytań odpowie. Po dzisiejszych eksperymentach chciałbym, żebyśmy oceniali go również na podstawie tego, czego potrafi nie zrobić.

Czy odmówi publikacji, gdy wyczerpiemy budżet? Czy odroczy decyzję, gdy zabraknie niezależnego dowodu? Czy zatrzyma automatyzację, gdy jakość spadnie? Czy zablokuje operację, gdy zgoda wygasła? Czy zachowa granice, których nie powinien przekraczać? To są właściwości, które możemy projektować i testować.

Nie chcę budować technologii, która wymaga nieustannego zaufania albo nieustannego pilnowania. Chcę budować systemy, które pomagają człowiekowi odzyskać czas i zachować decyzję. Wrócę tu do obrazu Orkadów. Technologia jest nam potrzebna również po to, aby czasami można było schować telefon, stanąć nad oceanem i słuchać.

Która granica bezpieczeństwa jest najważniejsza dla Państwa organizacji?

**Na sali:** Zakończ pytaniem i daj chwilę ciszy. Nie dopowiadaj od razu odpowiedzi. Jeśli moduł włączasz w środek szkolenia, wykorzystaj wypowiedzi grupy jako pomost do kolejnego laboratorium.
