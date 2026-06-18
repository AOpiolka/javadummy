![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### **Zrób to realne.**

---

## **Dokumentacja ogólna pakietu `example`**

Pakiet **`example`** to pakiet narzędziowy napisany w języku **Java**, zaprojektowany w celu demonstracji podstawowych koncepcji programistycznych, takich jak:
- **walidacja danych wejściowych**,
- **logika warunkowa**,
- **wstrzykiwanie zależności**,
- **analiza złożoności kodu**.

Składa się z dwóch głównych klas: **`Client`** oraz **`Service`**, które wspólnie ilustrują, jak strukturyzować proste, ale skuteczne metody utilitarne oraz jak z nimi interagować w architekturze klient-serwer.

Klasa **`Client`** działa jako **generator powitań**, który korzysta z klasy **`Service`**, aby sprawdzić, czy długość podanego ciągu znaków jest parzysta lub nieparzysta. Na tej podstawie formatuje wiadomość powitalną w **wielkich literach** (dla nazw o parzystej długości) lub **małych literach** (dla nazw o nieparzystej długości). Klasa zawiera **walidację danych wejściowych**, aby zapewnić odporność, rzucając wyjątek `IllegalArgumentException`, jeśli podana nazwa jest **`null`** lub pusta. Demonstruje to praktyki **programowania obronnego**, zapewniając, że system działa poprawnie nawet przy nieprawidłowych danych wejściowych.

Klasa **`Service`**, z kolei, oferuje dwie odrębne metody:
1. **`isEven(int input)`**: Prosta metoda utilitarna, która sprawdza, czy liczba całkowita jest parzysta przy użyciu operatora modulo (`%`). Jest to metoda **bezstanowa**, **samowystarczalna** i stanowi podstawowy przykład **funkcji czystej** bez efektów ubocznych.
2. **`highComplexityMethod(int a, int b, int c)`**: Metoda **celowo nadmiernie złożona**, zaprojektowana w celu pokazania **złych praktyk programistycznych**. Wykorzystuje **redundantne zagnieżdżone konstrukcje warunkowe**, aby wyświetlić status pozytywności trzech liczb całkowitych, zawierając przy tym **błąd logiczny**, gdzie gałąź `else` błędnie klasyfikuje wartości dodatnie jako "niepozytywne". Służy jako **przykład antywzorca**, ilustrujący, jak **głęboko zagnieżdżone warunki** oraz **powtarzające się sprawdzania** mogą pogarszać czytelność i utrzymywalność kodu.

Wraz wzięte, te klasy dostarczają **praktycznego, ale edukacyjnego** przykładu:
- **Wstrzykiwania zależności**: Klasa `Client` korzysta z klasy `Service`, demonstrując, jak **odłączać komponenty**, aby poprawić testowalność i modularność.
- **Walidacji danych wejściowych**: Klasa `Client` waliduje dane wejściowe, aby zapobiegać błędom w czasie wykonania, co jest kluczową praktyką w tworzeniu odpornego oprogramowania.
- **Analizy jakości kodu**: Klasa `Service` podkreśla znaczenie **czystego, efektywnego kodu**, kontrastując prostą metodę (`isEven`) z skomplikowaną (`highComplexityMethod`).

Pakiet ten **nie jest wrażliwy na bezpieczeństwo** i przeznaczony jest do celów **edukacyjnych**, szczególnie dla developerów chcących zrozumieć **podstawowe konstrukcje w Javie**, **najlepsze praktyki w strukturze kodu** oraz **częste pułapki w projektowaniu oprogramowania**. Przedstawione przykłady można dostosować do innych języków programowania, z odpowiednikami dla walidacji danych, logiki sprawdzania parzystości oraz konstrukcji warunkowych.

---

## **Spis treści**

- **[Client.md](Client.md)**
  - **Opis**: Dokument ten opisuje klasę **`Client`**, działającą jako generator powitań, który korzysta z klasy **`Service`**, aby sprawdzić, czy długość podanego ciągu znaków jest parzysta lub nieparzysta. Formatuje powitanie w wielkich literach dla nazw o parzystej długości oraz w małych literach dla nazw o nieparzystej długości. Ponadto implementuje **walidację danych wejściowych**, aby zapewnić odporność. Klasa demonstruje **wstrzykiwanie zależności**, **logikę warunkową** oraz **programowanie obronne**, rzucając wyjątki przy nieprawidłowych danych wejściowych. Pseudo-kod oraz odpowiedniki w innych językach programowania pokazują, jak podobną funkcjonalność można zaimplementować w innych środowiskach.

- **[Service.md](Service.md)**
  - **Opis**: Dokument opisuje klasę **`Service`**, klasę utilitarną zawierającą dwie metody: **`isEven(int input)`**, prostą i efektywną metodę sprawdzającą parzystość, oraz **`highComplexityMethod(int a, int b, int c)`**, celowo skomplikowaną metodę, zaprojektowaną w celu pokazania **złych praktyk programistycznych**. Metoda `isEven` stanowi **przykład najlepszych praktyk**, podczas gdy `highComplexityMethod` podkreśla problemy takie jak **redundantne zagnieżdżone warunki**, **błędy logiczne** oraz **niesprawne struktury kodu**. Dokument zawiera pseudo-kod, analizę przypadków brzegowych oraz odpowiedniki w innych językach, aby podkreślić znaczenie **czystego, utrzymywalnego kodu** oraz kontrastować skuteczne i nieskuteczne podejścia programistyczne.