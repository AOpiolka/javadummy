![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### **Zrób to realne.**

---

# **1. Przegląd**
Plik **`pom.xml`** to **Maven Project Object Model (POM)** – plik konfiguracyjny projektu w języku **Java** o nazwie **"dummy-java-project"**. Określa on:
- **Metadane projektu** (group ID, artifact ID, wersja).
- **Ustawienia kompilatora Java** (wersja źródłowa/target: **Java 17**).
- **Zależności dla testów** (JUnit 5, Mockito, AssertJ).
- **Konfigurację budowania**, w tym **Surefire Plugin** do uruchamiania testów.

Projekt **nie jest wrażliwy na bezpieczeństwo**, ale skupia się na **testowaniu jednostkowym** przy użyciu nowoczesnych narzędzi i frameworków w Javie.

---

# **2. Narzędzie do Budowania**
**Maven** (Apache Maven)
- Narzędzie do automatyzacji budowania i zarządzania zależnościami w projektach **Java**.
- Używa pliku **`pom.xml`** do definiowania struktury projektu, zależności oraz cyklu życia budowania.

---

# **3. Nazwa Skryptu/Pliku**
`pom.xml`
- Standardowy plik konfiguracyjny Maven.

---

# **4. Dokumentacja Szczegółowa**

---

### **Rozdział/Zadanie 1: Metadane Projektu**
#### **Opis**
Definiuje podstawowe identyfikatory i wersjonowanie projektu.
- **`groupId`**: Logiczna grupa dla projektu (`org.example`).
- **`artifactId`**: Nazwa projektu (`dummy-java-project`).
- **`version`**: Wersja projektu (`1.0-SNAPSHOT`, wskazująca na wersję rozwojową).

#### **Parametry**
| Parametr          | Wartość                     | Cel                                                                 |
|-------------------|-----------------------------|--------------------------------------------------------------------|
| `groupId`         | `org.example`               | Unikalny identyfikator grupy projektu.                             |
| `artifactId`      | `dummy-java-project`        | Nazwa artefaktu projektu.                                          |
| `version`         | `1.0-SNAPSHOT`              | Numer wersji (SNAPSHOT oznacza niestabilną wersję rozwojową).       |
| `modelVersion`    | `4.0.0`                     | Wersja modelu POM Maven (standard dla Maven 3+).                    |

#### **Istotna Logika**
- Brak skomplikowanej logiki; czysto deklaratywne metadane.
- Wersje **`SNAPSHOT`** powodują, że Maven częściej sprawdza dostępność aktualizacji.

---

### **Rozdział/Zadanie 2: Właściwości (Properties)**
#### **Opis**
Definiuje zmienne do ponownego użycia dla wersji kompilatora i zależności.
- **`maven.compiler.source`/`target`**: Ustawia **Java 17** jako wersję źródłową i docelową.
- **`project.build.sourceEncoding`**: Gwarantuje kodowanie UTF-8 dla plików źródłowych.
- **`junit.jupiter.version`**: Wersja JUnit Jupiter (używana w zależnościach).

#### **Parametry**
| Właściwość                          | Wartość  | Cel                                                                 |
|-------------------------------------|----------|--------------------------------------------------------------------|
| `maven.compiler.source`             | `17`     | Wersja kompatybilności źródła Java.                                |
| `maven.compiler.target`             | `17`     | Wersja kompatybilności bajtkodu Java.                              |
| `project.build.sourceEncoding`      | `UTF-8`  | Kodowanie znaków dla plików źródłowych.                            |
| `junit.jupiter.version`              | `5.10.0` | Wersja JUnit Jupiter (używana w zależnościach testowych).           |

#### **Istotna Logika**
- **Java 17** zapewnia dostęp do nowoczesnych funkcji języka (np. bloki tekstowe, klasy uszczelnione).
- **UTF-8** eliminuje problemy związane z kodowaniem w plikach źródłowych.
- **Zmienne wersji** centralizują zarządzanie zależnościami, ułatwiając aktualizacje.

---

### **Rozdział/Zadanie 3: Zależności**
#### **Opis**
Lista zewnętrznych bibliotek wymaganych przez projekt.
- Wszystkie zależności są **o zakresie `test`**, co oznacza, że są dostępne tylko podczas **kompilacji i wykonania testów**.
- Zawiera:
  - **JUnit 5** (framework testowy).
  - **Mockito** (biblioteka do tworzenia mocków w testach jednostkowych).
  - **AssertJ** (fluentne asercje dla czytelniejszych testów).

#### **Parametry**
| Grupa ID Zależności          | Artifact ID               | Wersja   | Zakres   | Cel                                                                 |
|-----------------------------|---------------------------|----------|----------|--------------------------------------------------------------------|
| `org.mockito`               | `mockito-core`            | `5.6.0`  | `test`   | Główna biblioteka Mockito do tworzenia obiektów mock.               |
| `org.assertj`               | `assertj-core`            | `3.24.2` | `test`   | Fluentne asercje do pisania czytelnych warunków testowych.         |
| `org.junit.jupiter`          | `junit-jupiter-engine`    | `5.10.0` | `test`   | Silnik testowy JUnit 5 (uruchamia testy).                          |
| `org.junit.jupiter`          | `junit-jupiter-api`       | `5.10.0` | `test`   | API JUnit 5 (anotacje, asercje).                                    |
| `org.mockito`               | `mockito-junit-jupiter`   | `5.6.0`  | `test`   | Rozszerzenie Mockito dla JUnit 5 (integracja z JUnit 5).           |

#### **Istotna Logika**
- **Zależności o zakresie `test`** zapewniają, że nie będą one włączone do ostatecznego artefaktu (tylko do testów).
- **JUnit 5** jest podzielony na:
  - `junit-jupiter-api`: Anotacje i podstawowe asercje.
  - `junit-jupiter-engine`: Silnik testowy.
- **Mockito-JUnit-Jupiter** łączy Mockito z modelem rozszerzeń JUnit 5.

#### **Przypadki Brzegowe**
- Jeśli brakuje którejś zależności, Maven nie skompiluje lub nie uruchomi testów.
- Niekompatybilne wersje (np. Mockito i JUnit 5) mogą powodować błędy w czasie wykonania.

---

### **Rozdział/Zadanie 4: Konfiguracja Budowania**
#### **Opis**
Konfiguruje **cykl życia budowania** oraz **wtyczki**.
- Obecnie zdefiniowana jest tylko **wtyczka Surefire** (domyślna wersja `3.0.0`).
- **Surefire Plugin** uruchamia testy jednostkowe podczas fazy `test` w procesie budowania Maven.

#### **Parametry**
| Grupa ID Wtyczki               | Artifact ID               | Wersja | Cel                                                                 |
|-------------------------------|---------------------------|--------|--------------------------------------------------------------------|
| `org.apache.maven.plugins`    | `maven-surefire-plugin`   | `3.0.0`| Uruchamia testy jednostkowe przy użyciu JUnit lub TestNG.           |

#### **Istotna Logika**
- **Domyślne zachowanie**: Surefire Plugin automatycznie odkrywa i uruchamia testy w katalogu `src/test/java`.
- **Brak konfiguracji niestandardowych**: Używa ustawień domyślnych (np. klasy testowe o nazwie `*Test.java`).
- **Kolejność wykonania testów**: Domyślnie testy uruchamiane są w kolejności alfabetycznej.

#### **Przypadki Brzegowe**
- Jeśli nie zostaną znalezione żadne testy, Maven pomija fazę testową, ale nie kończy się błędem.
- Niestandardowe konfiguracje testów (np. wykonanie równoległe) wymagają jawnych ustawień wtyczki.

---

# **5. Wersja Języka**
- **Java 17** (tak jak określono w `maven.compiler.source` i `maven.compiler.target`).
- Wymaga **JDK 17+** do kompilacji i uruchamiania projektu.

---

# **6. Wersje Zależności**
| Zależność               | Wersja  |
|-------------------------|---------|
| JUnit Jupiter           | 5.10.0  |
| Mockito                 | 5.6.0   |
| AssertJ                 | 3.24.2  |
| Wtyczka Maven Surefire  | 3.0.0   |

---

# **7. Pseudo Kod**
```
START Proces Budowania Maven dla "dummy-java-project"

// ===== 1. ŁADOWANIE METADANYCH PROJEKTU =====
ŁADUJ metadane projektu:
    - groupId = "org.example"
    - artifactId = "dummy-java-project"
    - version = "1.0-SNAPSHOT"
    - modelVersion = "4.0.0"

// ===== 2. ZASTOSOWANIE WŁAŚCIWOŚCI =====
USTAWIENIA kompilatora:
    - source = Java 17
    - target = Java 17
    - sourceEncoding = UTF-8

USTAWIENIA wersji zależności:
    - junit.jupiter.version = "5.10.0"

// ===== 3. ROZWIĄZYWANIE ZALEŻNOŚCI =====
ROZWIĄŻ testowe zależności:
    - Mockito Core (5.6.0) [zakres test]
    - AssertJ Core (3.24.2) [zakres test]
    - JUnit Jupiter API (5.10.0) [zakres test]
    - JUnit Jupiter Engine (5.10.0) [zakres test]
    - Mockito JUnit Jupiter (5.6.0) [zakres test]

JEŚLI brakuje którejś zależności:
    - KOŃCZ budowanie z błędem "Błąd rozpoznawania zależności"
KONIEC JEŚLI

// ===== 4. KONFIGURACJA WTYCZEK BUDOWANIA =====
KONFIGURUJ wtyczkę Surefire (3.0.0):
    - Domyślny silnik testowy dla JUnit 5
    - Odkrywanie testów: src/test/java/*
    - Kolejność wykonania testów: Domyślnie alfabetyczna

// ===== 5. FAZY BUDOWANIA =====
// Faza: KOMPILACJA
KOMPILUJ kod źródłowy główny (src/main/java) przy użyciu kompilatora Java 17
JEŚLI kompilacja nie powiedzie się:
    - KOŃCZ budowanie z błędem "Błędy kompilacji"
KONIEC JEŚLI

// Faza: TEST
ODKRYJ klasy testowe w src/test/java/
DLA każdej klasy testowej:
    - INSTANCJUJ silnik testowy JUnit 5
    - ŁADUJ Mockito i AssertJ dla asercji testowych
    - URUCHOM wszystkie metody testowe w klasie
    - ZAPAMIĘTAJ wyniki testów (sukces/porażka/błędy)
KONIEC DLA

JEŚLI któryś test nie powiedzie się:
    - KOŃCZ budowanie z błędem "Błędy w testach"
    - WYŚWIETL szczegółowe raporty testowe
INACZEJ:
    - SUKCES budowania
    - GENERUJ raporty testowe (katalog surefire-reports)
KONIEC JEŚLI

// Faza: PACKAGING (Opcjonalnie)
JEŚLI budowanie się powiedzie:
    - PACKUJ projekt do JAR/WAR (domyślnie JAR)
KONIEC JEŚLI

KOŃCZ Proces Budowania Maven
```

---

# **8. Ekwiwalenty Wtyczek i Zależności**
| Wtyczka/Zależność Maven       | Ekwiwalent w Gradle                          | Ekwiwalent w npm (Node.js)                     | Ekwiwalent w Innych Narzędziach               |
|-------------------------------|---------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| **Wtyczka Maven Surefire**    | Zadanie `test` (domyślne w Gradle)           | `jest` lub `mocha` (silniki testowe Node.js)   | pytest (Python), TestNG (Java)                 |
| **JUnit 5**                   | `testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'` | `jest` lub `@jest/globals`                   | pytest (Python), TestNG (Java)                 |
| **Mockito**                   | `testImplementation 'org.mockito:mockito-core:5.6.0'` | `sinon` lub `jest.mock()`                     | Mockito (Python), Mock (Ruby)                  |
| **AssertJ**                   | `testImplementation 'org.assertj:assertj-core:3.24.2'` | `chai` (Node.js)                              | Hamcrest (Java), asercje pytest (Python)       |
| **Wtyczka Maven Compiler**    | `sourceCompatibility = 17` i `targetCompatibility = 17` | N/A (Node.js używa silnika V8)                 | javac (Java), pyc (Python)                     |

---

# **9. Zakładania**
1. **JDK 17+** jest zainstalowany i dostępny w **PATH**.
2. **Maven 3.6.3+** jest używany (obsługuje Java 17).
3. **Testy spełniają konwencje**:
   - Znajdują się w katalogu `src/test/java/`.
   - Nazywane są `*Test.java` (domyślne dla Surefire).
4. **Brak niestandardowych konfiguracji testów** (np. wykonanie równoległe, niestandardowe raporty).
5. **Zależności są kompatybilne**:
   - Mockito 5.6.0 jest kompatybilny z JUnit 5.10.0.
   - Brak konfliktujących zależności przechodnich.

---
### **Podsumowanie Kluczowe**
- Ten plik `pom.xml` konfiguruje projekt **Java 17** z **JUnit 5**, **Mockito** i **AssertJ** do testowania.
- **Wtyczka Surefire** obsługuje domyślne uruchamianie testów.
- **Brak zależności produkcyjnych** (wszystkie o zakresie `test`).
- Istnieją ekwiwalenty konfiguracji w **Gradle**, **npm** i innych narzędziach budowania.