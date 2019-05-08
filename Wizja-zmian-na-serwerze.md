# Wizja zmian na serwerze InFUN

## Zmiany w istniejącej funkcjonalności

1. Usunięcie klas udostępniających niepotrzebne z punktu widzenia serwera Speed-game funkcjonalności.
1. Poprawa obsługi błędów po stronie widoku.
1. Refactoring kodu
    1. Usunięcie nieużywanych klas.
    1. Separacja kontrolera na mniejsze kontrolery: osobny do Rest API, osobny do MVC
    1. Usunięcie zbędnych komentarzy.
    1. Podział długich skomplikowanych metod na mniejsze - poprawa czytelności kodu.
    1. Przeniesienie logiki z klasy kontrolera do klasy serwisowej
    1. Przeniesienie logiki z klasy `Game.class` i `User.class` do klasy serwisowej
    1. Poprawa logowania (wykorzystanie logera)

## Nowe funkcjonalności

1. Dodanie warstwy persystencji z wykorzystaniem bazy in-memory H2
1. Dodanie podstrony z oceną gry.
1. Dodanie strony administracyjnej z możliwością:
    1. dodawania gier
    1. aktualizowania listy dostępnych gier w aktualnej rozgrywce
    1. przeglądu logów serwera
1. Dodanie prostej autoryzacji administratora.
1. Opracowanie algorytmu przydzielania gier użytkownikom na podstawie ocen (promowanie nowych gier).

## Projekt algorytmu oceny przydziału gier

`Probability = (3*5 + AmountOfRatings*AverageRating) / (3 + AmountOfRatings)`

Żeby każda gra zawsze miała szansę na bycie wylosowaną oraz by pomóc nowym grą w pozyskaniu większej ilości ocen opracowaliśmy prosty algorytm. Do obliczania prawdopodobieństwa wybrania danej gry będziemy do wszystkich wystawionych grze ocen dodawać 3 maksymalne oceny.

## Na następne przybliżenie (15.05.19):

1. Strona do konfiguracji gry:
    1. Usunąć dodawanie pokoju, liczbę gier.
    1. Zmiana nazw: "Stwórz grę", "Konfiguracja gry".
    1. Button "Zatwierdź" do modyfikacji gry, "Anuluj".
    1. Zalinkować na stronie "/manage" pozostałe podstrony do zarządzania.
1. Strona "/joinGame"
    1. Usunąć mechanizm autentykacji z ciasteczkami.