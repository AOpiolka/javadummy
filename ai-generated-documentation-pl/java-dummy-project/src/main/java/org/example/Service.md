![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**Logo Capgemini**

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realne.

---
**Nagłówek**
Podana wersja kodu Java definiuje klasę `Service`, która dostarcza dwa metody: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy podany integer jest parzysty, natomiast `highComplexityMethod` wykonuje złożone logikę warunkową na podstawie parametrów wejściowych.

**Nazwa pakietu/modułu**
org.example

**Nazwa klasy/pliku**
Service.java

**Szczegółowa dokumentacja**

### Metoda: isEven(input)

* **Opis**: Sprawdza, czy podany integer jest parzysty.
* **Parametry**:
	+ `input`: Integer do sprawdzenia (int)
* **Wartości zwracane**: Boolean wskazujący, czy input jest parzysty
* **Ważne logika**: Prostym powraca wynik operacji modulo (`input % 2 == 0`)

### Metoda: highComplexityMethod(a, b, c)

* **Opis**: Wykonuje złożoną logikę warunkową na podstawie parametrów wejściowych.
* **Parametry**:
	+ `a`: Pierwszy integer (int)
	+ `b`: Drugi integer (int)
	+ `c`: Trzeci integer (int)
* **Wartości zwracane**: Brak
* **Ważne logika**:
	1. Sprawdza znak `a` i drukuje komunikat odpowiedni.
	2. Jeśli `a` jest dodatnie, sprawdza znak `b` i drukuje komunikat odpowiedni.
	3. Jeśli `b` jest dodatnie, sprawdza znak `c` i drukuje komunikat odpowiedni.
	4. Jeśli którykolwiek z warunków w krokach 1-3 zostanie spełniony, drukuje dodatkowe komunikaty na podstawie znaków `a`, `b` i `c`.

### Zmienne i struktury danych

* Brak zmiennych deklarowanych explicitnie wewnątrz klasy.

### Założenia i zależności

* Kod założył, że parametry wejściowe do metody `highComplexityMethod` są poprawnymi integerami.
* Kod zależy od środowiska uruchomieniowego Java dla podstawowych operacji arytmetycznych.

**Warianty brzegowe i obsługa błędów**

* Metoda `isEven` nie wykonuje żadnej explicitnej obsługi błędów, ale powróci fałsz, jeśli input jest ujemny lub zero.
* Metoda `highComplexityMethod` drukuje komunikaty na podstawie znaków parametrów wejściowych, ale nie rzuca wyjątków dla niepoprawnych danych.

**Zależności i biblioteki**

Kod korzysta z standardowych bibliotek Java dla podstawowych operacji arytmetycznych. Równoległe biblioteki w innych językach programowania mogą obejmować:

* Python: Użyj modułu `math` do operacji modulo.
* C++: Wykorzystaj bibliotekę `<cmath>` do operacji modulo.
* JavaScript: Użyj operatora `%` do operacji modulo.

**Pseudo kod**
```
// Klasa: Service

// Metoda: isEven(input)
  1. Sprawdź, czy input jest parzysty
    - Jeśli tak, zwróć true
    - W przeciwnym wypadku, zwróć fałsz

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź znak a
    - Jeśli dodatni, drukuj "a jest dodatnie"
    - W przeciwnym wypadku, drukuj "a jest nieodpowiedzialne"
      2. Sprawdź znak b
        - Jeśli dodatni, drukuj "b jest dodatnie"
          3. Sprawdź znak c
            - Jeśli dodatni, drukuj "c jest dodatnie"
            - W przeciwnym wypadku, drukuj "c nieodpowiedzialne"
        - Jeśli nieodpowiedzialne, drukuj "b nieodpowiedzialne"
          4. Sprawdź znak c
            - Jeśli dodatni, drukuj "c jest dodatnie"
            - W przeciwnym wypadku, drukuj "c nieodpowiedzialne"
      2. Jeśli a nieodpowiedzialne, powtórz kroki 1-4
```
Uwaga, że pseudo kod zawiera wszystkie zidentyfikowane warianty brzegowe i szczegóły z oryginalnego kodu. Format przestrzega określonych wytycznych, używając punktów kropkowanych dla każdego kroku, odcięcia dla kroków zagnieżdżonych oraz spójne terminologii w całym tekście.