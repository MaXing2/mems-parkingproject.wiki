# Megépítési és fejlesztői dokumentáció

## Az eszköz megépítése

### Szükséges elemek:

* Arduino UNO Rev3 mikrovezérlő
* LoLin ESP 8266E NodeMcu v3 WiFi modul és mikrovezérlő
* 2 db DHT22 hőmérséklet és páratartalom érzékelő
* RF Receiver & Transmitter (2 külön egység)
* 6 db 330Ω és 2 db 1,5K Ω ellenállás
* 2 db HC-SR04 Ultrasonic távolségérzékelő
* 2 db zöld led, 2 db sárga led, 2 db piros led
* 2 db 433Mhz frekvencián működő ki/be kapcsolható dugalj + 1 db távirányító
* Az áramkör megépítéséhez szükséges vezetékek (3 típus: apa-apa, apa-anya, anya-anya)
* Bread Board

### Opcionális: (Csak a teljes funkcionalitáshoz szükségesek)

* Vezetékes lámpa
* Elektromos fűtőtest

### Szükséges szoftverek:

* XAMPP (MySQL, Apache, PHPmyAdmin)
* Arduino IDE

A szoftverek telepítéséhez és helyes konfigurációjához a hivatalos weboldalukon található segédlet.

Az elemek beszerzését és a szoftverek feltelepítését követően látogassunk el a [NewRemoteSwitch](https://github.com/hjgode/homewatch/tree/master/arduino/libraries/NewRemoteSwitch) github oldalra, és telepítsük fel az Arduino IDE -be a NewRemoteSwitch könyvtárat. 

Az ábra alapján építsük meg az áramkört, majd a "ShowReceivedCode" példaprogram alapján olvassuk ki a két 433MHZ frekvencián kapcsolható dugaljunkat működtető távirányító elküldött jelét.\
Pl.:

* Cím: 8709954
* Impulzus hossz: 257
* Egység: 14

Erre a három értékre lesz szükségünk mindkét dugaljnál.\
**Áramköri ábra az RF Receiverhez (A transmittert most figyelmen kívül hagyjuk):**

<img src="https://github.com/hjgode/homewatch/blob/master/arduino/libraries/NewRemoteSwitch/docs/hardware%20setup.jpg" width="400">\
forrás: [NewRemoteSwitch](https://github.com/hjgode/homewatch/tree/master/arduino/libraries/NewRemoteSwitch)


Miután végeztünk a dugaljak kódjának kiolvasásával, építsük meg az eszközt az ábra alapján.

### Áramköri ábra:

<img src="https://i.imgur.com/udN6Fg8.jpg">

<img src="https://i.imgur.com/meeCscK.jpg">\
(Itt az ESP8266 modul USB -n keresztül kap áramot, és nem az UNO -tól)

**### A megépítést követően olvassuk el a telepítési és felhasználói dokumentációt!**

# Fejlesztői dokumentáció