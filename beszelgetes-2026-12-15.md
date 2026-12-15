# Beszélgetés kivonat – 2026. december 15.

Forrás: hangalapú tervezési beszélgetés a Nodegents Central projektről.

## 1. Rendszerarchitektúra

- A rendszer egy teljesen offline, AI-alapú csarnokvilágítás-vezérlő.
- Az AI csak javasol, soha nem vezérel közvetlenül; minden változtatást ember hagy jóvá.
- A szabályok a központi vezérlőkön futnak helyben; ha a gép leáll, a világítás nem áll le.

## 2. Kétmodellű felépítés

- **Nyelvi modell:** szabad szöveges utasítást alakít gépi konfigurációvá. Offline, kvantizált helyi modell (pl. 8B-s Qwen vagy Llama GGUF formátumban, CPU-n vagy olcsó GPU-n).
- **Determinisztikus elosztó motor:** nem nyelvi modell, hanem program. Geometriát, zónahatárokat és lámpa fényeloszlási görbéket vesz, kiszámolja, hány eszköz kell és hova.
- A kettő között az MCP fájl a híd: mindkettőnek ugyanazt a szemantikus nézetet adja.

## 3. Kényszerek konfigurálása

- A korlátok (pl. max. 64 eszköz DALI-vonalon, 140 lámpa Zigbee-zónánként, mozgásérzékelő a vonal elejére és végére) külön sémafájlban (YAML/JSON) definiálandók, nem a kódban.
- Ezt a fájlt a nyelvi modell is látja, a felhasználó chatben módosíthatja, de a tényleges elosztást mindig a determinisztikus motor hajtja végre.
- Kész építőkockák: SciPy optimalizáció rács alapú elhelyezéshez, backtracking a buszkorlátokhoz. A ti egyedi kényszereiteket nektek kell összerakni.

## 4. ESP32 architektúra

- Hibrid: az ESP32-n minimális induló konfiguráció (buszok, címek, alap fényerő), a teljes séma, alaprajz, zónalogika és chat előzmények a számítógépen maradnak.
- Az ESP32 passzív: a felhasználó explicit gombnyomással tölti le az új konfigurációt, nem a kontroller kezdeményezi.
- Száraz-futás mód: letölti, de nem alkalmazza; visszaolvassa és visszaküldi egyeztetésre. Ha stimmel, jön az aktiválás.
- Backup mód: két konfigurációs slot (aktív és tartalék), probléma esetén automatikus visszaállás az előzőre.
- Időprogramok: a konfiguráció nem csak fix fényerő-szinteket, hanem görbéket és ütemezést is tartalmazhat (hajnalban felmegy, délben csúcs, este lecseng), külső érzékelők bemenetként az ütemezőbe.

## 5. ESP32-H2 és Zigbee

- Az ESP32-H2 natívan támogatja a Zigbee-t, flash memóriája elég a saját konfiguráció tárolására.
- OTA frissítés Zigbee-n: az új firmware a flash külön partíciójára töltődik, CRC-vel ellenőrizve, onnan aktiválódik. Ha nem sikerül, automatikus visszaállás. A firmware és a konfiguráció szétválik, a címek és csoporttagságok megmaradnak.
- A frissítést is kézi aktiváláshoz kötni, az eszközök egyesével, sorban kapják, nem egyszerre.
- Átmeneti időszakban a lámpáknak alapállapotban kell lenniük a Zigbee újrakapcsolódás alatt.

## 6. Geometria és szemantika szétválasztása

- Az alaprajzból tiszta geometria jön (falak, polcsorok, közlekedők, koordináták).
- Erre épül szemantikus réteg: entitások (szoba, zóna, sor, lámpa, érzékelő) UUID-vel és típuscímkével.
- A harmadik réteg a logika: esemény → szint.
- A konfigurációs fájl relatív pozíciókat és szabályokat tartalmaz (pl. "a polcsor mentén minden harmadik lámpa egy zóna"), nem konkrét koordinátákat.

## 7. Kliens felület

- Vékony kliens: chat ablak, alaprajz betöltése, generált lámpaelrendezés kirajzolása.
- Kétirányú szinkron: a chatből származó utasítások visszafelé is leképeződnek a konfigurációs fájlra.
- Az MCP fájlba kerül a vezérlővel (ESP32) való kapcsolódás leírása: DALI-vonalak, Zigbee-es relés és 0–10 V eszközök beállításai.

## 8. Nyitott kérdések

- A K15-ös kapcsolatvesztés-döntés: biztonságos szint (100%) vs. beállított érték megtartása. Javaslat: időzített, fokozatos visszaállás köztes szintre.
- A lefedettségi szint és eszközszám kalkuláció pontos algoritmusa.
- A BACnet BTL-minősítés és Vendor ID költsége.
- Az automatikus licenclevonás online fizetési igénye.

## 9. Hordozhatóság és telepítés

- Webes megoldás a jobb: egyetlen gépen fut a stack (nyelvi modell, motor, adatbázis, MCP fájlok), böngészőn keresztül érhető el bárhonnan.
- Python + FastAPI a backend, a frontend sima HTML/JavaScript vagy könnyű React. A Blazor .NET-Python hidat igényelne, ami bonyolítaná.
- Docker image tartalmazza a futási környezetet, a modellt és a motort. A felhasználó saját konfigurációja külön volume-ként csatlakozik.
- A modell mérete: 8B túl nagy. A Qwen3.5-4B a minimális (kb. 2,5 GB 4-biten, 8 GB RAM-on is fut), a Qwen3.5-9B vagy Gemma 4 12B a 16 GB-os célgép reális választása. Mindkettő Apache 2.0.
- A Qwen család lokálisan GGUF-ként és Alibaba Cloud API-n is elérhető, az Ollama helyi és felhő címkéket is ad.
- Rugalmas végrehajtás: először helyi modell, ha nincs vagy lassú, a ti szervereteken futó azonos modell, végső esetben publikus API a felhasználó beleegyezésével.

## 10. Két Docker image

- Első image: általános, minden felhasználónak azonos (modell, motor, program).
- Második image: egyedi felhasználói adat (driver, protokoll leírás, séma, kényszerek).
- Az MCP image tartalmazza a rendszer sémafájlját is, mert a nyelvi modellnek és a motornak ugyanarra a nézetre van szüksége.
- A kényszerek a ti oldali konfigurációból jönnek, termékverzió szerint, nem felhasználónként.

## 11. Verziózás

- Nincs szükség mini Git szerverre a konténerben. Elég egy verziótábla: minden mentéskor időbélyegű másolat, az utolsó tíz verzió megőrzése, legördülő listás visszaállítás a felületen.
- A ti frissítéseket a konténer induláskor vagy gombnyomásra kéri le a regisztrátorból, kézi aktiválással.
- A GitHub marad a fejlesztői igazság forrása, a futó példányok fogyasztók.

## 12. Adattárolás: SQLite az adatbázis

- JSON fájl is elég lenne, de az SQLite-ot választottuk: egy fájl, nulla szerver, teljes SQL, tranzakciók, konténerben gond nélkül elfér. Később átléphető Postgresre.
- Audit tábla: ki, mikor, melyik mező, régi és új érték. Visszakövethető, ki mit változtatott.
- Users tábla jelszó hash-sel, roles tábla (lekérdezés, konfigurálás, admin). FastAPI dependency ellenőrzi a jogosultságot minden kérésnél.

## 13. Config image mint volume helyettesítő

- A volume helyett második Docker image, amiben a konfigurációk vannak.
- Kompromisszum: minden adatmódosításnál újra kell építeni a képet, ami lassabb, mint fájlírás.
- Előny: a config image címkéi adják a verziótörténetet, a két image együtt hordozható csomag.
- Megoldás: a futó konténer a config image-et csak olvassa; mentéskor új config image készül új címkével, a régi érintetlen marad.
- Technika: `docker build` mappából image-építés, `docker commit` futó konténerből. A rétegek időnként összefésülendők.
