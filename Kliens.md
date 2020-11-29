# Kliens
A kliensalkalmazás elkészítéséhez JavaScript alapú, böngészőben futó vékonykliens készült. Az front-end alapvető felépítése egy többrétegű architektúrát követ. Az API kommunikáció a szervernél már ismertetett JSON objektumokkal történik, az egyes kliensek azonosítása token alapú.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Client.png)

1. ábra: a kliensalkalmazás felépítése

## API kommunikáció

A webalkalmazás funkciók regisztráció és bejelentkezés után érhetőek el. A regisztráció során a rendszer ellenőrzi, hogy a felhasználónév elérhető-e, valamint hogy a jelszó megfelel-e a minimum követelményeknek. 

A sikeres bejelentkezést a szerver egy JWT token válasszal jelzi a front-end felé. Ezt a kliens eltárolja, és a későbbi kérések során ezzel azonosítja magát.

## Biztonsági megfontolások

Néhány funkció (például CAFF file-ok módosítása, felhasználó törlése) csak adminisztrátorok számára látható.

A JWT token alapú azonosítás előnye, hogy a szerver így anélkül tudja authentikálni a felhasználót, hogy kérésenként a jelszó/felhasználónév a hálózaton átküldésre kerülne, illetve hogy hívásonként az adatbázisban tárolt sensitive adatok kiolvasására szükség lenne. Ezzel csökken a felhasználónév/jelszó kompromittálódásának lehetősége.

## Tesztelés

A kliens teszteléséhez az OWASP ZAP szoftverét használtuk, mely egy kényelmes felületet és automatikus tesztelést biztosít a rendszer publikus címén keresztül. A program 157208 kérést indított futása során.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap2.PNG)

2. ábra: OWASP ZAP tesztelés

Ezek közben 5 figyelmeztetést adott, melyek közül egyik sem jelent jelentős veszélyt és a rendszer telepítésekor helyes beállításokkal elkerülhetőek a ZAP által jelzett támadások.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap1.PNG)

3. ábra: OWASP ZAP tesztelés eredménye