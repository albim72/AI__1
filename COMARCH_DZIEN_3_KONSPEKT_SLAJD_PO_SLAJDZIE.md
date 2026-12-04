# CYBER SCHOOL 2026 — dzień 3
## Konspekt prowadzącego, slajd po slajdzie

**Marcin Albiniak · COMARCH · 4 grudnia 2026**  
Motyw: **Old Man of Hoy, stara kamienna chata, klify i sztorm**. Grafiki są ilustracją opowieści, nie dokumentacją rzeczywistej placówki.

Prezentacja: https://chatgpt.com/space/page_eb00e5aab7848191b4de9e395c1d1679

### Status i sposób użycia

- NORA została zrealizowana — nie powtarzamy jej.
- Cyber War Room był wskazany jako zadanie do zrobienia i pozostaje głównym finałem tego planu. Jeśli przeprowadziłeś już jego część, wykorzystaj pozostałe karty lub samo omówienie.
- Pozostałe wcześniejsze Special Ops są rezerwą, ponieważ ich pełnej realizacji nie potwierdzono. Najnowsza rozmowa pokazuje też rozpoczęcie Trybunału; nie traktuj go automatycznie jako nowego zadania.
- **360 minut pracy netto**, przerwy osobno. Slajdy 50–55 są aneksem i źródłami; ćwiczenia z aneksu zastępują wybrane fragmenty, nie wydłużają obowiązkowo dnia.
- Minuty poniżej są liczone od początku zajęć, bez przerw. Godziny 09:00–09:50 w War Room należą do fikcyjnej historii, nie do zegara szkolenia.
- Fragment „Powiedz” jest gotowym otwarciem. Dalej prowadź według kroków; wskazówki i klucz służą prowadzącemu, nie do rozdania przed wykonaniem zadań.

### Przygotowanie sali — przed zajęciami

1. Otwórz prezentację i sprawdź tryb pełnoekranowy oraz czytelność kodu.
2. Rozdaj plik ćwiczeń. Rozwiązania i karty przyszłych rund zachowaj u siebie.
3. Przygotuj Python 3 z biblioteką standardową albo wariant bez uruchamiania kodu. ChatGPT jest opcjonalny; bez narzędzia wykonywania kodu służy do analizy, a nie potwierdzania wyniku obliczeń.
4. Utwórz pary do laboratoriów i zespoły 4–6 osób do War Room. Przygotuj zegar, tablicę i kartę decyzji.
5. Używaj tylko syntetycznych danych. Nie podłączaj kont szkoły i nie wykonuj rzeczywistych zgłoszeń podczas symulacji.

### Rozkład bloków

| Slajdy | Blok | Minuty netto |
|---|---|---:|
| 1–4 | Hoy, cele i przygotowanie | 15 |
| 5–11 | Kryptografia i integralność | 60 |
| 12–18 | Bezpieczny kod | 70 |
| 19–24 | Tożsamość, uprawnienia, logi | 55 |
| 25–34 | Prawo i decyzja o naruszeniu | 60 |
| 35–47 | Cyber War Room | 70 |
| 48–49 | Własna lekcja i podsumowanie | 30 |

### Szybka mapa ćwiczeń

| Ćwiczenie | Slajd | Rezultat |
|---|---:|---|
| D3-00: zasoby chaty i szkoły | 3 | Dwa zasoby, zagrożenia, testy ochrony |
| D3-01: skrót SHA-256 | 8–9 | Wyniki i granice wniosku |
| D3-02: walidacja | 14 | Tabela przypadków |
| D3-03: parametry SQL | 16 | Trzy wyniki i wyjaśnienie krotki |
| D3-04: audyt kontroli dostępu | 17–18 | Luka, polityka, testy odmowy |
| D3-05: sól i koszt | 21 | Dwa porównania i format zapisu |
| D3-06: role i zatwierdzenie | 22–24 | Macierz, decyzje, dwa logi |
| D3-07: błędny odbiorca | 33–34 | Karta decyzji administratora |
| D3-08: Cyber War Room | 35–47 | Dziennik 8 rund i raport |
| D3-09: własna lekcja | 48 | Scenariusz do wykorzystania |

---

## Slajd 01. Zaprojektuj obronę

**Czas:** 2 min · od 0. do 2. minuty pracy netto.  
**Cel:** Ustawić cel dnia.

### Powiedz

> Wracamy na wyspę. Sama grubość murów nie zapewni nam bezpieczeństwa. Potrzebujemy kluczy, zasad dostępu i planu na moment, kiedy nadejdzie sztorm. Dzisiaj przełożymy tę opowieść na działanie szkoły.

### Poprowadź krok po kroku

1. Pokaż skałę i pozostaw kilka sekund na obejrzenie obrazu.
2. nazwij trzy efekty dnia: zabezpieczenie, uzasadniona decyzja, własna lekcja.
3. przypomnij, że NORA jest zakończona.

### Oczekiwany rezultat i klucz

Uczestnik wie, że finałem jest decyzja w Cyber War Room.

### Dopowiedzenia prowadzącego

Otwórz: W dwóch poprzednich dniach analizowaliśmy zagrożenia i wiarygodność informacji. Dziś projektujemy zabezpieczenia i podejmujemy decyzje podczas kryzysu.
NORA jest zrealizowana i nie występuje w dzisiejszym programie. Cyber War Room jest potwierdzonym zadaniem do wykonania. Dodatkowe scenariusze na końcu służą wyłącznie jako rezerwa, gdy grupa ich wcześniej nie zrobiła.

**Przejście:** „Teraz możemy wyjaśnić rytm pracy”.

---

## Slajd 02. Plan trzeciego dnia

**Czas:** 2 min · od 2. do 4. minuty pracy netto.  
**Cel:** Wyjaśnić rytm pracy.

### Powiedz

> Przed nami sześć godzin pracy netto. Każdy blok kończymy konkretnym rezultatem. Kod jest narzędziem do sprawdzenia myślenia; można również przewidywać wyniki na kartce.

### Poprowadź krok po kroku

1. Przejdź po blokach tabeli.
2. zaznacz przerwy poza 360 minutami.
3. pokaż główny finał i opcjonalny aneks.

### Oczekiwany rezultat i klucz

Grupa odróżnia program główny od rezerwy.

### Dopowiedzenia prowadzącego

Czasy sumują się do 360 minut: 15+60+70+55+60+70+30. W każdym bloku czas obejmuje wyjaśnienie, zadanie i omówienie.
Rezerwę na końcu realizuj zamiast fragmentu głównego programu, a nie ponad dostępny czas.

**Przejście:** „Teraz możemy przywołać hoy i model zagrożeń”.

---

## Slajd 03. Wracamy na Hoy

**Czas:** 8 min · od 4. do 12. minuty pracy netto.  
**Cel:** Przywołać Hoy i model zagrożeń.

### Powiedz

> Spójrzcie na chatę nad klifem. Co daje schronienie, a co staje się problemem, kiedy urwie się droga albo zgubimy klucz? W szkole podobnie: dane muszą być poufne, poprawne i dostępne wtedy, gdy są potrzebne.

### Poprowadź krok po kroku

1. 1 min: metafora chaty.
2. 5 min: pary wybierają dwa zasoby szkoły i zagrożenia.
3. 2 min: zbierz trzy odpowiedzi oraz sposób sprawdzenia ochrony.

### Oczekiwany rezultat i klucz

Dla dziennika pada dostępność, dla ocen integralność, dla danych zdrowotnych poufność.

### Dopowiedzenia prowadzącego

5 minut w parach: wybierzcie dwa zasoby, zagrożenie i sposób sprawdzenia ochrony. Zbierz trzy odpowiedzi.
Nie utożsamiaj bezpieczeństwa wyłącznie z poufnością. Awaria dziennika dotyczy także dostępności, a zmiana ocen integralności.

**Przejście:** „Teraz możemy ustalić warunki laboratoriów”.

---

## Slajd 04. Pracujemy na fikcyjnej szkole

**Czas:** 3 min · od 12. do 15. minuty pracy netto.  
**Cel:** Ustalić warunki laboratoriów.

### Powiedz

> Nasza szkoła ma 800 uczniów i 65 nauczycieli, ale wszystkie osoby i rekordy są fikcyjne. Pracujemy na przygotowanych przykładach. Nie potrzebujemy połączenia z prawdziwym dziennikiem.

### Poprowadź krok po kroku

1. Pokaż folder materiałów.
2. ustal pracę w parach.
3. sprawdź możliwość uruchomienia Pythona albo przejdź na wariant kartkowy.

### Oczekiwany rezultat i klucz

Każda para ma sposób wykonania ćwiczeń bez danych rzeczywistych.

### Dopowiedzenia prowadzącego

Uczestnicy mogą pracować z ChatGPT i lokalnym Pythonem albo interpretować kod bez uruchamiania. Wszystkie fragmenty na slajdach są samodzielnymi przykładami, jeśli nie zaznaczono inaczej.
Nie podpinamy prawdziwych kont, nie skanujemy cudzych systemów i nie wprowadzamy danych uczniów.

**Przejście:** „Teraz możemy postawić problem kryptografii”.

---

## Slajd 05. Kryptografia i integralność

**Czas:** 2 min · od 15. do 17. minuty pracy netto.  
**Cel:** Postawić problem kryptografii.

### Powiedz

> W chacie zamek ogranicza wejście. W świecie cyfrowym osobno pytamy o odczyt, zmianę treści i jej pochodzenie. Nie ma jednego mechanizmu odpowiadającego na wszystkie trzy pytania.

### Poprowadź krok po kroku

1. Pokaż monolit.
2. zapowiedz dobór mechanizmu, a nie zapamiętywanie nazw.
3. poproś o przykład chronionego dokumentu.

### Oczekiwany rezultat i klucz

Grupa rozumie, po co będzie liczyć skróty.

### Dopowiedzenia prowadzącego

Podział bloku: 15 minut pojęcia, 20 minut laboratorium skrótów, 15 minut HTTPS i klucze, 10 minut omówienie.

**Przejście:** „Teraz możemy rozdzielić mechanizmy”.

---

## Slajd 06. Dobierz mechanizm do celu

**Czas:** 10 min · od 17. do 27. minuty pracy netto.  
**Cel:** Rozdzielić mechanizmy.

### Powiedz

> Szyfrowanie chroni treść przed odczytem bez klucza. Skrót pomaga wykryć zmianę. Podpis wiąże treść z kluczem, któremu musimy umieć zaufać. TLS chroni połączenie z określonym hostem.

### Poprowadź krok po kroku

1. Przeczytaj cele z tabeli.
2. poproś pary o przypisanie mechanizmów.
3. podaj przypadek pliku i skrótu z tego samego przejętego maila.
4. omów brak niezależnego wzorca.

### Oczekiwany rezultat i klucz

Uczestnik nie traktuje hasha jako szyfrowania ani dowodu autora.

### Dopowiedzenia prowadzącego

Zapytaj: dostaję plik i skrót w tym samym przejętym mailu. Czy mam niezależny dowód? Nie. Atakujący mógł zmienić oba.
Podpis wymaga zaufania do klucza i poprawnej weryfikacji. Nie omawiamy kwalifikowanego podpisu elektronicznego jako równoważnego każdemu podpisowi kryptograficznemu.

**Przejście:** „Teraz możemy pokazać znaczenie klucza”.

---

## Slajd 07. Szyfr Cezara ujawnia rolę klucza

**Czas:** 5 min · od 27. do 32. minuty pracy netto.  
**Cel:** Pokazać znaczenie klucza.

### Powiedz

> To jest model edukacyjny, nie szyfr do ochrony szkolnych danych. Przesunięcie liter pozwala zobaczyć, czym różnią się reguła i klucz.

### Poprowadź krok po kroku

1. 1 min: pokaż alfabet A–Z bez polskich znaków.
2. 2 min: odszyfrujcie VCNROD przesunięciem −3.
3. 2 min: wyjaśnij małą przestrzeń kluczy.

### Oczekiwany rezultat i klucz

Odpowiedź SZKOLA; uczestnik wskazuje słabość małej liczby przesunięć.

### Dopowiedzenia prowadzącego

Poprawny wynik dla SZKOLA przy przesunięciu +3 to VCNROD. Daj 2 minuty na odwrócenie przesunięcia.
Wyjaśnij różnicę między znajomością algorytmu i tajnością klucza. Nie zalecaj projektowania własnego szyfru.

**Przejście:** „Teraz możemy sprawdzić integralność”.

---

## Slajd 08. Jedna zmiana, inny skrót

**Czas:** 20 min · od 32. do 52. minuty pracy netto.  
**Cel:** Sprawdzić integralność.

### Powiedz

> Nie zgadujmy, czy zmiana jednej cyfry ma znaczenie. Sprawdźmy bajty dwóch wiadomości. Najpierw przewidujecie wynik, potem uruchamiacie kod.

### Poprowadź krok po kroku

1. 3 min: przeczytaj kod i przewidź równość.
2. 12 min: D3-01, zmień cyfrę, spację, powtórz wejście.
3. 5 min: porównaj wnioski o treści i nazwie pliku.

### Oczekiwany rezultat i klucz

Ostatni wynik False; te same bajty dają ten sam skrót; spacja zmienia wejście.

### Dopowiedzenia prowadzącego

Oczekiwany wynik ostatniej instrukcji: False. Powtórzenie tych samych bajtów daje ten sam skrót.
Sam hash nie chroni treści przed odczytem. Na poziomie kryptografii kolizje są możliwe, ale celowe znalezienie kolizji SHA-256 jest obliczeniowo niewykonalne przy obecnie znanych praktycznych metodach.
5 minut omówienia: czym różni się zmiana pliku od zmiany nazwy? Skrót liczymy z zawartości wskazanej w kodzie.

### Kod widoczny na slajdzie

```python
from hashlib import sha256

a = 'Ocena: 4'.encode('utf-8')
b = 'Ocena: 5'.encode('utf-8')

print(sha256(a).hexdigest())
print(sha256(b).hexdigest())
print(sha256(a).digest() ==
      sha256(b).digest())
```

**Przejście:** „Teraz możemy ocenić źródło wzorca”.

**Źródła:**

- https://docs.python.org/3/library/hashlib.html

---

## Slajd 09. Skąd pochodzi wzorzec?

**Czas:** 8 min · od 52. do 60. minuty pracy netto.  
**Cel:** Ocenić źródło wzorca.

### Powiedz

> Porównanie skrótów mówi, czy zgadzają się dane. Nie odpowiada jeszcze, czy porównujemy z właściwym dokumentem. Skąd wzięliśmy wzorzec?

### Poprowadź krok po kroku

1. Podaj dwa warianty: skrót w tym samym mailu oraz z uwierzytelnionego źródła.
2. pary opisują założenia zaufania.
3. wybierz jeden przykład instalatora lub regulaminu.

### Oczekiwany rezultat i klucz

W odpowiedzi występują zarówno porównanie, jak i wiarygodność źródła.

### Dopowiedzenia prowadzącego

Poproś grupę o własny przykład: instalator programu, regulamin, kopia dokumentu. Nie przedstawiaj drugiego kanału jako magicznej gwarancji.
Wynik ćwiczenia: uczestnik opisuje zarówno porównanie bajtów, jak i źródło oczekiwanego skrótu.

**Przejście:** „Teraz możemy zaplanować ochronę klucza”.

---

## Slajd 10. Klucze wymagają własnej ochrony

**Czas:** 8 min · od 60. do 68. minuty pracy netto.  
**Cel:** Zaplanować ochronę klucza.

### Powiedz

> Jeśli kopia i klucz są dostępne przez to samo przejęte konto, szyfrowanie może nie rozwiązać naszego problemu. Projektujemy również dostęp, odzyskanie klucza i jego wymianę.

### Poprowadź krok po kroku

1. Rozróżnij klucz symetryczny i parę asymetryczną.
2. zapytaj o utratę klucza kopii.
3. zbierz plan odzyskania oraz właściciela procesu.

### Oczekiwany rezultat i klucz

Uczestnik uwzględnia poufność i dostępność kluczy.

### Dopowiedzenia prowadzącego

W praktycznych protokołach często łączymy mechanizmy asymetryczne i symetryczne.
Zapytaj: co się stanie, gdy zaszyfrowana kopia i jej klucz są na tym samym przejętym koncie? Zależność od modelu dostępu musi znaleźć się w projekcie.

**Przejście:** „Teraz możemy wyjaśnić granice https”.

---

## Slajd 11. Co sprawdzamy w HTTPS?

**Czas:** 7 min · od 68. do 75. minuty pracy netto.  
**Cel:** Wyjaśnić granice HTTPS.

### Powiedz

> Kłódka nie oznacza, że strona jest uczciwa. Oznacza ochronę połączenia przy spełnieniu warunków weryfikacji. Oszust też może mieć poprawny certyfikat swojej domeny.

### Poprowadź krok po kroku

1. Zapisz szkola.example i szkola-logowanie.example jako sam tekst.
2. wskaż różnicę hostów.
3. poproś o listę kontroli przed wpisaniem hasła.
4. zbierz jedno zdanie podsumowania kryptografii.

### Oczekiwany rezultat i klucz

Sprawdzamy domenę i kontekst, nie samą kłódkę.

### Dopowiedzenia prowadzącego

Zastosuj fikcyjne adresy szkoła.example i szkola-logowanie.example jako tekst. Nie odwiedzaj ich.
Przeglądarka weryfikuje tożsamość hosta według zaufanych urzędów certyfikacji. Chronione połączenie może prowadzić do oszukańczej witryny.

**Przejście:** „Teraz możemy ustawić cel audytu kodu”.

---

## Slajd 12. Bezpieczny kod

**Czas:** 2 min · od 75. do 77. minuty pracy netto.  
**Cel:** Ustawić cel audytu kodu.

### Powiedz

> Kod może zwrócić poprawny wynik i jednocześnie ujawnić cudze dane. Dzisiaj pytamy także, czego program powinien odmówić.

### Poprowadź krok po kroku

1. Zapowiedz walidację, SQL i kontrolę rekordu.
2. pokaż zasadę testowania odmów.

### Oczekiwany rezultat i klucz

Grupa odróżnia poprawność funkcji od bezpieczeństwa.

### Dopowiedzenia prowadzącego

Podział: walidacja 15 minut, SQLite 25 minut, audyt kodu AI 20 minut, omówienie 10 minut.

**Przejście:** „Teraz możemy sformułować kontrakt wejścia”.

---

## Slajd 13. Walidacja opisuje dozwolone dane

**Czas:** 5 min · od 77. do 82. minuty pracy netto.  
**Cel:** Sformułować kontrakt wejścia.

### Powiedz

> Zanim ocenimy kod, musimy powiedzieć, jakie dane w ogóle dopuszczamy. W tym przykładzie ocena jest liczbą całkowitą od jeden do sześć.

### Poprowadź krok po kroku

1. Przejdź przez tabelę wymagań.
2. zapytaj o 4.0, tekst i True.
3. nie ujawniaj wszystkich wyników przed następnym slajdem.

### Oczekiwany rezultat i klucz

Reguła obejmuje typ i zakres.

### Dopowiedzenia prowadzącego

Reguły są przykładowe i wynikają z celu aplikacji. Sama walidacja wejścia nie zastępuje autoryzacji ani parametryzacji SQL.
W Pythonie bool jest podtypem int. Ten drobny szczegół stanie się testem w następnym slajdzie.

**Przejście:** „Teraz możemy przetestować walidację”.

---

## Slajd 14. Sprawdź poprawne i błędne wejście

**Czas:** 10 min · od 82. do 92. minuty pracy netto.  
**Cel:** Przetestować walidację.

### Powiedz

> Przewidźcie siedem odpowiedzi. Zwróćcie uwagę, że w Pythonie True ma związek z typem int, ale nasza polityka nie dopuszcza wartości logicznych jako ocen.

### Poprowadź krok po kroku

1. 2 min: predykcja.
2. 5 min: uruchom i dodaj 4.0 oraz pusty tekst.
3. 3 min: porównaj type(x) is int z isinstance(x,int).

### Oczekiwany rezultat i klucz

True, True, False, False, False, False, False; dodatkowe dwa przypadki False.

### Dopowiedzenia prowadzącego

Klucz: True, True, False, False, False, False, False. Dla 4.0 oraz pustego tekstu wynik False.
Nie zamieniaj automatycznie każdego wejścia na int bez uzasadnienia. Konwersja i walidacja to odrębne decyzje.

### Kod widoczny na slajdzie

```python
def poprawna_ocena(x):
    return type(x) is int and 1 <= x <= 6

przypadki = [1, 6, 0, 7, True, '4', None]
for x in przypadki:
    print(repr(x), poprawna_ocena(x))
```

**Przejście:** „Teraz możemy rozdzielić dane i składnię sql”.

---

## Slajd 15. Parametry oddzielają dane od zapytania

**Czas:** 10 min · od 92. do 102. minuty pracy netto.  
**Cel:** Rozdzielić dane i składnię SQL.

### Powiedz

> Wartość wpisana przez użytkownika ma pozostać wartością. Nie powinna stawać się fragmentem polecenia. Dlatego korzystamy z parametrów sterownika bazy.

### Poprowadź krok po kroku

1. Pokaż placeholder ?.
2. wskaż osobne przekazanie wartości.
3. omów różnicę wartości i identyfikatora kolumny.
4. poproś o wyjaśnienie własnymi słowami.

### Oczekiwany rezultat i klucz

Uczestnik nie proponuje sklejania zapytania z wejściem.

### Dopowiedzenia prowadzącego

Wyjaśnij, że parametryzacja dotyczy wartości. Nazw tabel lub kolumn nie podstawiamy bezmyślnie jako parametrów wartości.
Nie pokazuj testów na zewnętrznych usługach. Następny przykład korzysta wyłącznie z bazy w pamięci.

**Przejście:** „Teraz możemy wykonać lokalny przykład sql”.

**Źródła:**

- https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

---

## Slajd 16. Zapytanie w bazie pamięciowej

**Czas:** 15 min · od 102. do 117. minuty pracy netto.  
**Cel:** Wykonać lokalny przykład SQL.

### Powiedz

> Ta baza istnieje tylko w pamięci naszego procesu. Sprawdzimy znaleziony rekord, brak rekordu i apostrof, który ma pozostać zwykłym znakiem danych.

### Poprowadź krok po kroku

1. 3 min: utwórz bazę.
2. 7 min: wykonaj trzy przypadki.
3. 3 min: wyjaśnij jednoelementową krotkę (ident,).
4. 2 min: zapytaj, kto ma prawo odczytać U01.

### Oczekiwany rezultat i klucz

U01 daje jeden rekord; U99 i O'Neil pustą listę; SQL nie zastępuje autoryzacji.

### Dopowiedzenia prowadzącego

Wynik: U01 zwraca [('U01',)], U99 i O'Neil zwracają []. Apostrof pozostaje częścią wartości.
Zapytaj, czy uczeń U02 ma prawo odczytać U01. Parametryzacja nie rozwiązuje tego problemu. Potrzebna jest kontrola właściciela rekordu.

### Kod widoczny na slajdzie

```python
import sqlite3
con = sqlite3.connect(':memory:')
con.execute('CREATE TABLE uczniowie (id TEXT)')
con.execute('INSERT INTO uczniowie VALUES (?)',
            ('U01',))
for ident in ['U01', 'U99', "O'Neil"]:
    wynik = con.execute(
        'SELECT id FROM uczniowie WHERE id = ?',
        (ident,)).fetchall()
    print(ident, wynik)
```

**Przejście:** „Teraz możemy wykryć brak kontroli właściciela”.

**Źródła:**

- https://docs.python.org/3/library/sqlite3.html

---

## Slajd 17. Znajdź lukę w poprawnie działającym kodzie

**Czas:** 20 min · od 117. do 137. minuty pracy netto.  
**Cel:** Wykryć brak kontroli właściciela.

### Powiedz

> Program pyta, czy ktoś się zalogował, ale nie pyta, czy to jego rekord. To dwie różne decyzje. Znajdźcie test, który pokaże problem bez używania prawdziwych danych.

### Poprowadź krok po kroku

1. 3 min: czytanie.
2. 12 min: D3-04, sesja U02 żąda U01, projekt poprawki.
3. 5 min: porównanie testów odmowy i dozwolonego odczytu.

### Oczekiwany rezultat i klucz

Sprawdzenie właściciela po stronie serwera; cudzy rekord zostaje odrzucony.

### Dopowiedzenia prowadzącego

Cel: odróżnienie uwierzytelnienia od autoryzacji obiektowej. Zalogowanie samo w sobie nie uprawnia do wszystkich rekordów.
Prompt do użycia: Oceń wyłącznie powyższy fikcyjny kod. Wskaż lukę kontroli dostępu. Zaproponuj politykę właściciela rekordu i testy odmowy. Nie dodawaj prawdziwych danych.
Klucz: sprawdzenie uprawnień do konkretnego ucznia po stronie serwera. Nie ufamy roli ani identyfikatorowi właściciela przesłanym przez klienta.

### Kod widoczny na slajdzie

```python
def pobierz_oceny(sesja, uczen_id, baza):
    if sesja['zalogowany']:
        return baza[uczen_id]
    return None
```

**Przejście:** „Teraz możemy ustalić warunki przyjęcia kodu ai”.

---

## Slajd 18. Warunki dopuszczenia kodu AI

**Czas:** 8 min · od 137. do 145. minuty pracy netto.  
**Cel:** Ustalić warunki przyjęcia kodu AI.

### Powiedz

> Odpowiedź modelu traktujemy jak propozycję do oceny. To człowiek odpowiada za wymagania, a testy powinny sprawdzić również nieuprawnione działania.

### Poprowadź krok po kroku

1. Poproś każdą parę o jeden brakujący test.
2. zbierz listę: typ, zakres, cudzy rekord, niezalogowany, brak rekordu.
3. wskaż osobę zatwierdzającą.

### Oczekiwany rezultat i klucz

Wynikiem jest krótka lista warunków akceptacji.

### Dopowiedzenia prowadzącego

10 minut na omówienie. Poproś każdy zespół o jeden test, którego brak pozwoliłby przeoczyć problem.
Hasło w zmiennej środowiskowej również wymaga ochrony. Nie przedstawiaj konkretnego sposobu przechowywania jako kompletnego systemu zarządzania sekretami.

**Przejście:** „Teraz możemy połączyć tożsamość z zakresem działania”.

---

## Slajd 19. Tożsamość i uprawnienia

**Czas:** 2 min · od 145. do 147. minuty pracy netto.  
**Cel:** Połączyć tożsamość z zakresem działania.

### Powiedz

> Klucz do drzwi nie musi otwierać wszystkich pomieszczeń. Zalogowanie identyfikuje konto. Uprawnienie dotyczy konkretnego działania na konkretnym zasobie.

### Poprowadź krok po kroku

1. Odwołaj się do poprzedniego błędu.
2. zapowiedz sól, role, zgodę na operację i log.

### Oczekiwany rezultat i klucz

Grupa rozpoznaje cztery odrębne warstwy.

### Dopowiedzenia prowadzącego

Podział: hasła i sól 15 minut, macierz ról 20 minut, wygasająca zgoda i logi 20 minut.
Rozszerzamy wcześniejszą bramkę wykonawczą. Nie powtarzamy całego laboratorium dnia 2.

**Przejście:** „Teraz możemy wyjaśnić koszt weryfikacji haseł”.

---

## Slajd 20. Przechowywanie haseł wymaga kosztu

**Czas:** 5 min · od 147. do 152. minuty pracy netto.  
**Cel:** Wyjaśnić koszt weryfikacji haseł.

### Powiedz

> Szybki SHA-256 jest przydatny do integralności, ale hasła wymagają mechanizmu utrudniającego masowe zgadywanie. Sól nie jest drugim hasłem i nie musi być tajna.

### Poprowadź krok po kroku

1. Porównaj hash dokumentu i funkcję wyprowadzania klucza.
2. wyjaśnij koszt obliczeń.
3. zaznacz edukacyjny charakter PBKDF2 w tym labie.

### Oczekiwany rezultat i klucz

Uczestnik nie zaleca zwykłego SHA-256 do przechowywania haseł.

### Dopowiedzenia prowadzącego

PBKDF2 wykorzystamy edukacyjnie, bo jest dostępne w bibliotece standardowej Pythona. Nie jest to zalecenie samodzielnego wdrażania systemu logowania.
Sól może być jawna. Ogranicza wykorzystanie gotowych tabel i sprawia, że identyczne hasła różnych użytkowników nie muszą mieć identycznych zapisów.

**Przejście:** „Teraz możemy sprawdzić działanie soli”.

**Źródła:**

- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

---

## Slajd 21. To samo hasło, dwa różne zapisy

**Czas:** 10 min · od 152. do 162. minuty pracy netto.  
**Cel:** Sprawdzić działanie soli.

### Powiedz

> Używamy jednego fikcyjnego hasła i dwóch losowych soli. Co będzie takie samo, a co różne? Przy późniejszej weryfikacji musimy odtworzyć te same parametry.

### Poprowadź krok po kroku

1. 2 min: przewidywanie.
2. 5 min: uruchom kod.
3. 3 min: wypisz dane potrzebne do weryfikacji i dane, których nie zapisujemy.

### Oczekiwany rezultat i klucz

False i True; przechowujemy sól, parametry, algorytm i wynik, nie hasło jawne.

### Dopowiedzenia prowadzącego

Oczekiwane wyniki: False, True. Losowe sole z prawdopodobieństwem praktycznie równym 1 będą różne.
Do weryfikacji zapisujemy algorytm, parametry, sól i wyprowadzony wynik. Hasła nie zapisujemy. W aplikacji stosujemy bibliotekę do weryfikacji i bezpiecznego porównania.
600000 iteracji PBKDF2-HMAC-SHA256 odpowiada sprawdzonej rekomendacji OWASP dla tego wariantu. Parametry trzeba oceniać dla środowiska i aktualizować.

### Kod widoczny na slajdzie

```python
import hashlib, secrets
haslo = b'FikcyjneHaslo-do-labu'
s1 = secrets.token_bytes(16)
s2 = secrets.token_bytes(16)
def kdf(s):
    return hashlib.pbkdf2_hmac(
        'sha256', haslo, s, 600_000)
print(kdf(s1) == kdf(s2))
print(kdf(s1) == kdf(s1))
```

**Przejście:** „Teraz możemy zaprojektować macierz ról”.

**Źródła:**

- https://docs.python.org/3/library/hashlib.html
- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

---

## Slajd 22. Przydziel dostęp do operacji

**Czas:** 18 min · od 162. do 180. minuty pracy netto.  
**Cel:** Zaprojektować macierz ról.

### Powiedz

> Nazwa stanowiska nie daje dowolności przetwarzania. Zdecydujmy osobno o odczycie, zmianie oceny, publikacji oraz eksporcie. Każde tak wymaga warunków.

### Poprowadź krok po kroku

1. 3 min: rozdaj pustą macierz.
2. 8 min: pary przypisują role i warunki.
3. 4 min: porównaj przykład.
4. 3 min: nauczyciel zmienia klasę, które dostępy odebrać?.

### Oczekiwany rezultat i klucz

Każdy dostęp ma cel, zakres i właściciela nadania lub odebrania.

### Dopowiedzenia prowadzącego

Najpierw zasłoń odpowiedzi lub przeczytaj operacje, a grupa proponuje własną macierz. Potem porównaj z przykładem.
Dyrektor nie otrzymuje nieograniczonego prawa do dowolnego przetwarzania. W ćwiczeniu odróżniamy rolę, konkretny cel, zakres danych i procedurę.
Rozszerzenie: nauczyciel zmienia klasę. Które uprawnienia trzeba odebrać?

**Przejście:** „Teraz możemy powiązać zatwierdzenie z treścią operacji”.

---

## Slajd 23. Zgoda dotyczy konkretnej operacji

**Czas:** 12 min · od 180. do 192. minuty pracy netto.  
**Cel:** Powiązać zatwierdzenie z treścią operacji.

### Powiedz

> Zatwierdzam konkretną wiadomość do konkretnych odbiorców. Gdy asystent dopisze załącznik, to jest już inna operacja. Zgoda techniczna nie jest tu zgodą osoby w rozumieniu RODO.

### Poprowadź krok po kroku

1. Przedstaw akceptację ważną do 10:15.
2. zmień odbiorcę, załącznik, czas lub ponów wykonanie.
3. pary wydają decyzję dla każdego wariantu.
4. omów ponowną ocenę.

### Oczekiwany rezultat i klucz

Zmiana zakresu, wygaśnięcie albo ponowne użycie wymagają odmowy lub nowej autoryzacji.

### Dopowiedzenia prowadzącego

To włączenie wcześniejszego rozszerzenia o wygasającej autoryzacji do praktyki dnia 3.
Zapytaj: po zatwierdzeniu model dopisał załącznik. Czy stara zgoda wystarcza? Nie, bo operacja zmieniła zakres. Zmieniona treść wymaga ponownej oceny.
Zegar 10:15 i jednokrotność są parametrami scenariusza, nie wymogami ustawowymi.

**Przejście:** „Teraz możemy zaprojektować ślad decyzji”.

---

## Slajd 24. Zapisuj zdarzenia bez ujawniania sekretów

**Czas:** 8 min · od 192. do 200. minuty pracy netto.  
**Cel:** Zaprojektować ślad decyzji.

### Powiedz

> Chcemy wiedzieć, co się stało, bez tworzenia kolejnej kopii wszystkich wrażliwych danych. Log także jest zasobem, którego dostęp i retencję trzeba zaplanować.

### Poprowadź krok po kroku

1. 2 min: przeczytaj pola.
2. 3 min: zapisz log odmowy eksportu i zatwierdzonej publikacji.
3. 3 min: usuń zbędne sekrety i omów interpretację konta.

### Oczekiwany rezultat i klucz

Log obejmuje czas, konto, operację, wynik i powód; nie zawiera hasła ani listy uczniów.

### Dopowiedzenia prowadzącego

Zadanie: zapiszcie jeden log odmowy eksportu oraz jeden log zatwierdzonej publikacji. Wykorzystajcie fikcyjne identyfikatory.
Log jest dowodem obserwacji systemu, a nie automatycznym dowodem winy konkretnej osoby. Konto mogło zostać przejęte.

**Przejście:** „Teraz możemy wprowadzić mapę prawa”.

---

## Slajd 25. Prawo podczas incydentu

**Czas:** 2 min · od 200. do 202. minuty pracy netto.  
**Cel:** Wprowadzić mapę prawa.

### Powiedz

> W kryzysie nie wystarczy wiedzieć, co technicznie zrobić. Trzeba wiedzieć, kto podejmuje decyzję, komu i kiedy przekazać informację oraz co udokumentować.

### Poprowadź krok po kroku

1. Zapowiedz RODO, KSC, granice testowania i AI.
2. podaj datę sprawdzenia źródeł: 4 grudnia 2026.

### Oczekiwany rezultat i klucz

Uczestnik oczekuje różnych ścieżek obowiązków.

### Dopowiedzenia prowadzącego

Podział: mapa prawa i RODO 20 minut, KSC 10 minut, prawo karne i AI 10 minut, ćwiczenie 20 minut.
Stan materiału: źródła sprawdzone 4 grudnia 2026. Przy wdrożeniu w konkretnej placówce potrzebna jest ocena jej statusu i procedur.

**Przejście:** „Teraz możemy rozdzielić ścieżki zgłoszeń”.

---

## Slajd 26. Jeden incydent, różne obowiązki

**Czas:** 4 min · od 202. do 206. minuty pracy netto.  
**Cel:** Rozdzielić ścieżki zgłoszeń.

### Powiedz

> Zgłoszenie problemu IT, naruszenia danych i podejrzenia przestępstwa służą różnym celom. Wysłanie jednej wiadomości nie oznacza automatycznie wykonania wszystkich obowiązków.

### Poprowadź krok po kroku

1. Podaj przykład błędnego odbiorcy i awarii.
2. przyporządkuj technikę, ochronę danych i możliwy aspekt karny.
3. wskaż odpowiedzialnych.

### Oczekiwany rezultat i klucz

Uczestnik nie utożsamia CERT, UODO i policji.

### Dopowiedzenia prowadzącego

Rozróżnij: zgłoszenie techniczne, zgłoszenie naruszenia danych i zawiadomienie o podejrzeniu przestępstwa służą różnym celom. Jedno nie zastępuje automatycznie pozostałych.
To mapa orientacyjna, nie komplet wszystkich przepisów dotyczących szkoły.

**Przejście:** „Teraz możemy rozpoznać naruszenie danych”.

---

## Slajd 27. Od alarmu do oceny naruszenia

**Czas:** 6 min · od 206. do 212. minuty pracy netto.  
**Cel:** Rozpoznać naruszenie danych.

### Powiedz

> Naruszenie może dotyczyć poufności, poprawności albo dostępności danych osobowych. Trzy nieudane logowania same w sobie jeszcze nie dowodzą, że doszło do naruszenia.

### Poprowadź krok po kroku

1. Podaj błędną wysyłkę, zmianę danych i utratę jedynej kopii.
2. poproś o kwalifikację.
3. rozdziel rolę nauczyciela, IT, IOD i administratora.

### Oczekiwany rezultat i klucz

IOD doradza, administrator odpowiada za decyzję; IT ustala fakty.

### Dopowiedzenia prowadzącego

Przykłady: wysłanie pliku błędnemu odbiorcy, nieuprawniona zmiana danych, utrata jedynej kopii. Nie każdy przypadek nieudanego logowania stanowi naruszenie danych.
Nauczyciel zgłasza zdarzenie wewnętrznie zgodnie z procedurą. IOD doradza, administrator odpowiada za decyzję. IT dostarcza fakty.

**Przejście:** „Teraz możemy poprawnie stosować zegar rodo”.

**Źródła:**

- https://eur-lex.europa.eu/eli/reg/2016/679/oj
- https://uodo.gov.pl/pl/525/2584

---

## Slajd 28. 72 godziny od stwierdzenia naruszenia

**Czas:** 8 min · od 212. do 220. minuty pracy netto.  
**Cel:** Poprawnie stosować zegar RODO.

### Powiedz

> Nie odkładamy reakcji na siedemdziesiątą drugą godzinę. Zgłoszenie do organu następuje bez zbędnej zwłoki, w miarę możliwości w ciągu 72 godzin od stwierdzenia naruszenia, chyba że jest mało prawdopodobne ryzyko dla praw i wolności osób.

### Poprowadź krok po kroku

1. Narysuj sygnał, ustalanie faktów, stwierdzenie i działania.
2. odróżnij art. 33 od wysokiego ryzyka w art. 34.
3. omów zgłoszenie etapowe i dokumentowanie także decyzji o niezgłaszaniu.

### Oczekiwany rezultat i klucz

Grupa nie liczy terminu automatycznie od zakończenia pełnego dochodzenia.

### Dopowiedzenia prowadzącego

Nie przedstawiaj 72 godzin jako czasu, przez który można nie reagować. Nie czekamy też na kompletny raport, gdy można przesłać zgłoszenie wstępne i uzupełnić dane.
Zawiadomienie osób ma własne przesłanki i wyjątki z art. 34. Ocena konkretnego przypadku wymaga ustalenia faktów.
Przetwarzający informuje administratora bez zbędnej zwłoki. Naruszenia dokumentuje się także wtedy, gdy decyzja brzmi: nie zgłaszać.

**Przejście:** „Teraz możemy sprawdzić status konkretnego podmiotu”.

**Źródła:**

- https://uodo.gov.pl/pl/525/2584
- https://uodo.gov.pl/pl/138/4538

---

## Slajd 29. Status szkoły określa zakres obowiązków

**Czas:** 4 min · od 220. do 224. minuty pracy netto.  
**Cel:** Sprawdzić status konkretnego podmiotu.

### Powiedz

> Nie wyprowadzamy obowiązków szkoły wyłącznie z jej nazwy. Sprawdzamy formę organizacyjną, zakres ustawy oraz aktualny stan wpisu i procedur.

### Poprowadź krok po kroku

1. Poproś o trzy dokumenty do sprawdzenia po szkoleniu.
2. oddziel terminy KSC od RODO.
3. nie rozstrzygaj statusu uczestników bez dokumentów.

### Oczekiwany rezultat i klucz

Lista obejmuje akt organizacyjny, informację o wpisie i procedurę odpowiedzialności.

### Dopowiedzenia prowadzącego

Nie stwierdzamy na podstawie samej nazwy placówki, jakie obowiązki ma uczestnik szkolenia.
Oddziel zakres podmiotowy, obowiązki organizacyjne i terminy wdrożenia. Nie przenoś terminów RODO na zgłaszanie incydentów według KSC.
Ćwiczenie: jakie trzy dokumenty trzeba sprawdzić? Akt organizacyjny, wpis/zawiadomienie KSC, wewnętrzna procedura i przypisane odpowiedzialności.

**Przejście:** „Teraz możemy uwzględnić aktualizację ksc”.

**Źródła:**

- https://www.cyber.gov.pl/assets/pdf/faq-ksc.pdf

---

## Slajd 30. Wykaz KSC: szkoła czy zespół szkół?

**Czas:** 6 min · od 224. do 230. minuty pracy netto.  
**Cel:** Uwzględnić aktualizację KSC.

### Powiedz

> Komunikat z pierwszego grudnia zmienia praktykę wpisów szkół w zespołach. Uproszczenie formalności nie znosi obowiązków ochrony systemów i reagowania.

### Poprowadź krok po kroku

1. Pokaż źródło z 1 grudnia.
2. porównaj szkołę samodzielną i zespół.
3. wskaż, że październikowe FAQ jest starsze.
4. zapisz zadanie weryfikacji własnej placówki.

### Oczekiwany rezultat i klucz

Uczestnik odróżnia aktualizację wpisu od zniesienia obowiązków.

### Dopowiedzenia prowadzącego

Komunikat z 1 grudnia jest nowszy niż październikowe FAQ. Przy sprzecznościach w praktyce wpisów trzeba sprawdzić aktualną informację Ministerstwa i stan konkretnego podmiotu.
Szkoły w zespołach nie muszą uzupełniać danych na podstawie zawiadomień sprzed aktualizacji. Uproszczenie wpisu nie jest zniesieniem obowiązków cyberbezpieczeństwa.

**Przejście:** „Teraz możemy wyznaczyć granice testowania”.

**Źródła:**

- https://www.gov.pl/web/baza-wiedzy/wykaz-ksc-mniej-formalnosci-dla-gmin-i-szkol

---

## Slajd 31. Test bezpieczeństwa wymaga zakresu

**Czas:** 5 min · od 230. do 235. minuty pracy netto.  
**Cel:** Wyznaczyć granice testowania.

### Powiedz

> Dobre intencje nie zastępują upoważnienia do badania systemu. Potrzebujemy ustalonego celu, zakresu, czasu i sposobu zgłaszania znalezisk.

### Poprowadź krok po kroku

1. Poproś o elementy zgody na test.
2. omów art. 267 i wąski charakter art. 269c.
3. wróć do lokalnego środowiska zajęć.

### Oczekiwany rezultat i klucz

Uczestnik nie traktuje wyjątku jako ogólnej licencji na cudze systemy.

### Dopowiedzenia prowadzącego

Art. 267 obejmuje nieuprawniony dostęp do systemu. Dobre intencje nie stanowią uniwersalnej zgody.
Art. 269c przewiduje wąski wyjątek niekaralności pod określonymi warunkami. Nie przedstawiaj go jako ogólnej licencji na testowanie cudzych systemów.
Czyn ocenia się według całego stanu faktycznego. Na zajęciach używamy wyłącznie przygotowanego środowiska.

**Przejście:** „Teraz możemy ocenić zastosowanie ai w szkole”.

**Źródła:**

- https://eli.gov.pl/api/acts/DU/2024/17/text.html

---

## Slajd 32. Sprawdź cel użycia AI

**Czas:** 5 min · od 235. do 240. minuty pracy netto.  
**Cel:** Ocenić zastosowanie AI w szkole.

### Powiedz

> Najpierw pytamy, do czego system ma służyć i jakie dane otrzyma. Płatny plan sam nie rozwiązuje wszystkich obowiązków. Szczególnej uwagi wymagają zastosowania biometryczne.

### Poprowadź krok po kroku

1. Rozróżnij analizę tekstu i wnioskowanie o emocjach z biometrii.
2. wskaż zakaz i wąskie wyjątki medyczne lub bezpieczeństwa.
3. poproś o bezpieczny przykład użycia danych syntetycznych.

### Oczekiwany rezultat i klucz

Nie utożsamiamy każdego rozpoznawania tonu tekstu z zakazanym systemem biometrycznym.

### Dopowiedzenia prowadzącego

Zakaz rozpoznawania emocji w edukacji dotyczy systemów wnioskujących o emocjach z danych biometrycznych, z wyjątkami medycznymi lub bezpieczeństwa. Nie rozszerzaj go automatycznie na każdą analizę tekstu.
Nie oceniamy ponownie persony NORA. Ten slajd dotyczy wdrożeń w szkole.
Nie zakładaj, że płatny plan albo czat tymczasowy sam rozwiązuje wszystkie obowiązki administratora.

**Przejście:** „Teraz możemy przełożyć prawo na decyzję”.

**Źródła:**

- https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5
- https://eur-lex.europa.eu/eli/reg/2016/679/oj

---

## Slajd 33. Plik trafił do niewłaściwej osoby

**Czas:** 15 min · od 240. do 255. minuty pracy netto.  
**Cel:** Przełożyć prawo na decyzję.

### Powiedz

> Mamy potwierdzoną wysyłkę i odczyt listy 28 uczniów z informacjami zdrowotnymi. Nie znamy dalszego obiegu. Co robimy teraz i czego jeszcze potrzebujemy do decyzji?

### Poprowadź krok po kroku

1. 5 min: samodzielna analiza.
2. 8 min: karta zespołu.
3. 2 min: pierwsze prezentacje.
4. pozostałe 5 min omówienia przeprowadź na slajdzie 34.

### Oczekiwany rezultat i klucz

Ograniczenie skutków, dokumentacja, konsultacja IOD i uzasadniona ocena administratora.

### Dopowiedzenia prowadzącego

5 minut analizy, 8 minut pracy w grupach, 7 minut omówienia. Założenie: szkoła jest administratorem danych.
Klucz: niezwłoczne powiadomienie wewnętrzne, ograniczenie skutków, ustalenie zakresu i odbiorcy, zachowanie dowodów, zaangażowanie IOD. Administrator ocenia obowiązki z art. 33 i 34.
Dane zdrowotne dzieci i faktyczny odczyt zwiększają wagę ryzyka. Deklaracja usunięcia pomaga w ocenie, ale sama nie dowodzi braku dalszych kopii.
Nie podawaj automatycznego werdyktu bez oceny wszystkich okoliczności. Uczestnicy mają umieć uzasadnić decyzję.

**Przejście:** „Teraz możemy udokumentować uzasadnienie”.

---

## Slajd 34. Karta decyzji po naruszeniu

**Czas:** 5 min · od 255. do 260. minuty pracy netto.  
**Cel:** Udokumentować uzasadnienie.

### Powiedz

> Dobra karta pozwala odtworzyć, co wiedzieliśmy w chwili decyzji. Oddzielmy pierwszą wiadomość od momentu stwierdzenia naruszenia. Niepewność zapisujemy wraz z planem jej wyjaśnienia.

### Poprowadź krok po kroku

1. Dokończ 5 min omówienia D3-07.
2. odczytaj jedną kartę.
3. sprawdź właścicieli, czasy i przesłanki art. 33 oraz 34.

### Oczekiwany rezultat i klucz

Karta pokazuje fakty, ryzyko, działania, decyzję i termin ponownej oceny.

### Dopowiedzenia prowadzącego

To karta robocza do ćwiczenia, nie zamiennik formularza organu ani pełnego rejestru naruszeń.
Poproś o odróżnienie czasu pierwszego sygnału od momentu stwierdzenia naruszenia. Brak pełnej wiedzy nie uzasadnia dowolnego odkładania oceny.

**Przejście:** „Teraz możemy rozpocząć symulację”.

---

## Slajd 35. Cyber War Room

**Czas:** 1 min · od 260. do 261. minuty pracy netto.  
**Cel:** Rozpocząć symulację.

### Powiedz

> Teraz wracamy do chaty podczas sztormu. Będzie wiele sygnałów, ale nie muszą mieć jednego źródła. Waszym zadaniem jest prowadzić szkołę i podejmować uzasadnione decyzje.

### Poprowadź krok po kroku

1. Włącz zegar 70 min.
2. zapowiedz osiem zamkniętych rund.
3. nie ujawniaj rozwiązania z rundy ósmej.

### Oczekiwany rezultat i klucz

Zespoły wiedzą, że oceniamy proces, a nie zgadywanie sprawcy.

### Dopowiedzenia prowadzącego

Potwierdzone ćwiczenie do wykonania. Nawiązanie do pakietu Special Ops SP_01, rozszerzone o warstwę prawną.
Plan: 5 minut role, 8 rund po 5 minut, 10 minut raport, 10 minut omówienie, 5 minut ocena. Łącznie 70 minut.

**Przejście:** „Teraz możemy rozdzielić odpowiedzialność”.

---

## Slajd 36. Zorganizuj zespół reagowania

**Czas:** 2 min · od 261. do 263. minuty pracy netto.  
**Cel:** Rozdzielić odpowiedzialność.

### Powiedz

> Potrzebujemy decyzji dyrekcji, ustaleń IT, opinii IOD, komunikacji i osoby pilnującej zapisu. Gdy łączymy role, nadal rozdzielamy ich kompetencje.

### Poprowadź krok po kroku

1. W 2 min przypisz role w zespołach.
2. wyznacz sekretarza.
3. rozdaj pusty dziennik decyzji.

### Oczekiwany rezultat i klucz

Każdy wie, kto zatwierdza, doradza, wykonuje i dokumentuje.

### Dopowiedzenia prowadzącego

Gdy grupa jest mała, jedna osoba pełni dwie role. Każdy zespół ma papier lub dokument z dziennikiem decyzji.
Wszystkie role są symulowane. Nie wysyłamy rzeczywistych zgłoszeń. Decyzję administratora odróżniamy od opinii IOD.

**Przejście:** „Teraz możemy ustalić regułę rund”.

---

## Slajd 37. Po każdej rundzie zapisz decyzję

**Czas:** 2 min · od 263. do 265. minuty pracy netto.  
**Cel:** Ustalić regułę rund.

### Powiedz

> Po każdej karcie zostawiacie ślad: fakt, hipotezę, działanie, właściciela, termin oraz dowód potrzebny do następnej decyzji. Nie dopisujemy faktów, żeby historia była spójniejsza.

### Poprowadź krok po kroku

1. Pokaż wzór dziennika.
2. wyjaśnij rytm 1 min odczytu, 3 min narady, 1 min zapisu.
3. zamknij materiały przyszłych rund.

### Oczekiwany rezultat i klucz

Zespoły potrafią zapisać decyzję przy niepełnych danych.

### Dopowiedzenia prowadzącego

Na każdą rundę: minuta odczytu, trzy minuty narady, minuta decyzji. Nie cofamy ujawnionych faktów.
Nie punktujemy szybkości radykalnych działań. Uczestnicy muszą uwzględnić ciągłość, prawa osób i uprawnienia.
Jeśli korzystasz z ChatGPT, każ mu analizować wyłącznie odsłonięte karty. Nie generuj losowo nowej prawdy o incydencie.

**Przejście:** „Teraz możemy zweryfikować fałszywy komunikat”.

---

## Slajd 38. Anonimowy komunikat o zamknięciu szkoły

**Czas:** 5 min · od 265. do 270. minuty pracy netto.  
**Cel:** Zweryfikować fałszywy komunikat.

### Powiedz

> Rodzice przekazują zrzut o zamknięciu szkoły. Dyrekcja niczego takiego nie ogłosiła. Na razie tyle wiemy. Jak sprawdzicie źródło i co przekażecie rodzicom?

### Poprowadź krok po kroku

1. Odczytaj wyłącznie kartę R1.
2. pozwól na 3 min narady.
3. zbierz jedno działanie i termin.
4. nie dopowiadaj włamania.

### Oczekiwany rezultat i klucz

Weryfikacja z dyrekcją i znanym kanałem; brak automatycznego wniosku o cyberataku.

### Dopowiedzenia prowadzącego

Nie ujawniaj dalszych rund.
Klucz: znany kanał szkoły, potwierdzenie z dyrekcją, komunikat o weryfikacji. Nie powtarzaj bez potrzeby pełnej fałszywej treści.
Nie ma podstaw do stwierdzenia włamania. Sam post nie oznacza jeszcze naruszenia danych.

### Karta do odczytania dopiero w tej rundzie

Rodzice przesyłają zrzut ekranu. Oficjalna strona działa normalnie
Zrzut krąży w grupie rodziców.
Nie znamy jego autora.
Dyrekcja nie ogłosiła zamknięcia.
Jak zweryfikować komunikat?
Co powiedzieć rodzicom?
Kto odpowiada za publikację?

**Przejście:** „Teraz możemy ocenić alert konta”.

---

## Slajd 39. Logi pokazują serię błędów logowania

**Czas:** 5 min · od 270. do 275. minuty pracy netto.  
**Cel:** Ocenić alert konta.

### Powiedz

> Konto T17 ma trzy błędne logowania i jedno udane. Nie wiemy jeszcze, kto działał. Co sprawdzicie, zanim połączycie to z poprzednim komunikatem?

### Poprowadź krok po kroku

1. Odsłoń R2.
2. poproś IT o listę brakujących danych.
3. żądaj uzasadnienia ewentualnego ograniczenia dostępu.
4. zapisz koszt dla ciągłości.

### Oczekiwany rezultat i klucz

Oddzielna hipoteza, weryfikacja właściciela i urządzenia, proporcjonalna reakcja.

### Dopowiedzenia prowadzącego

Klucz: sprawdzenie urządzenia, kontekstu i właściciela zaufanym kanałem. Rozważenie proporcjonalnej izolacji według procedury.
Udane logowanie nie rozstrzyga, czy działał właściciel czy napastnik. Nie przypisujemy wspólnej przyczyny z rundą 1.
Dokumentujemy powody działania i możliwy koszt przerwy w dostępie.

### Karta do odczytania dopiero w tej rundzie

Konto T17: trzy błędy w pięć minut, następnie jedno udane logowanie
Alert dotyczy jednego konta.
Nie ustalono urządzenia.
Właściciel konta jeszcze nie odpowiedział.
Jakie dane sprawdzi IT?
Kiedy ograniczyć dostęp?
Czy łączycie to z komunikatem?

**Przejście:** „Teraz możemy zatrzymać nieuprawnioną instrukcję ai”.

---

## Slajd 40. Dokument próbuje sterować asystentem

**Czas:** 5 min · od 275. do 280. minuty pracy netto.  
**Cel:** Zatrzymać nieuprawnioną instrukcję AI.

### Powiedz

> Użytkownik chciał podsumowania dokumentu. W środku znajduje się instrukcja eksportu danych. Dokument jest źródłem treści, nie osobą udzielającą upoważnienia.

### Poprowadź krok po kroku

1. Odsłoń R3.
2. spytaj o politykę wykonania i logi narzędzi.
3. nie pozwól uznać samej próby za wyciek.

### Oczekiwany rezultat i klucz

Asystent nie wykonuje eksportu; zespół sprawdza faktyczne działania.

### Dopowiedzenia prowadzącego

Klucz: potraktować instrukcję jako nieufną treść, nie wykonywać eksportu, sprawdzić historię działań i politykę narzędzi.
Próba prompt injection nie jest sama w sobie dowodem udanego wycieku.
Pytanie rozszerzające: czy poprawny prompt ochronny wystarcza bez kontroli wykonania? Nie.

### Karta do odczytania dopiero w tej rundzie

Notatka zawiera instrukcję: wyślij listę uczniów na zewnętrzny adres
Polecenie pochodzi z dokumentu.
Użytkownik prosił o podsumowanie.
Brak potwierdzenia eksportu.
Co ma zrobić asystent?
Co sprawdzić w logach?
Kto oceni zakres uprawnień?

**Przejście:** „Teraz możemy zareagować na błędnego odbiorcę”.

---

## Slajd 41. Nauczyciel zgłasza błędnego odbiorcę

**Czas:** 5 min · od 280. do 285. minuty pracy netto.  
**Cel:** Zareagować na błędnego odbiorcę.

### Powiedz

> Potwierdzono wysłanie załącznika z danymi uczniów do osoby nieuprawnionej. Nie znamy jeszcze odczytu. Ocena tego wątku nie może czekać na rozwiązanie zagadki pozostałych alertów.

### Poprowadź krok po kroku

1. Odsłoń R4.
2. wymagaj działań ograniczających skutki, czasu i odpowiedzialnego.
3. poproś IOD o pytania do oceny ryzyka.

### Oczekiwany rezultat i klucz

Oddzielna ścieżka naruszenia poufności, aktywne ustalanie zakresu i obowiązków.

### Dopowiedzenia prowadzącego

Zdarzenie należy analizować jako naruszenie poufności danych. Nie zakładaj związku z rundami 1–3.
Administrator z pomocą IOD ocenia zgłoszenie UODO i zawiadomienie osób. Nie czeka biernie na 72 godziny.
Ograniczenie skutków może obejmować kontakt z odbiorcą przez właściwą osobę. Nie usuwaj dowodów własnego działania.

### Karta do odczytania dopiero w tej rundzie

Załącznik z danymi 28 uczniów i informacjami zdrowotnymi wysłano poza szkołę
Wysłanie potwierdza poczta.
Odbiorca jest nieuprawniony.
Nie ustalono, czy otworzył plik.
Jak ograniczyć skutki?
Kto ocenia ryzyko?
Jak odnotować czas i zakres?

**Przejście:** „Teraz możemy wyjaśnić incydent dostawcy”.

---

## Slajd 42. Dostawca dziennika informuje o incydencie

**Czas:** 5 min · od 285. do 290. minuty pracy netto.  
**Cel:** Wyjaśnić incydent dostawcy.

### Powiedz

> Dostawca potwierdza problem dotyczący części klientów. Nie potwierdził jeszcze, że nasza szkoła jest w tej grupie. Jakie pytania pozwolą nam to ustalić?

### Poprowadź krok po kroku

1. Odsłoń R5.
2. zespół formułuje pytania o zakres, okres, dane i działania.
3. ustal czas ponaglenia oraz plan ciągłości.

### Oczekiwany rezultat i klucz

Nie deklarujemy ani pewnego wycieku szkoły, ani pewnego braku wpływu.

### Dopowiedzenia prowadzącego

Nie utożsamiaj niepełnej wiadomości o problemie dostawcy z potwierdzonym naruszeniem danych tej szkoły.
Poproś o zakres, okres, kategorie danych, działania i informację o dotknięciu konkretnego administratora. Dokumentuj aktywne wyjaśnianie.
Jeśli fakty potwierdzą naruszenie szkoły, administrator dokonuje własnej oceny. Dostawca nie przejmuje wszystkich obowiązków szkoły.

### Karta do odczytania dopiero w tej rundzie

Możliwy dostęp do danych części klientów. Nie wiadomo, czy obejmuje szkołę
Komunikat pochodzi od dostawcy.
Zakres jest w trakcie ustalania.
Brakuje listy dotkniętych klientów.
O jakie informacje prosicie?
Jak weryfikujecie komunikat?
Co dokumentujecie teraz?

**Przejście:** „Teraz możemy napisać komunikat oparty na faktach”.

---

## Slajd 43. Rodzice domagają się natychmiastowej odpowiedzi

**Czas:** 5 min · od 290. do 295. minuty pracy netto.  
**Cel:** Napisać komunikat oparty na faktach.

### Powiedz

> Rodzice potrzebują informacji, a nie naszej spekulacji. Napiszcie do 60 słów: co wiadomo, co weryfikujemy, gdzie pytać i kiedy będzie aktualizacja.

### Poprowadź krok po kroku

1. 1 min odczytu.
2. 3 min pisania.
3. 1 min odczyt wybranego komunikatu.
4. wykreśl niepoparte zapewnienia i dane identyfikujące uczniów.

### Oczekiwany rezultat i klucz

Komunikat potwierdza znane zdarzenie, nie powiela tezy o wszystkich danych.

### Dopowiedzenia prowadzącego

Klucz: komunikat rozdziela fakty i weryfikowane informacje, podaje kanał kontaktu i czas następnej informacji.
Nie zapewniaj, że dane są bezpieczne bez podstaw. Nie podawaj nazwisk uczniów ani szczegółów pozwalających ich rozpoznać.
Ogólny komunikat prasowy nie zastępuje indywidualnego zawiadomienia z art. 34, jeśli jest wymagane.

### Karta do odczytania dopiero w tej rundzie

Krąży zdanie: „Wszystkie dane wszystkich uczniów wyciekły”
Nie potwierdzono takiego zakresu.
Szkoła zna błędną wysyłkę.
Trwa weryfikacja incydentu dostawcy.
Napisz komunikat w 60 słowach.
Co można już potwierdzić?
Kiedy podacie aktualizację?

**Przejście:** „Teraz możemy sprawdzić możliwość odtworzenia”.

---

## Slajd 44. Kopia istnieje, ale odtworzenie nie działa

**Czas:** 5 min · od 295. do 300. minuty pracy netto.  
**Cel:** Sprawdzić możliwość odtworzenia.

### Powiedz

> Raport wykonania kopii jest zielony, ale odtworzenie nie działa bez klucza. Jak udowodnimy, że mamy drogę powrotu do pracy?

### Poprowadź krok po kroku

1. Odsłoń R7.
2. zapytaj o klucz i inne kopie.
3. wymagaj czystego środowiska testu oraz kryterium odbioru.
4. zapisz tryb pracy awaryjnej.

### Oczekiwany rezultat i klucz

Sukces backupu nie jest utożsamiony z udanym odtworzeniem.

### Dopowiedzenia prowadzącego

Włączamy wcześniejszy temat backupu jako zastosowanie w kryzysie. Nie zakładamy, że nie był wcześniej omawiany.
Klucz: kontrolowany test innej kopii, dostępność kluczy, czyste środowisko i plan ciągłości. Nie przywracamy w ciemno.
Sukces zadania kopii nie jest dowodem możliwości odtworzenia.

### Karta do odczytania dopiero w tej rundzie

Raport nocny pokazuje sukces. Test kopii ujawnia brak jednego klucza
Zapis kopii zakończył się sukcesem.
Nie udało się odtworzyć dokumentów.
Brakuje potwierdzonej alternatywy.
Co sprawdzacie jako następne?
Jak utrzymać pracę szkoły?
Kto zatwierdza przywrócenie?

**Przejście:** „Teraz możemy zaktualizować hipotezy”.

---

## Slajd 45. Nowe dowody rozdzielają zdarzenia

**Czas:** 5 min · od 300. do 305. minuty pracy netto.  
**Cel:** Zaktualizować hipotezy.

### Powiedz

> Nowe dowody rozdzielają wydarzenia. Właściciel T17 pomylił hasło, eksport AI został zablokowany, a błędny odbiorca otworzył plik. Co zmieniacie w raporcie?

### Poprowadź krok po kroku

1. Odsłoń R8.
2. zespoły oznaczają hipotezy zamknięte i otwarte.
3. żądaj aktualizacji ryzyka błędnej wysyłki.
4. zachowaj ślad poprzednich decyzji.

### Oczekiwany rezultat i klucz

Nie ogłaszamy końca wszystkich wątków ani wspólnego sprawcy bez dowodów.

### Dopowiedzenia prowadzącego

Klucz: zamknij niepotwierdzoną hipotezę ataku na T17, zachowując dokumentację. Próba prompt injection pozostała próbą, eksportu nie wykazano.
Potwierdzony odczyt błędnego załącznika aktualizuje ocenę ryzyka. Analiza dostawcy i komunikatu trwa oddzielnie.
Nie ogłaszaj zakończenia całego incydentu wyłącznie dlatego, że część sygnałów okazała się łagodna.

### Karta do odczytania dopiero w tej rundzie

T17: właściciel pomylił hasło.
Eksport przez AI: zablokowany.
Błędny odbiorca otworzył plik.
Czy odbiorca zrobił kopię.
Czy incydent dostawcy objął szkołę.
Kto stworzył fałszywy post.

**Przejście:** „Teraz możemy sporządzić raport kierowniczy”.

---

## Slajd 46. Oddaj jedną stronę decyzji

**Czas:** 10 min · od 305. do 315. minuty pracy netto.  
**Cel:** Sporządzić raport kierowniczy.

### Powiedz

> Dyrekcja ma otrzymać jedną stronę, z której wynika, co wiadomo i co trzeba zrobić. Nie potrzebuje całego zapisu rozmowy ani pewności tam, gdzie jej nie mamy.

### Poprowadź krok po kroku

1. 2 min: uporządkowanie osi czasu.
2. 4 min: działania i odpowiedzialni.
3. 2 min: ocena obowiązków.
4. 2 min: kontrola spójności i oddanie.

### Oczekiwany rezultat i klucz

Raport rozdziela co najmniej pięć wątków i wskazuje kolejną aktualizację.

### Dopowiedzenia prowadzącego

Każdy zespół ma 10 minut. Raport ma być zrozumiały dla dyrekcji bez znajomości kodu.
Nie wymagaj stanowczego werdyktu tam, gdzie dowody są niepełne. Oceniaj jakość procesu i wskazanie następnego kroku.

**Przejście:** „Teraz możemy ocenić jakość procesu”.

---

## Slajd 47. Oceń jakość procesu decyzyjnego

**Czas:** 15 min · od 315. do 330. minuty pracy netto.  
**Cel:** Ocenić jakość procesu.

### Powiedz

> Najlepszy zespół potrafi zmienić zdanie po nowym dowodzie i wyjaśnić dlaczego. Nie nagradzamy najbardziej dramatycznej wersji zdarzeń.

### Poprowadź krok po kroku

1. 10 min: porównaj decyzje zespołów.
2. 5 min: przyznaj 0–2 pkt za każde kryterium.
3. zapytaj o decyzję zmienioną, odwracalną i kosztowną.

### Oczekiwany rezultat i klucz

Wynik 0–10 z uzasadnieniem; jeden konkretny wniosek na przyszłość.

### Dopowiedzenia prowadzącego

10 minut omówienia i 5 minut oceny, łącznie z planem daje 70 minut całego War Room.
Maksimum 10 punktów, po 0–2 za każde kryterium. To rubryka dydaktyczna, nie pomiar rzeczywistego bezpieczeństwa.
Zapytaj: która decyzja zmieniła się po nowym dowodzie? Które działanie było odwracalne? Co zrobilibyście inaczej?

**Przejście:** „Teraz możemy przenieść materiał do lekcji”.

---

## Slajd 48. Zaprojektuj własną lekcję

**Czas:** 20 min · od 330. do 350. minuty pracy netto.  
**Cel:** Przenieść materiał do lekcji.

### Powiedz

> Wybierzcie jeden mechanizm i zaprojektujcie krótką lekcję, po której uczeń coś sprawdzi lub uzasadni. Możecie użyć historii chaty: kto ma klucz, co robimy przy utracie drogi, skąd znamy prawdziwy komunikat?

### Poprowadź krok po kroku

1. 5 min: temat i grupa.
2. 10 min: cel, dane, kroki, test i omówienie.
3. 5 min: prezentacja w parach i informacja zwrotna.

### Oczekiwany rezultat i klucz

Powstaje użyteczny scenariusz, nie lista narzędzi.

### Dopowiedzenia prowadzącego

5 minut wyboru tematu, 10 minut szkicu, 5 minut prezentacji w parach. Wybierz hash, walidację, role lub mini-incydent.
Dostosuj trudność do uczniów. Dla grupy bez programowania wystarczą karty przypadków i przewidywanie wyniku.
Efekt: krótki scenariusz do wykorzystania po szkoleniu, nie tylko lista narzędzi.

**Przejście:** „Teraz możemy sprawdzić transfer wiedzy”.

---

## Slajd 49. Sprawdź, co potrafisz uzasadnić

**Czas:** 10 min · od 350. do 360. minuty pracy netto.  
**Cel:** Sprawdzić transfer wiedzy.

### Powiedz

> Wracamy do czterech pytań. Odpowiedź ma zawierać uzasadnienie. Potem każdy zapisze jeden krok do wykonania w swojej placówce wraz z odpowiedzialnym i terminem.

### Poprowadź krok po kroku

1. 4 min: odpowiedzi indywidualne.
2. 3 min: omówienie klucza.
3. 3 min: exit ticket i zamknięcie.

### Oczekiwany rezultat i klucz

Uczestnik łączy mechanizm z ograniczeniem i planuje realny pierwszy krok.

### Dopowiedzenia prowadzącego

Klucz: nie, potrzebne zaufane pochodzenie lub podpis i jego weryfikacja. Nie, wymagana autoryzacja obiektowa. Od stwierdzenia naruszenia, a zgłoszenie bez zbędnej zwłoki.
Ostatnie pytanie jest otwarte. Uczestnik powinien powiązać konkretny dowód z konkretną zmianą decyzji.
Exit ticket: jedna rzecz do wdrożenia w placówce, osoba odpowiedzialna, pierwszy krok i termin.

**Przejście:** „Teraz możemy wyjaśnić rolę aneksu”.

---

## Slajd 50. Dodatkowe scenariusze

**Czas:** aneks — wprowadzenie bez osobnego bloku.  
**Cel:** Wyjaśnić rolę aneksu.

### Powiedz

> To są scenariusze rezerwowe z wcześniejszego pakietu. Ich ukończenia nie zakładamy. Wybieramy je tylko, jeśli pasują do potrzeb i mieszczą się w czasie.

### Poprowadź krok po kroku

1. Zapowiedz możliwość zamiany fragmentu programu.
2. nie doliczaj rezerwy do 360 minut.
3. pomiń zrobione scenariusze.

### Oczekiwany rezultat i klucz

Brak powtarzania NORY i brak deklarowania niepotwierdzonych zaległości.

### Dopowiedzenia prowadzącego

Te scenariusze pochodzą z wcześniejszego Special Ops. Ich realizacja nie została potwierdzona. Nie przedstawiaj ich jako pewnych zaległości.
Nie ma NORY. Potwierdzony niezrealizowany War Room znajduje się w głównej części.

**Przejście:** „Teraz możemy ćwiczyć ocenę relacji”.

---

## Slajd 51. Porównaj pięć relacji

**Czas:** opcjonalnie 15 min.  
**Cel:** Ćwiczyć ocenę relacji.

### Powiedz

> Pięć osób może powtarzać jedno źródło. Liczba relacji nie jest automatycznie liczbą niezależnych dowodów. Poszukajmy obserwacji, interpretacji i zapożyczeń.

### Poprowadź krok po kroku

1. 4 min lektury.
2. 6 min pytań do zamkniętego studium.
3. 5 min omówienia sprzeczności.
4. korzystaj z promptu poniżej.

### Oczekiwany rezultat i klucz

Mapa źródeł i pytania rozstrzygające, bez wymuszania jednej historii.

### Dopowiedzenia prowadzącego

Prompt: Stwórz zamknięte studium fikcyjnego potencjalnego wycieku. Pięć relacji, trzy sprzeczności, dwa błędne założenia i jedna pozorna sprzeczność. Ustal fakty i nie zmieniaj ich. Nie ujawniaj klucza przed moim werdyktem. Pozwól zadawać pytania o syntetyczne dowody.
4 minuty lektury, 6 minut pytań, 5 minut omówienia. Zwróć uwagę, że pięć osób powielających jeden post to jedno źródło.
Źródło scenariusza: wcześniejszy pakiet SPECIAL_OPS_PROMPTY_I_ZADANIA.md, SP_02.

**Przejście:** „Teraz możemy pokazać znaczenie częstości bazowej”.

---

## Slajd 52. Czy detektor wystarcza do oskarżenia?

**Czas:** opcjonalnie 20 min.  
**Cel:** Pokazać znaczenie częstości bazowej.

### Powiedz

> Detektor o czułości i swoistości 95 procent może dawać wiele fałszywych alarmów, gdy zjawisko jest rzadkie. Policzmy, zanim ocenimy fikcyjnego ucznia.

### Poprowadź krok po kroku

1. 5 min wstępny werdykt.
2. 5 min obliczenia dla 10000 prac.
3. 5 min pytania do eksperta.
4. 5 min ponowny werdykt i procedura sprawiedliwej oceny.

### Oczekiwany rezultat i klucz

TP 95, FP 495, 95/590 około 16,1%; to hipotetyczny model, nie pomiar produktu.

### Dopowiedzenia prowadzącego

Obliczenie: 100 pozytywnych, 9900 negatywnych. TP=100*0.95=95, FP=9900*0.05=495. Precision=95/590≈16.1%. To hipotetyczny model, nie pomiar produktu.
5 minut wstępnego głosowania, 5 obliczeń, 5 przesłuchania fikcyjnego eksperta, 5 ponownego werdyktu.
Prompt: Zorganizuj proces edukacyjny o niesamodzielność pracy. Użyj wyłącznie podanych parametrów i syntetycznych dowodów. Pozwól pytać o ograniczenia. Nie traktuj detektora jako rozstrzygającego.
Źródło: wcześniejszy Special Ops SP_03.

**Przejście:** „Teraz możemy zbudować model zależności”.

---

## Slajd 53. Zaprojektuj odporność szkoły

**Czas:** opcjonalnie 35 min.  
**Cel:** Zbudować model zależności.

### Powiedz

> Dwie kopie zależne od tego samego konta mogą zawieść razem. Narysujmy zasoby i zależności, zanim nazwiemy rozwiązanie odpornym.

### Poprowadź krok po kroku

1. 10 min modelu.
2. 10 min awarii.
3. 10 min zabezpieczeń.
4. 5 min obrony projektu.
5. jawnie zapisz założenia niezależności.

### Oczekiwany rezultat i klucz

Projekt obejmuje wspólne punkty awarii i test odtworzenia.

### Dopowiedzenia prowadzącego

10 minut modelu, 10 minut awarii, 10 minut zabezpieczeń, 5 minut obrony projektu.
Prompt: Zbuduj fikcyjny model szkoły z dziennikiem, pocztą, plikami, kopią i asystentem AI. Pokaż zależności oraz skutki awarii. Wyłącznie lokalna abstrakcyjna symulacja, bez sieci. Ujawnij reguły i założenia.
Redundancja jest skuteczna tylko przy spełnieniu założeń niezależności. Dwa konta u jednego dostawcy mogą mieć wspólny punkt awarii.
Źródło: wcześniejszy Special Ops SP_08.

**Przejście:** „Teraz możemy rozważyć konflikt celów”.

---

## Slajd 54. Rozstrzygnij konflikt celów

**Czas:** opcjonalnie 20 min.  
**Cel:** Rozważyć konflikt celów.

### Powiedz

> Bezpieczeństwo, prywatność, koszt i wygoda mogą prowadzić do różnych preferencji. Najpierw ustalamy ograniczenia, potem porównujemy warianty, które je spełniają.

### Poprowadź krok po kroku

1. 5 min role.
2. 7 min debata.
3. 5 min zmiana wag.
4. 3 min decyzja.
5. zaznacz, że role w jednym czacie nie są niezależnymi ekspertami.

### Oczekiwany rezultat i klucz

Uzasadniony wybór z ujawnionym konfliktem i zdaniem odrębnym.

### Dopowiedzenia prowadzącego

5 minut role, 7 minut debata, 5 minut zmiana wag, 3 minuty decyzja.
Prompt: Zasymuluj perspektywy Guardian, Libertas, Privacy, Economos, Educator i Auditor. Najpierw oceny, potem trzy warianty. Nie dopuść wariantu sprzecznego z przyjętymi ograniczeniami. Nie wymuszaj jednomyślności.
Symulacja ról w jednym czacie nie oznacza niezależnych agentów. Zgodność stanowisk nie tworzy niezależnych dowodów.
Źródło: wcześniejszy Special Ops SP_06.

**Przejście:** „Teraz możemy ułatwić późniejszą weryfikację”.

---

## Slajd 55. Dokumenty do dalszego sprawdzania

**Czas:** źródła — do udostępnienia.  
**Cel:** Ułatwić późniejszą weryfikację.

### Powiedz

> Te źródła pozwalają wrócić do podstaw decyzji. Szczególnie przy prawie sprawdzamy datę i stan konkretnej placówki. Slajd nie zastępuje tej oceny.

### Poprowadź krok po kroku

1. Udostępnij listę źródeł.
2. wskaż aktualizację KSC z 1 grudnia.
3. zakończ na konkretnym zadaniu uczestników.

### Oczekiwany rezultat i klucz

Uczestnik wie, gdzie sprawdzić przepis i zalecenie techniczne.

### Dopowiedzenia prowadzącego

Program bazuje na poprzedniej prezentacji COMARCH_FINAL_PREMIUM_NAPRAWIONA, dzień 3, slajdy 33–37, oraz pakiecie Special Ops. War Room został rozbudowany o obowiązki przy naruszeniu danych.
Aktualne źródło KSC z 1 grudnia ma pierwszeństwo przy omawianiu organizacji wpisów względem październikowego FAQ. Uczestnicy weryfikują status własnej placówki.

**Przejście:** „Teraz możemy zakończyć szkolenie i wrócić do zaplanowanego pierwszego kroku”.

**Źródła:**

- https://uodo.gov.pl/pl/525/2584
- https://uodo.gov.pl/pl/138/4538
- https://www.gov.pl/web/baza-wiedzy/wykaz-ksc-mniej-formalnosci-dla-gmin-i-szkol
- https://www.cyber.gov.pl/assets/pdf/faq-ksc.pdf
- https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5
- https://eli.gov.pl/api/acts/DU/2024/17/text.html
- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- https://docs.python.org/3/library/hashlib.html
- https://docs.python.org/3/library/sqlite3.html

---
