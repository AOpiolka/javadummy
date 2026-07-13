![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


Oto przetłumaczona dokumentacja zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Dokumentacja ogólna dla pakietu java-dummy-project

Opis: Projekt java-dummy-project to projekt Java zbudowany przy użyciu Apache Maven jako narzędzia budującego. Składa się z pliku `pom.xml`, który konfiguruje zależności projektu, ustawienia kompilatora oraz framework testowy. Projekt wykorzystuje JUnit 5 do testowania wraz z bibliotekami Mockito i AssertJ. Dostarczony skrypt `pom.xml` konfiguruje model projektu na Maven 4.0.0, określa kodowanie znaków dla plików projektu jako UTF-8 oraz konfiguruje różne właściwości procesu budowania, takie jak ustawienia kompilatora i wersje frameworka testowego. Deklaruje zależności wymagane przez projekt i konfiguruje proces budowania, w tym framework testowy przy użyciu wtyczki Maven Surefire (wersja 3.0.0).

## Spis treści
- [pom.md](pom.md)
  - **Opis:** Plik `pom.xml` to skrypt budowania Maven dla projektu java-dummy-project z grupy "org.example". Konfiguruje zależności projektu, ustawienia kompilatora oraz framework testowy przy użyciu JUnit 5 wraz z bibliotekami Mockito i AssertJ. Skrypt konfiguruje model projektu na Maven 4.0.0, określa kodowanie znaków dla plików projektu jako UTF-8 oraz konfiguruje różne właściwości procesu budowania, takie jak ustawienia kompilatora i wersje frameworka testowego. Deklaruje zależności wymagane przez projekt i konfiguruje proces budowania, w tym framework testowy przy użyciu wtyczki Maven Surefire (wersja 3.0.0).

Uwaga: W wykazie nie ma dostarczonych plików `_general.md`.

---

### Konfiguracja projektu
- **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator projektu w repozytorium.
  - `artifactId` (String): Nazwa projektu.
  - `version` (String): Wersja numeru projektu.
- **Ważna logika:** Ustawia model projektu na Maven 4.0.0 i określa kodowanie dla plików projektu.

### Konfiguracja właściwości
- **Opis:** Konfiguruje różne właściwości dla procesu budowania, takie jak ustawienia kompilatora i wersje frameworka testowego.
- **Parametry:**
  - `maven.compiler.source` (Integer): Docelowa wersja Javy do kompilacji.
  - `maven.compiler.target` (Integer): Źródłowa wersja Javy do kompilacji.
  - `project.build.sourceEncoding` (String): Kodowanie znaków dla plików budujących projektu.
  - `junit.jupiter.version` (String): Wersja JUnit 5 do użycia.
- **Ważna logika:** Ustawia wersję kompilatora Javy na 17 i konfiguruje kodowanie UTF-8 dla plików projektu.

### Zarządzanie zależnościami
- **Opis:** Deklaruje zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit 5.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator zależności w repozytorium.
  - `artifactId` (String): Nazwa zależności.
  - `version` (String): Wersja numeru zależności.
  - `scope` (String): Zakres, w którym używana jest zależność (np. compile, test).
- **Ważna logika:** Konfiguruje zależności testowe z określonymi wersjami i ustawia ich zakres na "test".

### Konfiguracja budowania
- **Opis:** Konfiguruje proces budowania, w tym framework testowy.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator wtyczki w repozytorium.
  - `artifactId` (String): Nazwa wtyczki.
  - `version` (String): Wersja numeru wtyczki.
- **Ważna logika:** Używa wtyczki Maven Surefire (wersja 3.0.0) do uruchamiania testów zdefiniowanych w projekcie.

---

### Wersja języka
Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

---

### Wersje zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

---

### Pseudokod
```xml
<!-- Definiowanie konfiguracji projektu -->
<groupId>org.example</groupId>
<artifactId>java-dummy-project</artifactId>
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

### Odpowiedniki zależności i wtyczek
- Maven Surefire Plugin: Gradle Testing Base Plugin, npm test command
- JUnit 5: Jest (JavaScript), Mocha (JavaScript)
- Mockito: Sinon.js (JavaScript), Jasmine (JavaScript)
- AssertJ: Chai (JavaScript), Should.js (JavaScript)