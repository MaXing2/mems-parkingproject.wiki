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

Az összes használt szenzor hivatalos dokumentációja elérhető a neten, ami tartalmazza a működési feszültséget, érzékelési tartományt és más egyebet.

### ESP8266 és UNO közötti kommunikáció
A két eszköz között vezetékes kommunikáció van. Az UNO RX és TX portja van öszekötve az ESP két digitális portjával, ezen zajlik az adat fogadás és küldés. A SoftwareSerial könyvtár használatával nyitva van egy serial kommunikáció az UNO felé, így minden üzenetet megkapunk az ESP modulon, ami az UNO serial portjára megy ki. A parancsok relációs jelek között vannak, az értékek pedig utánuk követően szögletes zárójelben. Pl.: <tavolsag>[150]. A "tavolsag" parancs jelentése, hogy a távolságérzékelő szenzorok által mért értékeket küldi, a szögletes zárójelben pedig maga az érték látható, ami esetükben 150 cm. A kommunikáció ezen projektnél egyirányú, csak az UNO küld üzenetet az ESP -nek.

### Arduino UNO feladata
Az Arduino UNO feladata, hogy a rácsatlakoztatott szenzorok értékeit kiolvassa, és továbbítsa az ESP felé egy előre meghatározott formában, majd ezeket az ESP - értelmezés után - feltölti az adatbázisba.\
Mért adatok az UNO által: 
* távolságérzékelés\
A távolságot biztonsági okokból két HC-SR04 szenzor méri, és a két szenzor által mért érték összehasonlításra kerül. Mindig a kisebb érték van figyelembe véve. Az érték továbbítása csak akkor történik meg, ha az előző értéktől maximum 60cm -vel tér el az új érték, valamint csakis akkor, ha az előző érték nem egyenlő az új értékkel. Ezzel elkerülhető az, hogy folyamatosan spammelve legyen a serial port, valamint ha érzékelő valamiért hibásan érzékel, akkor ne történjen irreálisan nagy ugrás. Pl.: Az autó folyamatosan közelíti meg az érzékelőt, így kijelenthető, hogy a egy-egy mérés között 60 centiméternél nagyobb távolságkülönbözet normál körülmények között nem lehet, ha igen, akkor valami zavarja az érzékelőt, és az érték nem lesz az adatbázisba rögzítve. A technológia sajnos nem engedi, hogy akár másodpercenként lehessen értéket frissíteni az adatbázisban az ESP modullal, így sajnos nem kivitelezhető valós időben az, hogy centiméter pontossággal mutassa az autó és a szenzor közti távolságot.\
Szenzor érzékelési tartománya: 0cm és 4m között

* hőmérséklet és páratartalom mérés\
A hőmérsékletet és páratartalmat két DHT22 szenzor méri, egyik a belsőt, másik a külsőt. A továbbítás az UNO számára percenként történik, és egy üzenet tartalmazza mind a négy értéket: <adatok>[temp1=20.00&temp2=20.00&hum1=50.00&hum2=50.00] Az egyik szenzor kevesebbet mér 5% -kal páratartalomban, mint a másik, így az +5% hozzáadásával korrigálva van a kódban. A külső hőmérséklet és páratartalom méréséhez a szenzort egy hosszabb vezetékkel épületen kívülre kell helyezni.\
Szenzor érzékelési tartománya:\
relatív páratartalom: 0 és 100% között (2-5% pontosság)\
hőmérséklet: -40 és + 80 °C között (0.2 °C pontosság)

### ESP8266 modul feladata

* Mért értékek továbbítása\
A modul az UNO által mért értékeket továbbítja interneten keresztül egy MySQL adatbázisba. Ennek fontos feltétele, hogy stabil vezeték-nélküli hálózatra kapcsolódjon. Az értékeket a már fentebb említett <parancs>[érték] formában kapja, és egy GET kéréssel tölti fel egy erre alkalmas php fájl segítségével az adatbázisba. A megoldás a jelenlegi formájában nem biztonságos, mert illetéktelen adatfeltöltéstől nem véd, de mindez némi időráfordítással orvosolható.

* Adatok lekérdezése az adatbázisból\
Az adatlekérdezés hasonló módszerrel történik, mint az adattovábbítás. Szintén GET kéréssel egy php fájlon keresztül közli, hogy milyen értéket akar lekérdezni, majd echoval kiírásra kerül.

* Vezérlés\
3 különböző dolog vezérlése történik:\
Automatikus fűtésszabályozás\
Manuális fűtés be/ki kapcsolás
Lámpa fel/lekapcsolás

Az RF Transmitter segítségével képes a dugaljakat be/kikapcsolni az adatbázisban tárolt értékek alapján. A művelet úgy történik, hogy először lekérdezi az adatbázisból az értéket, majd annak megfelelően be/ki kapcsolja az aktuális dugaljt - és ezzel együtt - a beledugott eszközt. (lámpa vagy fűtőtest)

**A forráskódokban kommentálva vannak a sorok, így azok segítségével értelmezhető, hogy melyik kód milyen célt hivatott szolgálni.**

### Weboldal

A weboldal reszponzív, így könnyedén áttekinthető mobilról, laptopról vagy más egyéb eszközről egyaránt. Az állapotváltozások ajaxszal lettek megoldva, így  oldalfrissítést nem igényelnek. Az ikonok, mutatók, grafikonok valós időben követhetőek. A kódok magyarázatához külön leírás nem készül, de a sorok ott is kommentálva vannak, így azokból megérhető. A "Telepítési és felhasználói dokumentációban" elolvasható az egyes menüpontok leírása.

Használt nyelvek: PHP, HTML, CSS, AJAX, Javascript

### Végszó:
Biztonsági szempontból a projekt rendkívül kritizálható (SQL Injection, stb), de mivel nem volt elsődleges cél, így figyelmen kívül lett hagyva. A mobilon figyelmen kísérhető tolatás sajnos csak akkor lenne igazán megbízható, ha az adatbázisba sokkal gyorsabban lehetne frissíteni az adatokat. A ledek visszajelzésére viszont nyugodt szívvel lehet alapozni, hisz azok tényleg valós időben változnak.

A projekt könnyen átdolgozható és továbbfejleszthető egy "Okos otthon" projekté, amiben sokkal több eszközt vezérelhetnénk, és nem csak a rádiófrekvenciás dugaljjal, hanem relék segítségével a már meglévő termosztátot stb. A távolságérzékelő szenzorokkal biztonsági rendszert is készíthetnénk egyes helységekbe. Az RF transmitter segítségével nyitható lehet az elektromos garázskapu, vagy épp a bejárati kapu. Az ESP modul önállóan képes ellátni az UNO feladatait, valamint az internetre is képes kapcsolódni, mindezt rendkívül olcsó áron, így érdemes inkább azt használni, ahol nem kell annyi I/O pin. Pl.: külső hőmérséklet méréséhez elég csak egy ESP -t egy napenergiával tölthető powerbankkal és egy DHT22 szenzorral elhelyezni, ahol még van wifi kapcsolat, és deepsleep móddal megoldva 10000 mAH kapacitással akár 1 évig is kibírná töltés nélkül. 


