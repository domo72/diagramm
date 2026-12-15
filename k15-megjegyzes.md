# K15 megjegyzés (2026-12-15)

**K15:** Kapcsolatvesztés: NEM BIZONYÍTOTT, nyitott döntés. Két lehetőség: (a) a lámpák biztonságos szintre állnak (alapérték 100%), (b) a beállított érték marad. Tesztelni kell, bemutatókban addig nem szerepelhet biztosként.

## Új javaslat

Kompromisszum a két szélsőség között: legyen egy felhasználó által definiált, beállítható érték, ami kapcsolatvesztés esetén életbe lép. Így a felhasználó maga dönti el, milyen szintre menjen a fény (pl. 50% vagy 70%), nem kell a 100%-os biztonságos szint és a beállított érték megtartása közül választani. Ez összhangban van a rendszer többi állítható paraméterével (pl. K13 időzítések).
