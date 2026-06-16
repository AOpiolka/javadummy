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