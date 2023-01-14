Strona zawierająca opis wiadomości przesyłanych pomiędzy urządzeniem a serwerem

# Podstawowe informacje na temat wiadomości HTTP

Struktura wiadomości jest następująca
1. Linia startowa np. OPTIONS * HTTP/1.1 (na końcu znajduje się \r\n)
2. 0 lub więcej pól nagłówka (Na końcu każdego nagłówka znajduje się \r\n)
3. Wiersz zawierający jedynie pola \r\n
4. Opcjonalnie treść komunikatu

## Struktura lini startowej

| Metoda  | Ścieżka | Wersja protokołu |
| ------------- | ------------- | ------------- |
| GET  | /  | HTTP/1.0  |
| POST  | *  | HTTP/1.1  |
| HEAD | http://www.w3.org/pub/WWW/TheProject.html  |   |
| OPTIONS  | /pub/WWW/TheProject.html  |   |
| PUT  | /setTime  |   |
| DELETE  |   |   |
| CONNECTION  |   |   |
| TRACE |   |   |

Przykładowe linie startowe:
* OPTIONS * HTTP/1.1
* GET http://www.w3.org/pub/WWW/TheProject.html HTTP/1.1
* GET /pub/WWW/TheProject.html HTTP/1.1

Opis poszczególnych metod 
| Metoda  | Opis |
| ------------- | ------------- |
| GET  | Metoda GET służy do pobierania informacji z danego serwera za pomocą podanego URI. Żądania wykorzystujące metodę GET powinny jedynie pobierać dane i nie powinny mieć żadnego innego wpływu na te dane |
| POST  | Żądanie POST służy do wysyłania danych do serwera, na przykład informacji o klientach, przesyłania plików itp. za pomocą formularzy HTML |
| HEAD | To samo co GET, ale przekazuje tylko linię statusu i sekcję nagłówka.(Nie przesyłana jest treść komunikatu) |
| OPTIONS  | Opisz opcje komunikacyjne dla zasobu docelowego |
| PUT  | Zastępuje wszystkie aktualne reprezentacje zasobu docelowego przesłaną zawartością |
| CONNECTION  | Usuwa wszystkie aktualne reprezentacje zasobu docelowego podanego przez URI |
| TRACE | Wykonuje test pętli zwrotnej wiadomości wraz ze ścieżką do zasobu docelowego |
