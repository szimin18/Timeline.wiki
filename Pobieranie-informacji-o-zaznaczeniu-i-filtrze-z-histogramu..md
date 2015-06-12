## Pobieranie informacji o filtrowaniu danych (Histogram)
Na histogramie rysowany jest suwak o zmiennej szerokości i pozycji. Histogram będzie posiadał mechanizm listenerów powiadamiających o zmianie położenia lub rozmiaru suwaka. Wszystkie zarejestrowane listenery powiadamiane są o każdej takiej zmianie.
  
Obiekt zdarzenia przesyłany wraz z powiadomieniem będzie zawierał informację o położeniu początku i końcu suwaka wyrażoną jako czas. Ponadto będzie zawierał metodę umożliwiającą pobranie listy zdarzeń które zaszły w przedziale określonym przez suwak.

Ten sposób obsługi eventów powinien być stosunkowo wydajny. Suwak da się przesuwać tylko o wielokrotność szerokości jednego słupka histogramu. Ograniczy to ilość tworzonych obiektów eventów. Ponadto obiekt eventu zawiera tylko podstawowe informacje i jego stworzenie stanowi małe obciążenie dla programu. Jedyna pracochłonna metoda - przefiltrowanie listy zdarzeń - wywoływana jest tylko na żądanie użytkownika.

### API
klasa `HistogramFilterChangeEvent`:
* `Histogram getSource()` - zwraca histogram, na którym nastąpiła zmiana filtra
* `Date getBeginning()` - zwraca czas rozpoczęcia obecnego obszaru wybranego do filtra
* `Date getEnd()` - zwraca czas zakończenia obecnego obszaru wybranego do filtra
* `List<TimelineCategory> getFilteredEvents()` - filtruje listę eventów i zwraca tylko te, które znalazły się w wybranym przedziale

interfejs `HistogramFilterChangeListener`:
* `void filterChanged(HistogramFilterChangeEvent event)` - metoda wywoływana jako reakcja na wystąpienie eventu 

## Pobieranie informacji o zaznaczeniu danych (Histogram)
Dowolny element na histogramie może zostać kliknięty co powoduje dodanie go do zaznaczenia, lub - jeśli już wcześniej był zaznaczony - wykluczenie go z niego. Podobnie jak w wypadku filtrowania istnieje event informujący o zmianie zaznaczenia.

### API
klasa `HistogramSelectionChangeEvent`:
* `Histogram getSource()` - zwraca histogram, na którym nastąpiła zmiana filtra
* `List<TimelineEvent> getSelectedEvents()` - tworzy i zwraca listę wszystkich eventów, które należą do zaznaczonych elementów histogramu

interfejs `HistogramSelectionChangeListener':
* `void selectionChanged(HistogramSelectionChangeEvent event)` - metoda wywoływana jako reakcja na wystąpienie eventu 

## Pobieranie informacji o zaznaczeniu danych (Zegar)
Dowolny element na zegarze może zostać kliknięty co powoduje wysłanie zdarzenia informującego o jego zaznaczeniu


### API
interfejs `IClockSelectionListener':

* `public void selectionRemoved()` - informuje o usunięciu zaznaczenia
* `public void selectionChanged(DayOfWeek dayOfWeek, String hourDescription)` - informuje o wybraniu elementu (dzień i zakres godzin)
