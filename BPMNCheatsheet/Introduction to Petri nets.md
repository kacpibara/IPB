Semantics of Process Models - Semantyka modeli procesów

- Czy model procesu jest poprawny w odniesieniu do rzeczywistości?
- Jak działa model procesu? Jakie są jego ślady?
- Czy zawiera on zakleszczenia, czy się kończy?
- Aby udzielić precyzyjnej odpowiedzi na te pytania, potrzebna byłaby precyzyjna semantyka modeli procesów.
- Wiele wysiłków poświęcono sformalizowaniu semantyki wizualnych języków modelowania.
- W niniejszym wykładzie: wprowadzenie do sieci Petriego.


Petri nets – Motivation and Background - Sieci Petriego – motywacja i kontekst
![[Pasted image 20260129171238.png]]
- Wynalezione przez C.A. Petriego w 1962 r.
- Zapewniają formalne podejście do modelowania procesów.
- Wiele języków modelowania procesów posiada podzbiór, który można odwzorować na sieci Petriego (BPMN, UML, EPK).
- Sieci Petriego oferują szeroki zakres narzędzi i technik analitycznych.
- Różne warianty, takie jak kolorowe sieci Petriego.

Petri nets – Foundation - Sieci Petriego – Podstawy
![[Pasted image 20260129171419.png]]
- A Sieć Petriego składa się z miejsc i przejść oraz relacji między miejscami i przejściami
- Miejsca i przejścia są połączone łukami
- Miejsca mogą zawierać tokeny

![[Pasted image 20260129171528.png]]
- Miejsce p nazywane jest miejscem wejściowym przejścia t, jeśli istnieje łuk od p do t.
-  Miejsce p nazywane jest miejscem wyjściowym przejścia t, jeśli istnieje łuk od t do p.
-  Tokeny w miejscach wejściowych przejścia określają, czy przejście może zostać uruchomione

Petri nets – Markings - Sieci Petriego – Oznaczenia

![[Pasted image 20260129171642.png]]
- Oznaczenie: Oznaczenie jest definiowane przez funkcję M odwzorowującą zbiór miejsc sieci Petriego na t
- Oznaczenie opisuje liczbę tokenów znajdujących się w każdym miejscu sieci Petriego.
- Oznaczenie jest również określane jako stan.

Petri nets – Firing of transitions - Sieci Petriego – uruchamianie przejść
![[Pasted image 20260129171840.png]]

- Przejście t jest włączone wtedy i tylko wtedy, gdy każde miejsce wejściowe p przejścia t zawiera co najmniej jeden token.
- Włączone przejście może zostać uruchomione. Jeśli zostanie uruchomione, zużywa jeden token z każdego miejsca wejściowego i umieszcza jeden token w każdym miejscu wyjściowym.

Petri nets – Reachability - Sieci Petriego – Osiągalność
![[Pasted image 20260129171943.png]]

- Oznaczenie (stan) Mn jest osiągalne z oznaczenia M1 wtedy i tylko wtedy, gdy istnieje sekwencja przejść t1, t2, t3, ... taka, że M1 -> Mn
- Prowadzi to do pojęcia wykresu osiągalności, który można obliczyć (1,0,0,0) -> (0,1,0,0) -> (0,0,1,0) -> (0,0,0,1)

Petri nets –Boundedness - Sieci Petriego – ograniczoność

![[Pasted image 20260129172238.png]]
- Sieć Petriego PN z początkowym oznaczeniem M jest ograniczona wtedy i tylko wtedy, gdy – dla każdego miejsca p istnieje liczba naturalna n taka, że dla każdego osiągalnego stanu M1 z M(p)<n.

- „w miejscu nie może znajdować się nieograniczona liczba tokenów”.

Petri nets – Liveness - Sieci Petriego – aktywność
![[Pasted image 20260129172327.png]]

- Sieć Petriego PN z początkowym oznaczeniem M jest aktywna wtedy i tylko wtedy, gdy – dla każdego stanu osiągalnego M1 i każdego przejścia t istnieje stan M2, który jest osiągalny z M1 i który umożliwia t
- „brak martwych przejść”

Mapping Process Models to Petri nets - Mapowanie modeli procesów na sieci Petriego 

Mapping Process Model Concepts to Petri nets - Mapowanie koncepcji modelu procesu na sieci Petriego
![[Pasted image 20260129172417.png]]
-  Działania mogą być modelowane za pomocą przejść.
- Bramki są modelowane za pomocą miejsc i/lub przejść (w zależności odsemantyki bramki).
- Działania są instancjonowane, jeśli przejście może zostać uruchomione, co jest określane przez tokeny w sieci Petriego 

Mapping Process Model Concepts to Petri nets - Examples

![[Pasted image 20260129172517.png]]
- Niejawna reprezentacja Xor Split i Xor Join
- Jawna reprezentacja Xor Split i Xor Join

![[Pasted image 20260129172554.png]]

- Równoległe rozdzielenie i równoległe połączenie można przedstawić za pomocą konstrukcji miejsce/przejście w sieci Petriego.

![[Pasted image 20260129172628.png]]- Iterację można przedstawić


- Podstawowe konstrukcje można ładnie przedstawić w sieciach Petriego.
- Przedstawienie wszystkich konstrukcji np. BPMN jest trudne (jeśli nie niemożliwe).
- Aktywny obszar badań dotyczy sposobu odwzorowania konstrukcji języków modelowania procesów na język o formalnej semantyce (taki jak sieci Petriego).
- Podobnie jest w przypadku łańcuchów procesów sterowanych zdarzeniami i innych języków modelowania procesów.

Poniżej przedstawiono przegląd technik analizy sieci Petriego.


Soundness of Process Models  - Solidność modeli procesów

Soundness of Process Models - Motivation - Solidność modeli procesów – motywacja

![[Pasted image 20260129172824.png]]
- „Czy każda transformacja jest osiągalna?” „Czy proces się kończy?” 
	-  W modelu procesu nie powinno być transformacji, które nigdy nie mogą wystąpić 
	-  W pewnym momencie model procesu powinien wygenerować wynik 
	-  Jeśli wynik zostanie wygenerowany, model procesu powinien się zakończyć i nie kontynuować

Soundness of Process Models – WF-Nets - Solidność modeli procesów – sieci WF
![[Pasted image 20260129172939.png]]
- Sieci WF zajmują się obsługą jednego przypadku w procesie 
	- różnica między instancją procesu a wszystkimi instancjami procesu modelu procesu
- Sieć Petriego jest siecią przepływu pracy wtedy i tylko wtedy, gdy
	1. PN ma specjalne miejsce i i specjalne miejsce o, tak że i ma tylko łuki wychodzące, a o ma tylko łuki przychodzące
	2. Każde przejście t w PN znajduje się na ścieżce od i do o
- Stan początkowy (1 token na i), stan końcowy (1 token na o)

Soundness of Process Models - Definition - Solidność modeli procesów – definicja
![[Pasted image 20260129173052.png]]
Poprawność: Sieć WF-net jest poprawna wtedy i tylko wtedy, gdy
1.  Dla każdego stanu M, do którego można dotrzeć ze stanu początkowego, istnieje sekwencja wyzwalająca prowadząca od M do stanu końcowego
2. Stan końcowy jest jedynym stanem osiągalnym ze stanu początkowego z co najmniej jednym tokenem na miejscu o
3. W stanie początkowym nie ma martwych przejść.

Soundness of Process Models - Example - Solidność modeli procesów – przykład

![[Pasted image 20260129173305.png]] 
- Jeśli wniosek zostanie zatwierdzony zarówno przez przełożonego, jak i przez urzędnika, wówczas „Zamknij zatwierdzony wniosek” zostanie wykonane dwukrotnie.
-  Pozostałe tokeny!!!

Reachability analysis for deciding soundness - Analiza dostępności w celu podjęcia decyzji o zasadności

![[Pasted image 20260129173420.png]]
- Poprawność można ustalić poprzez analizę osiągalności.
- Występuje problem eksplozji stanu.
- Czas obliczeń wykładniczy.
- Przykład: nieograniczony, naruszenie drugiego warunku.

The Soundness Theorem - Twierdzenie o poprawności

![[Pasted image 20260129173519.png]]
- Sieć przepływu pracy PN jest poprawna wtedy i tylko wtedy, gdy (PN’,i) jest aktywna i ograniczona.
- Poprawność sieci o swobodnym wyborze można ustalić w czasie wielomianowym.
- W przypadku innych sieci jest to kosztowne (EXPSPACE-trudne).

Free Choice Petri nets - Sieci Petriego z wolnym wyborem 

![[Pasted image 20260129173614.png]]
- Sieć Petriego PN jest siecią Petriego z wolnym wyborem wtedy i tylko wtedy, gdy dla każdej pary przejść t1 i t2
	- inputplaces(t1) ∩ inputplaces(t2) ≠ ∅ oznacza inputplaces(t1) = inputplaces(t2)
- Jeśli inputplaces(t1) przecina się z inputplaces(t2), to musi być równe.
- Modele procesów złożone z równoległego podziału/łączenia i podziału/łączenia Xor można odwzorować na dowolnie wybrane sieci Petriego.

Process Anti-Patterns - Antywzorce procesów

Well Structured Process Models and Process Antipattern - Dobrze skonstruowane modele procesów i antywzorce procesów
![[Pasted image 20260129173813.png]]
- Połączenie Or Split z And Join prowadzi do naruszenia poprawności.
- W związku z tym: zbiór antywzorców sytuacji, których należy unikać podczas modelowania biznesowego.
- Idea tworzenia dobrze skonstruowanych modeli procesów.
- Można formalnie udowodnić, że antywzorce prowadzą do powstania poprawnych modeli procesów.
- Wyrażone bezpośrednio na poziomie modelowania procesów (BPMN).

Informal Definition of Deadlock and Lack of Synchronization - Nieformalna definicja impasu i braku synchronizacji

![[Pasted image 20260129173925.png]]

Impas (nie w klasycznym znaczeniu sieci Petriego):
-  Oznaczenie, w którym nie może nastąpić żadne przejście i nie ma żetonu w miejscu końcowym.
 - Narusza właściwość poprawności 1)
Brak synchronizacji (nieformalna definicja):
- Niezamierzone wielokrotne uruchomienie działań


Process Anti-Pattern: Deadlock through Decision-Join Pair - Antywzorzec procesowy: impas spowodowany parą decyzji-połączenie

![[Pasted image 20260129174048.png]]


- Nieprawidłowe połączenie decyzji i połączenia może prowadzić do zakleszczenia.
- Model procesu nie jest poprawny!
	-  Zarówno w przypadku przepływu sterowania, jak i przepływu danych.


Process Anti-Pattern: Lack of Synchronization - Antywzorzec procesowy: brak synchronizacji 

![[Pasted image 20260129174136.png]]

- Nieprawidłowe połączenie rozgałęzienia i scalania prowadzi do braku synchronizacji.
- Model procesu jest nieprawidłowy!
	- Zarówno w przypadku przepływu sterowania, jak i przepływu danych.


Recommendation: Correct Branching - Zalecenie: Poprawne rozgałęzienie

![[Pasted image 20260129174255.png]]

- Każda decyzja powinna być powiązana z połączeniem
- Każde rozgałęzienie powinno być powiązane z połączeniem
- Można uniknąć zbędnych połączeń

Process Anti-Pattern: Cyclic Deadlock - Antywzorzec procesowy: cykliczny impas

![[Pasted image 20260129174331.png]]
- Nieprawidłowe połączenie połączenia AND z podziałem XOR
- Nieprawidłowe połączenie połączenia AND z podziałem AND
- Powoduje naruszenie poprawności

Process Anti-Pattern: Cyclic Lack of Synchronization - Antywzorzec procesowy: cykliczny brak synchronizacji

![[Pasted image 20260129174406.png]]

- Nieprawidłowe połączenie połączenia AND z podziałem Xor.
- Nieprawidłowe połączenie połączenia AND z podziałem AND.
- Powoduje to naruszenie poprawności.
- Zalecenie: 
	- Parowanie bramki musi być podziałem Xor, połączeniem Xor.

![[Pasted image 20260129174453.png]]