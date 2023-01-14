Strona zawierająca opis wiadomości przesyłanych pomiędzy urządzeniem a serwerem
Spis treści
* [Zapytanie](#Zapytanie)
  * [Linia startowa](#Linia-startowa)
  * [Nagłówek](#Nagłówek)
* [Odpowiedź](#Odpowiedź)
  * [Linia statusu](#Linia-statusu)
  * [Nagłówek odpowiedzi](#Nagłówek-odpowiedzi)
* [Przykładowe zapytania oraz odpowiedzi](#Przykładowe-zapytania-oraz-odpowiedzi)


# Zapytanie

Struktura zapytania jest następująca
1. Linia startowa np. OPTIONS * HTTP/1.1 (na końcu znajduje się \r\n)
2. 0 lub więcej pól nagłówka (Na końcu każdego nagłówka znajduje się \r\n)
3. Wiersz zawierający jedynie pola \r\n
4. Opcjonalnie treść komunikatu

## Linia startowa 

Struktura:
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

Opis poszczególnych metod:
| Metoda  | Opis |
| ------------- | ------------- |
| GET  | Metoda GET służy do pobierania informacji z danego serwera za pomocą podanego URI. Żądania wykorzystujące metodę GET powinny jedynie pobierać dane i nie powinny mieć żadnego innego wpływu na te dane |
| POST  | Żądanie POST służy do wysyłania danych do serwera, na przykład informacji o klientach, przesyłania plików itp. za pomocą formularzy HTML |
| HEAD | To samo co GET, ale przekazuje tylko linię statusu i sekcję nagłówka.(Nie przesyłana jest treść komunikatu) |
| OPTIONS  | Opisz opcje komunikacyjne dla zasobu docelowego |
| PUT  | Zastępuje wszystkie aktualne reprezentacje zasobu docelowego przesłaną zawartością |
| CONNECTION  | Usuwa wszystkie aktualne reprezentacje zasobu docelowego podanego przez URI |
| TRACE | Wykonuje test pętli zwrotnej wiadomości wraz ze ścieżką do zasobu docelowego |

## Nagłówek
Struktura bagłówka:
| Nazwa nagłówka | Separator | Wartośc   |
| ------------- | ------------- | ------------- |
| Accept-Charset | :  | utf-8 |

Opis poszczególnych nagłówków: 
| Nazwa nagłówka | Opis | Przykład   |
| ------------- | ------------- | ------------- |
| Accept-Charset | Zestaw znaków które są akceptowalne | Accept-Charset: utf-8 |
| Accept-Encoding | Lista dopuszczalnych kodowań | Accept-Encoding: gzip, deflate |
| Accept-Language | Lista dopuszczalnych jezyków | Accept-Language: en-US |
| Authorization | Dane uwierzytelniające | Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ== |
| Expect | Oczekiwania, które muszą być spełnione przez serwer aby pomyślnie obsłużyć żadanie | Expect: 100-continue |
| From | Adres e-mail użytkownika składającego żądanie  | From: user@example.com |
| Host | Nazwa/Adres klienta(w przypadku klienta); Nazwa/Adres oraz port TCP na którym nasłuchuje serwer. Nagłówek obowiązkowy od HTTP/1.1. Jeśli żądanie jest generowane w HTTP/2, nagłówek nie musi być używany  |  Host: en.wikipedia.org:8080 ; Host: 172.16.3.20 |
| If-Match | Serwer wykona żądaną operacje tylko wtedy gdy przesłana encja jest identyczna z wartością na serwerze. Używana głównie dla PUT.  | If-Match: "737060cd8c284d8af7ad3082f209582d" |
| If-Modified-Since | Pozwala na zwrócenie wartości 304 gdy zawartość nie została zmieniona | If-Modified-Since: Sat, 29 Oct 1994 19:43:31 GMT |
| If-None-Match | Nagłówek If-None-Match HTTP sprawia, że żądanie jest warunkowe. Dla metod GET i HEAD serwer zwróci żądany zasób ze statusem 200 tylko wtedy, gdy nie będzie on miał ETagu odpowiadającego podanym wartościom. Dla pozostałych metod, żądanie zostanie przetworzone tylko wtedy, gdy ETag ewentualnie istniejącego zasobu nie będzie pasował do żadnej z podanych wartości. | If-None-Match: "737060cd8c284d8af7ad3082f209582d" |
| If-Range | Jeśli obiekt jest niezmieniony, serwer przesyła cześć/części których brakuje klientowi. W przeciwnym razie prześlij mi cały nowy obiekt | If-Range: "737060cd8c284d8af7ad3082f209582d" |
| If-Unmodified-Since | Wyślij odpowiedź tylko wtedy, gdy obiekt nie został zmodyfikowany od określonego czasu | If-Unmodified-Since: Sat, 29 Oct 1994 19:43:31 GMT |
| Max-Forwards | Ograniczenie liczby razy, jakie wiadomość może być przekazywana przez proxy lub bramky  | Max-Forwards: 10 |
| Proxy-Authorization | Dane uwierzytelniające do połączenia z proxy. | Proxy-Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ== |
| Range | Żądanie tylko części obiektu. Bajty są numerowane od 0 | Range: bytes=500-999 |
| Referer | Jest to adres poprzedniej strony internetowej, z której nastąpiło przejście do aktualnie żądanej strony. (Słowo "referrer" było błędnie pisane w RFC, jak również w większości implementacji, do tego stopnia, że stało się standardowym użyciem i jest uważane za poprawną terminologię) | Referer: http://en.wikipedia.org/wiki/Main_Page |
| TE | Kodowania transferu, które agent użytkownika jest skłonny zaakceptować: można użyć tych samych wartości, co dla pola nagłówka odpowiedzi Transfer-Encoding, plus wartość "trailers" (związana z metodą transferu "chunked"), aby powiadomić serwer, że spodziewa się otrzymać dodatkowe pola w trailerze po ostatnim, zerowym rozmiarze | TE: trailers, [deflate](https://en.wikipedia.org/wiki/Deflate) |
| User-Agent| Ciąg znaków agenta użytkownika. | User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:12.0) Gecko/20100101 Firefox/12.0 |
| Cookie | Wartości wszystkich poprzednich ciasteczek które zostały ustawione przez serwer | Cookie: $Version=1; Skin=new; | 

Przykład zapytań:
```HTTP
GET /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```

```HTTP
POST /cgi-bin/process.cgi HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Content-Type: application/x-www-form-urlencoded
Content-Length: length
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive

licenseID=string&content=string&/paramsXML=string
```
```HTTP
POST /cgi-bin/process.cgi HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive

<?xml version="1.0" encoding="utf-8"?>
<string xmlns="http://clearforest.com/">string</string>
```

# Odpowiedź

Struktura odpowiedzi jest następująca
1. Linia status
2. 0 lub więcej pól nagłówka (Na końcu każdego nagłówka znajduje się \r\n).
3. Wiersz zawierający jedynie pola \r\n
4. Opcjonalnie treść komunikatu

## Linia statusu

Struktura:
| Wersja HTTP | = | Kod statusu | Opis kodu |
| ------------- | ------------- | ------------- | ------------- |
| HTTP/1.1 | = | 400  | Bad Request  |

Wartości kodów wraz z opisem:
1. 1xx - Informacyjny oznaczający że zapytanie zostało przyjęte i trwa jego przetwarzanie
2. 2xx - Zapytanie zostało odebrane oraz wykonane
3. 3xx - Przeniesienie informujące o przejściu na inną stronę celem dokończenia zapytania 
4. 4xx - Błąd w  strukturze zapytania 
5. 5xx - Błąd po stronie serwera 

## Nagłówek odpowiedzi
Struktura bagłówka:
| Nazwa nagłówka | Separator | Wartośc   |
| ------------- | ------------- | ------------- |
| Accept-Charset | :  | utf-8 |

Opis poszczególnych nagłówków: 
| Nazwa nagłówka | Opis | Przykład   |
| ------------- | ------------- | ------------- |
| Accept-Ranges | Akceptowalny zakres treści które obsługuje ten serwer | Accept-Ranges: bytes  |
| Age | Wiek obiektu w cache'u proxy w sekundach | Age: 12 |
| ETag | Identyfikator konkretnej wersji zasobu  | ETag: "737060cd8c284d8af7ad3082f209582d" |
| Location | Używany podczas przekierowania  | Location: http://www.w3.org/pub/WWW/People.html ; Location: /pub/WWW/People.html |
| Proxy-Authenticate | Żądanie uwierzytelnienia aby uzyskać dostęp do proxy | Proxy-Authenticate: Basic |
| Retry-After | Jeśli serwer jest tymczasowo niedostępny, instruuje to klienta, aby spróbował ponownie później. Wartość może być określonym okresem czasu (w sekundach) lub datą HTTP | Retry-After: 120 ; Retry-After: Fri, 07 Nov 2014 23:59:59 GMT  |
| Server | Nazwa serwera | Server: Apache/2.4.1 (Unix) |
| Vary | Mówi dalszym proxy, jak dopasować przyszłe nagłówki żądania, aby zdecydować, czy zbuforowana odpowiedź może być użyta zamiast żądania nowej z serwera początkowego. | Vary: * ; Vary: Accept-Language |
| WWW-Authenticate | Zawiera typ autoryzacji którą obsługuje serwer  | WWW-Authenticate: Basic |
| Set-Cookie | Ustawienie ciasteczek | Set-Cookie: UserID=JohnDoe; Max-Age=3600; Version=1 |

Przykładowe odpowiedzi:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
Content-Length: 88
Content-Type: text/html
Connection: Closed

<html>
<body>
<h1>Hello, World!</h1>
</body>
</html>
```

```HTTP
HTTP/1.1 404 Not Found
Date: Sun, 18 Oct 2012 10:36:20 GMT
Server: Apache/2.2.14 (Win32)
Content-Length: 230
Connection: Closed
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html>
<head>
   <title>404 Not Found</title>
</head>
<body>
   <h1>Not Found</h1>
   <p>The requested URL /t.html was not found on this server.</p>
</body>
</html>
```

```HTTP
HTTP/1.1 400 Bad Request
Date: Sun, 18 Oct 2012 10:36:20 GMT
Server: Apache/2.2.14 (Win32)
Content-Length: 230
Content-Type: text/html; charset=iso-8859-1
Connection: Closed

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html>
<head>
   <title>400 Bad Request</title>
</head>
<body>
   <h1>Bad Request</h1>
   <p>Your browser sent a request that this server could not understand.</p>
   <p>The request line contained invalid characters following the protocol string.</p>
</body>
</html>
```

# Przykładowe zapytania oraz odpowiedzi 
## Metoda GET
Zapytanie:
```HTTP
GET /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```
Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
ETag: "34aa387-d-1568eb00"
Vary: Authorization,Accept
Accept-Ranges: bytes
Content-Length: 88
Content-Type: text/html
Connection: Closed

<html>
<body>
<h1>Hello, World!</h1>
</body>
</html>
```
## Metoda HEAD
Zapytanie:
```HTTP
HEAD /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```

Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
ETag: "34aa387-d-1568eb00"
Vary: Authorization,Accept
Accept-Ranges: bytes
Content-Length: 88
Content-Type: text/html
Connection: Closed
```

## Metoda POST
Zapytanie:
```HTTP
POST /cgi-bin/process.cgi HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Content-Type: text/xml; charset=utf-8
Content-Length: 88
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive

<?xml version="1.0" encoding="utf-8"?>
<string xmlns="http://clearforest.com/">string</string>
```

Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
ETag: "34aa387-d-1568eb00"
Vary: Authorization,Accept
Accept-Ranges: bytes
Content-Length: 88
Content-Type: text/html
Connection: Closed

<html>
<body>
<h1>Request Processed Successfully</h1>
</body>
</html>
```

## Metoda PUT
Zapytanie:
```HTTP
PUT /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Connection: Keep-Alive
Content-type: text/html
Content-Length: 182

<html>
<body>
<h1>Hello, World!</h1>
</body>
</html>
```
Odpowiedź:
```HTTP
HTTP/1.1 201 Created
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Content-type: text/html
Content-length: 30
Connection: Closed

<html>
<body>
<h1>The file was created.</h1>
</body>
</html>
```

## Metoda DELETE
Zapytanie:
```HTTP
DELETE /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Connection: Keep-Alive
```

Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Content-type: text/html
Content-length: 30
Connection: Closed

<html>
<body>
<h1>URL deleted.</h1>
</body>
</html>
```


## Metoda CONNECT
Zapytanie:
```HTTP
CONNECT www.tutorialspoint.com HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
```

Odpowiedź:
```HTTP
HTTP/1.1 200 Connection established
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
```

## Metoda OPTIONS
Zapytanie:
```HTTP
OPTIONS * HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
```

Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Allow: GET,HEAD,POST,OPTIONS,TRACE
Content-Type: httpd/unix-directory
```

## Metoda TRACE
Zapytanie:
```HTTP
TRACE / HTTP/1.1
Host: www.tutorialspoint.com
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
```

Odpowiedź:
```HTTP
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Connection: close
Content-Type: message/http
Content-Length: 39

TRACE / HTTP/1.1
Host: www.tutorialspoint.com
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
```