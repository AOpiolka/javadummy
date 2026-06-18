![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### **Zrób to realne.**

---

### **1. Przegląd**
Plik `Service.java` definiuje klasę utilitarną z dwiema metodami:
1. **`isEven(int input)`**: Prosta metoda sprawdzająca, czy podana liczba całkowita jest parzysta.
2. **`highComplexityMethod(int a, int b, int c)`**: Metoda drukująca status pozytywności trzech liczb całkowitych (`a`, `b` i `c`) z nadmiernie zagnieżdżoną i redundancyjną logiką warunkową. Złożoność metody wynika z powtarzających się sprawdzeń dla `b` i `c`, niezależnie od wartości `a`.

Klasa **nie jest wrażliwa na bezpieczeństwo** i służy jako podstawowy utilitarz do prostych sprawdzeń matematycznych oraz wyświetlania informacji debugowania.

---

### **2. Nazwa pakietu/modułu**
`org.example`

---

### **3. Nazwa klasy/pliku**
`Service.java`

---

### **4. Dokumentacja szczegółowa**

#### **Klasa: `Service`**
- **Cel**:
  Klasa utilitarna oferująca dwie metody:
  - Proste sprawdzanie parzystości (`isEven`).
  - Metodę o nadmiernie skomplikowanej logice (`highComplexityMethod`), która drukuje status pozytywności trzech liczb całkowitych.
- **Zależności**:
  - Brak (klasa samowystarczalna).
- **Zmienne kluczowe**:
  - Brak (klasa bezstanowa).

---

#### **Metoda: `isEven(int input)`**
- **Opis**:
  Sprawdza, czy podana liczba całkowita `input` jest parzysta.
- **Parametry**:
  - `int input`: Liczba całkowita do sprawdzenia pod kątem parzystości.
- **Wartości zwracane**:
  - `boolean`: `true`, jeśli `input` jest parzysta, w przeciwnym razie `false`.
- **Istotna logika**:
  - Wykorzystuje operator modulo (`%`) do sprawdzenia, czy `input % 2 == 0`.
  - Brak walidacji danych (zakłada, że `input` jest liczbą całkowitą; nie obsługuje przypadków brzegowych takich jak `Integer.MIN_VALUE` lub `Integer.MAX_VALUE`).
- **Przypadki brzegowe**:
  - `input = 0` → Zwraca `true` (0 jest liczbą parzystą).
  - `input = Integer.MIN_VALUE` → Poprawnie zwraca `true` (parzysta).
  - `input = Integer.MAX_VALUE` → Poprawnie zwraca `false` (nieparzysta).

---

#### **Metoda: `highComplexityMethod(int a, int b, int c)`**
- **Opis**:
  Drukuje status pozytywności trzech liczb całkowitych (`a`, `b` i `c`) przy użyciu nadmiernie zagnieżdżonej i redundancyjnej logiki warunkowej. Struktura metody jest niepotrzebnie skomplikowana ze względu na powtarzające się sprawdzanie `b` i `c` we wszystkich gałęziach warunku dotyczącego `a`.
- **Parametry**:
  - `int a`: Pierwsza liczba całkowita do oceny.
  - `int b`: Druga liczba całkowita do oceny.
  - `int c`: Trzecia liczba całkowita do oceny.
- **Wartości zwracane**:
  - `void`: Metoda nie zwraca wartości; wyświetla wyniki na konsoli.
- **Istotna logika**:
  - **Redundantne zagnieżdżone warunki**:
    - Metoda najpierw sprawdza wartość `a` (`a == 0`, `a < 0` lub gałąź `else`, która błędnie klasyfikuje `a` jako "niepozytywne" nawet jeśli `a > 0`).
    - W każdej gałęzi warunku dotyczącego `a` sprawdza `b`, a następnie `c`, drukując ich status pozytywności.
    - Gałąź `else` dla `a` jest logicznie błędna (powinna być `a > 0` zamiast domyślnego "niepozytywnego").
  - **Wyświetlanie**:
    - Drukuje komunikaty typu `"a is positive"`, `"b is non-positive"`, itd., w zależności od wartości `a`, `b` i `c`.
- **Przypadki brzegowe**:
  - `a = 0`, `b = 0`, `c = 0` → Drukuje:
    ```
    a is positive
    b is positive
    c is non-positive
    ```
    (Uwaga: `0` nie jest ani dodatnia, ani ujemna, ale metoda traktuje ją jako dodatnią.)
  - `a = -1`, `b = 1`, `c = -1` → Drukuje:
    ```
    a is non-positive
    b is positive
    c is non-positive
    ```
  - `a = 1`, `b = -1`, `c = 1` → **Błąd**: Gałąź `else` błędnie klasyfikuje `a` jako "niepozytywne", mimo że `a > 0`.
- **Błędy**:
  - Gałąź `else` dla `a` jest nieprawidłowa. Powinna być `a > 0` zamiast domyślnego "niepozytywnego".
  - Metoda nie obsługuje przypadków, w których `a`, `b` lub `c` są równe `0` (ani dodatnie, ani ujemne) w sposób elegancki.

---

### **5. Pseudokod**

```
// Klasa: Service

// Metoda: isEven(input)
  1. Sprawdź, czy `input` jest parzysta:
    - Jeśli `input % 2 == 0`:
      - Zwróć `true`
    - W przeciwnym razie:
      - Zwróć `false`

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź wartość `a`:
    - Jeśli `a == 0`:
      - Wydrukuj "a is positive" (Uwaga: 0 nie jest ani dodatnie, ani ujemne)
      - Sprawdź wartość `b`:
        - Jeśli `b > 0`:
          - Wydrukuj "b is positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
        - W przeciwnym razie:
          - Wydrukuj "b is non-positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
    - Jeśli `a < 0`:
      - Wydrukuj "a is non-positive"
      - Sprawdź wartość `b`:
        - Jeśli `b > 0`:
          - Wydrukuj "b is positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
        - W przeciwnym razie:
          - Wydrukuj "b is non-positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
    - W przeciwnym razie: (Błąd: powinno być `a > 0`, ale błędnie klasyfikuje `a` jako "non-positive")
      - Wydrukuj "a is non-positive" (Błędne dla `a > 0`)
      - Sprawdź wartość `b`:
        - Jeśli `b > 0`:
          - Wydrukuj "b is positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
        - W przeciwnym razie:
          - Wydrukuj "b is non-positive"
          - Sprawdź wartość `c`:
            - Jeśli `c > 0`:
              - Wydrukuj "c is positive"
            - W przeciwnym razie:
              - Wydrukuj "c is non-positive"
```

---

### **6. Zależności i biblioteki**
- **Brak zewnętrznych zależności**:
  - Klasa jest samowystarczalna i nie korzysta z żadnych zewnętrznych bibliotek.
- **Równoważne metody w innych językach**:
  - **`isEven(int input)`**:
    - **Python**: `def is_even(input): return input % 2 == 0`
    - **JavaScript**: `function isEven(input) { return input % 2 === 0; }`
    - **C++**: `bool isEven(int input) { return input % 2 == 0; }`
    - **C#**: `public bool IsEven(int input) { return input % 2 == 0; }`
  - **`highComplexityMethod(int a, int b, int c)`**:
    - Ta metoda jest bardzo specyficzna ze względu na swoją redundancyjną logikę. W innych językach można ją zoptymalizować, unikając zagnieżdżonych warunków:
      - **Python**:
        ```python
        def check_positivity(a, b, c):
            print("a is positive" if a > 0 else "a is non-positive")
            print("b is positive" if b > 0 else "b is non-positive")
            print("c is positive" if c > 0 else "c is non-positive")
        ```
      - **JavaScript**:
        ```javascript
        function checkPositivity(a, b, c) {
            console.log(a > 0 ? "a is positive" : "a is non-positive");
            console.log(b > 0 ? "b is positive" : "b is non-positive");
            console.log(c > 0 ? "c is positive" : "c is non-positive");
        }
        ```

---

### **7. Zakładania**
1. Klasa `Service` jest przeznaczona do użytku wewnętrznego lub debugowania, biorąc pod uwagę skomplikowaną i redundancyjną logikę metody `highComplexityMethod`.
2. Metoda `isEven` zakłada standardową arytmetykę liczb całkowitych (brak problemów z przepełnieniem).
3. Metoda `highComplexityMethod` nie waliduje danych wejściowych (np. brak sprawdzania `null` lub przypadków brzegowych takich jak `Integer.MIN_VALUE`).
4. Gałąź `else` w metodzie `highComplexityMethod` zawiera błąd i powinna zostać poprawiona na `a > 0`.
5. Metoda traktuje `0` jako "pozytywne" (co jest nieprawidłowe matematycznie), co może być zamierzone w konkretnych przypadkach użycia.