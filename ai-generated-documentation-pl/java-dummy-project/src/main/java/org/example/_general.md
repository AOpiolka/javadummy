![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja ogólna dla pakietu example
Pakiet `example` składa się z dwóch głównych klas, `Client` i `Service`, które współpracują ze sobą w celu dostarczania spersonalizowanych powitań na podstawie długości wprowadzonych imion oraz wykonywania podstawowych sprawdzeń arytmetycznych. Klasa `Client` współdziała z obiektem `Service`, aby określić, czy długość nazwy jest parzysta lub nieparzysta i generować odpowiednie powitania. Klasa `Service` zawiera metody do sprawdzania, czy liczba całkowita jest parzysta (`isEven`) oraz drukowania stwierdzeń na podstawie znaków trzech wprowadzonych liczb całkowitych (`highComplexityMethod`). Wykorzystuje ona podstawowe operacje arytmetyczne i logikę warunkową do wykonywania tych zadań.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` współdziała z obiektem `Service`, aby generować spersonalizowane powitania na podstawie długości wprowadzonego imienia. Sprawdza, czy nazwa nie jest pusta lub null i określa, czy długość nazwy jest parzysta lub nieparzysta w celu zwrócenia powitania wielkimi literami lub oryginalną czcionką.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` dostarcza metody do sprawdzania, czy liczba całkowita jest parzysta (`isEven`) oraz drukowania stwierdzeń na podstawie znaków trzech wprowadzonych liczb całkowitych (`highComplexityMethod`). Wykorzystuje ona podstawowe operacje arytmetyczne i logikę warunkową do wykonywania tych zadań.

---

### Klasa: Client
- **Opis:** Klasa `Client` współdziała z obiektem `Service`, aby generować spersonalizowane powitania na podstawie długości wprowadzonego imienia. Sprawdza, czy nazwa nie jest pusta lub null i określa, czy długość nazwy jest parzysta lub nieparzysta w celu zwrócenia powitania wielkimi literami lub oryginalną czcionką.
- **Metody:**
  - `generateGreeting(String name)`: Generuje spersonalizowane powitanie na podstawie długości wprowadzonego imienia.
    - **Parametry:**
      - `name` (String): Wprowadzone imię do sprawdzenia.
    - **Zwraca:** String: Spersonalizowane powitanie w zależności od długości nazwy.
  - `checkNameValidity(String name)`: Sprawdza, czy wprowadzona nazwa nie jest pusta lub null.
    - **Parametry:**
      - `name` (String): Wprowadzone imię do sprawdzenia.
    - **Zwraca:** boolean: Prawda, jeśli nazwa jest ważna; w przeciwnym razie fałsz.

---

### Klasa: Service
- **Opis:** Klasa `Service` dostarcza metody do sprawdzania, czy liczba całkowita jest parzysta (`isEven`) oraz drukowania stwierdzeń na podstawie znaków trzech wprowadzonych liczb całkowitych (`highComplexityMethod`). Wykorzystuje ona podstawowe operacje arytmetyczne i logikę warunkową do wykonywania tych zadań.
- **Metody:**
  - `isEven(int number)`: Sprawdza, czy wprowadzona liczba całkowita jest parzysta.
    - **Parametry:**
      - `number` (int): Liczba całkowita do sprawdzenia.
    - **Zwraca:** boolean: Prawda, jeśli liczba jest parzysta; w przeciwnym razie fałsz.
  - `highComplexityMethod(int a, int b, int c)`: Drukuje stwierdzenia na podstawie znaków trzech wprowadzonych liczb całkowitych.
    - **Parametry:**
      - `a` (int): Pierwsza liczba całkowita.
      - `b` (int): Druga liczba całkowita.
      - `c` (int): Trzecia liczba całkowita.
    - **Zwraca:** void: Drukuje odpowiednie stwierdzenia na podstawie znaków wprowadzonych liczb.