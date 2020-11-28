A kliensalkalmazás elkészítéséhez JavaScript alapú, böngészőben futó vékonykliens készült. Az front-end alapvető felépítése egy többrétegű architektúrát követ. Az API kommunikáció JSON objektumokkal történik, az egyes kliensek azonosítása token alapon történik.

# API kommunikáció

A webalkalmazás funkciók regisztráció és bejelentkezés után érhetőek el. A regisztráció során a rendszer ellenőrzi, hogy a felhasználónév elérhető-e, valamint hogy a jelszó megfelel-e a minimum követelményeknek. 

A sikeres bejelentkezést a szerver egy JWT token válasszal jelzi a front-end felé. Ezt a kliens eltárolja, és a későbbi kérések során ezzel azonosítja magát. A szerver így anélkül tudja authentikálni a felhasználót, hogy kérésenként a jelszó/felhasználónév a hálózaton átküldésre kerülne, illetve hogy hívásonként az adatbázisban tárolt sensitive adatok kiolvasására szükség lenne.

# Biztonsági megfontolások
Néhány funkció (például CAFF file-ok módosítása, felhasználó törlése) csak adminisztrátorok számára látható.

# Tesztelés