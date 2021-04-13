# Estymaty czasowe
Korzystając z ilości godzin podanej w syllabusie wyliczyliśmy, że dysponujemy około 202,5 godzinami (czyli 25 dniami roboczymi po 8 godzin każdy).
Jest to jedynie wyliczenie poglądowe, realnie każdy z 3 członków zespołu jest w stanie poświęcić na realizację projektu około 8 dni roboczych po 8 godzin każdy.

Przewidujemy czas trwania projektu do 9.06.2021, by uwzględnić dodatkowy czas potrzebny na przygotowanie do sesji egzaminacyjnej. Dzieląc ten okres na dwutygodniowe sprinty otrzymaliśmy ich 6, z czego pierwszy kończy się 31.03.2021.

W związku z tymi przewidywaniami nie będzie możliwe zaimplementowanie zarówno możliwości synchronizacji z serwerem SSH jak i GoogleDrive. 

# Harmonogram sprintów
## Sprint 1 - 31.03.2021
> Stworzenie harmonogramu

> Stworzenie specyfikacji

> Stworzenie wizualizacji

> Stworzenie repozytorium projektu 
## Sprint 2 - 14.04.2021
> Stworzenie layoutu dla okna połączenia się poprzez SSH z serwerem (screen poglądowy w sekcji dodatki)

> Dodanie przycisków synchronizacji do bocznego menu (screen poglądowy w sekcji dodatki)

> Dodanie przycisku SSH do menu Repositories (screen poglądowy w sekcji dodatki)
 
> Wstępna, szkieletowa implementacja nawiązania połączenia SFTP

> Przeanalizowanie istniejącego kodu do synchronizacji repozytoriów 

> Stworzenie testowego serwera SSH/SFTP

> Dodanie przycisku SSH do view Repositories gdy nie ma jeszcze podpiętego żadnego repository (layout)

> Obsługa przycisku SSH w Repository Activity, gdy nie ma jeszcze podpiętego żadnego repository

## Sprint 3 - 28.04.2021
> Implementacja połączenia SFTP wraz ze wstępną implementacją przesyłania plików 

> Integracja UI z metodami połączenia 

> Integracja UI z metodami przesyłu plików

> Stworzenie testów jednostkowych

> Implementacja obsługi isniejącego przycisku Delete (okno Repositories) dla połączenia SSH

## Sprint 4 - 12.05.2021
> Pełna implementacja połączenia SFTP i przesyłania plików

> Integracja pobranych plików z serwera z aplikacją (wyświetlenie dodanych notatek lub usunięcie)

> Implementacja możliwości autentykacji hasłem z poziomu aplikacji

> Implementacja możliwości synchronizacji plików w kierunku aplikacja - serwer

## Sprint 5 - 26.05.2021
> Implementacja możliwości synchronizacji plików w obu kierunkach

> Wstępna implementacja możliwości autentykacji za pomocą klucza 

> Integracja stworzonych funkcjonalności z istniejącym UI aplikacji

## Sprint 6 - 09.06.2021
> Pełna implementacja autentykacji za pomocą klucza z poziomu aplikacji

> Przeprowadzenie testów "user acceptance"

> Uzupełnienie dokumentacji projektu
