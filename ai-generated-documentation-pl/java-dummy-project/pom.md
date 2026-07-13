![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczona dokumentacja zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Dokumentacja dla pliku `pom.xml` projektu "dummy-java-project"

Opis: Plik `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora oraz framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.

## Spis treści
- [1. Przegląd](#1-przeglad)
- [2. Narzędzie budowania](#2-narzdzie-budowania)
- [3. Nazwa skryptu/pliku](#3-nazwa-skryptu-pliku)
- [4. Dokumentacja szczegółowa](#4-dokumentacja-szczegowaa)
  - [Zadanie 1: Konfiguracja projektu](#zadanie-1-konfiguracja-projektu)
  - [Zadanie 2: Konfiguracja właściwości](#zadanie-2-konfiguracja-waaaciw)
  - [Zadanie 3: Zarządzanie zależnościami](#zadanie-3-zarzdzanie-zaleanociami)
  - [Zadanie 4: Konfiguracja budowania](#zadanie-4-konfiguracja-budowania)
- [5. Wersja języka](#5-wersja-jzyka)
- [6. Wersje zależności](#6-wersje-zaleanoeci)
- [7. Pseudokod](#7-pseudokod)
- [8. Odpowiedniki zależności i wtyczek](#8-odpowiedniki-zaleanoeci-i-wtyczek)

---

### 1. Przegląd
Plik `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora oraz framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.

---

### 2. Narzędzie budowania
Maven (Apache Maven)

---

### 3. Nazwa skryptu/pliku
`pom.xml` (Project Object Model file)

---

### 4. Dokumentacja szczegółowa

#### Zadanie 1: Konfiguracja projektu
- **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator projektu w repozytorium.
  - `artifactId` (String): Nazwa projektu.
  - `version` (String): Wersja numeru projektu.
- **Ważna logika:** Ustawia model projektu na Maven 4.0.0 i określa kodowanie dla plików projektu.

#### Zadanie 2: Konfiguracja właściwości
- **Opis:** Konfiguruje różne właściwości dla procesu budowania, takie jak ustawienia kompilatora i wersje frameworka testowego.
- **Parametry:**
  - `maven.compiler.source` (Integer): Docelowa wersja Javy do kompilacji.
  - `maven.compiler.target` (Integer): Źródłowa wersja Javy do kompilacji.
  - `project.build.sourceEncoding` (String): Kodowanie znaków dla plików budujących projektu.
  - `junit.jupiter.version` (String): Wersja JUnit 5 do użycia.
- **Ważna logika:** Ustawia wersję kompilatora Javy na 17 i konfiguruje kodowanie UTF-8 dla plików projektu.

#### Zadanie 3: Zarządzanie zależnościami
- **Opis:** Deklaruje zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit 5.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator zależności w repozytorium.
  - `artifactId` (String): Nazwa zależności.
  - `version` (String): Wersja numeru zależności.
  - `scope` (String): Zakres, w którym używana jest zależność (np. compile, test).
- **Ważna logika:** Konfiguruje zależności testowe z określonymi wersjami i ustawia ich zakres na "test".

#### Zadanie 4: Konfiguracja budowania
- **Opis:** Konfiguruje proces budowania, w tym framework testowy.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator wtyczki w repozytorium.
  - `artifactId` (String): Nazwa wtyczki.
  - `version` (String): Wersja numeru wtyczki.
- **Ważna logika:** Używa wtyczki Maven Surefire (wersja 3.0.0) do uruchamiania testów zdefiniowanych w projekcie.

---

### 5. Wersja języka
Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

---

### 6. Wersje zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

---

### 7. Pseudokod
```xml
<!-- Definiowanie konfiguracji projektu -->
<groupId>org.example</groupId>
<artifactId>dummy-java-project</artifactId>
<version>1.0-SNAPSHOT</version>

<!-- Ustawianie właściwości dla procesu budowania -->
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <junit.jupiter.version>5.10.0</junit.jupiter.version>
</properties>

<!-- Deklarowanie zależności -->
<dependencies>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.6.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>3.24.2</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-engine</artifactId>
        <version>${junit.jupiter.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-api</artifactId>
        <version>${junit.jupiter.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <version>5.6.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<!-- Konfigurowanie procesu budowania -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.0.0</version>
        </plugin>
    </plugins>
</build>
```

---

### 8. Odpowiedniki zależności i wtyczek
- Maven Surefire Plugin: Gradle Testing Base Plugin, npm test command
- JUnit 5: Jest (JavaScript), Mocha (JavaScript)
- Mockito: Sinon.js (JavaScript), Jasmine (JavaScript)
- AssertJ: Chai (JavaScript), Should.js (JavaScript)