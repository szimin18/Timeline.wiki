## Pobieranie informacji o filtrowaniu danych
Na histogramie rysowany jest suwak o zmiennej szerokości i pozycji. Histogram będzie posiadał mechanizm listenerów powiadamiających o zmianie położenia lub rozmiaru suwaka. Wszystkie zarejestrowane listenery powiadamiane są o każdej takiej zmianie.  
Obiekt zdarzenia przesyłany wraz z powiadomieniem będzie zawierał informację o położeniu początku i końcu suwaka wyrażoną jako czas. Ponadto będzie zawierał metodę umożliwiającą pobranie listy zdarzeń które zaszły w przedziale określonym przez suwak.
Ten sposób obsługi eventów powinien być stosunkowo wydajny. Suwak da się przesuwać tylko o wielokrotność szerokości jednego słupka histogramu. Ograniczy to ilość tworzonych obiektów eventów. Ponadto obiekt eventu zawiera tylko podstawowe informacje i jego stworzenie stanowi małe obciążenie dla programu. Jedyna pracochłonna metoda - przefiltrowanie listy zdarzeń - wywoływana jest tylko na żądanie użytkownika.
### Interfejs
klasa `HistogramFilterChangeEvent`:
     Histogram getSource() // zwraca histogram, na którym nastąpiła zmiana filtra.
     Date getBeginning()   // zwraca czas rozpoczęcia obecnego obszaru wybranego do filtra
     Date getEnd()         // zwraca czas zakończenia obecnego obszaru wybranego do filtra
     List<TimelineCategory> getFilteredEvents()  
                           // filtruje listę eventów i zwraca tylko te, które znalazły się w wybranym przedziale