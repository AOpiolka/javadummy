![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### **Zrób to realne.**

---

# **Dokumentacja ogólna pakietu **java-dummy-project***

Pakiet **java-dummy-project** to **projekt Java oparty na Mavenie**, zaprojektowany dla **testowania jednostkowego i modularnego rozwoju** przy użyciu nowoczesnej wersji języka **Java 17** oraz standardowych frameworków testowych. Projekt wykorzystuje **Maven** jako narzędzie do automatyzacji budowania, definiując zależności, ustawienia kompilatora oraz konfigurację budowania w pliku **`pom.xml`**. Głównym celem jest **rozwoj sterowany testami (TDD)**, z wsparciem dla **JUnit 5**, **Mockito** oraz **AssertJ** – trzech najpopularniejszych bibliotek testowych w ekosystemie Java.

Projekt **nie jest wrażliwy na bezpieczeństwo**, ale przestrzega najlepszych praktyk w zakresie **zarządzania zależnościami**, **kompatybilności kompilatora** oraz **wykonania testów**. Zawiera **zależności o zakresie testowym**, aby zapewnić, że tylko biblioteki testowe są włączane podczas rozwoju, podczas gdy ostateczny artefakt pozostaje lekki. **Wtyczka Surefire** jest skonfigurowana tak, aby automatycznie odkrywać i uruchamiać testy, zgodnie ze standardowymi konwencjami Maven. Takie rozwiązanie zapewnia **powtarzalność**, **scalowalność** oraz **utrzymywalność** zarówno dla developerów, jak i w ramach **CI/CD**.

Główne funkcje obejmują:
- **Kompatybilność z Java 17** (wersjonowanie źródłowe/targetowe) dla nowoczesnych funkcji językowych, takich jak **bloki tekstowe**, **klasy uszczelnione** oraz **rekordy**.
- **Kodowanie źródłowe UTF-8**, aby zapobiegać problemom z znakami w wielojęzycznych projektach.
- **Centralizowane wersjonowanie zależności**, ułatwiające aktualizacje i eliminujące konflikty.
- **Generowanie raportów z wykonania testów** za pomocą wtyczki Surefire, tworząc szczegółowe logi i raporty.
- **Ekwiwalenty konfiguracji** dla innych narzędzi budowania (Gradle, npm), ułatwiające migrację lub pracę w wielojęzycznych projektach.

Ten projekt służy jako **szablon dla projektów testowych w Javie**, demonstrując, jak skonfigurować pracę z **Mavenem**, **modularnymi zależnościami**, **czystymi asercjami testowymi** oraz **efektywnymi procesami budowania**. Jest idealny dla developerów, którzy chcą wdrożyć **testowanie jednostkowe**, **mockowanie** oraz **rozwoj sterowany zachowaniem (BDD)** w swoich aplikacjach Java.

---

## Spis treści
- **[pom.md](pom.md)**
  - **Opis:**
    Ten dokument opisuje konfigurację pliku **`pom.xml`** dla projektu **java-dummy-project**, szczegółowo przedstawiając jego **Maven Project Object Model (POM)**, w tym **metadane projektu** (group ID, artifact ID, wersja), **ustawienia kompilatora** (Java 17), **zależności testowe** (JUnit 5, Mockito, AssertJ) oraz **wtyczki budowania** (Surefire Plugin do uruchamiania testów). Wyjaśnia **cel każdej sekcji**, takiej jak **właściwości do zarządzania wersjami**, **rozpoznawanie zależności** oraz **konfiguracja cyklu życia budowania**. Ponadto zawiera **pseudokod procesu budowania Maven** oraz **ekwiwalenty w innych narzędziach budowania** (Gradle, npm). Dokumentacja zawiera również **zakładania dotyczące środowiska rozwoju** (JDK 17+, Maven 3.6.3+) oraz **najlepsze praktyki** dotyczące zależności o zakresie testowym oraz **przypadki brzegowe**, takie jak brak zależności lub niekompatybilne wersje, zapewniając klarowność zarówno dla początkujących, jak i doświadczonych developerów.