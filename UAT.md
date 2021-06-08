## Scenariusze
1. Po przejściu do _Repositories_, użytkownik ma możliwość wybrać opcję _SSH Connection_.  `PASSED`

2. Po kliknięciu w przycisk _LOAD SSH PUBLIC KEY (OPTIONAL)_ pojawia się pop-up, w którym użytkownik może wkleić prywatny klucz jako tekst. `PASSED`

3. Użytkownik może wyjść z okienka do wklejenia klucza prywatnego, wyczyścić zawartość oraz zapisać wartość klucza. `PASSED`

4. Użytkownik musi podać nazwę hosta lub adres IP, nazwę użytkownika, hasło i ścieżkę do katalogu docelowego. Ale w momencie podania klucza prywatnego, hasło nie jest wymagane. `PASSED`

5. Przycisk _TEST CONNECTION_ sprawdza połączenie z serwerem i wyświetla informację o statusie. W momencie wystąpienia problemu pod przyciskiem pojawia się treść wyjątku. `PASSED`

6. Po ponownym wejściu w zapisane repozytorium SSH użytkownik powinien mieć możliwość edycji zapisanej już konfiguracji połączenia. `PASSED`

7. Po utworzeniu notatki i kliknięciu przycisku synchronizacji pliki powinny zostać pobrane z serwera (jeśli istnieją) oraz wysłane z pamięci urządzenia na serwer. `PASSED`

8. Użytkownik powinien mieć możliwość nadpisania swojej wersji notatki/notatek z serwera lub z aplikacji. `PASSED`

9. Po zmianie nazwy notatki, nazwa powinna zostać również zmieniona na serwerze. `PASSED`

10. Po usunięciu notatki z zaznaczoną opcją _Delete linked remote notebook_, notatka powinna zostać również usunięta z serwera. `PASSED`

11. Po usunięciu notatki bez zaznaczonej opcji _Delete linked remote notebook_, notatka powinna zostać usunięta tylko z aplikacji, natomiast na serwerze powinna ona nadal istnieć. `PASSED`

12. W przypadku wykrycia przez aplikację różnicy między notatkami, podczas synchronizacji powinien pojawić się komunikat _Both local and remote notebook have been modified_. `PASSED`

13. W przypadku kiedy notatka na serwerze istnieje, a użytkownik utworzy nową notatkę z poziomu aplikacji o takiej samej nazwie i kliknie przycisk synchronizacji, aplikacja powinna zablokować taką transakcję oraz wyświetlić komunikat błędu: _Notebook has no link and one or more remote notebooks with the same name exist_. `PASSED`