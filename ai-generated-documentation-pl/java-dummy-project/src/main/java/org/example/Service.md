![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 1. Overview
Kod Java definiuje klasę `Service`, która zawiera dwie metody: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta poprzez wyznaczenie reszty z dzielenia przez 2. Metoda `highComplexityMethod` drukuje znaki trzech liczb (a, b i c) aby wskazać ich stosunek do zera.

2. Nazwa pakietu/modułu
Kod należy do pakietu `org.example`.

3. Dokumentacja szczegółowa
- Klasa/plik: Service.java

   - Funkcja/Metoda 1 (isEven)
     - Opis: Sprawdza, czy liczba całkowita jest parzysta poprzez wyznaczenie reszty z dzielenia przez 2.
     - Parametry:
       - input (int): Liczba całkowita do sprawdzenia na parzystość.
     - Wartości powrotne: Wartość logiczna, która wskazuje, czy liczba całkowita jest parzysta lub nieparzysta.
     - Logika ważna: Używa operatora modulo (%).
   - Funkcja/Metoda 2 (highComplexityMethod)
     - Opis: Drukuje znaki trzech liczb (a, b i c) aby wskazać ich stosunek do zera.
     - Parametry:
       - a (int): Pierwsza liczba całkowita do sprawdzenia na swój znak.
       - b (int): Druga liczba całkowita do sprawdzenia na swój znak.
       - c (int): Trzecia liczba całkowita do sprawdzenia na swój znak.
     - Wartości powrotne: Brak.
     - Logika ważna: Sprawdza znaki a, b i c za pomocą warunków logicznych.
   - Kluczowe zmienne: Brak.
   - Założenia lub zależności zewnętrzne: Nie są założone żadne zależności zewnętrzne ani założenia.

4. Pseudo kod
```
// Klasa: Service

// Metoda: isEven(int input)
  1. Inicjuje zmienne
  2. Sprawdza, czy input jest poprawny
    - Jeśli nie, rzuca wyjątek
  3. Wyznacza, czy input jest parzysta za pomocą operatora modulo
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