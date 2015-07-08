# Model danych

Podstawowymi obiektami reprezentującymi model danych są obiekty klasy `TimelineEvent` oraz `TimelineDataSet`. Obiekt `TimelineEvent` przedstawia pojedyncze wydarzenie umiejscowione w czasie. Obiekt `TimelineDataSet` przedstawia zbiór obiektów w czasie, grupując je i dodając im wspólną właściwość - kolor.

### API

Obiekt `TimelineEvent` tworzony jest za pomocą metody statycznej: `TimelineEvent.newInstance(Date dateTime, Object referencedObject)`, która przyjmuje datę i czas i na jej podstawie tworzy punkt w czasie o unikatowym ID. Można także przekazać do metody obiekt powiązany z danym wydarzeniem czasowym. Można go potem pobrać z wydarzenia używając metody: `public Object getReferencedObject()`.

Obiekt `TimelineDataSet` tworzony jest za pomocą konstruktora `TimelineDataSet.newInstance(List<TimelineEvent> unsortedEvents, Color color)` przyjmującego jako parametry listę wydarzeń, która nie musi być posortowana oraz kolor, który zostanie użyty do reprezentacji danych z danego DataSetu. Zamiast koloru jako drugi argument można przekazać obiekt rozszerzający `IDataSetColorProvider`. Obiekt ten generuje kolor zbioru danych mogąc do tego wykorzystać listę wydarzeń. Istnieje też wersja metody `newInstance`, która nie przyjmuje drugiego argumentu. W tej wersji używany jest domyślny zestaw kolorów, które są używane dla kolejnych zbiorów danych.

# Histogram

## Tworzenie
Klasa posiada dwa publiczne konstruktory:
* `Histogram(List<TimelineDataSet> timelineDataSets, GroupingMethod groupingMethod)`
* `Histogram(List<TimelineDataSet> timelineDataSets)`
Przyjmują one listę zbiorów danych, które mają być przedstawione na histogramie oraz - opcjonalnie - metodę grupowania.

## Pobieranie informacji o filtrowaniu danych
Na histogramie rysowany jest suwak o zmiennej szerokości i pozycji. Histogram będzie posiadał mechanizm listenerów powiadamiających o zmianie położenia lub rozmiaru suwaka. Wszystkie zarejestrowane listenery powiadamiane są o każdej takiej zmianie.
  
Obiekt zdarzenia przesyłany wraz z powiadomieniem będzie zawierał informację o położeniu początku i końcu suwaka wyrażoną jako czas. Ponadto będzie zawierał metodę umożliwiającą pobranie listy zdarzeń które zaszły w przedziale określonym przez suwak.

Ten sposób obsługi eventów powinien być stosunkowo wydajny. Suwak da się przesuwać tylko o wielokrotność szerokości jednego słupka histogramu. Ograniczy to ilość tworzonych obiektów eventów. Ponadto obiekt eventu zawiera tylko podstawowe informacje i jego stworzenie stanowi małe obciążenie dla programu. Jedyna pracochłonna metoda - przefiltrowanie listy zdarzeń - wywoływana jest tylko na żądanie użytkownika.

### API

Klasa `Histogram`:

* `public void addFilterChangeListener(HistogramFilterChangeListener listener)` - dodaje listenera nasłuchującego na zdarzenia związane ze zmianą filtra
* `public void removeFilterChangeListener(HistogramFilterChangeListener listener)` - usuwa listenera nasłuchującego na zdarzenia związane ze zmianą filtra

Klasa `HistogramFilterChangeEvent`:
* `Histogram getSource()` - zwraca histogram, na którym nastąpiła zmiana filtra
* `Date getBeginning()` - zwraca czas rozpoczęcia obecnego obszaru wybranego do filtra
* `Date getEnd()` - zwraca czas zakończenia obecnego obszaru wybranego do filtra
* `List<TimelineCategory> getFilteredEvents()` - filtruje listę eventów i zwraca tylko te, które znalazły się w wybranym przedziale

Interfejs `HistogramFilterChangeListener`:
* `void filterChanged(HistogramFilterChangeEvent event)` - metoda wywoływana jako reakcja na wystąpienie eventu 

## Pobieranie informacji o zaznaczeniu danych
Dowolny element na histogramie może zostać kliknięty co powoduje dodanie go do zaznaczenia, lub - jeśli już wcześniej był zaznaczony - wykluczenie go z niego. Podobnie jak w wypadku filtrowania istnieje event informujący o zmianie zaznaczenia.

### API

Klasa `Histogram`:

* `public void addSelectionChangeListener(HistogramSelectionChangeListener listener)` - dodaje listenera nasłuchującego na zdarzenia związane ze zmianą zaznaczenia
* `public void removeSelectionChangeListener(HistogramSelectionChangeListener listener)` - usuwa listenera nasłuchującego na zdarzenia związane ze zmianą zaznaczenia

Klasa `HistogramSelectionChangeEvent`:
* `Histogram getSource()` - zwraca histogram, na którym nastąpiła zmiana filtra
* `List<TimelineEvent> getSelectedEvents()` - tworzy i zwraca listę wszystkich eventów, które należą do zaznaczonych elementów histogramu

Interfejs `HistogramSelectionChangeListener':
* `void selectionChanged(HistogramSelectionChangeEvent event)` - metoda wywoływana jako reakcja na wystąpienie eventu 

# Zegar

## Tworzenie nowej instancji

Stworzenie nowej instancji zegara odbywa się przez wywołanie statycznej metody `newInstance` klasy `Clock`. Metoda ta przyjmuje jeden lub cztery parametry. Obowiązkowym parametrem jest lista obiektów klasy `TimelineDataSet` będących źródłem danych dla wykresu kołowego. Opcjonalnie można także przekazać trzy argumenty klasy `Color` odpowiadające kolejno bazowemu kolorowi elementów wykresu, kolorowi podświetlonych elementów wykresu oraz kolorowi elementów zaznaczonych. Obiekt zwrócony przez metodę `newInstance` jest klasy Clock, która rozszerza bezpośrednio klasę `Pane`, a więc może być obsługiwany jak zwykły obiekt graficzny technologii JavaFX.

### API
Klasa `Clock`:

* `public Clock newInstance(List<TimelineDataSet> timelineDataSets)` - tworzy instancję zegara w oparciu o przekazane zbiory danych
* `public static Clock newInstance(List<TimelineDataSet> timelineDataSets, Color chartBaseColor, Color chartHighlightedColor, Color chartSelectedColor)` - jak wyżej, przyjmuje także trzy argumenty odpowiadjące kolorom na wykresie: bazowemu, podświetlenia oraz zaznaczenia

## Pobieranie informacji o zaznaczeniu danych
Dowolny element na zegarze może zostać kliknięty co powoduje wysłanie zdarzenia informującego o aktualnym zaznaczeniu.

### API
Klasa `ClockSelectionEvent`:

* `public Iterable<TimelineEvnt> getSelectedEvents()` - zwraca obiekt do iteracji po zdarzeniach należących do zaznaczenia. Ewaluacja zdarzeń jest leniwa
* `public boolean isSliceSelected(DayOfWeek dayOfWeek, int hour)` - sprawdza, czy element wykresu odpowiadający podanemu dniowi tygodnia i podanej godzinie należy do zaznaczonych elementów wykresu
* `public int getSelectedEventsCount()` - zwraca ilość wydarzeń należących do zaznaczenia, ewaluacja NIE jest leniwa

Interfejs `IClockSelectionListener`:

* `public void selectionChanged(ClockSelectionEvent event)` - informuje o zmianie zaznaczenia. Dodatkowe informacje można uzyskać z obiektu `event`

Klasa `Clock`:

* `public void addSelectionListener(IClockSelectionListener listener)` - dodaje listenera nasłuchującego na zdarzenia związane ze zmianą zaznaczenia
* `public void removeSelectionListener(IClockSelectionListener listener)` - usuwa listenera nasłuchującego na zdarzenia związane ze zmianą zaznaczenia
