# Cel projektu
Projekt ma za zadanie rozszerzyć istniejące funkcjonalności aplikacji Orgzly, która służy do notowania w formacie org-mode. Celem naszego projektu jest dodanie możliwości synchronizacji plików poprzez wykorzystanie protokołu SSH. 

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

# Design
![](https://i.ibb.co/MCLMSm5/Webp-net-resizeimage-2.jpg)![](https://i.ibb.co/Jsw0BPS/Webp-net-resizeimage-3.jpg)![](https://i.ibb.co/JkhR3H8/Webp-net-resizeimage-1.jpg)

# Finalne UI
![](https://i.ibb.co/44pGwkp/repos.png)
![](https://i.ibb.co/qgCRL0w/ssh.png)
![](https://i.ibb.co/SRF3JRK/sync.png)

# Użyte biblioteki
1. Funkcjonalność synchronizacji plików za pomocą protokołu SSH została dostarczona przy użyciu biblioteki Jsch, która jest oparta o licencję BSD



