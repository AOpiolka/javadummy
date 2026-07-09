![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**Logo Capgemini**

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realne.

---
## Ogólna dokumentacja dla pakietu przykładowego

Pakiet przykładowy jest kompleksową kolekcją klas Java, w tym `Klient` i `Usługa`, zaprojektowaną do dostarczania personalizowanych powitań na podstawie wejścia użytkownika. Podstawowa funkcjonalność pakietu opiera się na interakcji między tymi dwoma klasami, wykorzystując architekturę usługową do generowania dostosowanych komunikatów.

W swojej podstawowej formie klasa `Klient` pełni rolę interfejsu pomiędzy użytkownikiem a instancją klasy `Usługa`, odpowiedzialną za generowanie personalizowanych powitań. To osiągnięto poprzez metodę `powitanie(imię)`, która przyjmuje imię użytkownika jako wejście i zwraca formatowany komunikat powitalny. Logika tej metody polega na sprawdzeniu, czy wprowadzone imię jest null lub puste, w takim przypadku rzucając wyjątek. Następnie wywołuje metodę `isEven` instancji klasy `Usługa`, aby określić, czy długość imienia jest parzysta. Jeśli długość jest parzysta, metoda konwertuje komunikat powitalny na wielkie litery.

Klasa `Klient` zawiera również konstruktor inicjalizujący nową instancję z podaną instancją klasy `Usługa`. Dzięki temu umożliwia się łatwe interakcje między warstwami klienta i usług.

Z drugiej strony klasa `Usługa` dostarcza dwóch głównych metod: `isEven(input)` i `highComplexityMethod(a, b, c)`. Pierwsza z nich sprawdza, czy dany integer jest parzysty poprzez prostą operację modulo (`input % 2 == 0`). Druga wykona skomplikowaną logikę warunkową na podstawie parametrów wejściowych, sprawdzając znaki `a`, `b` i `c` do drukowania komunikatów odpowiednich.

Architektura pakietu opiera się głównie na wzorcu architektury usługowej, gdzie klasa `Usługa` zawiera logikę biznesową dla generowania personalizowanych powitań. Ten podejście umożliwia elastyczność i skalowalność w obsłudze różnych wejść użytkownika i scenariuszy.

Podczas tworzenia pakietu zwrócono uwagę na przypadki brzegowe i obsługę błędów. Metoda `powitanie` rzuca wyjątek, jeśli wprowadzone imię jest null lub puste, podczas gdy metoda `highComplexityMethod` drukuje komunikaty na podstawie znaków parametrów wejściowych bez rzuconia wyjątków dla niepoprawnych danych.

Zależności i biblioteki pakietu opierają się na standardowe biblioteki Java dla podstawowych operacji arytmetycznych. Równoległe biblioteki w innych językach programowania mogą obejmować:

* Python: Użyj modułu `math` do operacji modulo.
* C++: Wykorzystaj bibliotekę `<cmath>` do operacji modulo.
* JavaScript: Użyj operatora `%` do operacji modulo.

## Spis treści

- [Klient.md](Client.md)
  - **Opis:** Ten plik zawiera szczegółową dokumentację klasy `Klient`, w tym jej metod i zmiennych. Oferuje kompleksowe zrozumienie, jak klient interakcje z warstwą usług do generowania personalizowanych powitań.
- [Usługa.md](Service.md)
  - **Opis:** Ten dokument opisuje funkcjonalność klasy `Usługa`, szczegółowo opisując jej metody i logikę dla generowania personalizowanych powitań. Służy jako przewodnik do architektury usługowej użytej w pakiecie.

Uwaga: Powyższy wynik został wygenerowany na podstawie dostarczonych plików Markdown (`Client.md` i `Service.md`) i spełnia określone wytyczne dotyczące struktury i treści.