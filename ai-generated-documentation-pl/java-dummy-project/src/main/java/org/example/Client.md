![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
Oto profesjonalny przekład dokumentacji na język polski, zachowujący oryginalną strukturę i precyzję techniczną:

---

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### **Zrób to realne.**

---

### **1. Przegląd**
Plik `Client.java` definiuje prostą klasę klienta, która współpracuje z obiektem `Service` w celu wygenerowania wiadomości powitalnej. Formatowanie wiadomości zależy od długości wprowadzonego `name`:
- Jeśli długość `name` jest **parzysta**, wiadomość jest zwracana **wielkimi literami**.
- Jeśli długość jest **nieparzysta**, wiadomość jest zwracana **małymi literami** (domyślnie).
- Klasa zawiera walidację danych, aby upewnić się, że `name` nie jest **null** ani pusty.

Plik ten **nie jest wrażliwy na bezpieczeństwo**, ale demonstruje podstawową walidację danych oraz logikę warunkową.

---

### **2. Nazwa pakietu/modułu**
`org.example`

---

### **3. Nazwa klasy/pliku**
`Client.java`

---

### **4. Dokumentacja szczegółowa**

#### **Klasa: `Client`**
- **Cel**: Klasa klienta, która wykorzystuje `Service` do generowania wiadomości powitalnej na podstawie długości wprowadzonego imienia.
- **Zależności**:
  - Klasa `Service` (założone, że jest zdefiniowana gdzie indziej, z metodą `isEven(int)`).
- **Zmienne kluczowe**:
  - `private final Service service`: Niezmienna referencja do obiektu `Service`, używana do sprawdzania, czy liczba jest parzysta.

---

#### **Konstruktor: `Client(Service service)`**
- **Opis**:
  Inicjalizuje nową instancję `Client` z zależnością `Service`.
- **Parametry**:
  - `Service service`: Obiekt `Service`, który zostanie wstrzyknięty do sprawdzania parzystości długości.
- **Wartości zwracane**: Brak (konstruktor).
- **Istotna logika**:
  - Pole `service` jest oznaczane jako `final`, co zapewnia jego niezmienność po utworzeniu.

---

#### **Metoda: `greeting(String name)`**
- **Opis**:
  Generuje wiadomość powitalną dla podanego `name`. Jeśli długość `name` jest parzysta, wiadomość jest zwracana **wielkimi literami**; w przeciwnym razie – **małymi literami**.
- **Parametry**:
  - `String name`: Imię do powitania. Nie może być **null** ani pustym.
- **Wartości zwracane**:
  - `String`: Sformatowana wiadomość ("Hello, {name}") w **wielkich literach**, jeśli długość `name` jest parzysta, w przeciwnym razie w **małych literach**.
- **Istotna logika**:
  - **Walidacja danych**:
    - Rzuca wyjątek `IllegalArgumentException`, jeśli `name` jest **null** lub pusty.
  - **Sprawdzanie parzystości**:
    - Wykorzystuje `service.isEven(name.length())`, aby określić, czy długość `name` jest parzysta.
    - Zwraca wiadomość w **wielkich literach**, jeśli długość jest parzysta; w przeciwnym razie zwraca ją w **małych literach** (domyślnie).
- **Przypadki brzegowe**:
  - `name` jest **null** → Rzuca `IllegalArgumentException`.
  - `name` jest pusty (`""`) → Rzuca `IllegalArgumentException`.
  - `name` składa się z **jednego znaku** (długość nieparzysta) → Zwraca wiadomość w małych literach.
  - `name` składa się z **dwóch znaków** (długość parzysta) → Zwraca wiadomość w wielkich literach.

---

### **5. Pseudokod**

```
// Klasa: Client

// Konstruktor: Client(service)
  1. Zapisz podany `service` w polu `service` (niezmienne).

// Metoda: greeting(name)
  1. Walidacja danych:
    - Jeśli `name` jest **null** lub pusty:
      - Rzuć wyjątek z komunikatem: "'name' nie może być null ani pusty".
  2. Sprawdź, czy długość `name` jest parzysta:
    - Wykorzystaj `service.isEven(name.length())`, aby określić parzystość.
  3. Sformatuj wiadomość:
    - Ustaw `greeting` jako "Hello, {name}" (z `name` jako placeholderem).
  4. Zastosuj transformację wielkości liter:
    - Jeśli długość jest parzysta:
      - Przekształć `greeting` na wielkie litery i zwróć.
    - W przeciwnym razie:
      - Zwróć `greeting` bez zmian (małe litery domyślnie).
```

---

### **6. Zależności i biblioteki**
- **Klasa `Service`**:
  - Zakłada się, że jest to klasa niestandardowa lub zewnętrzna z metodą `isEven(int)`, która zwraca `true`, jeśli liczba jest parzysta, w przeciwnym razie `false`.
  - Ekwiwalenty w innych językach:
    - **Python**: Wykorzystaj `math.is_even` (nie jest wbudowany; należy zaimplementować samodzielnie) lub `num % 2 == 0`.
    - **JavaScript**: Wykorzystaj `num % 2 === 0`.
    - **C++**: Wykorzystaj `num % 2 == 0`.
    - **C#**: Wykorzystaj `num % 2 == 0`.
- **Walidacja danych**:
  - Wyjątek `IllegalArgumentException` jest specyficzny dla Javy. Ekwiwalenty:
    - **Python**: `raise ValueError("name nie może być null ani pusty")`.
    - **JavaScript**: `throw new Error("name nie może być null ani pusty")`.
    - **C++**: `throw std::invalid_argument("name nie może być null ani pusty");`.

---

### **7. Zakładania**
1. Klasa `Service` istnieje i zapewnia metodę `isEven(int)`, która zwraca `true`, jeśli liczba jest parzysta, w przeciwnym razie `false`.
2. Obiekt `Service` jest **wątkobezpieczny** lub używany w kontekście **jednowątkowym** (nie ma widocznej synchronizacji).
3. Metoda `formatted()` (Java 15+) jest używana do interpolacji łańcuchów. W starszych wersjach Javy użyto by `String.format("Hello, %s", name)`.

---