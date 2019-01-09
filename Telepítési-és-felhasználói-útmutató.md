# Telepítési útmutató
(A leírás értelmezése alapvető arduino, php, html, sql ismereteket igényel)

Előfeltételek:
* XAMPP szolgáltatás csomag, vagy az azt tartalmazó szolgáltatások külön megléte (Apache, PHP, MySQL, PHPmyAdmin), és azok helyes konfigurációja
* Arduino IDE program megléte
* Megépített eszköz megléte (fejlesztői dokumentációban leírtak szerint)
* Vezeték-nélküli internet hozzáférés az ESP8266 modul számára

### A következő lépések követésével helyezhető üzembe az eszköz:

**0. A szükséges bekötéseket, csatlakozásokat azaz az eszköz megépítését a "Fejlesztői dokumentációban" leírtak szerint végezzük el!**

**1. Az adatbázistáblák feltöltése MySQL -be**

PHPmyAdminon vagy más egyéb adatbáziskezelő szoftver segítségével importáljuk a 'garazs' és 'homerseklet' táblákat az adatbázisunkba.

**2. Webes rész konfigurálása**\
\
Töltsük fel a webes rész forrásfájljait a webszerverünkre. Nyissuk meg a gyökérmappában található config.php fájlt, és értelemszerűen állítsuk be a saját mysql adatbázisunk hozzáférését:

 `$db_host = '127.0.0.1'; \\ Az ip cím vagy host`\
 `$db_database = 'test'; \\ Az sql adatbázisunk neve`\
 `$db_user = 'root'; \\ Felhasználónév`\
 `$db_password = 'jelszo'; \\ Jelszó`\
\
Miután ezt megtettük, több dolgunk nincs, ezzel a résszel megvolnánk.

**3. ESP8266 konfigurálása**\
\
Elsőként telepítsük a következő könyvtárakat:

* SoftwareSerial
* NewRemoteSwitch

Majd a szükséges alaplap-kezelőt:

* ESP8266

Minden megtalálható az Arduino IDE -n belül a könyvtár, illetve alaplap-kezelőben.

Miután a szükséges könyvtárakat telepítettük, nyissuk meg a garage_projekt_esp forrásfájlt az Arduino IDE programmal, és a konfigurációs résznél írjuk át a következő értékeket:

`String webcim = "http://192.168.1.150"; //Webcím megadása, ahol elérhetőek a webes fájlok`\
`String wifi_ssid = "halozatneve"; //SSID megadása`\
`String wifi_pw = "wifijelszo"; //Jelszó megadása`\
`NewRemoteTransmitter transmitter(8709954, D2, 257, 3); //Dugaljak cím, pin, impulzus hossz megadása`

Miután ezzel megvagyunk, töltsük fel a kódot az ESP8266 modulra.

**4. Az Arduino UNO mikrovezérlő forráskódjának feltöltése**\
\
Az Arduino forráskódján semmilyen módosítást nem kell végeznünk, így azt egy az egyben feltölthetjük az eszközre.

Szükséges könyvtárak:

* DHT
* Ultrasonic

**5. Lámpa, fűtőtest beüzemelése**\

A két dugaljat dugjuk be egy konnektorba, majd azokba a lámpát, fűtőtestet.\

Ha mindent jól csináltunk, akkor a rendszerünk már működik, és a webcím megnyitásával erről meg is bizonyosodhatunk.

**6. Eszköz elhelyezése**\

Helyezzük el az eszközt úgy, hogy a távolságmérő szenzorok egy magasságban legyenek az autó leghosszabbra kinyúló részével. A külső hőmérsékleti érzékelőt vezessük ki egy hosszabb vezetékkel a garázsból, és rögzítsük fel lehetőség szerint egy víztől óvott helyre. A két dugaljat csatlakoztassuk egy konnektorba, és a lámpát, fűtőtestet dugjuk be. Gondoskodjunk arról, hogy az ESP8266 modul számára stabil vezeték-nélküli internetkapcsolat legyen biztosítva, ha szükséges repeater/extender, vagy más egyéb módon.

# Felhasználói útmutató

A rendszer távolról, bárhonnan kezelhető, ahol van internet hozzáférésünk. A weboldal megnyitásával elérhető a felület.

**1. Lámpa, fűtéskapcsolás**\
A Smart Garage felirat mellett látható 2 ikon, melyek kapcsolóként funkcionálnak. A lámpára kattintva felkapcsolódik a dugaljba dugott lámpa, és az ikon megváltozik. Le: <img src="https://i.imgur.com/2kmXtH5.png" width="32" height="32">Fel: <img src="https://i.imgur.com/VGbKlYL.png" width="32" height="32">\
A fűtéskapcsolással bekapcsolhatjuk a dugaljba dugott elektromos fűtőtestet. Amennyiben az automatizált fűtésszabályozás aktív, úgy a manuális fűtéskapcsolás inaktív, nem használható. Ki: <img src="https://i.imgur.com/SBfQi4t.png" width="32" height="32"> Be: <img src="https://i.imgur.com/dlr5V2f.png" width="32" height="32">

**2. Parkolást segítő rendszer**\
A "Parkolás" menüpont megnyitásával láthatunk egy autót és egy garázst ábrázoló grafikát. Ez szemlélteti, hogy az autónk milyen távol áll az érzékelőtől. 3 állapot van: 150 cm, 90 cm, 40 cm. Az érzékelőhöz való közeledéssel vagy távolodással automatikusan frissül az ábra, és segít nekünk a fal távolságának megbecslésében. Ha 40 centiméteren belül érünk, akkor az ábra pirossá válik azt jelezvén, hogy álljunk meg. A parkolásban még segít a ledek nyújtotta visszajelzés is.\
A ledek felgyulladása a távolsági értékek szerint:
1. * zöld: 150 cm
2. * zöld: 120 cm
3. * sárga: 90 cm
4. * sárga: 60 cm
5. * piros: 40 cm
6. * piros: 20 cm


**3. Aktuális hőmérséklet, páratartalom, visszajelzés**\
Az "Aktuális adatok" menüpont alatt látható 4 mutató, melyek a következőket mutatják ebben a sorrendben, valós időben:
* Belső hőmérséklet (°C)
* Belső relatív páratartalom (%)
* Külső hőmérséklet (°C)
* Külső relatív páratartalom (%)

Az értékek percenként frissülnek, oldalfrissítés nélkül.

Az alatta lévő állapotsorban látható lámpa és fűtés ikonok a már fentebb említett állapotot mutatják. A garázsban álló autót ábrázoló ikon mutatja, hogy autónk a garázsban áll, vagy sem. Amennyiben az autó piros, az autó nincs a helyén. Zöld autó esetén az autó a garázsban áll. Kint: <img src="https://i.imgur.com/Sno8mn6.png" width="32" height="32"> Bent: <img src="https://i.imgur.com/KSpQxWK.png" width="32" height="32">

**4. Statisztikák a hőmérsékleti adatokról**\
A "Statisztikák" menüpont alatt 3 grafikon látható, ezek a következőket mutatják:

* Belső és külső hőmérséklet átlagolva, óránkénti bontásban
* Belső és külső hőmérséklet átlagolva, napi bontásban
* Belső és külső páratartalom átlagolva, óránkénti bontásban

Az adatok feltöltése percenként történik, és óránként vagy naponta átlagolódik. A grafikon automatikusan frissül, oldalfrissítést nem igényel.

**5. Automatikus fűtésszabályozás**

A "Fűtésszabályozás" menüpont alatt megadható a minimális, maximális hőmérséklet, valamint ki/be kapcsolható a rendszer.
Bekapcsolt rendszer esetén a fűtés bekapcsol, ha a minimális hőmérsékletet a belső hőmérséklet nem éri el, és kikapcsol, ha a maximális hőmérsékletet elérte.

Pl.: aktuális hőmérséklet: 3 °C, minimális hőmérséklet: 5 °C, maximális hőmérséklet: 12 °C.
A fűtőtest bekapcsol, mert nincs meg a minimális hőmérséklet, és mindaddig megy, amíg a helység hőmérséklete el nem éri a 12 °C -ot. Ekkor a fűtőtest kikapcsol, és visszakapcsol, ha a hőmérséklet ismét 5°C alá esett.\
Ezzel 5°C és 12 °C között tartható gazdaságosan a hőmérséklet, állandó ki-be kapcsolgatás nélkül.\
Minimálisan megadható hőmérséklet: 2 °C\
Maximálisan megadható hőmérséklet: 35 °C

**Fontos: Amíg az automatikus fűtésszabályozás be van kapcsolva, addig manuálisan nem lehet a fűtést vezérelni.**