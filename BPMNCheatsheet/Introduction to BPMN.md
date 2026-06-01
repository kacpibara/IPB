
### Czym jest modelowanie procesów?

Rejestrowanie uporządkowanej sekwencji działań biznesowych
i informacji pomocniczych
- Procesy biznesowe opisują sposób, w jaki firma realizuje swoje cele

Istnieją różne poziomy modelowania procesów:
- Mapy procesów – proste schematy blokowe działań
- Opisy procesów – schematy blokowe rozszerzone o
dodatkowe informacje, ale niewystarczające do pełnego zdefiniowania rzeczywistej
wydajności
- Modele procesów – schematy blokowe rozszerzone o wystarczającą ilość
informacji, aby proces mógł być analizowany, symulowany i/lub wykonywany
- BPMN obsługuje każdy z tych poziomów

**Modelowanie procesu biznesowego** to:
 - graficzny opis **jak praca faktycznie przebiega** w organizacji

Proces odpowiada na pytania:
- **Co** jest robione?
- **W jakiej kolejności**?
- **Kto** to robi?
- **Jakie decyzje** są podejmowane?
- **Jakie dane / komunikaty** są przekazywane?

Po co w ogóle modelować procesy?

BPMN (i BPM ogólnie) służy m.in. do:

- zrozumienia, jak działa firma,
- wykrycia wąskich gardeł,
- standaryzacji pracy,
- automatyzacji (workflow, systemy BPM),
- komunikacji między działami.

**Model ≠ dokumentacja dla szuflady**  

Model ma być:
- czytelny,
- jednoznaczny,
- możliwy do analizy,
- potencjalnie wykonywalny.

### Czym jest BPMN?
- BPMN to oparty na schematach blokowych zapis służący do definiowania procesów biznesowych.
![[Pasted image 20260129154558.png]]
- BPMN jest porozumieniem między wieloma dostawcami narzędzi do modelowania, którzy mieli własne zapisy, w celu stosowania jednego zapisu z korzyścią dla zrozumienia i szkolenia użytkowników końcowych.
- BPMN zapewnia mechanizm generowania wykonywalnego procesu biznesowego (BPEL) z notacji na poziomie biznesowym. 
	- Proces biznesowy opracowany przez analityka biznesowego może zostać bezpośrednio zastosowany w silniku BPM, zamiast przechodzić przez ludzkie interpretacje i tłumaczenia na inne języki.

Definicja z dokumentacji (w uproszczeniu)

**BPMN (Business Process Model and Notation)** to:
- międzynarodowy standard graficzny do modelowania procesów biznesowych

Jego **główny cel**:
- być **zrozumiałym dla biznesu**,
- a jednocześnie **wystarczająco precyzyjnym dla IT**.

Co BPMN standaryzuje?

BPMN definiuje:
- **symbole** (zadania, zdarzenia, bramki),
- **znaczenie symboli** (semantykę),
- **reguły łączenia elementów**,
- **zachowanie procesu** (tokeny, synchronizacja, wyjątki).

To nie jest tylko „ładny diagram”  
BPMN ma **formalną semantykę wykonania**

![[Pasted image 20260129154802.png]]
![[Pasted image 20260129154806.png]]![[Pasted image 20260129154811.png]]

### Pochodzenie BPMN

- Instytut Zarządzania Procesami Biznesowymi (BPMI — obecnie część OMG) opracowuje BPML (język wykonywania procesów XML) i dostrzega potrzebę graficznej reprezentacji
	- BPML został później zastąpiony przez BPEL jako docelowy język wykonywania.

- W sierpniu 2001 r. utworzono grupę roboczą ds. notacji. W skład grupy wchodziło 35 firm, organizacji lub osób prywatnych.
- BPMN 1.0
	- W maju 2004 r. specyfikacja BPMN 1.0 została podana do publicznej wiadomości.
	- W lutym 2006 r. BPMN 1.0 został przyjęty jako standard OMG
- Obecnie 39 firm posiada implementacje BPMN
- W sierpniu 2006 r. BPMN 1.0 został zastąpiony przez BPEL jako docelowy język wykonywania

Kto stworzył BPMN?

BPMN został opracowany przez **OMG (Object Management Group)** – to samo konsorcjum, które:

- rozwija UML,
- MOF,
- inne standardy modelowania.

### Na czym się wzorowano?

Twórcy BPMN:
- przeanalizowali **istniejące notacje**,
- wybrali **najlepsze praktyki**,
- połączyli je w jeden spójny standard.

Inspiracje:
- UML Activity Diagram,
- EPC,
- IDEF,
- BPEL (język wykonawczy).

BPMN **nie powstał w próżni** – to „destylat” lat doświadczeń.

### klepsydra BPM

To **kluczowy slajd koncepcyjny BPMN**.

Idea klepsydry

BPMN znajduje się **w środku** pomiędzy:

- **biznesem (góra)**,
- **technologią (dół)**.

Schematycznie:

![[Pasted image 20260129155309.png]] ![[Pasted image 20260129155314.png]]
### Znaczenie warstw

**Góra – biznes**
- strategia,
- cele,
- procedury,
- ludzie.

**Środek – BPMN**
- jeden wspólny język,
- jeden standard,
- jedno znaczenie symboli.

**Dół – IT**
- silniki BPM,
- BPEL,
- automatyzacja,
- systemy informatyczne.

BPMN jest **punktem styku**, nie konkurencją dla biznesu ani IT.

### Czynniki napędzające rozwój BPMN

- Musi być akceptowalny i użyteczny dla społeczności biznesowej.
- Musi umożliwiać generowanie procesów wykonywalnych (np. BPEL) za pomocą modelu BPMN (połączenie elementów graficznych i informacji pomocniczych (atrybutów)).
- Chociaż procesy wykonywalne były impulsem do rozwoju BPMN, oczekiwano, że BPMN będzie wykorzystywany do bardziej ogólnych celów biznesowych.
- BPM ma być metodologią agnostyczną.
- Metodologie będą zawierały wytyczne dotyczące celu i poziomu szczegółowości modelowania.
- BPMN jest tak złożony, jak to konieczne. Wystarczy używać tego, co jest potrzebne...

 Główne motywacje:

1. **Czytelność dla ludzi**
    - diagram ma być „czytany jak mapa procesu”.
2. **Jednoznaczność**
    - ten sam diagram → to samo znaczenie u każdego.
3. **Most do automatyzacji**
    - możliwość mapowania na języki wykonawcze (np. BPEL).
4. **Obsługa realnych procesów**
    - wyjątki,
    - zdarzenia,
    - kompensacje,
    - transakcje,
    - współpraca między firmami (B2B).
5. **Standaryzacja**
    - niezależność od narzędzia i dostawcy.

BPMN to **nie tylko rysowanie**, to **język procesów**.

# Basic Concepts - Podstawowe pojęcia

### Elementy diagramu
![[Pasted image 20260129155710.png]]
![[Pasted image 20260129155727.png]]
Activities - Czynności
- Czynność to praca wykonywana w ramach procesu biznesowego. Czynność może być atomowa lub nieatomowa (złożona). Rodzaje czynności, które są częścią modelu procesu to: podproces i zadanie.
- Czynności są przedstawiane jako zaokrąglone prostokąty.
- Mogą być wykonywane jednokrotnie lub mogą mieć wewnętrznie zdefiniowane pętle
![[Pasted image 20260129155747.png]]

Tasks - Zadania
- Zadanie to podstawowa czynność, która jest częścią procesu. Zadanie jest używane, gdy praca w procesie nie jest podzielona na bardziej szczegółowe poziomy modelu procesu
- Istnieją specjalne rodzaje zadań związanych z wysyłaniem i odbieraniem, zadania oparte na użytkowniku itp.
 - Do zadań można dodawać znaczniki lub ikony, aby ułatwić identyfikację rodzaju zadania.
	- Znaczniki nie mogą zmieniać obszaru zajmowanego przez zadanie ani kolidować z żadnym innym standardowym elementem BPMN.
![[Pasted image 20260129155910.png]]

Sub-Processes - Podprocesy 
- Podprocesy umożliwiają hierarchiczny rozwój procesu.
- Podproces jest złożonym działaniem, które jest zawarte w procesie. Jest ono złożone, ponieważ można je podzielić na bardziej szczegółowy poziom (proces) poprzez zestaw poddziałań.
- W przypadku zwiniętej wersji podprocesu szczegóły podprocesu nie są widoczne na diagramie. Znak „plus” w dolnej środkowej części kształtu wskazuje, że działanie jest podprocesem i ma niższy poziom szczegółowości.
- W przypadku rozwiniętej wersji podprocesu szczegóły (proces) są
widoczne w jego granicach.
- Istnieją dwa rodzaje podprocesów: wbudowane i niezależne (wielokrotnego użytku)
![[Pasted image 20260129160059.png]]

Events - Zdarzenia
- Zdarzenie to coś, co „dzieje się” w trakcie procesu biznesowego. Zdarzenia te wpływają na przebieg procesu i zazwyczaj mają przyczynę lub skutek. Mogą one rozpocząć, przerwać lub zakończyć przebieg procesu.
- Zdarzenia są okręgami.
	- Rodzaj granicy określa rodzaj zdarzenia.
![[Pasted image 20260129160302.png]]

Start Events - zdarzenia początkowe
- Zdarzenia startowe wskazują miejsce rozpoczęcia procesu.
- Istnieją różne „wyzwalacze”, które wskazują konkretne okoliczności, w których rozpoczyna się proces.
	- Zdarzenia startowe służą do oznaczania rozpoczęcia podprocesów lub sytuacji, w których rozpoczęcie nie jest zdefiniowane.
- Zdarzenie startowe połączenia zostanie usunięte w następnej wersji BPMN.
- Zdarzenia startowe służą do oznaczania rozpoczęcia podprocesów lub sytuacji, w których rozpoczęcie nie jest zdefiniowane.
![[Pasted image 20260129160419.png]]

Intermediate Events - Zdarzenia pośrednie
- Zdarzenia pośrednie mają miejsce po rozpoczęciu procesu i przed jego
zakończeniem.
- Istnieją różne „wyzwalacze”, które wskazują konkretne okoliczności zdarzenia.
- Można je umieścić w normalnym przebiegu procesu lub dołączyć do granicy działania.
![[Pasted image 20260129160602.png]]

Intermediate Events (Normal Flow) - Zdarzenia pośrednie (normalny przebieg)
- Zdarzenia umieszczone w przebiegu procesu reprezentują rzeczy, które mają miejsce podczas normalnego działania procesu.
- Mogą one reprezentować reakcję na zdarzenie (tj. odbiór wiadomości).
- Mogą one reprezentować utworzenie zdarzenia (tj. wysłanie wiadomości).

![[Pasted image 20260129160719.png]]

Intermediate Events (Attached to Boundary) - Zdarzenia pośrednie (powiązane z granicą)
- Zdarzenia powiązane z granicą działania wskazują, że działanie powinno zostać przerwane w momencie wywołania zdarzenia.
- Mogą być powiązane z zadaniami lub podprocesami.
- Służą do obsługi błędów, wyjątków i kompensacji.


![[Pasted image 20260129160823.png]]

End Events - Zdarzenia końcowe
- Zdarzenia końcowe wskazują miejsce zakończenia procesu.
- Istnieją różne „wyniki”, które wskazują konkretne okoliczności zakończenia procesu.
	- Zdarzenia początkowe służą do oznaczania rozpoczęcia podprocesów lub sytuacji, w których początek nie jest zdefiniowany.
	- Zdarzenie końcowe połączenia zostanie zastąpione w następnej wersji BPMN (prawdopodobnie sygnałem).

![[Pasted image 20260129160938.png]]

Gateways - Bramki
- Bramki są elementami modelowania, które służą do kontrolowania sposobu interakcji przepływów sekwencyjnych w momencie ich zbieżności i rozbieżności w ramach procesu
- Wszystkie typy bramek mają kształt rombu
	- Różne wewnętrzne znaczniki wskazują różne typy zachowań
	- Wszystkie bramki zarówno dzielą, jak i łączą przepływ
- Jeśli przepływ nie wymaga kontroli, bramka nie jest potrzebna. Romb oznacza zatem miejsce, w którym kontrola jest wymagana
![[Pasted image 20260129161112.png]]

Exclusive Gateways - Wyłączne bramki / Rozdzielajace *XOR*
- Wyłączne bramki (decyzje) to miejsca w procesie biznesowym, w których przepływ sekwencji może przebiegać dwiema lub więcej alternatywnymi ścieżkami. Jest to w zasadzie „rozwidlenie drogi” dla procesu.
- Podczas wykonywania procesu można wybrać tylko jedną z możliwych ścieżek wyjściowych.
- Istnieją dwa rodzaje mechanizmów decyzyjnych:
	- Dane (np. wyrażenia warunkowe)
	- Zdarzenia (np. odbiór alternatywnych komunikatów)
- Są one również wykorzystywane do łączenia przepływu sekwencyjnego.
	- Zachowanie łączenia może ulec zmianie w następnej wersji BPMN.

Exclusive Gateways, Based on Data - Ekskluzywne bramki oparte na danych
- Są to najczęściej stosowane typy bram.
	- Można je przedstawiać z wewnętrznym znacznikiem „X” lub bez niego. Najczęściej stosuje się wersję bez znacznika.
- Brama (decyzja) tworzy alternatywne ścieżki w oparciu o zdefiniowane warunki.

![[Pasted image 20260129161440.png]]

Exclusive Gateways, Based on Events - Ekskluzywne bramki oparte na zdarzeniach
- Ten rodzaj decyzji stanowi punkt rozgałęzienia w procesie, w którym alternatywy opierają się na zdarzeniach, które mają miejsce w tym punkcie procesu, a nie na warunkach
- Wielokrotne zdarzenie pośrednie służy do identyfikacji tej bramki
- Zdarzenie następujące po bramce diamentowej określa wybraną ścieżkę
	- Pierwsze zdarzenie, które zostało uruchomione, wygrywa
![[Pasted image 20260129161620.png]]

Inclusive Gateways - Bramka inkluzywna *OR*
- Bramki inkluzywne to decyzje, w przypadku których istnieje więcej niż jeden możliwy wynik.
- Do oznaczenia tej bramki używa się znaku „O”.
- Zazwyczaj po nich następuje odpowiednie połączenie.

![[Pasted image 20260129161842.png]]

Complex Gateways
- Bramki złożone to decyzje, w przypadku których można zdefiniować bardziej zaawansowane definicje zachowań.
- Do oznaczenia tej bramki używa się znaku gwiazdki.
- Złożone zachowania można zdefiniować zarówno dla zachowań łączenia, jak i dzielenia.

![[Pasted image 20260129161954.png]]

Parallel Gateways
- Bramki równoległe to miejsca w procesie, w których zdefiniowanych jest wiele ścieżek równoległych.
	- W większości sytuacji nie są one wymagane do rozgałęziania.
	- Można je wykorzystać do celów metodologicznych.
- Do oznaczenia tej bramki używa się znaku „+”.
- Bramka służy również do synchronizacji (oczekiwania) ścieżek równoległych.
![[Pasted image 20260129162056.png]]

Connectors
- Sekwencja przepływu służy do pokazania kolejności, w jakiej będą wykonywane czynności w procesie.
- Przepływ komunikatów służy do pokazania przepływu komunikatów między dwoma podmiotami, które są przygotowane do ich wysyłania i odbierania.
- Powiązanie służy do powiązania danych, informacji i artefaktów z obiektami przepływu.
- Obiekt przepływu służy do pokazania przepływu danych między dwoma podmiotami, które są przygotowane do ich wysyłania i odbierania.
![[Pasted image 20260129162219.png]]

Sequence Flow
- Przepływ sekwencyjny służy do pokazania kolejności, w jakiej będą wykonywane czynności w procesie.
- Źródło i cel muszą być jednym z następujących obiektów: zdarzenia, czynności i bramki.
- Przepływ sekwencyjny nie może przekraczać granicy podprocesu ani granicy puli.
![[Pasted image 20260129162518.png]]

Conditional Sequence Flow
-  Przepływ sekwencyjny MOŻE mieć zdefiniowany warunek, jeśli wychodzi z aktywności
	- Taka aktywność musi mieć co najmniej dwa przepływy sekwencyjne
- Warunek musi być prawdziwy, aby przepływ mógł kontynuować przepływ sekwencyjny
	- Mini-diament pokazuje, że przepływ sekwencyjny ma warunek
- Co najmniej jeden z wychodzących przepływów sekwencyjnych musi zostać wybrany podczas wykonywania procesu
![[Pasted image 20260129162744.png]]

Default Sequence Flow

- Przepływ sekwencji, który opuszcza wyłączną lub włączną bramę, można zdefiniować jako ścieżkę domyślną.
	- Zaznaczenie na początku linii wskazuje domyślny przepływ sekwencji.
- Ścieżka domyślna jest wybierana tylko wtedy, gdy wszystkie pozostałe warunki bramy są fałszywe.

![[Pasted image 20260129162828.png]]
Message Flow

- Przepływ komunikatów służy do pokazania przepływu komunikatów między dwoma uczestnikami procesu  
	- W BPMN oddzielne pule służą do reprezentowania uczestników
- Przepływ komunikatów może łączyć się z granicą puli lub z obiektem w obrębie puli
- Przepływ komunikatów nie jest dozwolony między obiektami w obrębie jednej puli
![[Pasted image 20260129163010.png]]

Associations

- Asocjacja służy do powiązania obiektów między sobą (np. artefaktów i działań).
- Asocjacje służą do pokazania, w jaki sposób dane są wprowadzane do i wyprowadzane z działań.
- Adnotacje tekstowe mogą być powiązane z obiektami.
![[Pasted image 20260129163103.png]]

Swimlanes

- BPMN wykorzystuje koncepcję znaną jako „swimlanes” (pas ruchu), aby pomóc w podziale i/lub organizacji działań.
- Istnieją dwa główne typy pasów ruchu: basen i tor.
	- Baseny reprezentują uczestników interaktywnego (B2B) diagramu procesu biznesowego.
	- Tory reprezentują podziały dla obiektów w ramach basenu.
![[Pasted image 20260129163201.png]]

Pools

- Pule reprezentują uczestników w interaktywnym (B2B) diagramie procesów biznesowych
	- Uczestnik może pełnić rolę biznesową (np. „kupujący” lub „sprzedający”) lub może być podmiotem biznesowym (np. „IBM” lub „OMG”)
- Pula może być „czarną skrzynką” lub może zawierać proces
- Interakcja między pulami jest obsługiwana poprzez przepływ komunikatów
- Przepływ sekwencji nie może przekraczać granic puli (tj. proces jest w całości zawarty w puli)

![[Pasted image 20260129163348.png]]
Lanes

- Pasma reprezentują podziały obiektów w ramach puli.
- Często reprezentują one role organizacyjne (np. kierownik, współpracownik), ale mogą reprezentować dowolną charakterystykę procesu.
- Przepływ sekwencji może przekraczać granice pasm.

![[Pasted image 20260129163402.png]]

Artifacts

- Artefakty umożliwiają wyświetlanie informacji wykraczających poza podstawową strukturę schematu blokowego procesu.
- Obecnie w BPMN istnieją trzy standardowe artefakty: obiekty danych, grupy i adnotacje.
	- Dodatkowe artefakty mogą zostać ujednolicone w późniejszej wersji.
	- Można również opracować zestawy artefaktów dla rynków wertykalnych.
- Modelarz lub narzędzie może rozszerzyć BPMN poprzez zdefiniowanie nowych artefaktów.

Text Annotations
- Adnotacje tekstowe to mechanizm umożliwiający modelarzowi dostarczenie dodatkowych informacji na temat procesu.
- Adnotacje tekstowe mogą być powiązane z konkretnym obiektem na diagramie za pomocą skojarzenia.
![[Pasted image 20260129163607.png]]


Data Objects
- Obiekty danych to artefakty, które służą do pokazania, w jaki sposób dane i dokumenty są wykorzystywane w ramach procesu.
- Obiekty danych mogą służyć do definiowania danych wejściowych i wyjściowych działań.
- Obiektom danych można nadać „stan”, który pokazuje, w jaki sposób dokument może zostać zmieniony lub zaktualizowany w ramach procesu.
![[Pasted image 20260129163711.png]]

Groups
- Grupy to artefakty służące do wyróżnienia określonych sekcji diagramu bez nakładania dodatkowych ograniczeń na wydajność – tak jak w przypadku podprocesu
	- Grupy mogą służyć do kategoryzowania elementów do celów raportowania.
- Grupy nie podlegają ograniczeniom związanym z pulami i pasami
![[Pasted image 20260129163833.png]]

Artifacts are Extendible
Artefakty są rozszerzalne.
- Modelarze i narzędzia do modelowania mogą dodawać nowe artefakty do diagramu.
	- Konkretne branże lub rynki mogą mieć własny zestaw artefaktów.
- Ich kształty nie mogą kolidować z istniejącymi kształtami.
- Nie są one częścią normalnego przepływu, ale mogą być powiązane z innymi elementami.

![[Pasted image 20260129163927.png]]

### Normal Flow

- Normalny przepływ sekwencji odnosi się do przepływu, który rozpoczyna się od zdarzenia początkowego i przebiega przez aktywności za pomocą alternatywnych i równoległych ścieżek, aż do zakończenia w zdarzeniu końcowym
	- Normalny przepływ nie obejmuje przepływu wyjątków ani przepływu kompensacyjnego
![[Pasted image 20260129164244.png]]


Link Events Within a Process
- Wydarzenia powiązane mogą być wykorzystywane jako łączniki poza stroną
- Wydarzenia powiązane mogą być wykorzystywane jako obiekty „Go-To”
![[Pasted image 20260129164345.png]]

Process Levels
- Procesy mogą być tworzone hierarchicznie, z wieloma poziomami poprzez podprocesy
- Sekwencja przepływu nie może przekraczać granic podprocesu
	- Przepływ komunikatów i powiązania mogą przekraczać granice podprocesów
![[Pasted image 20260129164430.png]]

Data Flow
Przepływ sekwencji i przepływ danych są oddzielone
![[Pasted image 20260129164549.png]]
Można je połączyć
![[Pasted image 20260129164557.png]]
Przykład zastosowania oddzielenia
![[Pasted image 20260129164605.png]]


Exception Handling
Zdarzenia pośrednie powiązane z granicą działania stanowią wyzwalacze, które mogą przerwać działanie. Wszystkie prace w ramach działania zostaną zatrzymane, a przepływ będzie kontynuowany od zdarzenia. Wyzwalaczami mogą być: timer, błędy, komunikaty itp.
![[Pasted image 20260129164708.png]]

Compensation and Transactions - Kompensacja i transakcje
- Transakcja to czynność, która ma podwójną granicę. Transakcje są obsługiwane przez protokół transakcyjny (np. WS-Transaction)
- Normalny przepływ sekwencji wychodzącej przedstawia ścieżkę prowadzącą do pomyślnego zakończenia
- Zdarzenie pośrednie anulowania przedstawia ścieżkę prowadzącą do anulowanego zakończenia
- Zdarzenie pośrednie wyjątku reprezentuje ścieżkę, którą należy podążać w przypadku zagrożenia transakcji (ale nie wykonuje się kompensacji)
- Czynności wykorzystywane do kompensacji (z znacznikiem) znajdują się poza normalnym przepływem i są powiązane z normalnymi czynnościami. Kompensacja przebiega „wstecz”.
![[Pasted image 20260129164855.png]]

Looping

Pętla czynności: Do-While;
While-Do; Wielokrotne wystąpienia
![[Pasted image 20260129165119.png]]
Pętla sekwencji przepływu
![[Pasted image 20260129165125.png]]

Timers

Timer do dodawania opóźnień w
procesie
![[Pasted image 20260129165221.png]]
Limity czasu dla obsługi wyjątków
![[Pasted image 20260129165234.png]]

Ad-Hoc processes
Nie ma z góry zdefiniowanego przepływu sekwencji.
![[Pasted image 20260129165335.png]]


Process Modeling Methodologies - Metodyki modelowania procesów
- BPMN ma być niezależny od metodyki
	- Można tworzyć proste lub złożone diagramy w oparciu o wybraną metodykę
	- Metodyki określają, jakie informacje są rejestrowane na temat procesu
- Do modelowania za pomocą BPMN można stosować wiele różnych metodyk
	- Niektóre mogą wymagać rozszerzonych artefaktów
- Przykłady metodyk:
	- LOVeM, EPC, metodyka RAD, IDEF
	- Metodologie organizacji konsultingowych

Example of EPC Modeled in BPMN
![[Pasted image 20260129165606.png]]


General Modeling Concepts - Ogólne pojęcia dotyczące modelowania

- Proces ma charakter chronologiczny. Dokładne modele powinny być ukierunkowane na oś czasu (ogólnie rzecz biorąc, od lewej do prawej strony w sekwencji)
- Procesy zazwyczaj rozpoczynają się od zdarzeń wyzwalających i prowadzą do osiągnięcia znaczących wyników biznesowych
	- Procesy mogą również reprezentować mniejsze segmenty pracy, które można ponownie wykorzystać
- Wszystkie zadania lub działania są przypisane do ról, które mają znaczenie dla osób w firmie. Należy upewnić się, że uwzględniono wszystkie istotne role, które czasami mogą wykraczać poza zakres działalności klienta.

- Kompletny model powinien przedstawiać sposób przekazywania obiektów lub danych (lub obu) oraz miejsce ich przeznaczenia
- Proces można modelować w sposób hierarchiczny (np. z wykorzystaniem podprocesów)
- Wybory dokonywane w ramach decyzji, które mają miejsce w ramach procesu, określają, która z wszystkich potencjalnych ścieżek zostanie wybrana

General Modeling Guidelines - Ogólne wytyczne dotyczące modelowania

- Ustal standardy lub wytyczne organizacyjne dotyczące opracowywania modeli i nazewnictwa elementów modelu, np.
	- Ustal konwencje nazewnictwa dla każdego typu obiektu modelowania. Na przykład wszystkie nazwy działań mogą mieć następujący format
		- czasownik + (przymiotnik/deskryptor) + rzeczownik
		- przykład: „Weryfikacja konta”
	- Aby ułatwić tworzenie raportów, nazwy powinny mieć maksymalnie 32 znaki Proces w nazwach procesów lub słów Zadanie lub Działanie w nazwach zadań
	- Aby ułatwić czytanie, wszystkie słowa powinny być pisane wielką literą
- Ustal zestaw standardowych rzeczowników, czasowników i akronimów używanych do nazywania obiektów
-  Ustal standardy metod wersjonowania powiązanych z modelem procesu i poziomem artefaktów, aby zapewnić identyfikowalność wymagań

### Orchestration vs. Choreography

- Koordynacja: przepływ pracy, procesy wewnętrzne, procesy prywatne
	- zawarte w jednej puli
- Choreografia: współpraca, procesy globalne, procesy B2B
	-  Definiowana przez interakcję między pulami

Orchestration - Koordynacja
- Orkiestracja definiuje procesy wewnętrzne dla konkretnej organizacji
	- W związku z tym są one zawarte w jednej Puli.
![[Pasted image 20260129170427.png]]

Choreography - Choreografia
- Proces choreografii przedstawia interakcje między co najmniej dwoma podmiotami gospodarczymi (modelowanymi za pomocą pul).
	- Jest on przedstawiany za pomocą przepływu komunikatów między pulami.
![[Pasted image 20260129170450.png]]
- Lub sekwencja interakcji (globalnych) rodzajów działań
![[Pasted image 20260129170624.png]]
- BPMN V2.0 prawdopodobnie zaktualizuje sposób modelowania choreografii

Zrobić zadania i powtórzyć to sobie jeszcze mi zostało ;)

