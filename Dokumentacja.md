# Identyfikacja i opis wymagań

Wymagania, które powinno realizować oprogramowanie:
* użytkownik powinien mieć możliwość wyboru synchronizacji poprzez SSH w momencie kliknięcia odpowiedniego przycisku w menu synchronizacji.
* po wyborze metody synchronizacji plików, aplikacja powinna wyświetlać menu logowania.
* menu logowania dla metody synchronizacji poprzez SSH ma umożliwiać wprowadzenie adresu serwera, nazwy użytkownika oraz hasła.
* dodatkowo, menu logowania powinno posiadać przycisk umożliwiający wgranie klucza SSH, którym będzie można się zalogować.
* aplikacja powinna obsługiwać błędy podczas logowania; powinnien zostać wyświetlony odpowiedni komunikat w zależności od błędu.
* użytkownik po utworzeniu nowej notatki poprzez kliknięcie przycisku w menu ma mieć możliwość umieszczania pliku na serwerze (przycisk synchronizacji na serwer).
* w momencie kliknięcia przycisku synchronizacji z serwera, pliki powinny być pobrane oraz zapisane w pamięci urządzenia.
* synchronizacja plików odbywa się przy pomocy protokołu SSH.
* menu Repositories zawiera dodatkową opcję SSH Connection.

# Spełnione wymagania
Wszystkie powyższe wymagania zostały zrealizowane.

# Instrukcja instalacji/wdrożenia
Aplikacja _Orgzly_ jest dostępna wyłącznie na urządzenia z systemem android.

Z uwagi na fakt, że nowa funkcjonalność aplikacji nie jest dostępna w Google Play, jej instalacja będzie wymagała pobrania z repozytorium pliku instalacyjnego _Orgzly.apk_

Plik można pobrać z repozytorium: [SP1_Orgzly](https://github.com/florekkinga/SP1-Orgzly/)

Po pobraniu plik należy zainstalować bezpośrednio na urządzeniu.
# Instrukcja użytkowania
Po uruchomieniu aplikacji uruchomi się ekran z notebookami. Aby utworzyć nowe repozytorium do przesyłania plików na serwer z wykorzystaniem protokołu SSH należy przejść do ustawień. Możemy to osiągnąć klikając np. w zaznaczony poniżej element.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/main_screen.PNG)

Po kliknięciu należy kliknąć w _Settings_.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/settings.PNG)

Następnie należy kliknąć _Sync_.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/settings_2.PNG)

W kolejnym kroku należy kliknąć _Repositories_.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/repositories.PNG)

Po kliknięciu zostanie wyświetlone menu z wszystkimi możliwymi integracjami.

Aby utworzyć nowe repozytorium SSH należy kliknąć _SSH CONNECTION_.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/repositories_2.PNG)

Po wciśnięciu przycisku nastąpi przekierowanie do okna, które umożliwia dodanie nowego połączenia SSH.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/SSH_Connection_screen.PNG)

Połączenie do serwera SSH można uzyskać poprzez:
1. Podanie adresu IP lub nazwy hosta; nazwy użytkownika; hasła; ścieżki do katalogu, w którym będą przechowywane notatniki.
2. Podanie adresu IP lub nazwy hosta; nazwy użytkownika; klucza publicznego; ścieżki do katalogu, w którym będą przechowywane notatniki.

Aby dodać klucz publiczny, należy kliknąć w przycisk _LOAD SSH PUBLIC KEY (OPTIONAL)_ oraz wkleić go w postaci tekstu. Po wklejeniu klucza. Należy go zapisać poprzez naciśnięcie przycisku _SET_. Przyciks _CLEAR_ resetuje wartość pola tekstowego, natomiast przycisk _CANCEL_ powoduje powrót do okna tworzenia repozytorium SSH.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/SSH_Key.PNG)


# Zakres odpowiedzialności
* User Interface (UI) - Kinga Florek
* Wdrożenie biblioteki Jsch oraz wykorzystanie jej do utworzenia połączenia SSH - Jakub Popielarz
* Integracja UI z backend'em - Radosław Mikołajczyk