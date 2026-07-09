![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**Capgemini Logo**

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realne.

---
**Nagłówek**
Podana wersja kodu Java definiuje klasę `Client`, która interakcje z instancją `Service` do generowania personalizowanych powitań na podstawie danych użytkownika.

**Nazwa pakietu/modułu**
org.example

**Nazwa klasy/pliku**
Client.java

**Szczegółowa dokumentacja**

### Klasa: Client

#### Metoda: greeting(name)

* **Opis**: Generuje personalizowane powitanie dla podanego nazwy użytkownika. Jeśli nazwa jest null lub pusta, rzuca wyjątek `IllegalArgumentException`.
* **Parametry**:
	+ `name`: Nazwa użytkownika (String)
* **Wartości zwracane**: Zformatowany ciąg zawierający komunikat powitania
* **Ważne logika**:
	1. Sprawdza, czy wejściowa `name` jest null lub pusta i rzuca wyjątek, jeśli tak.
	2. Wywołuje metodę `isEven` instancji `Service`, aby określić, czy długość nazwy jest parzysta.
	3. Formatuje komunikat powitania za pomocą podanej `name`.
	4. Jeśli długość nazwy jest parzysta, konwertuje komunikat powitania do wielkich liter.

### Metoda: Client(Service service)

* **Opis**: Inicjuje nowy instancję klasy `Client` z podaną instancją `Service`.
* **Parametry**:
	+ `service`: Instancja `Service` (Service)
* **Wartości zwracane**: Brak
* **Ważne logika**: Prostym przypisuje dostarczoną instancję `service` do pola klasy.

### Zmienne i struktury danych

* `service`: Odwołanie do instancji `Service`, używane do interakcji z warstwą usług.
* `name`: Nazwa użytkownika, przekazana jako argument metodzie `greeting`.

### Założenia i zależności

* Kod założył, że klasa `Service` jest poprawnie zaimplementowana i dostarcza niezbędnych funkcjonalności do generowania personalizowanych powitań.
* Kod zależy od instancji `Service`, która została prawidłowo zainicjowana przed jej użyciem.

**Pseudo kod**
```
// Klasa: Client

// Metoda: greeting(name)
  1. Sprawdź, czy name jest null lub pusty
    - Jeśli tak, rzuć wyjątek
  2. Pobierz długość nazwy
  3. Wywołaj service.isEven(długość) do sprawdzenia, czy długość jest parzysta
  4. Zformatuj komunikat powitania za pomocą nazwy
  5. Jeśli długość jest parzysta, konwertuj komunikat powitania do wielkich liter
  6. Zwróć zformatowany komunikat powitania

// Metoda: Client(service)
  1. Inicjuj instancję klasy Client z dostarczoną usługą
```
Uwaga, że pseudo kod zawiera tylko niezbędne kroki i nie zawiera żadnych szczegółów implementacyjnych lub specyficznych dla języka programowania.

**Warianty brzegowe i obsługa błędów**

* Metoda `greeting` rzuca wyjątek `IllegalArgumentException`, jeśli wejściowa `name` jest null lub pusta.
* Konstruktor klasy `Client` nie wykonuje żadnej explicitnej obsługi błędów, ale zależy od poprawnego inicjalizowania instancji `Service` do prawidłowego działania.

**Zależności i biblioteki**

Kod korzysta z następujących zależności:

* `org.example.Service`: Wersja usługowa klasy, która dostarcza funkcjonalność do generowania personalizowanych powitań. Równoległe biblioteki w innych językach programowania mogą obejmować:
	+ Java: Użyj podobnej architektury usługi z własną klasą usługową.
	+ Python: Wykorzystaj bibliotekę taką jak Flask lub Django do tworzenia warstwy usługowej.
	+ C++: Zaimplementuj własną klasę usługową za pomocą podobnego wzorca projektowego.

Uwaga, że powyższe biblioteki są tylko sugestiami i mogą nie być dokładnymi zgodności. Szczegóły implementacyjne będą zależeć od wymagań projektu i ograniczeń.