![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 ### Dokumentacja ogólna dla projektu Make it real

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

1. Przegląd
Plik konfiguracyjny Maven (pom.xml) definiuje strukturę, zależności i proces budowania dla projektu Java o nazwie `dummy-java-project`. Głównym celem tego pliku jest skompilowanie kodu źródłowego, zarządzenie zależnościami oraz uruchomienie testów za pomocą pakietów Maven.

2. Narzędzie Budowania
- Maven: Popularne narzędzie automatyzacji budowania, głównie używane dla projektów Java, które zapewnia spójny sposób na budowanie, testowanie i pakowanie aplikacji.

3. Nazwa Pliku/Skryptu
- pom.xml: Główny plik konfiguracyjny dla projektów Maven.

4. Dokumentacja Szczegółowa
   - Sekcja 1 (Informacje o Projekcie)
     - Opis: Definiuje podstawowe informacje o projekcie, takie jak groupId, artifactId i version.
     - Parametry: Brak.
     - Logika ważna: Brak.
   - Sekcja 2 (Właściwości)
     - Opis: Ustawia właściwości dla różnych konfiguracji, takie jak wersje języka Java źródłowego i docelowego, wersję JUnit Jupiter oraz kodowanie źródła projektu.
     - Parametry: maven.compiler.source, maven.compiler.target, project.build.sourceEncoding, junit.jupiter.version.
     - Logika ważna: Brak.
   - Sekcja 3 (Zależności)
     - Opis: Listuje wymagane zależności dla projektu, w tym biblioteki testowe, takie jak Mockito i AssertJ, oraz JUnit Jupiter.
     - Parametry: groupId, artifactId, version, scope.
     - Logika ważna: Brak.
   - Sekcja 4 (Budowanie)
     - Opis: Konfiguruje proces budowania za pomocą pakietów Maven, w tym pakietu Surefire dla uruchamiania testów.
     - Parametry: groupId, artifactId, version.
     - Logika ważna: Brak.

5. Wersja Języka
- Java 17: W tej konfiguracji język źródłowy i docelowy są ustawione na 17.

6. Wersje Zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

7. Pseudo Kod
   - Inicjuj projekt z podstawową informacją (groupId, artifactId i version)
   - Ustaw właściwości dla różnych konfiguracji, takie jak wersje języka Java źródłowego i docelowego, wersję JUnit Jupiter oraz kodowanie źródła projektu.
   - Dodaj wymagane zależności dla projektu, w tym biblioteki testowe, takie jak Mockito i AssertJ, oraz JUnit Jupiter.
   - Konfiguruj proces budowania za pomocą pakietów Maven, w tym pakietu Surefire dla uruchamiania testów.

8. Równoważniki Zależności i Pakiety
- Gradle:
  - Dla zarządzania zależnościami użyj bloku `dependencies` w pliku build.gradle.
  - Za uruchamianie testów użyj pakietu JUnit platformy (junitPlatform) zamiast Surefire.
- npm:
  - Ten skrypt jest dla projektów Java i nieaplikowalny do projektów JavaScript lub innych zarządzanych przez npm.