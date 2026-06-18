![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 ### Dokumentacja ogólna dla pakietu example
Ta dokumentacja została wygenerowana na podstawie dostarczonych plików Markdown, zbierając opisy z tych plików. Pakiet example zawiera dwie główne klasy: `Client` i `Service`.

Klasa `Client` przyjmuje obiekt `Service` jako argument konstruktora i oferuje metodę nazwaną `greeting(String name)`. Sprawdza, czy ciąg wejściowy `name` nie jest pusty lub pusty, a następnie wyznacza, czy długość nazwy jest parzysta za pomocą metody `isEven` obiektu `Service`. Jeśli długość nazwy jest parzysta, zwraca witaminkę w wielkich literach; w przeciwnym razie zwraca witaminkę bez zmian.

Klasa `Service` zawiera dwie metody: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta poprzez wyznaczenie reszty z dzielenia przez 2. Metoda `highComplexityMethod` drukuje znaki trzech liczb (a, b i c) aby wskazać ich stosunek do zera.

## Spis Treści
- [Client.md](Client.md)
  - **Opis:** Ten plik zawiera szczegółowe dokumentację dla klasy Client, w tym konstruktora, metody greeting i pseudo kodu. Wyjaśnia, jak klasa Client działa i interakcjonizuje z klasą Service.
- [Service.md](Service.md)
  - **Opis:** Ten dokument zawiera szczegółowe informacje o klasie Service, w tym metodzie isEven i highComplexityMethod funkcji, kluczowych zmiennych, zależności lub założeń, a także pseudo kodu. Wyjaśnia funkcjonalność każdej metody w klasie Service.

### Klient.md
#### Opis:
Ten plik zawiera szczegółowe dokumentację dla klasy Client, w tym konstruktora, metody greeting i pseudo kodu. Wyjaśnia, jak klasa Client działa i interakcjonizuje z klasą Service.
#### Parametry:
- name (String): Ciąg wejściowy do sprawdzenia na długość parzystość.
#### Wartości powrotne:
- String: Zwraca witaminkę w wielkich literach, jeśli długość nazwy jest parzysta; w przeciwnym razie zwraca witaminkę bez zmian.
#### Logika ważna:
Sprawdza, czy ciąg wejściowy `name` nie jest pusty lub pusty, a następnie wyznacza, czy długość nazwy jest parzysta za pomocą metody `isEven` obiektu `Service`. Jeśli długość nazwy jest parzysta, zwraca witaminkę w wielkich literach; w przeciwnym razie zwraca witaminkę bez zmian.
#### Pseudo kod:
```
// Klasa: Client

// Metoda: greeting(String name)
  1. Inicjuje zmienne
  2. Sprawdza, czy name jest poprawny
    - Jeśli nie, rzuca wyjątek
  3. Wyznacza długość nazwy za pomocą metody length()
  4. Sprawdza, czy długość nazwy jest parzysta za pomocą metody isEven obiektu Service
    - Jeśli tak, zwraca witaminkę w wielkich literach
    - W przeciwnym razie zwraca witaminkę bez zmian
```
### Service.md
#### Opis:
Ten dokument zawiera szczegółowe informacje o klasie Service, w tym metodzie isEven i highComplexityMethod funkcji, kluczowych zmiennych, zależności lub założeń, a także pseudo kodu. Wyjaśnia funkcjonalność każdej metody w klasie Service.
#### Parametry:
- input (int): Liczba całkowita do sprawdzenia na parzystość.
- a (int): Pierwsza liczba całkowita do sprawdzenia na swój znak.
- b (int): Druga liczba całkowita do sprawdzenia na swój znak.
- c (int): Trzecia liczba całkowita do sprawdzenia na swój znak.
#### Wartości powrotne:
Brak.
#### Logika ważna:
Sprawdza, czy liczba całkowita jest parzysta poprzez wyznaczenie reszty z dzielenia przez 2. Drukuje znaki trzech liczb (a, b i c) aby wskazać ich stosunek do zera.
#### Pseudo kod:
```
// Klasa: Service

// Metoda: isEven(int input)
  1. Inicjuje zmienne
  2. Sprawdza, czy input jest poprawny
    - Jeśli nie, rzuca wyjątek
  3. Wyznacza, czy input jest parzysta za pomocą operatora modulo (%).
  4. Zwraca wynik

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Inicjuje zmienne
  2. Sprawdza, czy a jest poprawny
    - Jeśli nie, rzuca wyjątek
  3. Wyznacza znak a
  4. Sprawdza, czy b jest poprawny
    - Jeśli nie, rzuca wyjątek
  5. Wyznacza znak b
  6. Sprawdza, czy c jest poprawny
    - Jeśli nie, rzuca wyjątek
  7. Wyznacza znak c
  8. Drukuje znaki a, b i c
```