Dla serwera jest przygotowany obiekt który zlicza liczbę wysłanych bajtów w sumie. I też dla każdego z clientów)
(w tym liczy czas od uruchomienai serwera i podaje jakie było zużycie średnie na sekundę.

Funkcja dodająca pobrane/wysłane dane (w bajtach)

```c
LogDownloaded(64);
LogUploaded(64);
```

Funkcja zwarcające pobrane/wysłane dane (w bajtach)

```c
GetUpload();     //64
GetDownload();   //64
```

Fukcja wyświetlająca statystyki

```c
PrintStat();
```
![](https://github.com/john-bartu/Unity-Socket-Multiplayer-Server/blob/master/images/Statistics.png)
