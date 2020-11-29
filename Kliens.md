A kliensalkalmazás elkészítéséhez JavaScript alapú, böngészőben futó vékonykliens készült. Az front-end alapvető felépítése egy többrétegű architektúrát követ. Az API kommunikáció a szerver dokumentációban bemutatott JSON objektumokkal történik, az egyes kliensek azonosítása token alapú. A jQuery könyvtár segítségével történik az alkalmazáson belüli DOM manipuláció.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Client.png)
1. ábra: a kliensalkalmazás felépítése

# API kommunikáció

A webalkalmazás funkciók regisztráció és bejelentkezés után érhetőek el. A regisztráció során a rendszer ellenőrzi, hogy a felhasználónév elérhető-e, valamint, hogy a jelszó megfelel-e a minimum követelményeknek. 

A sikeres bejelentkezést a szerver egy JWT token válasszal jelzi a front-end felé. Ezt a kliens eltárolja, és a későbbi kérések során ezzel azonosítja magát.

# Biztonsági megfontolások

Néhány funkció (például CAFF file-ok módosítása, felhasználó törlése) csak adminisztrátorok számára látható.

A JWT token alapú azonosítás előnye, hogy a szerver így anélkül tudja authentikálni a felhasználót, hogy kérésenként a jelszó/felhasználónév a hálózaton átküldésre kerülne, illetve hogy hívásonként az adatbázisban tárolt sensitive adatok kiolvasására szükség lenne. Ezzel csökken a felhasználónév/jelszó kompromittálódásának lehetősége.

Amikor egy felhasználó regisztrálni vagy jelszavat változtatni próbál, még a kliensben ellenőrzésre kerül a választott jelszó. Amennyiben az bizonyos követelményeknek (minimum 6 karakter hosszú, kis- és nagybetű, szám is legyen benne) nem tesz eleget, nem is kerül továbbításra a szerver felé.

# Tesztelés

A kliens teszteléséhez az OWASP ZAP szoftverét használtuk, mely egy kényelmes felületet és automatikus tesztelést biztosít a rendszer publikus címén keresztül. A program 157208 kérést indított futása során.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap2.PNG)

Ezek közben 5 figyelmeztetést adott, melyek közül egyik sem jelent jelentős veszélyt és a rendszer telepítésekor helyes beállításokkal elkerülhetőek a ZAP által jelzett támadások.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap1.PNG)