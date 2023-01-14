Strona zawierająca opis wiadomości przesyłanych pomiędzy urządzeniem a serwerem

# Podstawowe informacje na temat wiadomości HTTP

Struktura wiadomości jest następująca
1. Linia startowa np. OPTIONS * HTTP/1.1 (na końcu znajduje się \r\n)
2. 0 lub więcej pól nagłówka (Na końcu każdego nagłówka znajduje się \r\n)
3. Wiersz zawierający jedynie pola \r\n
4. Opcjonalnie treść komunikatu

## Struktura lini startowej