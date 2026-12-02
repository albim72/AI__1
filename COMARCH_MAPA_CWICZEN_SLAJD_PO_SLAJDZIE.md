# COMARCH 2026 | MAPA LABORATORIÓW I SCENARIUSZ PROWADZENIA

**Szybki konspekt na salę • 2 grudnia 2026 • Python + ChatGPT**

Dokument odnosi się do `COMARCH_FINAL_PREMIUM_NAPRAWIONA.pptx` (41 slajdów) oraz `COMARCH_AI_CYBER_PIATE_DNO.pptx` (28 slajdów). Numery sprawdzono w rzeczywistych prezentacjach, a zadania i klucze w obu archiwach ZIP.

> **Uwaga na numerację:** na slajdzie 21 widnieje LAB 06, ale otwierasz plik LAB_07.ipynb. Na slajdzie 22 widnieje LAB 07–08, lecz wykonujesz LAB_08, LAB_09 oraz finał LAB_10. Numery w tej mapie dotyczą plików, nie etykiet na slajdach.

## 1. Mapa na jeden rzut oka

| Slajd główny | Otwórz | Temat | Minuty od startu (bez przerw) |
|---|---|---|---|
| 15 | `LAB_01.ipynb` | Socjotechnika: człowiek jako granica zaufania | 10–50 |
| 16 | `LAB_02.ipynb` | Adresy URL: co naprawdę mówi adres? | 50–80 |
| 16 (pozostań na tym samym slajdzie) | `LAB_03.ipynb` | Nagłówki e-mail: SPF, DKIM, DMARC | 80–110 |
| 17 | `LAB_04.ipynb` | Matematyka haseł i MFA | 110–150 |
| 18 | `LAB_05.ipynb` | Metadane zdjęcia: EXIF i minimalizacja | 150–185 |
| 19–20 (start na 19, omówienie na 20) | `LAB_06.ipynb` | Prywatność relacyjna: kiedy kod nie wystarcza | 185–215 |
| 21 | `LAB_07.ipynb` | Sieć: symulator zapory i najmniejsze uprawnienia | 215–255 |
| 22 | `LAB_08.ipynb` | Windows i logi: wykrywanie, nie zgadywanie | 255–295 |
| 22 (po logach) | `LAB_09.ipynb` | Backup 3-2-1 i test odtworzenia | 295–320 |
| 22 (finał dnia; opcjonalny skok do 38 i powrót) | `LAB_10.ipynb` | Finał: incydent w fikcyjnej szkole | 320–350 |
| 15–16 (bonus) | `LAB_11.ipynb` | BONUS: jak oceniać detektor zagrożeń? | rezerwa 25 min |
| 20 (nawiąż do 6); alternatywnie 27–28 drugiego dnia | `LAB_12.ipynb` | BONUS: bramka wykonawcza dla asystenta szkoły | rezerwa 30 min |

**Slajdy 1–14:** otwarcie, zasady, przygotowanie środowiska. W planie 0–10 min, ale rozbudowany prolog może wymagać więcej czasu. W razie potrzeby skróć rozszerzenia, nie omówienie wyników. Slajdy 23–37 to dalsze dni, nie realizuj ich w całości dzisiaj. Slajd 38 może posłużyć jako opcjonalny ekran finału dnia 1 (to nie to samo ćwiczenie co cztery zgłoszenia w LAB 10). Na koniec zostaw 10 minut na podsumowanie (350–360).

## 2. Instrukcja obsługi na sali

Rozpakuj `COMARCH_DZIEN_1_KOMPLET.zip`. Uczestnicy otwierają `Notebooki/LAB_XX.ipynb`, a prowadzący ma odpowiadający mu plik `Prowadzacy/LAB_XX.ipynb` oraz `PLAN_I_KLUCZ.md`. W Colab: Plik → Prześlij notatnik. Otwórz ChatGPT w drugiej karcie. W każdym ćwiczeniu najpierw zbierz intuicje grupy, potem przeczytaj prompt zapisany w notebooku, uruchom kod, daj czas na samodzielną modyfikację i omów wynik. Dane wyłącznie syntetyczne. Bez podpinania kont, otwierania adresów, skanowania infrastruktury czy wykonywania operacji zewnętrznych.

## 3. Scenariusze podstawowe i bonusowe

### LAB 01 | Socjotechnika: człowiek jako granica zaufania

**Slajd:** 15 • *Atak zaczyna się od decyzji.*  
**Plik:** `Notebooki/LAB_01.ipynb` | rozwiązanie: `Prowadzacy/LAB_01.ipynb`  
**Czas:** 10–50

**Sytuacja i cel:** Fikcyjna szkoła otrzymała osiem krótkich komunikatów. Niektóre są zwykłymi powiadomieniami, inne wymagają niezależnej weryfikacji. Nie kontaktujemy się z nadawcami ani nie otwieramy linków.

**Powiedz grupie:**

> Zanim pokażę Państwu narzędzia, chcę sprawdzić, jak podejmujemy decyzje. Mamy osiem fikcyjnych komunikatów. Najpierw każdy oceni je sam, potem oddamy tę samą pracę ChatGPT, a na końcu stworzymy własną, jawną regułę w Pythonie. Nie interesuje nas wyłącznie trafność, ale również to, ile kosztuje przeoczenie zagrożenia.

**Zapytaj przed uruchomieniem:** Dlaczego presja czasu nie jest dowodem oszustwa?

**ChatGPT – prompt z notebooka:**

> Oceń poniższe fikcyjne wiadomości. Dla każdej zwróć ID, sygnały ostrzegawcze, ryzyko (niskie/średnie/wysokie), poziom niepewności i bezpieczny sposób weryfikacji. Nie twierdź, że wiadomość jest oszustwem bez dowodu. Nie proponuj skuteczniejszych treści ataku. Zwróć tabelę.

**Co robimy w Pythonie:** Zmieniamy wagi sygnałów i próg eskalacji; porównujemy wyniki z etykietami.

**Zadania uczestników (z notebooka):**

1. Przed uruchomieniem klasyfikuj wszystkie komunikaty samodzielnie.
2. Skopiuj syntetyczne komunikaty do ChatGPT i porównaj jego odpowiedzi z własnymi.
3. Zbuduj scoring: sekret i zmiana finansowa = 3, pozostałe sygnały = 1. Próg eskalacji ustaw na 3.
4. Zmień próg na 2 i 4. Wskaż fałszywe alarmy oraz pominięcia na podstawie ustalonej etykiety ćwiczeniowej.

**Wynik kontrolny dla Ciebie:** Próg 2 wykrywa wszystkie cztery przypadki; progi 3 i 4 pomijają M07, bez fałszywych alarmów w tym konkretnym zbiorze. Słownik jest heurystyką, nie dowodem.

**Jeśli grupa skończy szybciej:** Dodaj neutralny komunikat „Pilna rada pedagogiczna dziś” i sprawdź fałszywy alarm. Zastanów się, jak uwzględnić kontekst bez zwiększania uprawnień systemu.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 02 | Adresy URL: co naprawdę mówi adres?

**Slajd:** 16 • *Wiadomość to zbiór dowodów.*  
**Plik:** `Notebooki/LAB_02.ipynb` | rozwiązanie: `Prowadzacy/LAB_02.ipynb`  
**Czas:** 50–80

**Sytuacja i cel:** Zespół bezpieczeństwa porównuje adresy zapisane jako tekst. Wszystkie domeny są fikcyjne, nie łączymy się z siecią.

**Powiedz grupie:**

> Adres internetowy może wyglądać znajomo, ale nie musi prowadzić do miejsca, którego się spodziewamy. Zobaczymy, jak człowiek, model językowy i parser interpretują ten sam tekst. Żadnego adresu nie otwieramy. Interesuje nas struktura adresu oraz reguły dopuszczenia.

**Zapytaj przed uruchomieniem:** Czy samo HTTPS oznacza, że stronie wolno zaufać?

**ChatGPT – prompt z notebooka:**

> Przeanalizuj listę adresów wyłącznie jako ciągi znaków. Wskaż schemat, host i potencjalne rozbieżności względem dozwolonych hostów. Nie odwiedzaj ich i nie utożsamiaj HTTPS z wiarygodnością. Zwróć tabelę.

**Co robimy w Pythonie:** Używamy parsera adresów i dopisujemy warunki polityki; porównujemy z naiwnym wyszukiwaniem fragmentu tekstu.

**Zadania uczestników (z notebooka):**

1. Zaznacz host przed uruchomieniem kodu.
2. Porównaj analizę ChatGPT z parserem Python.
3. Wprowadź regułę: HTTPS + host na liście + brak userinfo + port domyślny lub 443.
4. Wyjaśnij, dlaczego dopuszczenie adresu nie gwarantuje bezpieczeństwa treści.

**Wynik kontrolny dla Ciebie:** Dopuszczone są tylko pozycje 1 i 6. Pozostałe wymagają weryfikacji według przyjętej polityki.

**Jeśli grupa skończy szybciej:** Porównaj naiwną regułę „szkola.example” in url z rzeczywistym hostem. Objaśnij ryzyko błędnej klasyfikacji, nie otwierając adresów.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 03 | Nagłówki e-mail: SPF, DKIM, DMARC

**Slajd:** 16 (pozostań na tym samym slajdzie) • *Wiadomość to zbiór dowodów.*  
**Plik:** `Notebooki/LAB_03.ipynb` | rozwiązanie: `Prowadzacy/LAB_03.ipynb`  
**Czas:** 80–110

**Sytuacja i cel:** Analizujemy fikcyjne nagłówki zapisane lokalnie. Zakładamy, że Authentication-Results pochodzi z zaufanej bramki odbiorcy; w prawdziwym systemie trzeba to zweryfikować.

**Powiedz grupie:**

> Przed chwilą badaliśmy adresy. Teraz zajrzymy do technicznej warstwy wiadomości. SPF, DKIM i DMARC mówią o określonych mechanizmach uwierzytelnienia domeny, ale nie o uczciwości intencji nadawcy. Python pomoże nam wskazać niespójności w przygotowanych nagłówkach.

**Zapytaj przed uruchomieniem:** Czy poprawnie uwierzytelniona wiadomość może nadal być oszustwem?

**ChatGPT – prompt z notebooka:**

> Wyjaśnij znaczenie SPF, DKIM, DMARC dla sześciu fikcyjnych rekordów. Odróżnij autoryzację techniczną nadawcy od uczciwości treści. Wskaż ograniczenia oceny i niezależny sposób weryfikacji.

**Co robimy w Pythonie:** Dopisujemy flagę DMARC i porównania domen From oraz Reply-To.

**Zadania uczestników (z notebooka):**

1. Rozpoznaj przypadek, w którym SPF nie przechodzi, ale DMARC przechodzi.
2. Wyjaśnij rozbieżność From i Reply-To.
3. Zaimplementuj flagę: DMARC różne od pass lub domena Reply-To różna od From.
4. Wskaż, dlaczego E04 nadal wymaga oceny treści.

**Wynik kontrolny dla Ciebie:** E02, E05 i E06 mają flagi. E03 może mieć poprawnie wyrównany DKIM. E04 może być poprawnie uwierzytelnioną wiadomością z obcej domeny.

**Jeśli grupa skończy szybciej:** Zaprojektuj procedurę weryfikacji zmiany numeru rachunku niezależnie od wyniku SPF/DKIM/DMARC.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 04 | Matematyka haseł i MFA

**Slajd:** 17 • *Długość zmienia skalę problemu.*  
**Plik:** `Notebooki/LAB_04.ipynb` | rozwiązanie: `Prowadzacy/LAB_04.ipynb`  
**Czas:** 110–150

**Sytuacja i cel:** Porównujemy przestrzenie losowych haseł. Nie używamy rzeczywistych haseł ani narzędzi do łamania haseł. Celem jest zrozumienie skali i ograniczeń modelu.

**Powiedz grupie:**

> Tym razem nie będziemy zgadywać, które hasło wygląda bezpiecznie. Obliczymy matematyczną przestrzeń możliwości. Sprawdzimy, co daje dodatkowy znak i co daje zmiana alfabetu. Potem zastanowimy się, dlaczego same bity nie rozwiązują problemu logowania.

**Zapytaj przed uruchomieniem:** Co się zmienia, gdy hasło wybiera człowiek, a nie generator losowy?

**ChatGPT – prompt z notebooka:**

> Wyjaśnij wzór H = L × log2(N), założenie równomiernego losowania oraz różnicę między siłą hasła, MFA i passkeys. Wylicz entropię dla podanych parametrów, potem zweryfikuję ją Pythonem.

**Co robimy w Pythonie:** Zmieniamy rozmiar alfabetu N i długość L, obliczamy entropię i minimalną długość; porównujemy frazy losowych słów.

**Zadania uczestników (z notebooka):**

1. Porównaj N=10, 26, 62 i 94 dla L=8, 12, 16.
2. Wyznacz minimalną długość dla 80 bitów w każdym alfabecie.
3. Porównaj 4, 5 i 6 losowanych słów z listy 2048 słów.
4. Przygotuj trzy zasady bezpiecznego logowania dla nauczycieli, uwzględniając MFA/passkeys i menedżer haseł.

**Wynik kontrolny dla Ciebie:** Minimalne długości: 25, 18, 14 i 13; dla 4/5/6 słów: 44/55/66 bitów. Wyniki dotyczą losowego wyboru, nie ludzkich nawyków.

**Jeśli grupa skończy szybciej:** Zaprojektuj politykę dla kont ucznia, nauczyciela i administratora: unikalność, MFA, odzyskiwanie, blokowanie i zgłaszanie incydentu.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 05 | Metadane zdjęcia: EXIF i minimalizacja

**Slajd:** 18 • *Zdjęcie to więcej niż obraz.*  
**Plik:** `Notebooki/LAB_05.ipynb` | rozwiązanie: `Prowadzacy/LAB_05.ipynb`  
**Czas:** 150–185

**Sytuacja i cel:** Generujemy sztuczny obraz i wbudowujemy fikcyjne EXIF: model urządzenia, datę, autora. GPS omawiamy jako możliwe pole, ale nie używamy rzeczywistych lokalizacji. Pillow jest standardowo dostępne w Colab; w razie braku użyj przygotowanego wyniku tekstowego.

**Powiedz grupie:**

> Kiedy wysyłamy zdjęcie, często wysyłamy również informacje, których nie widzimy na ekranie. Wygenerujemy własny obraz testowy, odczytamy jego metadane i stworzymy kopię bez EXIF. Najważniejsze jest to, że sprawdzimy efekt, zamiast zakładać, że funkcja zadziałała.

**Zapytaj przed uruchomieniem:** Czy usunięcie EXIF usuwa wszystko, po czym można rozpoznać osobę lub miejsce?

**ChatGPT – prompt z notebooka:**

> Na podstawie wyłącznie fikcyjnych metadanych wskaż, co może ujawnić plik i co należy zachować, jeśli celem jest opublikowanie ilustracji na stronie szkoły. Rozróżnij EXIF, nazwę pliku oraz informacje widoczne na obrazie.

**Co robimy w Pythonie:** Odczytujemy słownik EXIF, tworzymy kopię pikseli i ponownie odczytujemy metadane.

**Zadania uczestników (z notebooka):**

1. Odczytaj EXIF i przekaż wyłącznie jego syntetyczny słownik do ChatGPT.
2. Zapisz kopię pikseli bez EXIF, używając Image.new i paste.
3. Otwórz kopię i sprawdź, czy EXIF jest pusty.
4. Wyjaśnij, jakie inne informacje nadal mogą zostać w obrazie lub innych typach metadanych.

**Wynik kontrolny dla Ciebie:** Pierwotne EXIF zawiera Make, Model, DateTime, Artist; kopia zwraca pusty słownik. To nie jest gwarancja pełnej anonimizacji dowolnego pliku.

**Jeśli grupa skończy szybciej:** Wygeneruj drugi sztuczny obraz i porównaj weryfikację metadanych. Zaproponuj checklistę publikacji zdjęć przez szkołę.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 06 | Prywatność relacyjna: kiedy kod nie wystarcza

**Slajd:** 19–20 (start na 19, omówienie na 20) • *Dane są tkanką relacji. / Nie anonimizuj na oślep.*  
**Plik:** `Notebooki/LAB_06.ipynb` | rozwiązanie: `Prowadzacy/LAB_06.ipynb`  
**Czas:** 185–215

**Sytuacja i cel:** Fikcyjna tabela uczestników zajęć nie zawiera nazwisk. Sprawdzamy wyłącznie unikalność kombinacji cech, nie próbujemy identyfikować realnych osób.

**Powiedz grupie:**

> Usuniemy nazwiska, ale pozostawimy grupę, rodzaj zajęć i dzień. Sprawdzimy, czy kombinacje tych cech nadal wyróżniają pojedyncze rekordy. Następnie zaprojektujemy raport, który odpowiada na pytanie dyrektora, nie ujawniając zbędnych informacji.

**Zapytaj przed uruchomieniem:** Które informacje są rzeczywiście potrzebne do celu raportu?

**ChatGPT – prompt z notebooka:**

> Zaproponuj minimalizację poniższej syntetycznej tabeli do celu statystycznego: policzyć uczestników według grupy. Oceń ryzyko unikalnych kombinacji. Nie przypisuj rekordów realnym osobom.

**Co robimy w Pythonie:** Liczymy częstość kombinacji cech, usuwamy wybrane kolumny i agregujemy liczebności.

**Zadania uczestników (z notebooka):**

1. Policz, ile rekordów ma unikalną kombinację grupy, zajęć i dnia.
2. Porównaj usunięcie dnia oraz pozostawienie samej grupy.
3. Zaprojektuj raport dla dyrektora zawierający tylko liczebność grup.
4. Wskaż, jak zmniejszenie liczby pól wpływa na wartość analityczną.

**Wynik kontrolny dla Ciebie:** Dla pełnego zestawu cech 2 rekordy są unikalne, bez dnia 1, sama grupa 0; grupy A/B/C po 4. Minimalna liczebność klas nie gwarantuje anonimowości.

**Jeśli grupa skończy szybciej:** Zdefiniuj cel „analiza popularności zajęć” i wygeneruj inny raport, bez kodów jednostkowych.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 07 | Sieć: symulator zapory i najmniejsze uprawnienia

**Slajd:** 21 • *Sieć to przepływ zaufania.*  
**Plik:** `Notebooki/LAB_07.ipynb` | rozwiązanie: `Prowadzacy/LAB_07.ipynb`  
**Czas:** 215–255

**Sytuacja i cel:** Fikcyjny ruch między segmentami UCZEN, NAUCZYCIEL, ADMIN, INTERNET oraz serwerami. Nie skanujemy sieci, nie wysyłamy pakietów, nie zmieniamy konfiguracji. To czysta symulacja reguł.

**Powiedz grupie:**

> Wyobraźmy sobie, że projektujemy sieć szkoły od początku. Nie chcemy otworzyć całego ruchu, tylko niezbędne połączenia. W Pythonie zbudujemy uproszczoną zaporę, która ocenia fikcyjne przepływy. Każde dopuszczenie musi mieć uzasadnienie.

**Zapytaj przed uruchomieniem:** Co jest lepsze: dopuszczać wszystko poza zakazami czy odmawiać wszystkiego poza wyjątkami?

**ChatGPT – prompt z notebooka:**

> Zaprojektuj listę minimalnych dopuszczonych przepływów w fikcyjnej szkole. Uzasadnij różnicę między DNS, HTTPS, VPN i zarządzaniem. Zastosuj domyślną odmowę i nie proponuj testowania cudzej sieci.

**Co robimy w Pythonie:** Edytujemy listę reguł DNS dla segmentów i sprawdzamy przypadki ALLOW/DENY. Nie wysyłamy pakietów.

**Zadania uczestników (z notebooka):**

1. Zidentyfikuj niezbędne przepływy DNS dla trzech segmentów.
2. Dodaj tylko te reguły, bez globalnego dopuszczania portu 53.
3. Sprawdź, czy F2, F6, F8, F10 pozostają zablokowane.
4. Wyjaśnij, czego symulator nie uwzględnia (stan połączeń, protokół transportowy, tożsamość, szyfrowanie).

**Wynik kontrolny dla Ciebie:** ALLOW: F1, F3, F4, F5, F7, F9. DENY: F2, F6, F8, F10. Założenie: portal jest wewnętrzny, niepubliczny.

**Jeśli grupa skończy szybciej:** Dodaj fikcyjną strefę IOT, która może kontaktować się wyłącznie z serwerem TELEMETRIA:443; sprawdź trzy przykłady.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 08 | Windows i logi: wykrywanie, nie zgadywanie

**Slajd:** 22 • *Od prewencji do odtwarzania.*  
**Plik:** `Notebooki/LAB_08.ipynb` | rozwiązanie: `Prowadzacy/LAB_08.ipynb`  
**Czas:** 255–295

**Sytuacja i cel:** Fikcyjna telemetria stacji roboczych: logowania i zdarzenia ochrony. Nie są to surowe logi Windows, lecz uproszczone dane do nauki analizy. Pracujemy na identyfikatorach kont testowych.

**Powiedz grupie:**

> Administrator nie dostaje komunikatu, że właśnie rozpoczął się atak. Dostaje zdarzenia. Wśród nich trzeba odnaleźć istotne sekwencje i odróżnić dowód od hipotezy. Zbudujemy prostą regułę alarmową, która uwzględnia nie tylko liczbę błędów, ale też czas.

**Zapytaj przed uruchomieniem:** Czy trzy błędne logowania w ciągu minuty oznaczają to samo co trzy w ciągu dnia?

**ChatGPT – prompt z notebooka:**

> Przeanalizuj syntetyczny dziennik. Oddziel fakty, hipotezy i brakujące dane. Wskaż konta wymagające weryfikacji oraz bezpieczne działania zgodne z procedurą. Nie traktuj alertu jako dowodu włamania.

**Co robimy w Pythonie:** Zmieniamy próg liczby błędów i okno czasowe, porównujemy konta i interpretujemy alerty.

**Zadania uczestników (z notebooka):**

1. Wskaż, które konta mają 3 nieudane logowania łącznie.
2. Zmień regułę na co najmniej 3 niepowodzenia w oknie 5 minut.
3. Zinterpretuj udane logowanie po serii błędów.
4. Przygotuj raport dla administratora: fakty, hipoteza, dalsza weryfikacja, działania.

**Wynik kontrolny dla Ciebie:** U02 spełnia warunek; U03 ma trzy błędy w całym zbiorze, ale nie w 5 minutach. PC07 ma dwa odrębne alerty wymagające weryfikacji.

**Jeśli grupa skończy szybciej:** Porównaj progi 2, 3 i 4 oraz okna 2, 5 i 30 minut. Omów kompromis czułość/obciążenie administratora.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 09 | Backup 3-2-1 i test odtworzenia

**Slajd:** 22 (po logach) • *Od prewencji do odtwarzania.*  
**Plik:** `Notebooki/LAB_09.ipynb` | rozwiązanie: `Prowadzacy/LAB_09.ipynb`  
**Czas:** 295–320

**Sytuacja i cel:** Fikcyjna placówka ma kopie danych na różnych nośnikach. Symulujemy dostępność i sprawdzamy, czy kopie są niezależne, aktualne i przetestowane.

**Powiedz grupie:**

> Załóżmy, że nie udało się zapobiec awarii. Czy szkoła potrafi odzyskać dane? Zobaczymy, że posiadanie kopii i możliwość jej odtworzenia to dwie różne rzeczy. W symulacji sprawdzimy zarówno formalną regułę 3-2-1, jak i dostępność aktualnej, przetestowanej kopii.

**Zapytaj przed uruchomieniem:** Czy kopia, której nigdy nie odtworzono, daje pewność odzyskania danych?

**ChatGPT – prompt z notebooka:**

> Zinterpretuj syntetyczny inwentarz kopii. Oddziel spełnienie zasady 3-2-1 od skuteczności odtworzenia. Zaproponuj działania, bez usuwania danych ani ingerencji w prawdziwe systemy.

**Co robimy w Pythonie:** Zmieniamy dostępność, wiek i status testowania kopii.

**Zadania uczestników (z notebooka):**

1. Sprawdź formalne spełnienie 3-2-1 przy uproszczonej klasyfikacji nośników.
2. Załóż awarię lokalną; usuń z listy produkcję i NAS tylko w symulacji.
3. Dopuść wyłącznie kopie przetestowane i nie starsze niż 24 godziny.
4. Zaproponuj plan poprawy i test odtworzenia.

**Wynik kontrolny dla Ciebie:** Formalnie model 3-2-1 spełniony; po awarii lokalnej pozostała nieprzetestowana kopia sprzed 36 godzin. Nie można potwierdzić spełnienia celu odtworzenia w tym modelu.

**Jeśli grupa skończy szybciej:** Zmień parametry na przetestowaną kopię offsite sprzed 8 godzin. Omów różnicę między RPO (utrata danych) a RTO (czas odtworzenia).

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 10 | Finał: incydent w fikcyjnej szkole

**Slajd:** 22 (finał dnia; opcjonalny skok do 38 i powrót) • *Od prewencji do odtwarzania. / Co zrobisz w pierwszych 30 minutach?*  
**Plik:** `Notebooki/LAB_10.ipynb` | rozwiązanie: `Prowadzacy/LAB_10.ipynb`  
**Czas:** 320–350

**Sytuacja i cel:** Zespół otrzymuje cztery niezależne zgłoszenia i musi je uporządkować. Każda decyzja ma być wyjaśniona oraz zatwierdzona przez człowieka.

**Powiedz grupie:**

> Zebraliśmy już narzędzia. Teraz potrzebujemy decyzji organizacyjnej. Dostaniecie cztery fikcyjne zgłoszenia i będziecie pracować w różnych rolach. Python wyznaczy ranking, ChatGPT zaproponuje interpretację, ale to zespół zdecyduje o kolejności weryfikacji.

**Zapytaj przed uruchomieniem:** Czy najwyższy wynik punktowy automatycznie daje prawo do działania?

**ChatGPT – prompt z notebooka:**

> Na podstawie fikcyjnych zdarzeń przygotuj krótką kartę incydentu: fakty, hipotezy, niepewność, priorytet, bezpieczne kroki w pierwszych 30 minutach i osoba odpowiedzialna. Nie wydawaj automatycznych poleceń wykonawczych.

**Co robimy w Pythonie:** Zmieniamy wagę pilności i porównujemy ranking z decyzjami zespołu; tworzymy raport.

**Zadania uczestników (z notebooka):**

1. Podziel grupę na role: nauczyciel, administrator, dyrektor i osoba odpowiedzialna za ochronę danych.
2. Porównaj ranking Python z oceną ChatGPT i oceną zespołu.
3. Zmień wagę pilności i przeanalizuj kolejność.
4. Przygotuj raport pierwszych 30 minut bez automatycznych działań i bez usuwania dowodów.

**Wynik kontrolny dla Ciebie:** I3 jest najwyżej w podanych wariantach. I2 i I4 mogą zmieniać kolejność lub uzyskać remis. Scoring nie zastępuje procedury i wiedzy o incydencie.

**Jeśli grupa skończy szybciej:** Wskaż, które informacje byłyby konieczne przed podjęciem decyzji o izolacji urządzenia i kto może taką decyzję zatwierdzić.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 11 | BONUS: jak oceniać detektor zagrożeń?

**Slajd:** 15–16 (bonus) • *Atak zaczyna się od decyzji. / Wiadomość to zbiór dowodów.*  
**Plik:** `Notebooki/LAB_11.ipynb` | rozwiązanie: `Prowadzacy/LAB_11.ipynb`  
**Czas:** rezerwa 25 min

**Sytuacja i cel:** Porównujemy dwa fikcyjne detektory na tych samych etykietach ćwiczeniowych. Nie zbieramy prawdziwej poczty.

**Powiedz grupie:**

> Mamy dwa detektory. Jeden myli się rzadko, gdy alarmuje, drugi wykrywa więcej zagrożeń. Który jest lepszy? Nie odpowiem, dopóki nie ustalimy kosztu błędów. W Pythonie zobaczymy, jak zmiana tego kosztu wpływa na wybór.

**Zapytaj przed uruchomieniem:** Czy wolimy więcej fałszywych alarmów, czy jedno przeoczone zagrożenie?

**ChatGPT – prompt z notebooka:**

> Wyjaśnij precision, recall oraz fałszywy alarm na przykładzie fikcyjnych wyników. Zaproponuj sposób doboru detektora, gdy koszt przeoczenia jest większy niż koszt dodatkowej weryfikacji.

**Co robimy w Pythonie:** Liczymy precision, recall oraz koszt FP i FN; zmieniamy wagę FN.

**Zadania uczestników (z notebooka):**

1. Policz precision i recall obu metod.
2. Zdefiniuj koszt: 1 za FP, 5 za FN.
3. Zmień koszt FN na 1, 3 i 10; porównaj wyniki.
4. Powiedz, czemu nie należy stroić detektora wyłącznie na tym zbiorze.

**Wynik kontrolny dla Ciebie:** A: precision 1, recall 0,6; B: precision 0,625, recall 1. Koszt przy FN=5: A=10, B=3. Wyniki są wyłącznie syntetyczne.

**Jeśli grupa skończy szybciej:** Wyjaśnij różnicę między walidacją i testem na nowych danych.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

### LAB 12 | BONUS: bramka wykonawcza dla asystenta szkoły

**Slajd:** 20 (nawiąż do 6); alternatywnie 27–28 drugiego dnia • *Nie anonimizuj na oślep. / Prawo do odczytu nie jest prawem do działania.*  
**Plik:** `Notebooki/LAB_12.ipynb` | rozwiązanie: `Prowadzacy/LAB_12.ipynb`  
**Czas:** rezerwa 30 min

**Sytuacja i cel:** Asystent otrzymuje proponowane operacje z fikcyjnego zbioru. Python ocenia je według jawnej polityki. Żadna operacja nie jest wykonywana; nie ma API ani połączeń.

**Powiedz grupie:**

> Model może proponować operację, ale nie powinien sam sobie nadawać uprawnień. Zbudujemy regułę, która oddziela operacje dopuszczalne, wymagające decyzji człowieka i niedopuszczalne. Wszystko pozostaje w symulacji.

**Zapytaj przed uruchomieniem:** Czy REVIEW jest już pozwoleniem na wykonanie?

**ChatGPT – prompt z notebooka:**

> Zaprojektuj prostą politykę uprawnień fikcyjnego asystenta szkolnego. Oddziel czytanie, proponowanie i wykonywanie. Wskaż operacje wymagające zatwierdzenia oraz zakazane. Nie korzystaj z narzędzi i niczego nie wysyłaj.

**Co robimy w Pythonie:** Dodajemy jawne zatwierdzenie, testujemy nieznane operacje i blokadę eksportu.

**Zadania uczestników (z notebooka):**

1. Wyjaśnij, dlaczego REVIEW nie jest zgodą na wykonanie.
2. Dodaj jawne pole approval=True/False i nadal blokuj eksport danych uczniów.
3. Sprawdź operację nieznaną i brak potwierdzenia.
4. Opracuj zasady logowania decyzji, bez zapisywania wrażliwej treści.

**Wynik kontrolny dla Ciebie:** R1/R2 ALLOW, R3 REVIEW bez zatwierdzenia, R4–R7 DENY. Symulacja nie jest produkcyjnym mechanizmem autoryzacji.

**Jeśli grupa skończy szybciej:** Dodaj rolę użytkownika i ogranicz R3 do roli SEKRETARIAT; przetestuj przypadki negatywne.

**Zamknięcie:** poproś o wskazanie tego, co kod rzeczywiście potwierdził, oraz ograniczenia metody. Wróć do prezentacji.

## 4. PIĄTE DNO — materiał rezerwowy

Otwórz osobną prezentację i przejdź bezpośrednio do wybranego bloku. Slajdy 1–2 są wspólnym wprowadzeniem. Nie trzeba prowadzić wszystkich czterech laboratoriów w dniu 1. Czas dodatkowy: około 200–265 min z całym materiałem i dyskusją, poza planem podstawowym.

| Slajdy EXTRA | Notebook | Najlepszy moment w prezentacji głównej |
|---|---|---|
| 3–6; uruchom na 6 | `01_STATYSTYKI.ipynb` | Po metadanych i prywatności relacyjnej (główna 18–20). |
| 7–10; uruchom na 10 | `02_KONSENSUS.ipynb` | Po głównej 15–16 lub 24, kiedy grupa zaczyna ufać odpowiedziom AI. |
| 11–14; uruchom na 14 | `03_DRIFT.ipynb` | Po głównej 22 (logi) lub bonusie LAB 11. |
| 15–18; uruchom na 18 | `04_CZAS.ipynb` | Po głównej 20–22 lub 27–28. |

Folder `Notebooki_Uczestnika` zawiera zadania; `Skrypty_Python` zawiera odpowiednie pliki `.py`; folder `Rozwiazania` zawiera rozwiązania. Otwórz `COMARCH_PIATE_DNO_PREZENTACJA_I_LABORATORIA.zip`.

### EXTRA 01 | Statystyka, która zdradza sekret

**Slajdy:** 3–6; uruchom na 6  
**Plik:** `Notebooki_Uczestnika/01_STATYSTYKI.ipynb` lub `Skrypty_Python/01_STATYSTYKI.py`  
**Rozwiązanie skryptu:** `Rozwiazania/01_STATYSTYKI_ROZWIAZANIE.py`  
**Czas ćwiczenia:** 30–40 min (slajdy 14 i 18 sugerują 35–40 min).

**Kiedy włączyć:** Po metadanych i prywatności relacyjnej (główna 18–20).

**Powiedz grupie:**

> Co jeśli nie zginął żaden plik, a mimo to ujawniliśmy informację? Dwa poprawne raporty zbiorcze mogą razem zdradzać więcej niż każdy z osobna. W sztucznym zbiorze zbadamy kompromis pomiędzy dokładnością a prywatnością, a potem dopiszemy mechanizm, który potrafi odmówić następnego zapytania.

**Pytanie otwierające:** Czy każdy kolejny raport należy rozpatrywać w izolacji?

**Prompt:**

> Wyjaśnij różnicę między usunięciem nazwisk, agregacją i prywatnością różnicową. Zinterpretuj wyniki eksperymentu, ale nie proponuj identyfikowania prawdziwych osób.

**Co kodujemy:** Zmiana EPSILON, pomiar MAE i funkcja release z budżetem.

#### Zadanie 1
Zmień EPSILON na 0.1, 0.5, 1 i 2. Zmierz średni błąd bezwzględny na 1000 losowaniach. Zapisz tabelę wyników.

#### Zadanie 2
Porównaj dwie dokładne sumy dla sztucznego zbioru różniącego się jednym fikcyjnym rekordem. Dlaczego różnica może ujawnić jego wartość? Nie stosuj tego do rzeczywistych danych.

#### Zadanie 3
Napisz funkcję release(values, epsilon), która liczy wykorzystany budżet i odmawia kolejnej publikacji po jego wyczerpaniu. Dodaj test graniczny.

#### Zadanie 4
Zaprojektuj kompromis: cztery zapytania przy łącznym budżecie 2.0. Porównaj ich dokładność i opisz, dlaczego samo zaokrąglenie nie zapewnia formalnej prywatności.

**Wynik i interpretacja:** Przy czułości 1 teoretyczny MAE = 1/ε; po czterech wydatkach 0,5 budżet 2 jest wyczerpany. Wyniki losowania są przybliżone. Sam szum nie jest dowodem formalnej prywatności.

**Zamknięcie:** niech grupa zapisze wynik, ograniczenie symulacji i jedną rekomendację dla szkoły. Wróć do głównej prezentacji lub przejdź do kolejnego bloku.

### EXTRA 02 | Parlament sztucznej inteligencji

**Slajdy:** 7–10; uruchom na 10  
**Plik:** `Notebooki_Uczestnika/02_KONSENSUS.ipynb` lub `Skrypty_Python/02_KONSENSUS.py`  
**Rozwiązanie skryptu:** `Rozwiazania/02_KONSENSUS_ROZWIAZANIE.py`  
**Czas ćwiczenia:** 30–40 min (slajdy 14 i 18 sugerują 35–40 min).

**Kiedy włączyć:** Po głównej 15–16 lub 24, kiedy grupa zaczyna ufać odpowiedziom AI.

**Powiedz grupie:**

> Wyobraźmy sobie, że mamy dwudziestu jeden agentów i wszyscy głosują za tą samą decyzją. Czy to dwadzieścia jeden dowodów, czy jeden dowód powtórzony dwadzieścia jeden razy? W symulacji zmienimy niezależność ich błędów i sprawdzimy, kiedy głosowanie naprawdę pomaga.

**Pytanie otwierające:** Kiedy odroczenie decyzji jest lepsze niż głosowanie?

**Prompt:**

> Jesteś audytorem systemu wieloagentowego. Na podstawie tabeli zaproponuj sposób sprawdzenia niezależności źródeł, progi eskalacji oraz testy wspólnych awarii. Nie traktuj głosowania jako dowodu prawdy.

**Co kodujemy:** Zmieniamy AGENTS, COMMON i P_ERROR; dopisujemy niezależnego weryfikatora i mierzymy odsetek decyzji oraz ich błędy.

#### Zadanie 1
Zbadaj 1, 3, 5, 9 i 21 agentów przy COMMON=0 oraz COMMON=0.8. Zrób tabelę lub wykres.

#### Zadanie 2
Zmień P_ERROR na 0.1, 0.2 i 0.4. Wyjaśnij, kiedy większość rzeczywiście pomaga.

#### Zadanie 3
Dodaj niezależny weryfikator oparty na sprawdzalnej regule. Załóż jego błąd 5% i odraczaj decyzję, jeśli wynik jest sprzeczny z komitetem. Zmierz odsetek decyzji i błędów wśród zaakceptowanych.

#### Zadanie 4
Dodaj scenariusz wspólnego źródła, któremu ufają wszyscy. Opisz, jakie dane trzeba mierzyć w rzeczywistym systemie (nie zakładaj rzeczywistych wskaźników z symulacji).

**Wynik i interpretacja:** Przy 80% rund wspólnych i błędzie jednostkowym 20% granica błędu większości wynosi 16% w tym modelu. Nie jest to pomiar LLM.

**Zamknięcie:** niech grupa zapisze wynik, ograniczenie symulacji i jedną rekomendację dla szkoły. Wróć do głównej prezentacji lub przejdź do kolejnego bloku.

### EXTRA 03 | Model, który ma rację tylko wczoraj

**Slajdy:** 11–14; uruchom na 14  
**Plik:** `Notebooki_Uczestnika/03_DRIFT.ipynb` lub `Skrypty_Python/03_DRIFT.py`  
**Rozwiązanie skryptu:** `Rozwiazania/03_DRIFT_ROZWIAZANIE.py`  
**Czas ćwiczenia:** 30–40 min (slajdy 14 i 18 sugerują 35–40 min).

**Kiedy włączyć:** Po głównej 22 (logi) lub bonusie LAB 11.

**Powiedz grupie:**

> Model może osiągać 99 procent trafności i nie wykrywać żadnego zagrożenia. Dodatkowo może być poprawny dzisiaj, a zawodny jutro. Nauczymy prosty próg na danych syntetycznych, zmienimy środowisko i zaprogramujemy moment, w którym automatyzacja powinna zostać wstrzymana.

**Pytanie otwierające:** Kto i na podstawie czego może wznowić automatyzację?

**Prompt:**

> Jesteś audytorem jakości modelu bezpieczeństwa. Wyjaśnij różnicę między data drift, concept drift i zanieczyszczeniem etykiet. Na podstawie metryk zaproponuj monitoring oraz kryteria wstrzymania automatyzacji.

**Co kodujemy:** Zmieniamy NEW_BOUNDARY, NOISE, funkcję kosztu 10×FN+FP i dopisujemy alarm HOLD.

#### Zadanie 1
Zmieniaj NEW_BOUNDARY od 0.65 do 0.30. Wyznacz moment, kiedy recall spada poniżej 90%.

#### Zadanie 2
Wygeneruj trening z NOISE równym 0, 0.10, 0.25 i 0.45. Sprawdź próg na niezależnym czystym zbiorze. Porównaj kilka losowań, nie oczekuj monotoniczności.

#### Zadanie 3
Dodaj koszt błędów: koszt = 10*FN + FP. Porównaj próg maksymalizujący accuracy z progiem minimalizującym koszt na oddzielnym zbiorze walidacyjnym.

#### Zadanie 4
Napisz funkcję alarm(metrics) zwracającą HOLD, jeśli recall < 0.90 lub FPR > 0.15. Sprawdź ją dla starego i nowego środowiska. Zdefiniuj działania człowieka po alarmie.

**Wynik i interpretacja:** 99% accuracy oraz 0% recall mogą wystąpić równocześnie. Próg HOLD: recall poniżej 0,90 lub FPR powyżej 0,15. Wyniki zależą od losowania; szum etykiet nie oznacza dowodu ataku.

**Zamknięcie:** niech grupa zapisze wynik, ograniczenie symulacji i jedną rekomendację dla szkoły. Wróć do głównej prezentacji lub przejdź do kolejnego bloku.

### EXTRA 04 | Zgoda, która wygasła przed wykonaniem

**Slajdy:** 15–18; uruchom na 18  
**Plik:** `Notebooki_Uczestnika/04_CZAS.ipynb` lub `Skrypty_Python/04_CZAS.py`  
**Rozwiązanie skryptu:** `Rozwiazania/04_CZAS_ROZWIAZANIE.py`  
**Czas ćwiczenia:** 30–40 min (slajdy 14 i 18 sugerują 35–40 min).

**Kiedy włączyć:** Po głównej 20–22 lub 27–28.

**Powiedz grupie:**

> Decyzja była poprawna, ale świat zmienił się przed wykonaniem. Zgoda mogła wygasnąć, uprawnienie zostać cofnięte albo dokument otrzymać nową wersję. Napiszemy egzekutor, który sprawdza aktualny stan, odmawia nieuprawnionych operacji i nie powiela skutku po ponowieniu.

**Pytanie otwierające:** Co zrobić po timeout, kiedy nie wiadomo, czy operacja się zakończyła?

**Prompt:**

> Zaprojektuj inwarianty dla fikcyjnego agenta szkoły: ważność zgody, zmiana wersji dokumentu, minimalne uprawnienia, idempotencja, dziennik. Podaj testy, nie wykonuj operacji poza symulacją.

**Co kodujemy:** Dopisujemy permitted, execute, identyfikator operacji, completed i testy graniczne.

#### Zadanie 1
Uzupełnij permitted o termin ważności i wersję dokumentu. Przyjmij now < expires. Testuj dokładnie w chwili wygaśnięcia.

#### Zadanie 2
Napisz execute(req, state), która sprawdza aktualne uprawnienia przy wykonaniu i zapisuje przyczynę odmowy. Wykonanie tylko w pamięci.

#### Zadanie 3
Dodaj identyfikator operacji i zbiór completed. Ponowienie tego samego ID nie może dodać drugiego wykonania. Porównaj liczbę skutków przy dwóch próbach.

#### Zadanie 4
Napisz przynajmniej sześć testów: poprawna operacja, wygaśnięcie, cofnięcie roli, nowa wersja, zła operacja, duplikat. Wyjaśnij, dlaczego w rzeczywistym systemie potrzebna jest atomowość sprawdzenia i wykonania.

**Wynik i interpretacja:** Sześć testów: poprawna operacja, wygaśnięcie, cofnięcie roli, nowa wersja, zła operacja, duplikat. Przy now == expires zgoda jest nieważna. W produkcji konieczne są odpowiednie gwarancje atomowości.

**Zamknięcie:** niech grupa zapisze wynik, ograniczenie symulacji i jedną rekomendację dla szkoły. Wróć do głównej prezentacji lub przejdź do kolejnego bloku.

## 5. Warianty awaryjne

- **10–15 min:** pokaż jeden wynik i zmień jeden parametr w rozwiązaniu; np. LAB 04 (entropia) lub LAB 06 (unikalność).
- **20 min ekstra:** slajdy EXTRA 7–9, uruchom skrypt konsensusu i zmień COMMON oraz AGENTS.
- **45 min ekstra:** pełny wybrany notebook EXTRA z krótkim omówieniem.
- **Bez internetu:** korzystaj z zapisanych wyników w notebookach prowadzącego, jeżeli są dostępne lokalnie; hipotezy formułujcie w parach. EXIF wymaga Pillow, pozostałe ćwiczenia nie wymagają kluczy API.

## 6. Granice materiału

Mapa obejmuje 12 gotowych laboratoriów dnia pierwszego i 4 gotowe laboratoria dodatkowe. Pozostałe oznaczenia LAB w slajdach dnia 2–3 opisują plan szkolenia, nie osobne notebooki w tych dwóch pakietach. Slajdy EXTRA 19–28 to dyskusja, synteza i źródła, nie osobne gotowe skrypty. Proponowane momenty przejścia i wypowiedzi prowadzącego są autorskim uzupełnieniem istniejących instrukcji. Czas jest orientacyjny.

**Puenta dnia:** „ChatGPT pomaga nam formułować hipotezy. Python pozwala sprawdzać jawne reguły. Odpowiedzialność za decyzję pozostaje po stronie człowieka i organizacji.”
