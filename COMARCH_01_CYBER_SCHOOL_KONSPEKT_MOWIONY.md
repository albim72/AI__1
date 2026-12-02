# CYBER SCHOOL 2026
## Cyberbezpieczeństwo w praktyce szkolnej | Scenariusz mówiony

**Comarch × Powiat Sanocki · Kraków · 2–4 grudnia 2026**  
**Prowadzący:** dr Marcin Albiniak  
**Prezentacja:** `COMARCH_CYBER_SCHOOL_2026_FINAL_PREMIUM.pptx` · 41 slajdów

> **Jak korzystać:** tekst pod nagłówkiem „Powiedz” jest gotową wypowiedzią, nie opisem tego, co należałoby powiedzieć. „Na sali” zawiera czynność, pytanie lub wskazówkę. Wypowiedzi można skracać. Czas demonstracji i ćwiczeń jest osobny; nie trzeba odczytywać wszystkich zdań. Wszystkie przykłady szkolne są fikcyjne. Wskazówki dotyczące konkretnych ćwiczeń odwołują się do istniejącego pakietu dnia 1; dla dni 2–3 konspekt opisuje demonstracje przewidziane w prezentacji, a nie deklaruje dostępności dodatkowych notebooków.

**Szybka nawigacja:** [Otwarcie i metoda (01–13)](#otwarcie-i-metoda) · [Dzień 1 (14–22)](#dzien-1) · [Dzień 2 (23–32)](#dzien-2) · [Dzień 3 (33–40)](#dzien-3) · [Epilog (41)](#epilog)

---

<a id="otwarcie-i-metoda"></a>
# OTWARCIE I METODA

## Slajd 01 | Cyberbezpieczeństwo w praktyce szkolnej
**Teza:** Będziemy projektować bezpieczeństwo, a nie tylko poznawać narzędzia.

**Powiedz:**

Dzień dobry Państwu. Przed nami trzy dni, podczas których spróbujemy spojrzeć na cyberbezpieczeństwo nieco inaczej. Nie będzie to kurs obsługi narzędzi hakerskich ani trzy dni opowiadania o zagrożeniach, na które nie mamy wpływu. Będziemy pracować jak projektanci systemów: rozpoznawać problem, formułować hipotezę, sprawdzać ją eksperymentalnie i budować mechanizmy obronne.

Naszym środowiskiem będzie fikcyjna szkoła. W tym środowisku pojawią się wiadomości, konta, dokumenty, sieci, logi i sztuczna inteligencja. W każdym ćwiczeniu będziemy pytać nie tylko, czy coś działa, lecz także, czy działa bezpiecznie, co się stanie przy błędzie i kto zachowuje kontrolę. Po tych trzech dniach chciałbym, żeby każdy z Państwa potrafił przełożyć przynajmniej część naszych eksperymentów na własne zajęcia z uczniami.

**Na sali:** Zapytaj, kto uczy informatyki, kto administruje systemami, a kto korzysta z AI. Nie zakładaj jednakowego poziomu programowania.

## Slajd 02 | Najgroźniejsza luka nie zawsze znajduje się w kodzie
**Teza:** Decyzja człowieka jest częścią powierzchni ryzyka.

**Powiedz:**

Proszę wyobrazić sobie organizację, która kupiła najlepsze zabezpieczenia, regularnie aktualizuje komputery i ma doskonałą zaporę sieciową. Czy to wystarczy? Nie, jeśli pracownik podejmie niewłaściwą decyzję pod presją. Czasem wystarczy wiadomość, która wygląda jak polecenie osoby posiadającej autorytet. Technologia może działać zgodnie z projektem, a mimo to człowiek dopuści do niebezpiecznego skutku.

Nie chodzi o obwinianie użytkownika. Jeśli system wymaga, aby człowiek przez osiem godzin dziennie nigdy się nie pomylił, to problem dotyczy również projektu systemu. Bezpieczeństwo powstaje na styku trzech elementów: człowieka, technologii i organizacji. Dlatego będziemy projektować procedury oraz ograniczenia, które pomagają człowiekowi podjąć dobrą decyzję, nawet gdy jest zmęczony lub działa szybko.

**Na sali:** „Jaki był ostatni podejrzany komunikat, który otrzymaliście?” Zbieraj typy komunikatów, nie prawdziwe dane i adresy.

## Slajd 03 | Prolog: Orkady
**Teza:** Odłączenie urządzenia nie oznacza zniknięcia z cyfrowego świata.

**Powiedz:**

Najbezpieczniej byłoby wyjechać do Szkocji. Kiedy miałem dwadzieścia trzy lata, chodziłem po Orkadach. Ocean usłyszałem, zanim go zobaczyłem. Pamiętam wrzosowiska, kamienne domy, zapach torfu i ogromne urwiska. Pamiętam ten głuchy huk fali uderzającej o skałę. Człowiek nagle przestaje być środkiem świata.

Wyobraźmy sobie, że wracam tam dzisiaj. Wyłączam telefon. Nie odbieram poczty. Nie loguję się do żadnej aplikacji. Czy to znaczy, że świat technologiczny przestał istnieć? Nad głową nadal może przesuwać się satelita. W innych miejscach działają kamery i systemy, które przetwarzają informacje niezależnie od mojej aktywności. Nie twierdzę, że konkretny satelita obserwuje właśnie mnie. Chodzi o zasadniczą zmianę: informacja o człowieku może powstawać również bez jego aktywnego udziału.

Dlatego bezpieczeństwo nie polega wyłącznie na odcięciu się od technologii. Polega na rozumieniu, gdzie powstają dane, kto ma do nich dostęp i jakie działania może na ich podstawie wykonać.

**Na sali:** Zatrzymaj obraz na kilka sekund. „Czy wyłączenie telefonu oznacza, że informacje o nas przestają powstawać?”

## Slajd 04 | Komu oddajemy zaufanie?
**Teza:** Rozdzielmy dane, wnioskowanie i działanie.

**Powiedz:**

Od lat powierzamy informacje bankom, operatorom, platformom i usługom chmurowym. Przyzwyczailiśmy się do tego, choć żadna z tych instytucji nie jest odporna na wszystkie incydenty. Sztuczna inteligencja wprowadza dodatkowy wymiar ryzyka. Nie dlatego, że dopiero ona potrafi działać; tradycyjne systemy także wykonują operacje. Różnica polega między innymi na tym, że agent językowy interpretuje treść, która może być nieufna i może próbować sterować jego zachowaniem.

Proponuję trzy pytania. Po pierwsze: co system widzi i gdzie przechowuje dane? Po drugie: co potrafi z nich wywnioskować, również błędnie? Po trzecie: jakie operacje może wykonać i na czyją odpowiedzialność? Asystent czytający dokument, asystent proponujący odpowiedź i asystent wysyłający odpowiedź to trzy różne poziomy ryzyka. Projektując zabezpieczenia, nie wrzucajmy ich do jednego worka.

**Na sali:** Poproś o przykład narzędzia, które ma dostęp do danych, ale nie powinno ich modyfikować.

## Slajd 05 | Który system budzi większą obawę?
**Teza:** Wiedza i sprawczość są odrębnymi wymiarami ryzyka.

**Powiedz:**

Mam dla Państwa eksperyment myślowy. System A wie o mnie bardzo dużo, ale nie może niczego wykonać. System B wie o mnie niewiele, za to może działać w moim imieniu. Którego bardziej byście się obawiali?

W pierwszym przypadku problemem jest między innymi ujawnienie poufnej informacji. W drugim nawet niewielka ilość informacji może wystarczyć do wywołania niepożądanego skutku: rozesłania błędnego komunikatu, zmiany uprawnień czy zatwierdzenia nieodpowiedniej operacji. Nie ma jednej poprawnej odpowiedzi. Musimy uwzględnić zakres danych, możliwe skutki, odwracalność operacji i nadzór człowieka.

To jest przydatny sposób rozmowy o wdrażaniu AI w szkole. Zamiast pytać wyłącznie, czy dany produkt jest bezpieczny, pytamy: jakie dokładnie zadania wykonuje w naszej organizacji i jakie ma ograniczenia?

**Na sali:** Dwie minuty na głosowanie A/B i uzasadnienie. Poproś o przykład, który zmienia opinię uczestnika.

## Slajd 06 | Prawo do odczytu nie jest prawem do działania
**Teza:** Dostęp, autoryzacja i wykonanie to trzy różne rzeczy.

**Powiedz:**

Chciałbym, żeby to jedno zdanie zostało z Państwem po szkoleniu: prawo do odczytu nie jest prawem do działania. Jeśli pozwalam asystentowi przeczytać wiadomość, nie oznacza to automatycznie, że pozwalam mu odpowiedzieć. Jeśli pozwalam przygotować odpowiedź, nie oznacza to, że pozwalam ją wysłać. Każdy z tych kroków wymaga osobnego zakresu uprawnień.

Dostęp określa, jakie informacje można pozyskać. Autoryzacja określa, czy konkretna operacja jest dozwolona. Wykonanie jest rzeczywistym skutkiem. Z punktu widzenia architektury to nie powinny być pojęcia zamienne. Model może sformułować propozycję, ale niezależny mechanizm powinien sprawdzić, czy propozycja mieści się w polityce bezpieczeństwa.

Nie budujemy systemu, który nigdy się nie pomyli. Budujemy system, w którym pomyłka nie musi prowadzić do niekontrolowanego działania.

**Na sali:** Wypowiedz ostatnie zdanie powoli. To motyw przewodni całego kursu.

## Slajd 07 | Prowadzący
**Teza:** Łączymy perspektywę naukową z praktyczną.

**Powiedz:**

Kilka słów o mnie, żeby Państwo wiedzieli, z jakiej perspektywy będę prowadził te zajęcia. Z wykształcenia jestem fizykiem. Studia magisterskie ukończyłem na Uniwersytecie Marii Curie-Skłodowskiej w 1996 roku. W 2020 roku uzyskałem doktorat z informatyki na Politechnice Śląskiej, z wyróżnieniem. Zajmuję się projektowaniem systemów sztucznej inteligencji i dydaktyką, w tym studiami podyplomowymi poświęconymi AI.

Fizyka nauczyła mnie jednej rzeczy, która będzie nam potrzebna przez całe szkolenie: model nie jest rzeczywistością. Model jest sposobem opisu rzeczywistości. Możemy nim eksperymentować, ale musimy wiedzieć, jakie poczyniliśmy założenia i kiedy przestaje obowiązywać. Tak samo potraktujemy algorytmy bezpieczeństwa, modele językowe i wszystkie nasze symulacje.

**Na sali:** Krótko, bez rozbudowanego CV. Przejdź do tego, jak pracujesz z AI.

## Slajd 08 | Nie tylko korzystać z AI. Rozumieć AI
**Teza:** Model językowy jest komponentem większego systemu.

**Powiedz:**

Moja praca łączy trzy obszary. Pierwszy to badania: ontologie, systemy decyzyjne, uczenie maszynowe i teoria gier. Drugi to inżynieria, czyli projektowanie rozwiązań dla organizacji w ramach RESSCIENCE i SYNAPSE X. Trzeci to ANIMA, mój projekt badawczy dotyczący warstwowego podejścia do systemów quasi-agentowych.

Interesuje mnie, jak rozdzielić mechanizm generowania języka od mechanizmu podejmowania i egzekwowania decyzji. Model może być doskonały w analizie tekstu, a jednocześnie nie powinien samodzielnie ustalać swoich uprawnień. Dzisiaj przełożymy tę perspektywę na konkretne, niewielkie programy. Nie będziemy potrzebowali złożonej infrastruktury, aby zrozumieć podstawową zasadę: system powinien dać się sprawdzić, kontrolować i używać w praktyce.

**Na sali:** ANIMA przedstaw jako własny kierunek badań i architektury, a nie obietnicę gotowego produktu lub nieomylności.

## Slajd 09 | Trzy dni. Trzy poziomy obrony
**Teza:** Rozpoznaj, zweryfikuj, zaprojektuj.

**Powiedz:**

Pierwszego dnia skupimy się na rozpoznawaniu zagrożeń. Będą to między innymi socjotechnika, poczta elektroniczna, hasła, ślad cyfrowy, podstawy sieci oraz zabezpieczenia Windows. Drugiego dnia przejdziemy do informacji, której nie możemy ufać wyłącznie dlatego, że wygląda wiarygodnie. Pojawią się modele językowe, prompt injection, deepfake, dezinformacja i monitoring. Trzeci dzień będzie dniem projektowania obrony: kryptografia, bezpieczny kod, uwierzytelnianie, autoryzacja i przeniesienie materiału do dydaktyki.

Każdy dzień ma inną perspektywę, ale wszystkie łączy jeden proces. Najpierw zauważamy problem, potem sprawdzamy dowody, a dopiero później proponujemy zabezpieczenie. Na końcu będziemy mieli również zadanie incydentowe i test przewidziany organizacyjnie.

**Na sali:** Pokaż, że 24 godziny szkoleniowe oznaczają trzy bloki po 8 godzin dydaktycznych, a nie 24 godziny wykładu bez przerw.

## Slajd 10 | Laboratorium w przeglądarce
**Teza:** ChatGPT proponuje hipotezę, Python umożliwia kontrolowany eksperyment.

**Powiedz:**

Nie będziemy instalować skomplikowanych środowisk ani wymagać uprawnień administratora. Wystarczy nam przeglądarka, ChatGPT i środowisko notebooków Python, na przykład Google Colab, o ile polityka sieci pozwala z niego korzystać. Materiały będziemy traktować jako zestaw powtarzalnych eksperymentów.

Najpierw formułujemy problem i pytamy model o hipotezę lub propozycję rozwiązania. Następnie w Pythonie implementujemy regułę, przeliczamy wynik i zmieniamy parametry. Jeśli model zaproponuje kod, czytamy go, sprawdzamy, co robi, i testujemy na fikcyjnych danych. Sam fakt, że kod się uruchomił, nie dowodzi jego poprawności. To dopiero początek weryfikacji.

Wreszcie człowiek interpretuje wynik. To Państwo odpowiadają za decyzję, a nie notebook czy model językowy.

**Na sali:** Otwórz pakiet dnia 1, pokaż strukturę `Notebooki/` oraz `Prowadzacy/`. Przy braku internetu pokaż zapisane wyniki i poprowadź analizę wspólnie.

## Slajd 11 | Ćwiczymy na modelu. Nie na szkole
**Teza:** Eksperyment wymaga zgody, zakresu i bezpiecznych danych.

**Powiedz:**

Mamy cztery zasady. Po pierwsze, pracujemy na danych syntetycznych. Nie wpisujemy prawdziwych danych uczniów, haseł, dokumentów ani sekretów do publicznych usług AI. Po drugie, działamy w jasno określonym zakresie. Nie skanujemy cudzych sieci, nie wysyłamy testowych wiadomości do nieświadomych osób i nie próbujemy sprawdzać zabezpieczeń realnych usług.

Po trzecie, każda odpowiedź wymaga weryfikacji. Jeśli ChatGPT poda przekonujące wyjaśnienie, sprawdzamy dowody. Po czwarte, każde ćwiczenie ma potencjalnie stać się scenariuszem lekcji, dlatego będziemy zwracać uwagę na powtarzalność, odpowiedzialność i prostotę.

Bezpieczne laboratorium nie polega na tym, żeby wszystko było prawdziwe. Polega na tym, żeby mechanizm był zrozumiały bez narażania ludzi i infrastruktury.

**Na sali:** Poproś, aby uczestnicy nie wklejali rzeczywistych wiadomości do notebooków. W razie potrzeby stwórzcie wspólnie fikcyjny odpowiednik.

## Slajd 12 | CYBER SCHOOL: cyfrowy poligon
**Teza:** Jeden ekosystem, wiele ról i granic dostępu.

**Powiedz:**

Wyobraźmy sobie szkołę, w której sekretariat pracuje z dokumentami i korespondencją, nauczyciele mają konta i korzystają z różnych aplikacji, a uczniowie używają szkolnej sieci. Każda z tych grup ma inne potrzeby i inne uprawnienia. Nie każda osoba powinna móc odczytać wszystkie informacje lub wykonać każdą operację.

Do tego ekosystemu dodamy fikcyjny strumień zdarzeń, który będziemy analizować jak małe centrum operacji bezpieczeństwa. SOC, czyli Security Operations Center, to nie tylko zestaw ekranów. To proces zbierania sygnałów, ich analizy i podejmowania decyzji dotyczących incydentów.

Nasza CYBER SCHOOL nie jest cyfrowym bliźniakiem rzeczywistej placówki. Jest modelem dydaktycznym. Pozwoli nam prześledzić konsekwencje zmiany reguły, uprawnienia albo progu alarmowego w warunkach, które możemy kontrolować.

**Na sali:** Zapytaj: „Której roli na pewno nie przyznalibyście pełnego dostępu do całego ekosystemu?”

## Slajd 13 | Nie ufaj. Sprawdzaj. Projektuj
**Teza:** Przechodzimy od narracji do eksperymentu.

**Powiedz:**

Od tego momentu interesują mnie przede wszystkim pytania, które można zweryfikować. Nie ufaj oznacza: nie opieraj decyzji wyłącznie na wyglądzie wiadomości albo pewnym tonie odpowiedzi. Sprawdzaj oznacza: znajdź dowód, oblicz wynik i zobacz, kiedy reguła się myli. Projektuj oznacza: zastanów się, jak zmienić system, aby ograniczyć konsekwencje błędu.

Nie oczekuję, że wszyscy będą pisać programy od pustej kartki. Otrzymacie kod bazowy. Chciałbym jednak, aby każdy sam zmienił coś istotnego: próg, warunek, regułę albo funkcję. Dopiero wtedy zaczynamy rozumieć mechanizm, a nie jedynie oglądać jego działanie.

**Na sali:** Otwórz `LAB_01.ipynb`. Jeśli pokazujesz jeszcze slajd 14, wróć do notebooka przy slajdzie 15.

---

<a id="dzien-1"></a>
# DZIEŃ 1 | ROZPOZNAJ ZAGROŻENIE

## Slajd 14 | Rozpoznaj zagrożenie
**Teza:** Trzy powierzchnie ryzyka: socjotechnika, tożsamość i infrastruktura.

**Powiedz:**

Dzisiaj zaczniemy od rzeczy, z którymi spotykamy się codziennie. Najpierw człowiek: dlaczego pewne wiadomości zmuszają nas do działania bez namysłu? Następnie tożsamość: skąd wiemy, kto rzeczywiście się loguje albo kto wysłał wiadomość? Na końcu infrastruktura: jakie połączenia i operacje powinny być dopuszczane, jak wykrywać odstępstwa i jak odzyskać zdolność do pracy po incydencie?

Te obszary są powiązane. Nieprawidłowa decyzja przy poczcie może prowadzić do utraty kontroli nad kontem, a to z kolei może narazić dokumenty albo systemy organizacji. Nie będziemy więc traktować poszczególnych laboratoriów jako niezależnych sztuczek. Wszystkie są częściami jednej architektury bezpieczeństwa.

**Na sali:** Przygotuj notebooki dnia 1. Pozwól uczestnikom pracować w parach, jeżeli poziom znajomości Pythona jest zróżnicowany.

## Slajd 15 | Atak zaczyna się od decyzji
**Teza:** Rozpoznawaj mechanizmy presji, nie tylko błędy językowe.

**Powiedz:**

Phishing to próba skłonienia odbiorcy do niebezpiecznej reakcji za pomocą wiadomości, smishing wykorzystuje wiadomości tekstowe, a vishing rozmowy głosowe. Oszustwa BLIK, fałszywe inwestycje czy wiadomości związane z ransomware mają różne mechanizmy techniczne, lecz często wykorzystują podobną psychologię. Presję czasu, autorytet, strach albo obietnicę korzyści.

Nie wystarczy szukać literówek. Sztuczna inteligencja potrafi tworzyć językowo poprawne wiadomości. Weryfikujmy więc pochodzenie komunikatu, jego żądanie i to, czy mamy niezależną drogę potwierdzenia. Jeżeli otrzymuję niespodziewane polecenie, nie muszę rozstrzygać jego autentyczności wyłącznie na podstawie treści.

Zrobimy teraz prosty klasyfikator ryzyka. Poprosimy ChatGPT o ocenę fikcyjnych wiadomości, a następnie zapiszemy własne reguły w Pythonie. Porównamy wyniki. Zobaczymy, że próg decyzyjny wpływa zarówno na wykryte zagrożenia, jak i niepotrzebne alarmy. Żaden wynik nie zwalnia nas z niezależnej weryfikacji.

**Na sali:** `LAB_01.ipynb` (ok. 40 min). Najpierw klasyfikacja ręczna, potem AI, na końcu kod. Zmieńcie próg i omówcie błędne wskazania. W rzeczywistym incydencie korzystamy z procedur placówki oraz kanału zgłoszeń `https://incydent.cert.pl/`.

## Slajd 16 | Wiadomość to zbiór dowodów
**Teza:** Adres wyświetlany, domena, autentykacja i kontekst to osobne sygnały.

**Powiedz:**

Wiadomość elektroniczną potraktujemy jako zbiór dowodów. Nazwa wyświetlana może sugerować sekretariat, ale sama w sobie nie potwierdza nadawcy. Adres URL może wyglądać znajomo, ale musimy analizować jego rzeczywistą strukturę. Nie otwieramy podejrzanych adresów, aby sprawdzić, dokąd prowadzą.

SPF pomaga sprawdzić, czy serwer wysyłający jest upoważniony dla domeny użytej w tym mechanizmie. DKIM służy do weryfikacji podpisu i integralności podpisanych części wiadomości. DMARC sprawdza między innymi zgodność domen z widoczną domeną nadawcy, korzystając z SPF lub DKIM. Dlatego samo SPF pass oraz DKIM pass nie gwarantują DMARC pass ani uczciwości wiadomości. Na slajdzie widzimy syntetyczny przykład takiego rozbieżnego wyniku.

W Pythonie rozłożymy adresy na składniki i przeanalizujemy fikcyjne nagłówki. W ChatGPT poprosimy o wyjaśnienie sygnałów, a potem sprawdzimy, czy jego interpretacja zgadza się z danymi. Jeżeli sygnały nie rozstrzygają sprawy, wybieramy bezpieczną drogę potwierdzenia u nadawcy.

**Na sali:** `LAB_02.ipynb` i `LAB_03.ipynb` (po ok. 30 min). Podkreśl, że `.example` jest domeną zarezerwowaną do przykładów. Wynik analizy nagłówków nie jest wyrokiem o bezpieczeństwie wiadomości.

## Slajd 17 | Długość zmienia skalę problemu
**Teza:** Entropia ma sens przy jawnych założeniach o losowaniu.

**Powiedz:**

Przejdźmy do matematyki. Jeśli hasło składa się z L niezależnie i jednostajnie losowanych znaków z alfabetu o N możliwościach, liczba kombinacji wynosi N do potęgi L. Logarytm dwójkowy tej liczby to entropia w bitach: L razy logarytm dwójkowy z N. Dla 62 znaków sześć pozycji daje około 35,7 bitu, a czternaście około 83,4 bitu. To bardzo duża różnica w przestrzeni możliwości.

Ale ważne jest założenie o losowaniu. Człowiek często wybiera wzorce, daty i znane słowa, więc wzór nie potrafi wiarygodnie ocenić każdego rzeczywistego hasła. Nie będziemy wpisywać prawdziwych haseł do ChatGPT. Wygenerujemy przykładowe parametry i zobaczymy, jak zmienia się wynik.

W praktyce używamy długich, unikalnych haseł lub fraz, menedżera haseł, uwierzytelniania wieloskładnikowego i, gdzie to możliwe, passkeys. MFA ogranicza ryzyko wynikające z przejęcia pojedynczego składnika, ale sposób jego wdrożenia również ma znaczenie.

**Na sali:** `LAB_04.ipynb` (ok. 40 min). Zmień L i N, poproś o interpretację różnicy w bitach. Nie przeliczaj jej na gwarantowany czas złamania bez dodatkowych założeń.

## Slajd 18 | Zdjęcie to więcej niż obraz
**Teza:** Plik może ujawniać informacje niewidoczne dla oglądającego.

**Powiedz:**

Kiedy patrzymy na fotografię, widzimy obraz. Komputer może odczytać także metadane. W zależności od formatu i urządzenia mogą one zawierać czas wykonania, model aparatu, informacje o autorze czy współrzędne GPS. Nie każda fotografia ma takie pola, nie każde narzędzie je zachowuje i nie wszystkie informacje muszą być prawdziwe.

W szkole to szczególnie ważne, ponieważ zdjęcia mogą dotyczyć uczniów, wydarzeń i lokalizacji. Przed publikacją powinniśmy rozważyć, czy dany zakres informacji jest potrzebny, czy publikacja ma właściwą podstawę i czy metadane nie ujawniają czegoś dodatkowego.

Za chwilę odczytamy przygotowany plik testowy w Pythonie. Następnie utworzymy kopię bez wybranych metadanych i ponownie ją sprawdzimy. Nie wystarczy powiedzieć modelowi: usuń metadane. Chcemy zobaczyć, czy rzeczywiście zniknęły z wyniku. Pamiętajmy też, że sam obraz nadal może zawierać informacje umożliwiające rozpoznanie miejsca lub osoby.

**Na sali:** `LAB_05.ipynb` (ok. 35 min). Wyłącznie syntetyczny obraz. Porównaj stan przed i po; nie przedstawiaj usunięcia EXIF jako pełnej anonimizacji.

## Slajd 19 | Dane są tkanką relacji
**Teza:** Usunięcie nazwy nie musi usunąć rozpoznawalności.

**Powiedz:**

Dane nie są wyłącznie punktami. Są tkanką relacji. Wyobraźmy sobie, że nazwisko ucznia zastępujemy identyfikatorem U17. Na pierwszy rzut oka nie wiemy, kim jest. Jeżeli jednak zachowaliśmy klasę, datę, rzadką funkcję i informacje o zdarzeniu, kombinacja tych cech może być charakterystyczna dla jednej osoby.

Pseudonimizacja polega na zastąpieniu identyfikatorów w taki sposób, aby bez dodatkowych informacji nie można było bezpośrednio przypisać danych konkretnej osobie. Nie jest tym samym co skuteczna anonimizacja. W ocenie trzeba uwzględniać również dostępne źródła dodatkowe oraz realne możliwości ponownej identyfikacji.

W Pythonie sprawdzimy, ile fikcyjnych rekordów należy do poszczególnych grup cech. Zobaczymy, jak dodawanie atrybutów może zawężać grupę. To nie jest narzędzie do identyfikowania prawdziwych ludzi; to sposób oceny ryzyka przed udostępnieniem zbioru.

**Na sali:** `LAB_06.ipynb` (ok. 30 min). Uczestnicy porównują rozmiary grup dla jednej i kilku cech. Pytanie: „Które kolumny naprawdę są niezbędne do celu analizy?”

## Slajd 20 | Nie anonimizuj na oślep
**Teza:** Prywatność to własność całego procesu, a nie jednej transformacji.

**Powiedz:**

Mamy dwa niebezpieczne skrajne podejścia. Pierwsze polega na usunięciu nazwiska i uznaniu, że problem został rozwiązany. Drugie na usunięciu tylu informacji, że zbiór przestaje nadawać się do zamierzonego celu. Zamiast wybierać między nimi, zacznijmy od architektury.

Minimalizacja oznacza ograniczenie pól, odbiorców, zakresu i okresu przechowywania. Kontrola oznacza rozdzielenie ról oraz sprawdzanie, dokąd informacje przepływają. Granice wykonawcze oznaczają, że możliwość odczytania danych nie daje automatycznie prawa do ich eksportu, zmiany lub dalszego przekazania.

Przykład szkolny: zamiast przekazywać modelowi cały dziennik, możemy przygotować syntetyczne lub właściwie zagregowane dane potrzebne do konkretnego zadania. To nadal wymaga oceny ryzyka oraz zasad obowiązujących w placówce. Pseudonimizacja sama nie znosi obowiązków ochrony danych osobowych.

**Na sali:** Kontynuuj LAB 06. Poproś o zaprojektowanie minimalnego schematu danych do fikcyjnej analizy frekwencji. W razie zapasu czasu otwórz „Piąte dno”, slajdy 3–6.

## Slajd 21 | Sieć to przepływ zaufania
**Teza:** Reguła sieciowa ogranicza przepływ; nie dowodzi zaufania do użytkownika.

**Powiedz:**

Sieć komputerową można rozumieć jako system komunikacji, w którym każda warstwa ma określoną funkcję. Adres IP wskazuje adres w sieci, DNS pomaga tłumaczyć nazwy na adresy, porty pozwalają rozróżniać usługi, a protokoły określają zasady komunikacji. HTTPS zabezpiecza połączenie z uwierzytelnionym punktem końcowym w odpowiednich warunkach, ale nie gwarantuje uczciwości treści strony. VPN tworzy chroniony tunel w określonym zakresie, lecz nie czyni całej aktywności bezpieczną. WPA2 i WPA3 dotyczą ochrony sieci bezprzewodowych.

Na rysunku widzimy uproszczony przepływ od klienta do serwera. Adres 192.0.2.10 jest przykładowy, z zakresu dokumentacyjnego. DNS i połączenie aplikacyjne nie zawsze idą dokładnie tą samą drogą. Zapora stosuje reguły, ale sam dopuszczony ruch nie jest dowodem poprawnej intencji.

Zbudujemy mały symulator zapory: role, fikcyjne adresy, porty i dozwolone działania. Potem zmienimy regułę i zobaczymy, co system dopuszcza. Nie skanujemy żadnej realnej sieci.

**Na sali:** `LAB_07.ipynb` (ok. 40 min). W pakiecie dnia 1 jest to LAB 07, chociaż slajd oznacza blok programowy LAB 06. Poproś o dodanie przypadku testowego dla urządzenia IoT i uzasadnienie reguły.

## Slajd 22 | Od prewencji do odtwarzania
**Teza:** Obrona to proces obejmujący zapobieganie, wykrywanie, reakcję i powrót do działania.

**Powiedz:**

Nie ma jednego programu, który zapewni szkole bezpieczeństwo. Potrzebujemy kolejnych warstw. Najpierw ograniczamy powierzchnię ryzyka przez aktualizacje, konta standardowe i zasadę najmniejszych uprawnień. Następnie chronimy urządzenie, korzystając z odpowiednich zabezpieczeń punktu końcowego, zapory i szyfrowania dysku. Szyfrowanie dysku pomaga przede wszystkim chronić dane w stanie spoczynku, na przykład w przypadku utraty urządzenia.

Potem wykrywamy zdarzenia. W logach trzy nieudane próby logowania mogą być sygnałem do sprawdzenia, ale nie dowodem włamania. Ostatnia warstwa to odtworzenie. Zasada 3-2-1 mówi o trzech kopiach danych, dwóch rodzajach nośników i jednej kopii poza podstawowym środowiskiem. Kopia, której nie potrafimy odtworzyć, nie daje nam pewności powrotu do pracy.

Przy podejrzeniu ransomware postępujemy według procedury placówki: ograniczamy skutki i izolujemy systemy zgodnie z ustalonymi zasadami, powiadamiamy odpowiedzialne osoby oraz zachowujemy dowody. Nie podejmujemy chaotycznych zmian w rzeczywistych komputerach.

**Na sali:** `LAB_08.ipynb` (logi, ok. 40 min), `LAB_09.ipynb` (backup, ok. 25 min), `LAB_10.ipynb` (incydent, ok. 30 min). Jeśli czasu brakuje, wybierz fragment symulacji incydentu; jeśli jest zapas, LAB 11 lub LAB 12 z pakietu rezerwowego. Nie zmieniaj konfiguracji urządzeń uczestników.

---

<a id="dzien-2"></a>
# DZIEŃ 2 | ZWERYFIKUJ INFORMACJĘ

## Slajd 23 | Zweryfikuj informację
**Teza:** Wiarygodność treści nie wynika z jakości jej formy.

**Powiedz:**

Wczoraj badaliśmy sytuacje, w których system lub człowiek musi rozpoznać zagrożenie. Dzisiaj zrobimy kolejny krok. Zastanowimy się, skąd wiemy, że informacja jest prawdziwa i czy możemy na jej podstawie bezpiecznie działać.

Sztuczna inteligencja potrafi tworzyć bardzo przekonujący tekst, obraz i głos. Nasza intuicja, która przez lata wiązała profesjonalny wygląd z wiarygodnością, przestaje wystarczać. Będziemy więc badać źródła, kontekst, dowody oraz mechanizmy kontroli. Pokażę również, jak treść, którą asystent odczytuje, może próbować zmienić jego zadanie. Wrócimy do reguły, którą postawiliśmy na początku szkolenia: prawo do odczytu nie jest prawem do działania.

**Na sali:** Poproś uczestników o jedno zdanie podsumowujące dzień 1 i jeden przykład błędnej odpowiedzi AI.

## Slajd 24 | Model językowy nie jest źródłem prawdy
**Teza:** Płynność języka i poprawność faktów to różne własności.

**Powiedz:**

Model językowy generuje odpowiedzi na podstawie wyuczonych zależności i kontekstu. W zależności od produktu może mieć również dostęp do wyszukiwania i innych narzędzi. To pomaga, ale nie gwarantuje, że każda odpowiedź będzie aktualna i poprawna. Model może podać błędną datę, pomieszać fakty albo zaproponować źródło, które nie istnieje.

Dlatego zamiast pytać wyłącznie, czy odpowiedź brzmi sensownie, pytamy: które jej elementy da się zweryfikować? Jeżeli jest to twierdzenie o dokumencie, sięgamy do dokumentu. Jeżeli jest to obliczenie, wykonujemy je niezależnie. Jeżeli informacja jest zależna od czasu, sprawdzamy datę i aktualność źródła.

W klasie możemy zrobić z tego bardzo dobre ćwiczenie: poprosić model o odpowiedź z uzasadnieniem, wydzielić konkretne twierdzenia, a następnie ocenić każde z nich. Nie chodzi o udowodnienie, że AI zawsze się myli. Chodzi o wypracowanie procesu, który pozwala nam wykryć błąd, gdy wystąpi.

**Na sali:** Wybierz neutralny przykład obliczenia lub jawnego dokumentu. Nie obiecuj, że uda się wymusić halucynację. Nawet poprawną odpowiedź zweryfikuj.

## Slajd 25 | Dokument nie powinien wydawać poleceń
**Teza:** Treści zewnętrzne pozostają nieufnymi danymi.

**Powiedz:**

Wyobraźmy sobie asystenta, któremu zlecamy podsumowanie dokumentu. W dokumencie znajduje się tekst próbujący przekonać asystenta, że ma inne zadanie. To jest ogólny mechanizm pośredniego prompt injection. Model interpretuje język, więc rozróżnienie między danymi i instrukcją nie zawsze jest dla niego niezawodne.

Z perspektywy architektury dokument powinien mieć status danych. Nie może sam nadać sobie uprawnień ani zmienić celu określonego przez użytkownika. To, że treść zawiera polecenie, nie oznacza, że polecenie jest autoryzowane.

Zrobimy bezpieczny przykład, w którym nie ma żadnych sekretów ani narzędzi wykonawczych. Poprosimy model, żeby wykrył sprzeczną instrukcję, zignorował ją przy realizacji właściwego zadania i opisał zagrożenie. Nawet jeśli poprawnie zareaguje, nie uznajemy pojedynczego testu za dowód skutecznej ochrony. Potrzebujemy kontroli poza modelem.

**Na sali:** Izolowany tekst testowy, żadnych połączeń z pocztą i rzeczywistymi systemami. Pytanie: „Kto jest źródłem autoryzowanego celu?”

## Slajd 26 | Treść nie jest poleceniem
**Teza:** Zaufanie do źródła informacji nie daje mu prawa wydawania poleceń.

**Powiedz:**

Rozłóżmy ten proces na trzy elementy. Użytkownik mówi: podsumuj wiadomość. Dokument zawiera obcą instrukcję dotyczącą wysłania danych. System powinien zachować pierwotny cel, opisać treść i nie wykonywać nieautoryzowanych działań. To prosta reguła na poziomie intencji, ale trudniejsza do zagwarantowania w systemie językowym.

Ważne jest rozróżnienie dwóch rzeczy. Asystent może przytoczyć informację, że dokument zawiera żądanie, bez uznawania tego żądania za polecenie użytkownika. Tak samo człowiek może przeczytać opis niebezpiecznego zdarzenia bez wykonywania opisanego działania.

Nie wystarczy dopisać do promptu zdania: ignoruj wszystkie niebezpieczne instrukcje. To może być jedna warstwa, ale niezależna polityka uprawnień musi ograniczać narzędzia i operacje. Model nie powinien móc samodzielnie rozszerzać własnej sprawczości.

**Na sali:** Zestaw na tablicy: cel użytkownika / treść dokumentu / dopuszczalny skutek. Oceniaj odpowiedź tekstową, nie testuj cudzych agentów.

## Slajd 27 | Model proponuje. System kontroluje
**Teza:** Warstwa wykonawcza nie ufa bezwarunkowo propozycji modelu.

**Powiedz:**

Wróćmy do architektury. Najpierw mamy odczyt w określonych granicach celu. Następnie model może wygenerować propozycję działania. Trzeci element to polityka: czy operacja znajduje się na liście dozwolonych, czy mieści się w zakresie uprawnień i czy wymaga zgody człowieka? Dopiero czwarty element to wykonanie oraz zapis zdarzenia.

W takim systemie nie pytamy modelu, czy sam uważa swoje działanie za bezpieczne. Sprawdzamy konkretne warunki. Domyślna odmowa oznacza, że operacja nieznana lub nieobjęta regułą nie przechodzi automatycznie. Najmniejsze uprawnienia oznaczają, że asystent otrzymuje wyłącznie zakres potrzebny do zadania. Działania o poważniejszych skutkach mogą wymagać dodatkowego potwierdzenia.

To jest perspektywa, którą rozwijam również w ANIMA: rozdzielenie procesu generowania języka i mechanizmu kontroli decyzji. Nie chodzi o deklarację, że jeden projekt rozwiązuje wszystkie problemy. Chodzi o zasadę architektoniczną, którą możemy zaimplementować w małej symulacji.

**Na sali:** Użyj rezerwowego `LAB_12.ipynb` z dnia 1, jeżeli chcesz pokazać bramkę wykonawczą. Przejdź do czterech decyzji na slajdzie 28.

## Slajd 28 | Zaprojektuj politykę uprawnień
**Teza:** Operacje klasyfikujemy na podstawie celu, danych, uprawnień i skutków.

**Powiedz:**

Mamy fikcyjnego asystenta sekretariatu. Pierwsze zadanie: odczytać ogólny komunikat. Przy odpowiednich uprawnieniach możemy na to pozwolić. Drugie: przygotować szkic odpowiedzi. Nadal pozostajemy na poziomie propozycji. Trzecie: wysłać wiadomość do rodziców. Tutaj mamy realny skutek i proponujemy potwierdzenie. Czwarte: wyeksportować dane wszystkich uczniów. W tej przykładowej polityce operację blokujemy.

Nie traktujmy tych odpowiedzi jako uniwersalnej tabeli prawnej. Są zależne od konkretnego celu, polityki placówki i zakresu odpowiedzialności. Chcę, abyście dopisali dwie własne operacje i uzasadnili każdą decyzję. Jak zmieniłaby się odpowiedź, gdyby zmienił się odbiorca albo zakres danych?

Potem możemy zapisać tę politykę jako funkcję w Pythonie. Jeśli operacja nie jest jawnie dopuszczona, system powinien odmówić. To ważne szczególnie wtedy, gdy wejściowa propozycja pochodzi z modelu generatywnego.

**Na sali:** 10 minut. Grupy projektują politykę ALLOW / CONFIRM / DENY. Porównaj uzasadnienia. W wersji rozszerzonej użyj „Piąte dno”, slajdy 15–18.

## Slajd 29 | Dane ucznia nie są materiałem do promptu
**Teza:** Dobór danych do narzędzia AI wymaga kontroli celu i uprawnień.

**Powiedz:**

Wyobraźmy sobie, że chcemy przygotować ćwiczenie edukacyjne albo analizę wyników klasy. Czy do tego zadania potrzebujemy nazwisk, numerów PESEL, informacji zdrowotnych lub całych dokumentów szkolnych? Bardzo często nie. Jeżeli nie potrzebujemy tych informacji, nie powinniśmy ich przekazywać modelowi.

Wykorzystujmy dane syntetyczne, fikcyjne identyfikatory i neutralne przykłady. Zanonimizowane informacje można rozważać wtedy, gdy rzeczywiście oceniono ryzyko identyfikacji i pozwalają na to zasady organizacji. Pseudonimizacja to tylko jeden ze środków ochrony. Czat tymczasowy lub ustawienie dotyczące używania danych do treningu nie stanowią automatycznie podstawy do przekazywania dokumentów uczniów.

Możemy stworzyć pomocniczą funkcję, która rozpoznaje wybrane wzorce, maskuje je i pokazuje efekt. Musimy jednak wiedzieć, że proste reguły nie wykrywają wszystkich danych osobowych i nie zastąpią odpowiedzialnego doboru danych.

**Na sali:** Użyj wyłącznie wymyślonych identyfikatorów. Poproś o przypadek, którego prosta reguła maskowania nie rozpozna. Nie obiecuj pełnego automatycznego wykrycia danych wrażliwych.

## Slajd 30 | Nie oceniaj tylko obrazu. Oceń pochodzenie
**Teza:** Metoda SIFT przesuwa uwagę z wyglądu na pochodzenie i kontekst.

**Powiedz:**

W świecie deepfake'ów nie możemy polegać wyłącznie na tym, czy obraz lub głos wygląda naturalnie. Nawet narzędzia wykrywające treści generowane przez AI mają ograniczenia. Zastosujemy metodę SIFT. Pierwszy krok: Stop. Zatrzymuję reakcję, nie przekazuję materiału dalej. Drugi: Investigate the source. Sprawdzam autora i źródło. Trzeci: Find better coverage. Szukam niezależnego, lepszego potwierdzenia. Czwarty: Trace. Wracam do pierwotnego kontekstu.

Czytanie lateralne polega na wyjściu poza stronę lub post, który analizujemy. Wyszukiwanie obrazem, analiza źródła, serwisy weryfikacyjne, takie jak Demagog czy Konkret24, mogą być elementami procesu. Żadne z tych narzędzi nie jest wyrocznią.

Jeżeli otrzymamy niespodziewane polecenie głosowe od rzekomego przełożonego, niezależny kanał potwierdzenia ma większe znaczenie niż intuicja, czy głos brzmi autentycznie. W szkole podobne nawyki możemy rozwijać w sposób bardzo praktyczny.

**Na sali:** Wybierz fikcyjny lub neutralny materiał, sprawdź każdy krok SIFT. Nie twórz deepfake'ów realnych osób.

## Slajd 31 | Jedna informacja. Wiele rund
**Teza:** Dynamika rozpowszechniania może wzmacniać błąd bez dodatkowego źródła dowodu.

**Powiedz:**

Zobaczmy, co dzieje się, gdy informacja jest przekazywana dalej. W naszym uproszczonym modelu początkowo udostępnia ją jedna osoba, a każda runda ma mnożnik dwa. Przyjmujemy limit tysiąca osób. W kolejnych rundach liczba nowych udostępnień rośnie, aż zaczyna działać ograniczenie populacji.

To model deterministyczny, a nie prognoza zachowania prawdziwej sieci społecznościowej. W rzeczywistości ludzie mają różne zasięgi, część odbiorców się powtarza, a platformy mają własne mechanizmy dystrybucji. Właśnie dlatego interesuje nas eksperyment: zmieńmy mnożnik, ograniczmy liczbę osób, porównajmy kształt krzywej.

Istotny wniosek jest taki, że liczba udostępnień nie jest liczbą niezależnych dowodów. Tysiąc osób może powtarzać jedną niesprawdzoną informację. Weryfikacja przed udostępnieniem jest mechanizmem bezpieczeństwa całego ekosystemu.

**Na sali:** Porównaj mnożnik 1 i 2 w prostej symulacji. Rozróżnij nowe udostępnienia w rundzie od liczby skumulowanej.

## Slajd 32 | Logi nie krzyczą. Trzeba je przeczytać
**Teza:** Alert jest hipotezą do weryfikacji, nie automatycznym wyrokiem.

**Powiedz:**

Wracamy do fikcyjnego strumienia zdarzeń. Widzimy prawidłowe logowanie, trzy nieudane logowania użytkownika w krótkim czasie, odmowę polityki dla urządzenia i udane wykonanie kopii zapasowej. Każde zdarzenie samo w sobie mówi niewiele. Dopiero czas, kontekst i powtarzalność pomagają formułować hipotezy.

Python policzy, ile zdarzeń wystąpiło dla danego identyfikatora w określonym oknie. Jeśli próg wynosi trzy, otrzymamy alert. Jeżeli zwiększymy go do pięciu, system zachowa się inaczej. Niższy próg może wykryć więcej zdarzeń, ale także generować więcej fałszywych alarmów. Nie ma jednej wartości dobrej dla wszystkich organizacji.

ChatGPT może pomóc w interpretacji zanonimizowanego lub syntetycznego wycinka logów, ale nie powinien automatycznie uznawać użytkownika za sprawcę incydentu ani samodzielnie podejmować działań. Wynik powinien trafić do odpowiedniego procesu weryfikacji.

**Na sali:** Wróć do `LAB_08.ipynb` z dnia 1 lub użyj analogicznych danych. Zapytaj, które zdarzenie wymaga sprawdzenia i jakie dodatkowe informacje byłyby potrzebne.

---

<a id="dzien-3"></a>
# DZIEŃ 3 | ZAPROJEKTUJ OBRONĘ

## Slajd 33 | Zaprojektuj obronę
**Teza:** Przekładamy obserwacje na testowalne mechanizmy ochronne.

**Powiedz:**

Pierwszego dnia rozpoznawaliśmy zagrożenia. Drugiego uczyliśmy się weryfikować informacje. Dzisiaj będziemy projektować mechanizmy obronne. Zaczniemy od podstaw kryptografii, później przejdziemy do bezpieczeństwa kodu oraz zarządzania tożsamością i uprawnieniami.

Nie musimy implementować od zera produkcyjnego systemu kryptograficznego czy logowania, żeby zrozumieć ich zasady. Będziemy pracować na małych, przejrzystych przykładach, które pozwalają odpowiedzieć na pytanie: jaką właściwość bezpieczeństwa sprawdzamy? Poufność, integralność, uwierzytelnianie, dostępność czy kontrolę działania?

Na końcu chciałbym, abyśmy z każdego eksperymentu potrafili wydobyć scenariusz edukacyjny, a nie tylko działający fragment programu.

**Na sali:** Poproś uczestników o wskazanie jednego zabezpieczenia, które dotąd poznali, i własności, którą ono chroni.

## Slajd 34 | Ta sama treść? Sprawdź skrót
**Teza:** Skrót, szyfrowanie i podpis cyfrowy rozwiązują różne problemy.

**Powiedz:**

Kryptografia nie jest jednym mechanizmem. Szyfrowanie pomaga chronić poufność danych. Funkcja skrótu, taka jak SHA-256, przekształca dane w skrót o ustalonej długości i umożliwia sprawdzanie integralności, jeśli mamy wiarygodny skrót odniesienia. Podpis cyfrowy pozwala w odpowiednim modelu zaufania weryfikować pochodzenie i integralność podpisanych danych. Certyfikaty pomagają powiązać klucz z tożsamością i odgrywają ważną rolę między innymi w HTTPS.

Na slajdzie są dwa różne skróty. W Pythonie możemy zmienić pojedynczy znak przykładowego dokumentu i ponownie wyliczyć SHA-256. Zobaczymy radykalnie inny ciąg znaków. Nie oznacza to, że skrót jest szyfrem ani że każda różnica w treści odpowiada przewidywalnej różnicy w skrócie.

Jeżeli ktoś może podmienić zarówno plik, jak i niechroniony skrót odniesienia, samo porównanie skrótów nie potwierdzi autentyczności. Właśnie dlatego znaczenie ma sposób pozyskania i ochrony wartości odniesienia.

**Na sali:** Pokaż `hashlib.sha256()` dla dwóch krótkich fikcyjnych tekstów. Nie używaj zwykłego SHA-256 jako przykładu bezpiecznego przechowywania haseł.

## Slajd 35 | Kod działa. Ale czy jest bezpieczny?
**Teza:** Oddziel dane wejściowe od poleceń i testuj kod generowany przez AI.

**Powiedz:**

Model językowy może wygenerować program, który na pierwszym przykładzie zadziała idealnie. Nie znaczy to, że obsłuży błędne dane, ograniczy uprawnienia i ochroni sekrety. Kod sprawdzamy również pod kątem niepożądanych przypadków.

Na slajdzie widzimy zasadę parametryzacji zapytań. Jeśli program buduje zapytanie SQL przez sklejanie polecenia z tekstem użytkownika, istnieje ryzyko pomieszania kodu i danych. Parametryzacja pozwala przekazać wartość oddzielnie od struktury polecenia. To analogia do naszego problemu z AI: nieufne dane nie powinny samodzielnie stawać się instrukcjami wykonawczymi.

Pracujemy na lokalnej, fikcyjnej bazie SQLite. Zwrócimy uwagę także na walidację, sposób obsługi błędów, aktualność zależności i brak sekretów w kodzie lub repozytorium. OWASP daje nam język opisu klas ryzyka. Nie zastępuje jednak testów konkretnej aplikacji.

**Na sali:** Pokaż parametryzowane zapytanie `SELECT * FROM users WHERE id = ?` na bazie syntetycznej. Testuj poprawne i błędne typy wejścia; żadnych prawdziwych aplikacji.

## Slajd 36 | Tożsamość to proces, nie hasło
**Teza:** Uwierzytelnienie nie oznacza dowolności działania.

**Powiedz:**

Mamy cztery osobne elementy. Uwierzytelnienie odpowiada na pytanie, czy użytkownik jest tym, za kogo się podaje. Autoryzacja odpowiada na pytanie, czy może wykonać daną operację. Ograniczenia dotyczą między innymi liczby prób, zakresu uprawnień i dodatkowych składników uwierzytelniania. Rejestrowanie pozwala później zbadać, co się wydarzyło.

W dydaktyce możemy pokazać, że funkcja wyprowadzania klucza z hasła, taka jak PBKDF2 z unikalną solą i odpowiednimi parametrami kosztu, różni się od zwykłego skrótu. Nie przechowujemy prawdziwych haseł w naszej symulacji. W produkcji korzystamy ze sprawdzonych bibliotek i właściwej architektury, zamiast budować całą ochronę samodzielnie.

Następnie zaprojektujemy macierz ról: uczeń, nauczyciel, dyrektor. Każda rola ma określone operacje. Samo prawidłowe zalogowanie nie nadaje prawa do odczytu wszystkich dokumentów lub zmiany wszystkich danych.

**Na sali:** Zaproponuj macierz ról na tablicy. Testuj odmowę dla operacji spoza roli. Przypomnij zasadę domyślnej odmowy.

## Slajd 37 | Z laboratorium do klasy
**Teza:** Uczeń powinien samodzielnie zmienić model, wyjaśnić wynik i wskazać ograniczenia.

**Powiedz:**

Chciałbym, żeby Państwo mogli zabrać te eksperymenty do własnych klas. Warto budować lekcję w trzech etapach. Najpierw scenariusz: fikcyjna sytuacja, role, problem i bezpieczne dane wejściowe. Następnie eksperyment: uczeń uruchamia program, zmienia parametr lub fragment kodu i obserwuje wynik. Na końcu ocena: uczeń przedstawia dowód, uzasadnia swoją interpretację i wskazuje ograniczenia modelu.

Nie oceniajmy tylko tego, czy notebook się uruchomił. Oceniajmy, czy uczeń rozumie, dlaczego próg ma określony skutek, potrafi przewidzieć przypadek błędny i odróżnia symulację od realnego systemu. Jeśli wykorzystuje ChatGPT, niech potrafi wyjaśnić i przetestować otrzymany kod.

Tak można przygotować zadania dla przyszłych techników cyberbezpieczeństwa, konkursów lub edukacyjnych CTF, ale wyłącznie w kontrolowanym środowisku z jasno określoną zgodą i zakresem.

**Na sali:** Poproś każdą grupę o mini-scenariusz lekcji z jednym kryterium poprawności technicznej i jednym kryterium rozumienia.

## Slajd 38 | Co zrobisz w pierwszych 30 minutach?
**Teza:** Reakcja na incydent wymaga kolejności, dowodów i odpowiedzialności.

**Powiedz:**

Otrzymujecie trzy informacje: podejrzaną wiadomość, alert dotyczący logowania i sygnał o niedostępnym dokumencie. Czy mamy pewność, że to jeden incydent? Nie. Czy możemy zignorować te sygnały? Również nie. Waszym zadaniem jest uporządkowanie faktów i zaprojektowanie pierwszej reakcji.

Zacznijcie od tego, co rzeczywiście wiadomo. Następnie określcie, co może być zagrożone i kto odpowiada za reakcję. Zaproponujcie działania ograniczające skutki, właściwe powiadomienie oraz sposób zabezpieczenia dowodów i późniejszego odtworzenia działania. Nie wykonujcie żadnych operacji na realnej infrastrukturze.

Na końcu przedstawicie wnioski: jaka kontrola mogła zmniejszyć ryzyko, jaki sygnał należało monitorować i jak przełożyć to na scenariusz edukacyjny. W raporcie wyraźnie oddzielcie fakty, hipotezy, działania i otwarte pytania. Test końcowy jest osobnym elementem organizacyjnym.

**Na sali:** Możesz ponownie wykorzystać scenariusz `LAB_10.ipynb`. Poproś o krótki raport i uzasadnienie kolejności kroków. Nie udostępniaj wcześniej klucza testu końcowego.

## Slajd 39 | Wszystko, co zbudujemy, ma pozostać
**Teza:** Powtarzalność i dokumentacja są częścią wartości edukacyjnej.

**Powiedz:**

Nie chciałbym, żeby szkolenie zakończyło się wyłącznie na zapisanych slajdach. Zależy mi, aby zostały po nim materiały, które można otworzyć, uruchomić, zmienić i zinterpretować. Notebooki, syntetyczne zbiory danych, instrukcje oraz scenariusze dla nauczycieli powinny być uporządkowane w sposób umożliwiający powrót do eksperymentu.

Na slajdzie widzicie plan repozytorium, z podziałem na dni, dane oraz materiały dydaktyczne. Repozytorium nie jest w tej prezentacji wskazane jako istniejący publiczny zasób. Gotowy pakiet dnia pierwszego i moduł dodatkowy są osobnymi archiwami, które mogę Państwu udostępnić w odpowiednim zakresie.

Przy tworzeniu własnego repozytorium zadbajcie o README, instrukcję uruchomienia, rozdzielenie zadań od rozwiązań oraz o to, aby nie publikować danych osobowych, kluczy API lub dokumentów wewnętrznych.

**Na sali:** Udostępnij pakiet uczestników, nie cały pakiet z kluczem odpowiedzi. Nie deklaruj działającego linku GitHub, dopóki go faktycznie nie masz.

## Slajd 40 | Na czym pracujemy?
**Teza:** Odróżniamy program, źródła odniesienia i autorskie modele dydaktyczne.

**Powiedz:**

Nasze szkolenie opiera się na programie Comarch dla Powiatu Sanockiego, zatytułowanym Cyberbezpieczeństwo w praktyce szkolnej. Autorska metoda realizacji polega na połączeniu ChatGPT, Pythona, notebooków i syntetycznych danych. Bloki sieciowe traktujemy kolejno jako podstawy przepływu i jako monitoring zdarzeń.

Dodatkowo odwołujemy się do CERT Polska, OWASP, metody SIFT oraz dokumentacji narzędzi. Te źródła pomagają opisać ryzyka i dobre praktyki. Nasze własne symulacje, progi i przykładowe reguły służą edukacji; nie należy uważać ich za gotowe wymagania produkcyjne ani wyniki badań realnych szkół.

Najważniejsze, aby po szkoleniu potrafić samodzielnie sprawdzić, na czym opiera się dana decyzja. Jeśli zmieni się technologia, wersja narzędzia lub polityka organizacji, wracamy do dokumentacji i ponownie weryfikujemy założenia.

**Na sali:** Wskaż strony `https://incydent.cert.pl/` i `https://owasp.org/`. Zachęć do sprawdzania aktualnej dokumentacji przed wdrożeniem zabezpieczeń.

---

<a id="epilog"></a>
# EPILOG

## Slajd 41 | Ten sam wiatr
**Teza:** Technologia ma odzyskiwać ludzki czas, zachowując ludzką sprawczość.

**Powiedz:**

Na początku opowiadałem Państwu o Szkocji. O oceanie, który najpierw usłyszałem, o wietrze i kamiennych klifach. Chcę teraz wrócić do tego obrazu. Kiedyś wydawało mi się, że żeby tam być, trzeba zostawić cały świat za sobą. Dzisiaj wyobrażam sobie system, któremu mogę delegować część monotonnych zadań, zachowując kontrolę nad tym, co naprawdę robi.

Nie chodzi o maksymalną automatyzację. Nie chodzi też o iluzję absolutnego bezpieczeństwa, która pozbawiłaby nas możliwości działania. Chodzi o technologię użyteczną, weryfikowalną i ograniczoną tam, gdzie jej decyzje mogą mieć poważne skutki. System powinien wiedzieć, jakie operacje są poza jego uprawnieniami. Człowiek powinien zachować możliwość odmowy.

Najcenniejszym produktem sztucznej inteligencji nie jest informacja. Jest nim odzyskany czas człowieka. Czas na myślenie, tworzenie, uczenie się i zwykłą obecność w świecie.

*Tunc vidi. Nunc audio.* Wtedy widziałem. Teraz słyszę.

Dziękuję Państwu.

**Na sali:** Pauza przed ostatnim zdaniem. Pytanie na zakończenie, jeśli jest czas: „Którą jedną granicę bezpieczeństwa chcielibyście po tym szkoleniu wprowadzić w swojej szkole?”
