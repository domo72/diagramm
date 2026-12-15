# Nodegents Central – K-pontok megjegyzésekkel

Forrás: node.md (Imre Sebok, 2026. nov. 21.)
Megjegyzések: 2026. dec. 15.

## 4.1 Szöveges beállítás

**K1:** A felhasználó magyar nyelvű (később angol) szabad szöveggel ad utasítást. A rendszer ebből szabályt készít.
> Megjegyzés: Alapból többnyelvű, nincs probléma. Kell egy olyan modell, ami a fordításokat megcsinálja.

**K2:** A szabály emberi nyelven és gépi alakban is látszik, és szerkeszthető.

**K3:** Hiányos utasításnál (nincs terület, szint vagy idő) a rendszer visszakérdez.
> Megjegyzés: A területet MCP fájllal lehet definiálni, ami a közvetlen környezetet írja le, és ebből tudjuk, milyen területek léteznek.

**K4:** A rendszer jelzi az ellentmondó szabályokat. Prioritás: kapcsolatvesztés (biztonságos állapot), jelenlét, nappali fény, kért szint.

**K5:** Jóváhagyás előtt szimuláció mutatja, hány lámpa és hány kW változik.
> Megjegyzés: Grafikus modell generálása az alaprajzon, amin a felhasználóval közösen látszik, mely lámpák kapcsolnak be a szabály hatására. Lesz egy alaprajz (csarnokvilágítás), rákerülnek a lámpák – automatikusan jelezni kell, melyik lámpa fog bekapcsolni.

**K6:** A szabályok verziózottak, korábbi változat visszaállítható.

## 4.2 Alaprajz és elhelyezés (tervezett funkció)

**K7:** Alaprajz feltöltése DXF vagy DWG formátumban. A DWG zárt formátum, offline átalakító kell hozzá (licenc nyitott).
> Megjegyzés: Bármilyen vektoros formátum megteszi, például SVG is. Nem kell feltétlenül DWG, vagy konvertálni tudunk belőle.

**K8:** A rendszer felismeri a falakat, a polcsorokat és a főutat, és zónákat javasol (relé, DALI-2, 0–10 V).

**K9:** Javaslat a lámpák, érzékelők és központi vezérlők helyére. A javaslat szerkeszthető.

**K10:** Kimenet: eszközlista darabszámmal és Nodegents eladási árral.

**K11:** A javaslat betartja a korlátokat: legfeljebb 64 eszköz egy DALI-buszon, 140 lámpa egy központi vezérlőre (Zigbee-lámpavezérlők) a relés és 0–10 V zónában, 2 jelenlét-érzékelő soronként (kezdő érték, állítható). A 140 érték a Zigbee hatótávolság mérése előtt tervezési érték (K38).

## 4.3 Üzemeltetés

**K12:** Eszközök automatikus beolvasása: a rendszer minden eszközt (DALI-vonalak, Zigbee) automatikusan megtalál és beolvas, a címeikkel együtt. Eszközlista, állapot és hibajelzés. Kézi felvétel csak kivételként. Nyitott: a még címezetlen DALI-eszközök automatikus címkiosztása nem bizonyított.

**K13:** Irányérzékelés a két érzékelős sorokban: belépés és kilépés számlálása, 15 s ablak, 30 s tartás, 10 s lecsengetés (alapértékek, állíthatók).

**K14:** Nappali fény szerinti szabályozás a 0–10 V zónában, lux-érzékelő alapján.

**K15:** Kapcsolatvesztés: NEM BIZONYÍTOTT, nyitott döntés. Két lehetőség: (a) a lámpák biztonságos szintre állnak (alapérték 100%), (b) a beállított érték marad. Tesztelni kell, bemutatókban addig nem szerepelhet biztosként.

**K16:** Ha 30 percig nincs esemény egy sorban, a fény marad, és a rendszer riaszt.

**K17:** Energia: becsült teljesítmény, mert a vezérlő nem mér. A felület jelzi, hogy becslés.

## 4.4 Integráció

**K18:** Központi vezérlők: TCP/IP kapcsolat.

**K19:** Épületfelügyelet: a protokollokat és az eszközfelfedezést a 4.6 pont írja le. Első termékben nincs BACnet, KNX és Modbus; a 4.6 funkciók 2. fázisra tervezettek.

**K20:** Helyi REST API.

## 4.5 Kamera (feltételes)

**K21:** ONVIF/RTSP bemenet, csak események (jelenlét, irány), kép nem tárolódik. Csak GDPR jogi jóváhagyása után.

## 4.6 Eszközfelfedezés és licencelt adatolvasás (tervezett, 2. fázis)

**K22:** Felfedezés: adminisztrátori indításra végigkérdezi az alhálózatokat és protokollokat. Csak jóváhagyott hálózati tartományban.

**K23:** Protokollok kizárólag Ethernet/IP oldalról: BACnet/IP, Modbus TCP, KNX (KNXnet/IP), LON (LON/IP). Soros vonalak csak ügyfél IP-átjáróján át.

**K24:** Eszközlista: protokoll, cím, név, gyártó, típus, állapot, utoljára látva, licencállapot.

**K25:** Felfedezés protokollonként: BACnet Who-Is/I-Am (BBMD), KNX multicast, Modbus TCP pásztázás, LON/IP az útválasztótól.

**K26:** Eszközönkénti licenc: adatokat csak érvényes licenccel olvassa fel.

**K27:** Licenc vásárlása: licenckérés, offline aktiválás licencfájl feltöltésével.

**K28:** Licenc aláírt fájl, eszközazonosítóhoz és telepítéshez kötve. Lejárat, eszközcsere, visszavonás nyitott.

**K29:** Licenc csak olvasásra jogosít. Írás és vezérlés külön, jóváhagyott funkció.

**K30:** Biztonság: pásztázás csak jóváhagyott tartományban, titkosított hitelesítők, auditnapló.

**K31:** Olvasott adat szabályokban csak jóváhagyás után. Az AI az eszköz adataihoz nem fér hozzá (A3).

**K51:** BACnet/IP: objektumlista olvasás, COV-feliratkozás, gyártóspecifikus objektumok nem garantáltak.

**K52:** Modbus TCP: regisztertérkép kell eszközönként; az AI javaslatot adhat, ember hagyja jóvá.

**K53:** KNX és LON: ETS-projektfájl (.knxproj) ill. XIF/LNS kell. Nyitott: LON/IP IP-852 útválasztó igénye.

**K54:** AI-s értelmezés: nyers pontnevekből jelentést javasol, ember hagyja jóvá. Csak a pontlista jelentését kapja, nem az élő értékeket.

**K55:** Döntés (2026-12-09): cél a vezérlés is, nem csak olvasás. Írás külön engedélyezett és licencelt. Az AI az írást sem hajtja végre.

## 4.7 Adatgyűjtés, statisztika, nyelv, szoftver ára

**K32:** Lámpánként minden kiolvasható adat tárolódik. Rendszerszintű statisztika is készül.

**K33:** A statisztikából később energiamegtakarítási javaslat. Az adatmodellt most kell előkészíteni.

**K34:** Az AI többnyelvű.

**K35:** A DWG-rajz beolvasása automatikus, AI nélkül.

**K36:** DALI-vonalak tervezése a szabvány szerint (64 lámpa és 64 vezérlőeszköz vonalanként, max. 300 m, tervezésnél 250 m). Központonként 4 vonal.

**K37:** Az alap szoftver ingyenes, az ára a hardverbe épül. Fizetős csak a 4.6 kiegészítő modul.

**K38:** DALI-vonalak csatornánként DALI vagy DALI-2. A központ DALI-modulja 1–2 vagy 3–4 vonalas.

**K39:** Lámpavezérlő relé kimenet 1 × 5 A, mellette 0–10 V kimenet és 2 potenciálmentes bemenet.

**K40:** Központ 2 DI és 2 DO, 24 V DC bemenet. Külső tápegység, PoE nincs.

**K41:** Zigbee: központonként 140–150 lámpavezérlő. Hatótáv kb. 80–90 m, csarnokban mérendő.

## 4.8 Engedélyek és tanúsítás

**K42:** EU: CE jelölés (LVD, EMC, RED EN 18031 szerint), CRA-előkészítés.

**K43:** USA rádió és EMC: FCC Part 15.

**K44:** USA biztonság: UL vagy ETL listázás (UL 916/508/8750).

**K45:** USA hálózati feszültség: 120/277 V-os lámpavezérlő változat.

**K46:** USA energiakódok: ASHRAE 90.1, IECC, California Title 24.

**K47:** Szaúd-Arábia: Saber termékbizonyítvány (SASO-CITC-GEN001, GEN003). Helyi képviselő kell.

**K48:** GCC: kisfeszültségi megfelelőségi jelölés.

**K49:** UAE: ECAS regisztráció és TDRA típusjóváhagyás.

**K50:** A 24 V DC tápegységnek is kell célpiaci engedély.

## 4.9 Integráció: kiolvasás és vezérlés

**K56:** Hardver: a központ és a lámpavezérlők nem igényelnek pluszt az Ethernet-oldali integrációhoz. A szoftver szerveren/PC-n fut az ügyfél hálózatán.

**K57:** Ügyfél oldali hardverigény jelezendő: KNX IP-interfész, LON IP-852 útválasztó, soros vonalakhoz IP-átjáró.

**K58:** Ügyféltől bekért anyagok: hálózati tartomány, hitelesítők, ETS-fájl, KNX kulcsfájl, LON XIF/LNS, Modbus regisztertérképek, pontlista, írásbeli hozzájárulás.

**K59:** Vezérlés biztonsága: írás csak jóváhagyott pontra, érték-határokkal, kétlépcsős jóváhagyás, auditnapló, relinquish kapcsolatvesztéskor.

**K60:** Felelősség: más gyártó rendszerének vezérlése garanciális és jogi kérdés, ügyfélszerződésbe és jogász szerinti szövegbe kell.

**K61:** Szoftver: BACnet-, Modbus-, KNX- és LON-kapcsolati könyvtárak licencét ellenőrizni. BACnet BTL-minősítés és Vendor ID kérése nyitott.

**K62:** Sorrend javaslat: 1. BACnet/IP, 2. Modbus TCP, 3. KNX, 4. LON.

**K63:** Üzleti modell: ingyen szoftver a világítási rendszerhez. Ingyenes: felderítés és eszközlista. Fizetős: adatolvasás, tárolás, statisztika, szabályokban felhasználás. Vezérlés külön, magasabb szint.

**K64:** Díj (feltevés): kb. 5–6 € eszközönként egyszeri, kb. 1–2 € évente követési díj. Kimaradt évek díját is fizetni kell újracsatlakozáskor. Minimális éves díj nyitott.

**K65:** Licencegység: egy azonosított fizikai eszköz. Pontszám-korlát eszközönként (érték nyitott).

**K66:** Licencet kivitelező és végfelhasználó is vásárolhat. A kivitelező visszatérítést kap, nem tehet árrést. Nyitott: ki a licenctulajdonos, ha a kivitelező kiszáll.

**K67:** Döntés (2026-12-09): 30 nap ingyenes próba, a díj a 31. napon automatikusan levonásra kerül. Nyitott: az automatikus levonáshoz online fizetés szükséges.
