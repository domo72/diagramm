# AgeCare rendszer koncepció – beszélgetés kivonata

**Dátum:** 2026. december 14.  
**Téma:** Idős szülő távoli megfigyelése ESP32 mozgásérzékelővel, minimális külső infrastruktúrával, push értesítéssel, helyi jóváhagyással és AI-alapú szokás-anomália detektálással.

## 1. Alapprobléma

Egy lakásban lévő ASP / mozgásérzékelő processzor (ESP32) mozgást érzékel, és erről üzenetet kell küldeni egy másik helyen lévő telefonra. Cél: minél kevesebb külső infrastruktúra, biztonságosan, távolról is.

## 2. Alap architektúra

- **ESP32** → kifelé kezdeményez (ne fogadjon bejövő kapcsolatot NAT mögött).
- **MQTT broker** egy VPS-en (Mosquitto).
- **Push értesítés**: VPS fogadja az MQTT üzenetet → Firebase Cloud Messaging (Android) / APNs (iOS) → telefon.
- Telefon app feliratkozik a megfelelő topicra.

**Előny:** Nincs port forwarding, nincs nyitott bejövő port az otthoni routeren.

## 3. VPS és költségek

- Olcsó VPS (Hetzner, DigitalOcean stb.): havi 2–15 € skálázva.
- FCM teljesen ingyenes.
- APNs-hez Apple Developer Account kell (~99 USD/év), ha iOS-t is támogatunk.
- Android-only indulás: szinte nulla fix költség a VPS-en kívül.

## 4. Telefon app és konfiguráció

- Egyedi Android/iOS app kell (nincs kész általános megoldás pontosan erre).
- Közelálló kész opciók: **ntfy.sh** (nyílt forrású, self-hostolható), Pushover, Home Assistant companion app.
- App feladatai:
  - ESP32 konfigurálása (SoftAP → Wi-Fi, VPS adatok, topicok).
  - Helyi jelenlét jelzése (ping az ESP32 felé, amíg ugyanazon a hálózaton van).
  - Push fogadása.
  - Opcionálisan: akkuállapot küldése, mozgásérzékelők (gyorsulásmérő) adatai.

## 5. Helyi jóváhagyás / eszkaláció

- Ha a telefon ugyanazon a Wi-Fi-n van → helyi értesítés először (jóváhagyás / blokkolás).
- Timeout (pl. 10–15 mp) után automatikus eszkaláció a VPS-re és távoli push.
- Jelenlét detektálás: aktív ping jobb, mint MAC cím figyelés (randomizált MAC miatt).

## 6. Kétirányú kommunikáció

- ESP32 feliratkozhat parancs topicokra → távoli vezérlés (csipogás, relé, LED stb.).
- Állapot publikálása status topicra.

## 7. Idős gondozás (fordított szülői felügyelet)

- Nem a gyereket figyeli a szülő, hanem a gyerek az idős szülőt.
- Cél: elesés, eszméletvesztés, szokatlan mozdulatlanság, eltérő napi rutin korai jelzése.
- Geokerítés + szokás-anomália detektálás.
- Akkuállapot figyelése (ha lemerül, jelzés a gyereknek).

## 8. AI / anomália detektálás

- Nem nagy LLM kell, hanem könnyű idősoros modell (Isolation Forest, egyszerű baseline, esetleg kis LSTM).
- Tanulja a napi rutint (mikor mozog, meddig, hol tartózkodik).
- Eltérésre fokozatos eszkaláció (napló → figyelmeztetés → hívás).
- Multi-tenant: egy VPS-en topic-prefix + adatbázis-szintű szeparáció (nem kell külön konténer mindenkinek).

## 9. Létező hasonló szolgáltatások (referencia)

- **CarePredict** – csuklós szenzor + AI rutinfigyelés (drágább, zárt).
- **SafelyYou** – főleg létesítményeknek.
- **Gondosóra** (Magyarország) – állami, elesésérzékelő + GPS, de nincs AI rutin.
- ntfy.sh, Pushover, Home Assistant companion – közelálló építőkockák.

## 10. GDPR és adatvédelem

- Hely- és egészségügyi adatok különleges kategória (GDPR 9. cikk).
- Kifejezett írásos beleegyezés kell az idős személytől is.
- Hozzáférési, törlési, hordozhatósági jog biztosítása.
- Titkosítás nyugalmi és mozgó állapotban.
- 20+ fő felett adatvédelmi tisztviselő ajánlott / kötelező.
- Multi-tenant szeparáció nem mentesít az adatkezelői felelősség alól.

## 11. Skálázás és üzemeltetés

- Egyezres felhasználónál a terhelés elhanyagolható (ritka, kis üzenetek).
- Ajánlott: egyetlen VPS + multi-tenant (topic prefix + DB szeparáció) a konténeres megoldás helyett.
- Üzemeltetési munka: frissítés, monitorozás, mentés, ügyfélszolgálat.

## 12. Összefoglaló ajánlás

1. ESP32 → MQTT (kifelé) → VPS (Mosquitto + kis Python push közvetítő) → FCM/APNs.
2. Egyedi (vagy ntfy-alapú) mobil app konfigurációhoz + helyi jelenlét + push.
3. Helyi jóváhagyás timeouttal + távoli eszkaláció.
4. Könnyű per-user AI modell a rutin-anomáliákra (multi-tenant).
5. GDPR-kompatibilis beleegyezés és adatkezelés az első verzió előtt.

---

*Generálva: Grok (xAI) – 2026. december 14.*
