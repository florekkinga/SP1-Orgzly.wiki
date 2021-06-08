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
Po uruchomieniu aplikacji uruchomi się ekran z notebookami.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/main_screen.PNG)

# Zakres odpowiedzialności
* User Interface (UI) - Kinga Florek
* Wdrożenie biblioteki Jsch oraz wykorzystanie jej do utworzenia połączenia SSH - Jakub Popielarz
* Integracja UI z backend'em - Radosław Mikołajczyk