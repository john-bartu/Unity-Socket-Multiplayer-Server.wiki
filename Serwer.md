1. Tworzy osobny wątek dla wejścia dla administratora żeby móc wpisywać jakieś komendy stat itp
2. Następnie tworzy się socket servera i on nasłuchuje. Jeżeli jakiś client chce się połączyć. Połączenie jest przechwytywane i dla każdego z clientów tworzony jest nowy Thread
3. Każdy thread clienta nasłuchuje czy jest jakaś wiadomość dopiero wtedy jest generowana odpowiedź

(założenie było takie że serwer sam nie wysyła nic do Clienta. Tylko na żądanie clienta serwer coś odpowiada)

![](https://github.com/john-bartu/Unity-Socket-Multiplayer-Server/blob/master/images/MicrosoftTeams-image.png)
Tak wygląda nowo postawiony serwer z uruchomioną komendą stat