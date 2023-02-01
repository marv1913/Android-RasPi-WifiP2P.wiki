## Voraussetzungen

Auf dem Raspberry Pi wurde für das Projekt das Betriebssystem Raspberry Pi OS installiert. Um den Raspberry Pi als Access Point (AP), einzurichten kann das Kommandozeilenprogramm `wpa_cli` verwendet werden. Damit der Raspberry Pi als Wi-Fi Direct Zugriffspunkt dienen kann, müssen zuvor noch einige Pakete installiert werden und einige Konfigurationen vorgenommen werden. 

## Anwendung für den Verbindungsaufbau auf der Seite des Raspberry's

Da das Kommandozeilenprogramm nicht sehr benutzerfreundlich ist und es häufig zu Fehlern kommt, wurde ein Wrapper erstellt, welcher alle diese genannten Funktionen als Python Methoden bereitstellt. Zudem bietet das Programm den Vorteil alle Funktionen direkt aus dem Python Code auszuführen, ohne diese händisch eingeben zu müssen. Dadurch ist es möglich mit nur einem Kommando den Raspberry Pi auf eingehende Verbindungen vorzubereiten.

Die Anwendung bietet die folgenden Funktionen:

- Überprüfen anhand des Gerätenamens, ob ein P2P-Geräte bereits mit dem Raspberry verbunden ist
- Ausgeben aller in der nähe befindlichen Wi-Fi Direct Geräte 
- den Raspberry Pi für andere Geräte in der Umgebung sichtbar machen 
- eine Verbindung zu einem Wi-Fi Direct Gerät herstellen
- auf eine eingehende Verbindung warten und die Verbindungsanfrage bestätigen

Die Klasse WifiDirectConnector implementiert diese Funktionen:


![class diagramm](http://www.plantuml.com/plantuml/svg/dLHBJ-C-4B_tKrYSYg0SE790L6tW7wcFgkr_EI0qSfqXjKZio3Cje2xVVUFWa6x30hkdjFuzF8_nN15Bnviywn2oC397AgJ21HRIIRPE66kmqr6P91972vqN6OwH24sAxaX84iLv0SeQWwgadptf1ms9TgWOoAf7PF2QimEbs7M4EB46LARHS6s0IVVuTo3HrCPATzHRX1o9P8hTyBqGgnT6gbY49W76PswJYDrnvxLEwROCU5Z5EmX9V9LMSzhMlYMs8vQirQkuYPPm6r_744-MqVowFuX4TVy-PtO-Wy5qCea6ou_1wtWoB1dZSNyoFCHkvjF_Pp2FnjCVKSrfkzpE-Z0OnV1VD9hz6Ht5YsKq-GIV3lhBUFe9mqSqYwBvuciA3ADbFnxLJDyojKRr239pA9ENlOb8SAiLWf5vQ9xeNOgLjLaZUYga7nYGMwapkShmRLI21x25OA8V6iw-yQcGp9WNJ1T26puLh7FqEieGY-hiq96bIv63SV2wy4sP8JfFxk4pgWtZUtJAvhaqIJTygsHEXKwDTGY-K1igEKdfCYrOMoEpEstutkSRodcI8ZS9XBkfMxBGFSXMaJ9DV1SYklVoN3xMAjXgqk-LSfZRBO9rnLeQyBEVEhifQ1zjZhl-_SWLiPEAHUiXBQft_wtbS7Qe4Zi_2q6YhV7pKG7bwTeIlqzMOPt_eur73XO20Q_z59NuilhXAPjwRsYJDdWzHxiwdLVnuLPgSzeBgatx_gwgSM0Rd3za-cKDX6wBBbImkhC7K47rRI6_RX3PeWrKehVNqrIxQko_BVHUx-VbtxUxSuKcsUJPBm00)  

## Senden und Empfangen von Daten unter Verwendung von Wi-Fi Direct
