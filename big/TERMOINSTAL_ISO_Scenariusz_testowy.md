# SYNAPSE X | TERMOINSTAL ISO Agent
## Scenariusz testowy i prezentacja Etapu I

**Wersja agenta:** 1.0.0  
**Autor:** Marcin Albiniak / SYNAPSE X  
**Czas prezentacji:** maksymalnie 30 minut  
**Wtyczka:** [SYNAPSE X | TERMOINSTAL ISO Agent](https://chatgpt.com/plugins/plugins_6b2469f3b94c8191917bbde7012dc1af)

Uruchom wtyczkę i załącz paczkę dokumentacji TERMOINSTAL. Wykonuj prompty w jednej rozmowie, w podanej kolejności.

### Test 1 — Gotowość środowiska

```text
Sprawdź gotowość środowiska wykonawczego. Uruchom niezależny silnik Python TERMOINSTAL ISO, podaj jego wersję i sprawdź kompletność załączonej paczki dokumentacji. Wskaż dostępne izometryki.
```

### Test 2 — Analiza pojedynczego izometryku

```text
Wybierz rysunek PIP-ISO-0001-R02 dotyczący instalacji 01NDZ10BR001. Zidentyfikuj instalację, rewizję oraz wszystkie tabele materiałowe. Przedstaw odczyt danych wraz ze wskazaniem źródeł.
```

### Test 3 — Zestawienie materiałowe

```text
Wygeneruj kompletne zestawienie materiałowe dla tego izometryku. Uwzględnij rury, kolana, kołnierze, uszczelki, zestawy śrub i podpory. Podaj wymiary, gatunki materiałów, normy, jednostki oraz ilości.
```

### Test 4 — Analiza spoin

```text
Odczytaj listę spoin z analizowanego izometryku. Podaj ich liczbę w podziale na średnice nominalne i typy spoin. Wskaż źródło każdej pozycji.
```

### Test 5 — Kontrola wiarygodności

```text
Przeprowadź audyt wyników. Wskaż niejednoznaczne odczyty, potencjalne duplikaty, brakujące parametry i pozycje wymagające decyzji kosztorysanta. Nie uzupełniaj braków na podstawie domysłów.
```

### Test 6 — Analiza wielu izometryków

```text
Przeanalizuj cztery izometryki PORR: PIP-ISO-0001-R02, PIP-ISO-0002-R03, PIP-ISO-0003-R02 oraz PIP-ISO-0004-R03. Przygotuj osobne zestawienia dla każdej instalacji oraz zbiorcze zestawienie materiałowe projektu.
```

### Test 7 — Porównanie z dokumentacją referencyjną

```text
Porównaj uzyskane zestawienie zbiorcze PORR z arkuszem referencyjnym PIP-LST-0001-R02. Wskaż pozycje zgodne, różnice ilościowe, braki oraz możliwe przyczyny rozbieżności. Nie modyfikuj danych odczytanych z rysunków.
```

### Test 8 — Generowanie dokumentacji wynikowej

```text
Wygeneruj za pomocą niezależnego silnika Python plik XLSX zawierający zestawienia materiałowe poszczególnych instalacji, zestawienie zbiorcze projektu, listy spoin, porównanie referencyjne i audyt. Dołącz raport HTML oraz dane JSON.
```

---

## Wyniki kontrolne dla prowadzącego

Nie podawaj ich agentowi przed testem. Są to wyniki wcześniejszego pilotażu, a nie niezależnie zatwierdzony przedmiar kosztorysanta.

| Parametr | Wynik dotychczasowego pilotażu |
|---|---:|
| Pozycje materiałowe izometryku 01NDZ10BR001 | 10 |
| Pozycje z listy spoin | 14 |
| Długość rur według BOM | 20,1 m |
| Porównywalne pozycje zbiorcze PORR | 16 |
| Pozycje zgodne ilościowo | 13 |
| Rozbieżności ilościowe | 3 |

Zgodność 13/16 dotyczy wyłącznie porównywalnych kluczy, bez tolerancji, i nie stanowi miary całkowitej skuteczności agenta. Zakres referencji wymaga potwierdzenia. Pozycje spoin wymagają potwierdzenia unikalności fizycznej.

## Plan spotkania (30 minut)

- 0–3 min: cel biznesowy.
- 3–7 min: architektura wtyczki i niezależnego silnika.
- 7–15 min: demonstracja testów 1–5 na jednym dokumencie.
- 15–22 min: wyniki przygotowanych wcześniej testów 6–8.
- 22–26 min: audyt, niepewność i rola kosztorysanta.
- 26–30 min: warunki odbioru Etapu I oraz dalszy rozwój.

Przed spotkaniem sprawdź faktyczne uruchomienie silnika we wtyczce. Przygotuj wcześniej Excel i raport HTML z pilotażu jako plan awaryjny. Nie deklaruj wykonania obliczeń przez niezależny silnik bez potwierdzenia jego uruchomienia.
