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
