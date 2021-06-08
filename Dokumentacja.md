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

Zalecane jest przetestować połączenie przed zapisaniem repozytorium. W tym celu należy kliknąć przycisk _TEST CONNECTION_.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/test_connection_1.PNG)

Informacja o rezultacie testowego połączenia z serwerem jest widoczna pod przyciskiem _TEST CONNECTION_. Jeśli połączenie zostało nawiązane poprawnie można zapisać repozytorium klikając w ikonkę w prawym górnym rogu.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/save_repo.PNG)

Po zapisaniu nowo utworzone repozytorium zostaje dodane do _Repositories_, z którego poziomu możemy je usunąć (poprzez dłuższe kliknięcie w dane repozytorium, a następnie _Delete_) lub edytować klikając na dane repozytorium.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/saved_repo_view.PNG)

Po ukończonej konfiguracji można przejść do ekranu początkowego klikając ikony powrotu w lewym górnym rogu.

Aby utworzyć nową notatkę należy nacisnąć _+_ w prawym dolnym rogu.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/new_note.PNG)

Po utworzeniu notatki/notatek w celu synchronizacji plików z repozytorium SSH należy kliknąć:
1. Ikonę w lewym górnym rogu.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/sync_way1.PNG)

Z tego poziomu należy kliknąć:

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/sync_way1_click.PNG)

2. Lub ikonę w prawym górnym rogu.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/sync_way2.PNG)

Oraz przycisk _Sync_:

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/sync_way2_click.PNG)

Po synchronizacji notatki z serwera zostaną ściągnięte do aplikacji, natomiast notatki z aplikacji zostaną wysłane na serwer.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/sync_result.PNG)

W przypadku wystąpienia konfliktu między notatkami lub chęci jej nadpisania, należy dłużej kliknąć na wybraną notatkę oraz wybrać odpowiednią opcję.
1. Pierwsza ikona z strzałką w dół nadpisuje notatkę, pobierając ją z serwera SSH.
2. Druga ikona z strzałką w górę nadpisuje notatkę, wysyłając ją na serwer SSH.

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/overwriting.PNG)

Z tego poziomu są dostępne inne opcje dostępne po kliknięciu w trzy kropki znajdujące się obok dwóch ikon do nadpisywania notatki:

![](https://github.com/florekkinga/SP1-Orgzly/blob/main/Dokumentacja/wiki_images/other_sync_options.PNG)

1. _Rename_ zmienia nazwę notatki zarówno w aplikacji jak i na serwerze SSH.
2. _Set Link_ zmienia link do repozytorium.
3. _Export_ służy do eksportu danej notatki do pamięci wewnętrznej urządzenia.
4. _Delete_ usuwa notatkę (z możliwością wyboru usunięcia jej zarówno z serwera).

# Zakres odpowiedzialności
* User Interface (UI) - Kinga Florek
* Wdrożenie biblioteki Jsch oraz wykorzystanie jej do utworzenia połączenia SSH - Jakub Popielarz
* Integracja UI z backend'em - Radosław Mikołajczyk