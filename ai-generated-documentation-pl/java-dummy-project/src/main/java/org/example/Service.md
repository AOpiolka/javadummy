![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczona dokumentacja zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta, natomiast `highComplexityMethod` wyświetla komunikaty na podstawie znaków trzech liczb całkowitych (a, b, c).

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service {
    // Implementacja klasy
}
```
Plik nazywa się `Service.java` i zawiera implementację klasy `Service`.

4. Szczegółowa dokumentacja

   - Funkcja/Metoda 1: isEven(int input)
     - Opis: Sprawdza, czy podana liczba całkowita jest parzysta.
     - Parametry: 
       - `input` (int): Liczba całkowita do sprawdzenia.
     - Wartości zwracane: 
       - boolean: Prawda, jeśli input jest parzysty, w przeciwnym razie fałsz.
     - Ważna logika: Używa operatora modulo (`%`) do określenia, czy input jest podzielny przez 2.

   - Funkcja/Metoda 2: highComplexityMethod(int a, int b, int c)
     - Opis: Wyświetla komunikaty na podstawie znaków trzech liczb całkowitych (a, b, c).
     - Parametry: 
       - `a` (int): Pierwsza liczba całkowita.
       - `b` (int): Druga liczba całkowita.
       - `c` (int): Trzecia liczba całkowita.
     - Wartości zwracane: Brak
     - Ważna logika: Używa zagnieżdżonych instrukcji if-else do sprawdzenia znaków a, b i c oraz wyświetla odpowiednie komunikaty.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawdź, czy input jest podzielny przez 2 za pomocą operatora modulo.
  2. Zwróć prawda, jeśli input jest parzysty (input % 2 == 0), w przeciwnym razie fałsz.

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak 'a':
     - Jeśli a jest 0, wyświetl "a jest dodatnie".
       - Sprawdź znak 'b':
         - Jeśli b > 0, wyświetl "b jest dodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
         - W przeciwnym razie wyświetl "b jest niedodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
     - Jeśli a < 0, wyświetl "a jest ujemne".
       - Sprawdź znak 'b':
         - Jeśli b > 0, wyświetl "b jest dodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
         - W przeciwnym razie wyświetl "b jest niedodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
     - W przeciwnym razie wyświetl "a jest ujemne".
       - Sprawdź znak 'b':
         - Jeśli b > 0, wyświetl "b jest dodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
         - W przeciwnym razie wyświetl "b jest niedodatnie".
           - Sprawdź znak 'c':
             - Jeśli c > 0, wyświetl "c jest dodatnie".
             - W przeciwnym razie wyświetl "c jest niedodatnie".
```