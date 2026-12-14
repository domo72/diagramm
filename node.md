Nodegents Central követelmények

2026. nov. 21.
 · @Imre Sebok · első változat, offline AI-s szoftver
1. Cél

A Nodegents Central a Nodegents Lighting Control rendszer szoftvere. Egyetlen helyi gépen fut, internet nélkül. Szöveges utasításból beállítja a világítást (AI), kiadja a szabályokat a központi vezérlőknek, felügyeli a rendszert, és kapcsolódik az épületfelügyelethez.

2. Kiindulás és hatókör

Példa-csarnok: 150 × 500 m, 750 lámpa, 12 központi vezérlő, 300 lámpavezérlő (relés és 0–10 V lámpákban), 100 jelenlét-érzékelő, 2 lux-érzékelő.
Központi vezérlő: Zigbee és DALI-2, kimenete TCP/IP, ezen csatlakozik a szoftverhez.
A DALI-lámpák vezetékes buszon vannak a központi vezérlőn (vonalanként 64 lámpa és 64 vezérlőeszköz, központonként 4 vonal; a kábel legfeljebb 300 m, tervezéskor 250 m).
Most nem cél: vészvilágítás kiváltása, felhős működés.
Kamera: csak akkor, ha a GDPR engedi. Jogi döntésig nem része a követelményeknek.
A jelenlegi szoftver készültségi állapota ebben a dokumentumban nincs felmérve, külön egyeztetendő.
3. Alapelvek

Az AI csak beállít és javasol, a vezérlésben nem vesz részt.
Minden AI-javaslatot ember hagy jóvá, mielőtt élesbe megy.
A szabályokat a központi vezérlők helyben hajtják végre. A szoftver vagy a gép kiesése nem állítja le a világítást.
Teljesen offline: a telepítés és az üzem sem igényel internetet.
Minden változás naplózott és visszavonható.
4. Funkcionális követelmények

4.1 Szöveges beállítás

K1: A felhasználó magyar nyelvű (később angol) szabad szöveggel ad utasítást, például „a polcsorokban üresen 10%, ha belép valaki, 100%”. A rendszer ebből szabályt készít.
K2: A szabály emberi nyelven és gépi alakban is látszik, és szerkeszthető.
K3: Hiányos utasításnál (nincs terület, szint vagy idő) a rendszer visszakérdez.
K4: A rendszer jelzi az ellentmondó szabályokat. Prioritás: kapcsolatvesztés (biztonságos állapot), jelenlét, nappali fény, kért szint.
K5: Jóváhagyás előtt szimuláció mutatja, hány lámpa és hány kW változik.
K6: A szabályok verziózottak, korábbi változat visszaállítható.
4.2 Alaprajz és elhelyezés (tervezett funkció)

K7: Alaprajz feltöltése DXF vagy DWG formátumban. A DWG zárt formátum, offline átalakító kell hozzá (licenc nyitott).
K8: A rendszer felismeri a falakat, a polcsorokat és a főutat, és zónákat javasol (relé, DALI-2, 0–10 V).
K9: Javaslat a lámpák, érzékelők és központi vezérlők helyére. A javaslat szerkeszthető.
K10: Kimenet: eszközlista darabszámmal és Nodegents eladási árral.
K11: A javaslat betartja a korlátokat: legfeljebb 64 eszköz egy DALI-buszon, 140 lámpa egy központi vezérlőre (Zigbee-lámpavezérlők) a relés és 0–10 V zónában, 2 jelenlét-érzékelő soronként (kezdő érték, állítható). A 140 érték a Zigbee hatótávolság mérése előtt tervezési érték (K38).
4.3 Üzemeltetés

K12: Eszközök automatikus beolvasása: a rendszer minden eszközt (DALI-vonalak, Zigbee) automatikusan megtalál és beolvas, a címeikkel együtt (DALI-cím, Zigbee-cím). Eszközlista, állapot és hibajelzés. Kézi felvétel csak kivételként. Nyitott: a még címezetlen DALI-eszközöknek az automatikus címkiosztás nem bizonyított.
K13: Irányérzékelés a két érzékelős sorokban: belépés és kilépés számlálása, 15 s ablak, 30 s tartás, 10 s lecsengetés (alapértékek, állíthatók).
K14: Nappali fény szerinti szabályozás a 0–10 V zónában, lux-érzékelő alapján.
K15: Kapcsolatvesztés: NEM BIZONYÍTOTT, nyitott döntés. Két lehetőség: (a) a lámpák biztonságos szintre állnak (alapérték 100%), (b) a beállított érték marad, amíg a kapcsolat helyre nem áll. A viselkedést tesztelni kell, és a végleges működés után döntünk. A bemutatókban addig nem szerepelhet biztosként.
K16: Ha 30 percig nincs esemény egy sorban, a fény marad, és a rendszer riaszt.
K17: Energia: becsült teljesítmény, mert a vezérlő nem mér. A felület jelzi, hogy becslés.
4.4 Integráció

K18: Központi vezérlők: TCP/IP kapcsolat.
K19: Épületfelügyelet: az épületfelügyeleti protokollokat és az eszközfelfedezést a 4.6 pont írja le. Korábbi döntés: az első termékben nincs BACnet, KNX és Modbus, a 4.6 funkciók a 2. fázisra tervezettek.
K20: Helyi REST API.
4.5 Kamera (feltételes)

K21: ONVIF/RTSP bemenet, csak események (jelenlét, irány), kép nem tárolódik. Az éles használat későbbi döntés, de a rendszert elő kell készíteni rá (az eszközmodell fogadja az eseményeket). Csak a GDPR jogi jóváhagyása után.
4.6 Eszközfelfedezés és licencelt adatolvasás (tervezett, 2. fázis)

A szoftver a hálózaton automatikusan megkeresi az eszközöket, protokollonként listázza őket, és egy kiválasztott eszköz adatait csak az arra az eszközre megvásárolt licenccel olvassa fel. Ez kiegészítő modul. Az alapfunkció változatlan: a DALI és DALI-2 eszközök beolvasása és vezérlése 4 vonalon (vonalanként 64 lámpa és 64 vezérlőeszköz), valamint a Zigbee lámpavezérlők (központonként 140). A Zigbee oldalon csak a Nodegents saját eszközei működnek, idegen Zigbee-eszközöket a rendszer nem kezel. A további protokollok későbbi bővítések. Az első termék a 4.6 funkcióit nem tartalmazza.

K22: Felfedezés: a szoftver adminisztrátori indításra végigkérdezi a megadott alhálózatokat és protokollokat. Magától nem fut, csak jóváhagyott hálózati tartományban.
K23: Protokollok, kizárólag Ethernet/IP oldalról (a központban nincs soros port), külön modulként és külön engedélyezhetően: BACnet/IP, Modbus TCP, KNX (KNXnet/IP-n), LON (LON/IP, CEA-852 átjárón). Soros vonalak (BACnet MS/TP, Modbus RTU, KNX TP, LON FT-10) csak az ügyfél saját IP-átjáróján át, külön hardver nélkül. Általános TCP/IP eszközfelismerés egyelőre nem cél.
K24: Eszközlista: protokoll, cím, név, gyártó, típus, állapot, utoljára látva, licencállapot. Szűrhető és csoportosítható protokollonként.
K25: A felfedezés protokollonként más: BACnet/IP Who-Is/I-Am (alhálózatok közt BBMD-n át), KNX átjáró-keresés KNXnet/IP-n (multicast), Modbus TCP címtartomány- és 502-es port-pásztázás (nincs szabványos felfedezés, nincs eszközleírás), LON/IP csatornán át az IP-852 útválasztótól. Ahol nincs szabványos felfedezés, az eszköz kézzel is felvehető.
K26: Eszközönkénti licenc: az eszköz adatait a szoftver csak érvényes licenccel olvassa fel. Licenc nélkül az eszköz látszik a listában (név, protokoll, cím), az adatai nem.
K27: Licenc vásárlása: a felhasználó kijelöli az eszközöket, a szoftver licenckérést készít, a megvásárolt licencfájl feltöltésével aktiválódik. Internet nélkül is működik (offline aktiválás).
K28: A licenc aláírt fájl, az eszköz azonosítójához és a telepítéshez kötve. Lejárat, eszközcsere és visszavonás kezelése nyitott.
K29: A licenc csak olvasásra jogosít. Írás és vezérlés külön, jóváhagyott funkció.
K30: Biztonság: hálózati pásztázás csak jóváhagyott tartományban és korlátozott sebességgel. A hitelesítő adatok titkosítva tárolódnak. Felfedezés, licenc-aktiválás és adatolvasás auditnaplóba kerül.
K31: Az olvasott adat szabályokban csak jóváhagyás után, a szabálymotoron át használható. Az AI az eszköz adataihoz közvetlenül nem fér hozzá (A3).
K51: BACnet/IP: az eszköz objektumlistájából (bemenet, kimenet, érték, ütemezés, trend) a név, leírás, mértékegység és aktuális érték kiolvasható. Változásra COV-feliratkozás. Ami jelszóval vagy BACnet/SC-vel védett, azt csak megadott hitelesítéssel. Gyártóspecifikus objektumok olvasása nem garantált.
K52: Modbus TCP: nincs eszközleírás, ezért regisztertérkép kell eszközönként (gyártói dokumentációból, kézzel vagy feltöltve). Az AI a feltöltött dokumentációból regisztertérkép-javaslatot adhat, ezt ember hagyja jóvá. A javaslat pontosságát nem mértük.
K53: KNX és LON: a csoportcímek és a hálózati változók önmagukban nem mondanak semmit. KNX-nél az ETS-projektfájl feltöltése, LON-nál a gyártói XIF-fájl vagy az LNS-adatbázis kell az értelmezéshez. Nyitott: LON/IP hozzáférés, hogy kell-e külön IP-852 útválasztó az ügyfélnél.
K54: AI-s értelmezés: az AI a nyers pontnevekből (pl. „AHU1_SAT_T”) jelentést javasol (mi mérés, mi jelenlét, mi teljesítmény), többnyelvű pontnevekkel is. A javaslatot ember hagyja jóvá. Az AI csak a pontlista jelentését kapja, nem az élő értékeket (A3 szerint). A kiolvasott és jóváhagyott adat bekerül a lámpánkénti és rendszerszintű statisztikába, ebből későbbi megtakarítási javaslat készülhet.
K55: Döntés (2026-12-09): a cél nem csak olvasás, hanem más rendszerek vezérlése is a saját szoftverünkből. Az olvasás az első lépés, az írás külön engedélyezett és külön licencelt funkció (K29, 4.9). Az AI az írást sem hajtja végre, csak javaslatot ad (A3).
Működés lépésről lépésre:

Az adminisztrátor kiválasztja a hálózati tartományt és a protokollokat, és elindítja a felfedezést.
A szoftver listázza a talált eszközöket protokollonként.
A felhasználó kijelöli az eszközt, amelynek az adatát olvasni szeretné.
A szoftver licenckérést készít, a megvásárolt licencfájl feltöltése után az eszköz engedélyezett.
A szoftver felolvassa az eszköz adatait, csak olvasásra.
Az adat jóváhagyás után szabály bemenete lehet.
Minden lépés auditnaplóba kerül.
4.7 Adatgyűjtés, statisztika, nyelv, szoftver ára

K32: Lámpánként minden kiolvasható adat tárolódik (állapot, szint, ha a meghajtó támogatja, teljesítmény és energia, DALI-diagnosztika). A rendszer szintű statisztika is készül.
K33: A statisztikából később javaslat adható további energiamegtakarításra. Az adatmodellt és a tárolást ehhez most kell előkészíteni.
K34: Az AI többnyelvű.
K35: A DWG-rajz beolvasása automatikus, AI nélkül.
K36: A DALI-vonalak tervezése a szabvány szerint történik (64 lámpa és 64 vezérlőeszköz vonalanként, legfeljebb 300 m, tervezésnél 250 m). Központonként 4 vonal.
K37: Az alap szoftver ingyenes. Az ára a hardver árába épül, külön szoftverlicenc nincs. Fizetős csak a 4.6 kiegészítő modul.
K38: A DALI-vonalak csatornánként DALI vagy DALI-2 eszközökhöz köthetők. A központ DALI-modulja 1–2 vagy 3–4 vonalas változatban készül.
K39: A lámpavezérlő relé kimenete 1 × 5 A. Mellette 0–10 V kimenet és 2 potenciálmentes bemenet van.
K40: A központ 2 db digitális bemenettel (DI) és 2 db digitális kimenettel (DO) rendelkezik, 24 V DC bemenettel. A tápot külső tápegység adja, PoE nincs. A központ belső DC/DC fokozatai állítják elő a vezérlő feszültségét és a leválasztott DALI-tápokat.
K41: Zigbee: központonként 140–150 lámpavezérlő. A hatótáv (kb. 80–90 m) csarnokban mérendő.
4.8 Engedélyek és tanúsítás (EU, USA, Közel-Kelet)

A lista a 2026-12-04-i keresés alapján készült, a végleges tartalmat akkreditált labor erősíti meg. A költségek nincsenek benne: labor-árajánlat kérendő.

K42: EU: CE jelölés (LVD, EMC, RED az EN 18031 szerint), CRA-előkészítés. A kereskedelmi kapcsolódás a 6. és 7. részben van.
K43: USA, rádió és EMC: FCC Part 15. A Zigbee rádió szándékos sugárzó (15.247), a digitális elektronika Subpart B vizsgálatot kap. Kész, FCC-azonosítóval rendelkező Zigbee modul használata egyszerűsíti.
K44: USA, biztonság: UL vagy ETL listázás, a labor dönt a szabványról (UL 916 vagy UL 508 a központra, UL 8750 a lámpába szerelt vezérlőre). Az újabb UL 916 kiadás az okos eszközökre funkcionális biztonsági vizsgálatot kér.
K45: USA, hálózati feszültség: a lámpavezérlőből 120/277 V-os változat kell, a relé 1 × 5 A névleges értékét a labor ellenőrzi.
K46: USA, energiakódok: a rendszernek támogatnia kell a kódok által kért funkciókat (jelenlét, nappali fény, többszintű vezérlés): ASHRAE 90.1, IECC, California Title 24. A kaliforniai átvételi tesztet a kivitelező végzi.
K47: Szaúd-Arábia: Saber termékbizonyítvány (SASO által elfogadott tanúsító szervezettől), amely a biztonságot és a rádiót is lefedi (SASO-CITC-GEN001, GEN003). Helyi képviselő kell. A HS-kód dönti el a bizonyítvány típusát.
K48: GCC: GCC kisfeszültségi megfelelőségi jelölés az érintett termékekre (Szaúd-Arábia és UAE).
K49: UAE: ECAS regisztráció a MOIAT-nál (elektromos biztonság) és TDRA típusjóváhagyás (rádió). A gyártót vagy forgalmazót a TDRA-nál is regisztrálni kell.
K50: A központ 24 V DC bemenetéhez használt külső tápegységnek is kell a célpiacra érvényes engedély.
4.9 Integráció: mit kell tudnunk kiolvasni és vezérelni, mi kell hozzá

Cél: az ügyfél meglévő rendszereinek (BACnet/IP, Modbus TCP, KNX, LON) pontjait a saját szoftverünk megtalálja, kiolvassa, értelmezi (AI-javaslat, emberi jóváhagyás) és jóváhagyás után vezérelje. Az AI nem ír eszközre (A3), a vezérlést a szabálymotor végzi.

Protokoll

Felderítés

Olvasás

Írás / vezérlés

Mi kell hozzá (adat, fájl)

Hardver

Nehézség

BACnet/IP

Who-Is / I-Am, alhálózatok közt BBMD vagy Foreign Device regisztráció

Objektumlista, név, leírás, egység, érték (ReadProperty/ReadPropertyMultiple), COV-feliratkozás

WriteProperty prioritással (a prioritástömb 1–16 szintjén), visszavonással

Hálózati elérés (UDP 47808), eszközazonosító, BACnet/SC esetén tanúsítvány és hub-cím

Nincs többlet Ethernetre. MS/TP-hez az ügyfél IP-átjárója

Alacsony

Modbus TCP

Nincs. Címtartomány- és 502-es port-pásztázás, kézi felvétel

Regiszter olvasása (3, 4, 1, 2 funkciókód)

Regiszter írása (5, 6, 15, 16 funkciókód)

Regisztertérkép eszközönként: cím, típus, bájt- és szósorrend, skálázás, egység, olvasható vagy írható

Nincs többlet Ethernetre. RTU-hoz az ügyfél átjárója

Közepes (a térkép hiánya a gond)

KNX (KNXnet/IP)

Átjáró-keresés multicasttal (224.0.23.12, 3671-es port)

Csoportcím-érték olvasás (GroupValueRead), figyelés

GroupValueWrite

ETS-projektfájl (.knxproj): csoportcímek, nevek, adattípusok. KNX Secure esetén kulcsfájl (.knxkeys) és jelszó

KNX IP-interfész vagy IP-útválasztó az ügyfélnél. Tunneling esetén kevés párhuzamos kapcsolat

Közepes (az ETS-fájl nélkül csak nyers érték)

LON (LON/IP)

LON/IP csatornán, IP-852 útválasztón át

Hálózati változók (NV) olvasása

NV írása

Gyártói XIF-fájlok, LNS-adatbázis vagy a hálózat címzése (domain, alhálózat, csomópont)

IP-852 útválasztó az ügyfélnél. Nélküle LON–IP átjáró kell

Magas (kevés nyílt megoldás, a licenc költsége nyitott)

Amit minden pontról tárolni kell (adatmodell): protokoll, eszközazonosító és cím, pont azonosítója, eredeti név, leírás, adattípus, egység, skálázás, olvasható vagy írható, mintavétel vagy COV, minőség (érvényes, hibás, nincs kapcsolat), utolsó érték és időbélyeg, az AI javasolta jelentés, jóváhagyás állapota és ki hagyta jóvá, licencállapot, hozzárendelés a saját szoftver objektumához (lámpa, zóna, sor).

K56: Hardver: a központ és a lámpavezérlők nem igényelnek semmi pluszt az Ethernet-oldali integrációhoz. A felfedezést, az AI-értelmezést és az olvasást a szoftver végzi egy szerveren vagy PC-n az ügyfél hálózatán, nem a központ. A szerver teljesítményigénye nincs mérve.
K57: Az ügyfél oldalán lehet hardverigény, ezt az ajánlatban jelezni kell: KNX IP-interfész vagy IP-útválasztó, LON IP-852 útválasztó, soros vonalakhoz (MS/TP, RTU, KNX TP, LON FT-10) IP-átjáró. Ha az ügyfélnek nincs, a költség az ügyfélé vagy külön tétel.
K58: Az ügyféltől bekért anyagok: hálózati tartomány és a pásztázás jóváhagyása, hitelesítő adatok, ETS-projektfájl és KNX kulcsfájl, LON XIF és LNS-adatbázis, Modbus regisztertérképek vagy gyártói dokumentáció, a pontlista (ha van), írásbeli hozzájárulás a vezérléshez.
K59: Vezérlés biztonsága: írás csak jóváhagyott pontra, megadott érték-határokkal. Két lépéses jóváhagyás. BACnetnél alacsony prioritású vagy megadott prioritás, és visszavonás (relinquish) kapcsolatvesztéskor vagy leállításkor. Minden írás auditnaplóba kerül. A kézi vezérlés (BMS, kapcsoló) elsőbbsége megadható.
K60: Felelősség: más gyártó rendszerének vezérlése garanciális és jogi kérdéseket vet fel (az ügyfél rendszere, a gyártó támogatása). Ügyfélszerződésbe és jogász szerinti szövegbe kell.
K61: Szoftver: BACnet-, Modbus-, KNX- és LON-kapcsolati könyvtárak és licencük ellenőrizendő (nyílt licenc, kereskedelmi felhasználhatóság). A BACnet BTL-minősítés és az ASHRAE gyártói azonosító (Vendor ID) kérése, ha saját BACnet-eszközként jelenünk meg, nyitott. Költségüket nem néztem utána.
K62: Sorrend javaslat: 1. BACnet/IP, 2. Modbus TCP, 3. KNX, 4. LON. Mérés az első valós ügyfélrendszeren, pontosság és sebesség nélkülözhetetlen előtte.
K63: Üzleti modell (2026-12-09, az ár feltevés): az ügyfél világítási rendszert vesz, hozzá ingyen szoftvert kap. A szoftverbe más szabványos protokollú eszközök csatornázhatók. Ingyenes: felderítés és eszközlista (protokoll, cím, név, gyártó, típus, állapot). Fizetős: az eszköz adatainak olvasása, tárolása, statisztika és a szabályokban való felhasználás. Vezérlés (írás) külön, magasabb szint.
K64: Díj (feltevés, összeg nem végleges): kb. 5–6 € eszközönként egyszeri és kb. 1–2 € eszközönként évente szoftverkövetési díj (frissítés, illesztőprogramok, biztonsági javítás, támogatás). Az egyszeri díj tartós használati jog. Döntés (2026-12-09): aki a követési díjat egy időre abbahagyja és később újra csatlakozik, az kimaradt évek díját is fizeti. Minimális éves díj telepítésenként kell (összeg nyitott).
K65: Licencegység: egy azonosított fizikai eszköz (BACnet device instance, Modbus IP és unit ID, KNX fizikai cím az ETS-fájlból, LON csomópont). Átjáró vagy vezérlő sok pontot adhat, ezért pontszám-korlát kell eszközönként (érték nyitott), fölötte több egység. KNX-nél az IP-interfész mögötti eszközöket csak az ETS-fájlból ismerjük.
K66: Licencet kivitelező és végfelhasználó is vásárolhat, a licenc a telepítéshez kötött. Döntés (2026-12-09): a kivitelező nem tehet rá árrést. Helyette visszatérítést (jóváírást) kap, amelyet licencvásárlásra felhasználhat, vagy havi vagy negyedéves összesítésben kifizetünk. A visszatérítés mértéke nyitott. Nyitott: ki a licenctulajdonos, ha a kivitelező kiszáll.
K67: Döntés (2026-12-09): 30 nap ingyenes próba. A fizetés a próba alatt is megrendelhető, de a díjat csak a 31. napon vonjuk le automatikusan. Nyitott: az automatikus levonáshoz online fizetési meghatalmazás (kártya vagy SEPA) kell, ez nem megy az offline aktiválással (K27). Szerződési feltétel (automatikus megújulás, lemondás a próba alatt) jogászi szöveget igényel.
K68: Statisztika csak licencelt eszközről. Az ingyenes listán megjelölhető, melyik eszköztípusnál van energiamegtakarítási lehetőség (pl. szellőztetés jelenlétre), ez becslés, nem mért érték.
K69: A licenc offline aláírt fájl, szoftveres védelem, nem feltörhetetlen. Az érték a frissítésben, az illesztőprogramokban és a támogatásban van, ezt az ár- és díjmodellnél figyelembe kell venni.
K70: Szabálysablonok eszköztípusonként (pl. szellőztetés és klíma csak jelenlét esetén, fűtés éjszakai csökkentése). A sablont ember hagyja jóvá, a szabálymotor hajtja végre (A3).
K71: Megtakarítási riport eszközönként és telepítésenként: a bevezetés előtti és utáni állapot összehasonlítása, exportálható. Megtakarításként csak mért adatból mutatható. Szimulált érték külön jelölve.
K72: A megtakarítás az ügyfélé.
K73: A statisztikai adatokat ingyen megkapjuk (pilot projektek). Csak névtelenített, összesített adat, szerződésben rögzített hozzájárulással. Jelenléti adat személyes adat lehet (GDPR), ezt jogásszal kell tisztázni.
K74: Kritikus eszközt (pl. tűzjelző, biztonsági, belépési, orvosi, vészvilágítás) a szoftver csak akkor enged be, ha az ügyfél a NIS2-nek való megfelelést igazolja. A szoftver a megfelelést nem tudja ellenőrizni, ezért az ügyfél jelöli az eszközt kritikusnak, és írásban nyilatkozik. Alapból kritikus eszköz nem olvasható és nem vezérelhető. A vészvilágítás 2029. február 1-ig tiltott marad.
K75: Szerződés: a licenc az ügyfélnek a mi szoftverünk funkciójának használati jogát adja, nem a másik gyártó adatait. Más gyártó rendszerének vezérlése jogászi szöveget igényel (garancia, felelősség).
5. AI-követelmények

A1: A nyelvi modell helyben fut, internet nélkül, és cserélhető.
A2: A kimenet kötött szerkezetű, séma szerint ellenőrzött. A sémát sértő kimenetet a rendszer elveti.
A3: Az AI nem ír közvetlenül eszközre és nincs hálózati hozzáférése. Csak javaslatot ad a szabálymotornak.
A4: Magyar nyelven mérni kell a pontosságot. Pilot előtt 100 mintaparancsból tesztkészlet készül, a küszöböt a teszt után határozzuk meg.
A5: Nem valós idejű: beállításnál elfogadható a több másodperces válasz.
A6: A modell licence engedje a kereskedelmi felhasználást.
A7: Napló: kérés, javaslat, jóváhagyó személy, időpont.
A8: Helymegfeleltetés a szoftver funkciója. A DALI-címekhez és a Zigbee eszközökhöz sort és pozíciót rendel DWG-importból, villogtatásos bejárásból vagy kézi jelöléssel. Szöveges feladat (például "5. sor") csak megfeleltetett lámpákra hajtható végre.
A9: Vészvilágítás tiltás: a rendszer 2029. február 1-ig nem kezelhet vészvilágító eszközt. Az AI és a szabálymotor ilyen eszközt nem címezhet, nem módosíthat és nem kapcsolhat. A busz-leltárban az ilyen eszközök meg vannak jelölve és ki vannak zárva. A tiltás feloldása külön döntés.
6. Hardver és telepítés

H1: Helyi gép, a pontos méret a kiválasztott modelltől függ (nyitott). Beállításhoz nem kell valós idejű teljesítmény.
H2: Telepítés és frissítés internet nélkül, fájlból.
H3: Mentés és visszaállítás.
H4: A gép ára új költségtétel. Az alap szoftver ingyenes, az ára a hardverben van.
H5: A DALI-busz tápja beépített, vonalanként leválasztott. A központ ára ezt tartalmazza.
7. Biztonság és adatvédelem

B1: Szerepkörök: megtekintő, szerkesztő, jóváhagyó, adminisztrátor.
B2: Jelszavas hozzáférés, titkosított tárolás, a vezérlők hálózata elkülönítve.
B3: Személyes adatot a jelenlét-érzékelők nem gyűjtenek. Kamera esetén GDPR-vizsgálat kell.
B4: Auditnapló minden változtatásról.
8. Méretezés

A példa-csarnok: 750 lámpa, 12 központi vezérlő, 300 lámpavezérlő, 100 érzékelő.
Az alap szoftver ingyenes, az árát a hardver árába építjük be. Több épület kezelése későbbi bővítés.
Egy központi vezérlő 100 lámpás határa és a Zigbee működése fémpolcok között mérésre vár.
9. Nyitott döntések

Eldöntve (2026-12-01):

AI nyelve: többnyelvű (K34). DWG-beolvasás: automatikus, AI nélkül (K35).
Épületfelügyelet: 2. ütem (4.6). Zónák és érzékelők: egyelőre a jelenlegi (soronként 2) elég.
DALI-tápegység: beépítve (H5). Kamera: későbbi döntés, az előkészítés most kell (K21).
Lámpánkénti adat és statisztika: igen (K32, K33). Betáplálás és kábelhossz: a szabvány szerint, 250 m tervezési érték (K36).
DALI-2 firmware: saját. Tanúsítás: egyelőre csak a szabványt írjuk fel, a DALI logóra nem hivatkozunk.
Soron az érzékelő: Zigbee és DALI-2 egyaránt lehet. Zigbee csak saját eszköz, DALI bármilyen.
Az alap szoftver ingyenes, az ára a hardverben van (K37). A 10. pont (AI jóváhagyási folyamat) később kerül véglegesítésre.
Még nyitott:

Modell és hardver kiválasztása.
A pilot elfogadási küszöbei (lásd a következő rész).
Az AI-javaslat jóváhagyási folyamatának részletei (később véglegesítendő).
Az 1/2/4 vonalas DALI modul és a beépített táp hatása a központ árára. A szoftver árát a hardver árába kell beépíteni, az összeget el kell dönteni.
Az AI-s konfigurálás első pilotja: egy DALI busz, leltár API és helymegfeleltetés.
A prezentáció animációinak lejátszása PowerPointban nem ellenőrzött.
Nyitott az engedélyeknél (4.8):

Katar, Kuvait, Omán és Izrael szabályai nincsenek megvizsgálva.
Tanúsítási költség és átfutási idő: labor-árajánlat kérendő (UL/ETL, FCC, Saber, ECAS, TDRA).
USA-változat feszültsége és relé értéke (120/277 V, 5 A elég-e).
Kész, már engedélyezett Zigbee modul kiválasztása (FCC, SASO, TDRA).
Kiberbiztonsági előírások (USA állami törvények, Közel-Kelet) nincsenek megvizsgálva.
Az eszközönkénti licenc nyitott döntései (4.6):

Licencmodell és ár: eszközönként egyszeri, éves, vagy adatpontonként.
Mi számít eszköznek: egy Modbus-egység, egy BACnet-objektum, egy KNX-csoportcím vagy egy fizikai készülék.
A protokollok kereskedelmi használatának feltételei (BACnet BTL, KNX, LON licenc és tanúsítás): ellenőrizendő.
Fázisbeosztás: az első termékben nincs BACnet, KNX és Modbus, ez a funkció a 2. fázis.
Offline licencelés: kulcskezelés, csalás elleni védelem, eszközcsere.
Jogi: hálózati pásztázás az ügyfél hálózatán, az adatolvasás hozzájárulása.
10. Pilot elfogadási kritériumok (javaslat)

Egy szöveges utasításból a rendszer szabályt készít, ami jóváhagyás után szerkesztés nélkül működik (küszöb a teszt után).
Két érzékelős soron a belépés és a kilépés iránya helyesen számolódik, a fény követi.
A szoftveres gép kikapcsolása közben a világítás tovább megy a szabályok szerint.
Kapcsolatvesztéskor a lámpák a biztonságos szintre állnak.
Az épületfelügyelet látja az állapotokat.
A pilotban mért energiamegtakarítást összevetjük a szimulációval, mielőtt ígéretet teszünk az ügyfélnek.
