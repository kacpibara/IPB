# IPB – Notacja BPMN i Modelowanie Procesów Biznesowych

## Co to jest BPMN?

**BPMN (Business Process Model and Notation)** to międzynarodowy standard notacji do modelowania procesów biznesowych. Pozwala na graficzną reprezentację sekwencji działań, decyzji i przepływów danych w procesach organizacyjnych. BPMN jest zrozumiały zarówno dla analityków biznesowych, jak i dla projektantów systemów IT, ułatwiając komunikację i dokumentację procesów.

---

## BPMN Cheatsheet

### Wprowadzenie do BPMN

Ten folder zawiera materiały edukacyjne dotyczące notacji BPMN i sieci Petriego - fundamentalnych narzędzi do modelowania procesów biznesowych.

#### Diagramy i materiały pomocnicze:

![BPMN zamowienia 1](./BPMNCheatsheet/BPMN%20zamowienia_1.png)

![BPMN zamowienia 2](./BPMNCheatsheet/BPMN%20zamowienia_2.png)

![BPMN procesy](./BPMNCheatsheet/BPMN_procesy.png)

#### Dokumentacja:
- **Introduction to BPMN.md** – Wprowadzenie do notacji BPMN
- **Introduction to Petri nets.md** – Wprowadzenie do sieci Petriego
- **Bizagi_BPMN_Poster.pdf** – Poster z przeglądem notacji BPMN (Bizagi)
- **Bizagi_BPMN_Quick_Reference_Guide_ENG.pdf** – Szybki przewodnik referencyjny BPMN

---

## Ćwiczenia

### Ćwiczenie 1: Diagramy Aktywności – Procesy Biznesowe

Diagramy aktywności ilustrujące przepływ procesów biznesowych z decyzjami i rozgałęzieniami.

**Zagadnienia:**
- Obsługa zamówień – rejestracja, walidacja i zatwierdzanie zamówień katalogowych
- Zarządzanie zmianą – proces zgłaszania, weryfikacji i wdrażania zmian w systemach IT

![Ćwiczenie 1](./cwiczenie-01/s25101.drawio%20(2).png)

---

### Ćwiczenie 2: Diagram Aktywności z Przepływem Obiektów

Modelowanie procesów z uwzględnieniem przepływu danych i obiektów biznesowych.

**Zagadnienie:**
- Helpdesk – proces wsparcia technicznego z weryfikacją SLA, analizą problemu i bazą wiedzy

![Ćwiczenie 2](./cwiczenie-02/s25101.drawio%20(3).png)

---

### Ćwiczenie 3: Diagramy Przypadków Użycia i Analityczne

Modelowanie biznesowych aktorów, procesów i interakcji z użyciem diagramów przypadków użycia i analitycznych.

**Zagadnienie:**
- Serwis AGD – proces serwisowania urządzeń elektronicznych z podziałem gwarancji, wyceny i naprawy

![Ćwiczenie 3](./cwiczenie-03/s25101.drawio%20(4).png)

---

### Ćwiczenie 4: Diagram BPMN – Walidacja i Losowanie

Zaawansowany diagram BPMN z warunkowymi przepływami, weryfikacją formalną i procesem losowania.

**Zagadnienie:**
- Dopłaty unijne – proces rozpatrywania wniosków o dopłaty dla hodowli z walidacją, opiniowaniem przez ekspertów i losowaniem dla wniosków z 2 pozytywnymi opiniami

---

### Ćwiczenie 5: Diagram BPMN – E-commerce z Message Flow

Złożony diagram BPMN modelujący proces zakupu w sklepie internetowym z uwzględnieniem wielu procesów (sklep, bank, kurier) i komunikacji między nimi.

**Zagadnienie:**
- Sklep internetowy – proces zamówienia, wyboru metody płatności, weryfikacji i wysyłki z obsługą błędów płatności

![Ćwiczenie 5](./cwiczenie-05/s25101.png)

---

### Ćwiczenie 6: Diagram BPMN – Procesy Wielopoziomowe z Kolaboracją

Zaawansowany diagram modelujący interakcję między wieloma procesami (pool) z wymianą wiadomości i obiektów danych.

**Zagadnienie:**
- Rekrutacja pracownika – proces rekrutacji z podziałem na 3 procesy (dział projektów, kadr, kandydat) z testami, rozmowami i przygotowaniem umowy

**Materiały:**
- Wykorzystanie Timer Events do modelowania terminów
- Data Objects do reprezentacji dokumentów
- Message Flow do komunikacji między procesami
- Zgodność z best practices Bizagi

---

### Ćwiczenie 7: Narzędzia do Modelowania – Bonita BPM

Ćwiczenie ukazujące praktyczne narzędzie do modelowania i automatyzacji procesów biznesowych.

**Zagadnienie:**
- Zapoznanie się z Bonita BPM
- Export/Import projektów w formacie .bos
- Podstawowe operacje w środowisku Bonita

**Materiały:**
- Tutorial: Bonita BPM Getting Started
- Login testowy: walter.bates / bpm

---

## Projekt Zaliczeniowy

Projekt zaliczeniowy realizowany w 2-osobowych grupach lub indywidualnie, mający na celu modelowanie realnego procesu biznesowego i zaproponowanie jego automatyzacji.

### Wymagania:

**Termin:** 21.06.2025 (oddanie dokumentacji)  
**Prototyp:** 28.06.2025 (prezentacja na ostatnich zajęciach dla oceny 5.0)

#### Część 1: Analiza Procesu Bieżącego

Szczegółowy opis obecnej postaci wybranego procesu biznesowego z wskazaniem nieefektywności i obszarów do usprawnienia.

**Diagramy do wykonania:**
- Biznesowy diagram przypadków użycia
- Biznesowy diagram analityczny (business workers, business entities)
- Diagram BPMN procesu obecnego

#### Część 2: Projektowanie Procesu Docelowego

Zaproponowanie zmian w procesie z wykorzystaniem narzędzi informatycznych, automatyzacji i wsparcia systemowego.

**Diagramy i artefakty do wykonania:**
- Diagram BPMN procesu docelowego
- Diagram przypadków użycia (zwykły, nie biznesowy)
- Prototyp aplikacji wspierającej proces (minimum Bonita BPM)

#### Materiały do dostarczenia:

![Diagram analityczny stary proces](./Projekt/Projekt/diagram_analityczny_stary_proces.drawio.png)

![Diagram biznesowych przypadków użycia stary proces](./Projekt/Projekt/diagram_biznesowych_przypadkwo_uzycia_stary_proces.drawio.png)

![Use Case nowy proces](./Projekt/Projekt/usecase_nowy_proces.drawio.png)

#### Dokumentacja:
- **dokumentacja.pdf** – Kompletna dokumentacja projektu
- **bpmn_stary_proces.bpm** – Diagram BPMN procesu obecnego (Bizagi)
- **bpm_nowy_proces.bpm** – Diagram BPMN procesu docelowego (Bizagi)

### Wymagania Techniczne:

- **Minimalna liczba aktywności:** 15 (projekty indywidualne), 20 (projekty grupowe)
- **Edytory wymagane:**
  - Bizagi Modeler dla diagramów BPMN: https://www.bizagi.com/en/platform/try-modeler
  - Draw.io dla diagramów UML/biznesowych: https://app.diagrams.net/
  - Bonita BPM dla prototypu (dla oceny 5.0): https://www.bonitasoft.com/downloads

- **Format dostarczenia:** PDF z wklejonymi diagramami + pliki źródłowe edytorów

### Narzędzia Wspomagające:
- [Bizagi Platform](https://www.bizagi.com/en/platform/try-modeler)
- [Draw.io](https://app.diagrams.net/)
- [Bonita BPM](https://www.bonitasoft.com/downloads)
- [Best Practices Bizagi](https://help.bizagi.com/platform/en/index.html?best_practices_in_modeling.htm)

---

## Dodatkowe Materiały

### UML Cheatsheet

Materiały zawierające diagramy UML Activity oraz Business Model użyteczne w modelowaniu procesów.

![UML Activity glosowanie](./UMLCheatsheet/UML%20Activity%20glosowanie.png)

![UML Activity reklamacje](./UMLCheatsheet/UML%20Activity%20reklamacje.png)

![UML Business Model lotnisko](./UMLCheatsheet/UML%20Business%20Model%20lotnisko.png)