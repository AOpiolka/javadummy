![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**Logo Capgemini**

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realne.

---
**Podsumowanie**
Powyższy skrypt budowy Maven (`pom.xml`) definiuje projekt o następujących cechach:

* Identyfikator grupy: `org.example`
* Identyfikator artefaktu: `dummy-java-project`
* Wersja: `1.0-SNAPSHOT`

Skrypt konfiguruje zależności, pluginy i właściwości dla budowania i testowania projektu.

**Oprogramowanie budowy**
Maven

**Nazwa skryptu/pliku**
`pom.xml`

**Szczegółowa dokumentacja**

### Sekcja 1: Konfiguracja Projektu
* **Opis**: Definiuje metadane projektu, w tym identyfikator grupy, identyfikator artefaktu, wersję i właściwości.
* **Parametry**:
	+ `groupId`: Identyfikator grupy projektu (String)
	+ `artifactId`: Identyfikator artefaktu projektu (String)
	+ `version`: Wersja projektu (String)
	+ `modelVersion`: Wersja modelu POM (String)
* **Ważna logika**: Brak

### Sekcja 2: Zależności
* **Opis**: Lista zależności projektu, w tym Mockito, AssertJ i JUnit Jupiter.
* **Parametry**:
	+ `groupId`: Identyfikator grupy zależności (String)
	+ `artifactId`: Identyfikator artefaktu zależności (String)
	+ `version`: Wersja zależności (String)
	+ `scope`: Zakres zależności (String)
* **Ważna logika**: Brak

### Sekcja 3: Konfiguracja Budowy
* **Opis**: Konfiguruje proces budowy, w tym pluginy i właściwości.
* **Parametry**:
	+ `maven.compiler.source`: Wersja źródła kompilatora Java (int)
	+ `maven.compiler.target`: Wersja docelowa kompilatora Java (int)
	+ `project.build.sourceEncoding`: Kodowanie źródłowe projektu (String)
	+ `junit.jupiter.version`: Wersja JUnit Jupiter (String)
* **Ważna logika**: Brak

### Sekcja 4: Pluginy
* **Opis**: Lista pluginów używanych w procesie budowy, w tym Maven Surefire Plugin.
* **Parametry**:
	+ `groupId`: Identyfikator grupy pluginu (String)
	+ `artifactId`: Identyfikator artefaktu pluginu (String)
	+ `version`: Wersja pluginu (String)
* **Ważna logika**: Brak

### Sekcja 5: Właściwości
* **Opis**: Definiuje właściwości używane w procesie budowy, w tym wersji JUnit Jupiter.
* **Parametry**:
	+ `junit.jupiter.version`: Wersja JUnit Jupiter (String)
* **Ważna logika**: Brak

**Wersja języka**
Java 17

**Wersje zależności**

| Zależność | Wersja |
| --- | --- |
| Mockito | 5.6.0 |
| AssertJ | 3.24.2 |
| JUnit Jupiter Engine | 5.10.0 |
| JUnit Jupiter API | 5.10.0 |
| Mockito JUnit Jupiter | 5.6.0 |

**Pseudo Kod**
```
// Konfiguracja Projektu
1. Definiuj metadane projektu:
	* Identyfikator grupy: org.example
	* Identyfikator artefaktu: dummy-java-project
	* Wersja: 1.0-SNAPSHOT

2. Konfiguruj właściwości:
	* Wersja źródła kompilatora Java: 17
	* Wersja docelowa kompilatora Java: 17
	* Kodowanie źródłowe projektu: UTF-8
	* Wersja JUnit Jupiter: 5.10.0

// Zależności
3. Lista zależności:
	+ Mockito Core (org.mockito, mockito-core, 5.6.0)
	+ AssertJ Core (org.assertj, assertj-core, 3.24.2)
	+ JUnit Jupiter Engine (org.junit.jupiter, junit-jupiter-engine, 5.10.0)
	+ JUnit Jupiter API (org.junit.jupiter, junit-jupiter-api, 5.10.0)
	+ Mockito JUnit Jupiter (org.mockito, mockito-junit-jupiter, 5.6.0)

// Konfiguracja Budowy
4. Konfiguruj proces budowy:
	* Użyj Maven Surefire Plugin (org.apache.maven.plugins, maven-surefire-plugin, 3.0.0)

// Pluginy
5. Lista pluginów:
	+ Maven Surefire Plugin (org.apache.maven.plugins, maven-surefire-plugin, 3.0.0)
```
**Zależności i pluginy równoległe**

* Mockito: Równoległy w Gradle to `testImplementation 'org.mockito:mockito-core:5.6.0'`. W npm użyj `npm install --save-dev @types/mockito`.
* AssertJ: Równoległy w Gradle to `testImplementation 'org.assertj:assertj-core:3.24.2'`. W npm użyj `npm install --save-dev @types/assertj-core`.
* JUnit Jupiter Engine i API: Równoległe w Gradle to `testImplementation 'org.junit.jupiter:junit-jupiter-engine:5.10.0'` i `testImplementation 'org.junit.jupiter:junit-jupiter-api:5.10.0'`. W npm użyj `npm install --save-dev @types/jest`.
* Maven Surefire Plugin: Równoległy w Gradle to `test { useJUnitPlatform() }`. W npm użyj `npm test` z Jest lub Mocha.

Uwaga: Pseudo kod zawiera wszystkie identyfikowane przypadki brzegowe i szczegóły z oryginalnego skryptu. Format przestrzega określonych wytycznych, korzystając z punktów kropkowanych dla każdego kroku, wcięć dla kroków zagnieżdżonych oraz spójne terminologię przez cały tekst.