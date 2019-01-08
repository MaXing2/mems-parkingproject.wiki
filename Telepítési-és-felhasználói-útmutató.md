# Telepítési útmutató
(A leírás értelmezése alapvető arduino, php, html ismereteket igényel)

Előfeltételek:
* XAMPP szolgáltatás csomag, vagy az azt tartalmazó szolgáltatások külön megléte (Apache, PHP, MySQL, PHPmyAdmin), és azok helyes konfigurációja

### A következő lépések követésével helyezhető üzembe az eszköz:

1. A htdocs vagy www 

1. A Wifi konfigurálása

Nyissuk meg a garage_projekt_esp forrásfájlt az Arduino IDE programmal, és írjuk át a következő értékeket:

`WiFi.begin("OpenWrt2", "rexcarlos");   // Az "OpenWrt2" a hálózat azonosítója, a "rexcarlos" a jelszó`

Miután ezzel megvagyunk, töltsük fel a kódot az ESP8266 modulra.

2. 
