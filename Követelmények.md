# Követelmények

Az alábbi fejezet bemutatja az SDL requirements fázisa során elvégzett lépéseket.

## Funkcionális követelmények

A rendszernek két féle felhasználója van, egyszerű felhasználók és adminisztrátori jogosultsággal rendelkező felhasználók. A legfontosabb felhasználói szcenáriók az alábbiak:
* Az egyszerű felhasználók számára lehetővé kell tenni CAFF fájlok feltöltését, letöltését és keresését, illetve CAFF fájlokhoz megjegyzések hozzáfűzését.
* A felhasználók tudnak új fiókot létrehozni, bejelentkezni és a személyes adataikat módosítani.
* Az adminisztrátorok képesek az oldalt kezelni, törölhetnek CAFF fájlokat és megjegyzéseket, beállíthatják a felhasználók jogosultságát, valamint deaktiválhatnak felhasználói fiókokat.

### Egyszerű felhasználói use-case-ek

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Requirements-UseCase.png)

### Adminisztrátor use-case-ek

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Requirements-UseCaseAdmin.png)

## Biztonsági követelmények és célok
A webshop rendszerével egyszerű felhasználók és adminisztrátorok kerülhetnek interakcióba. A velük történő kommunikáció távoli kérésekkel valósul meg és ezeket a kéréseket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. A rendszer működéséhez szükség van a felhasználók adatainak tárolására. A tárolt személyes adatokhoz való hozzáférés is bizalmi kérdéseket vet fel a rendszerrel kapcsolatban. A bizalmi kérdések és a rendszer nagy vonalú vázlata az alábbi ábrán látható.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Requirements-Rendszer.png)

A rendszer biztonsági követelményeit a CIA és AAA kategóriákba sorolhatjuk. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.

* Bizalmasság
  * A felhasználók személyes adatait csak ők maguk, illetve az adminisztrátorok ismerhetik meg.
  * A felhasználók csak a saját CAFF letöltéseiket láthatják. Nem láthatják, hogy más felhasználó mit vásárolt meg.
  * Az adminisztrátorok minden felhasználó vásárlásait láthatják.

* Integritás
  * A felhasználók csak a saját adataikat módosíthatják.
  * Csak adminisztrátoroknak van jogosultsága másik felhasználó megjegyzésének és CAFF fájljának törlésére.
  * Csak adminisztrátorok deaktiválhatnak felhasználói fiókot.
  * Csak adminisztrátorok módosíthatják egy felhasználó jogosultságait.

* Elérhetőség
  * A felhasználók bejelentkezés után bármikor használhatják a rendelkezésre álló funkciókat.

* Autentikáció
  * Minden felhasználó csak bejelentkezés után használhatja a webshopot.
  * Deaktivált fiókkal rendelkező felhasználó nem léphet be a rendszerbe.

* Autorizáció
  * Az oldal kezelése, más felhasználók fájljainak vagy megjegyzéseinek törlése, egy fiók deaktiválása, a jogosultságok kezelése mind szerepkörhöz kötött tevékenységek.

* Auditálás
  * Minden tevékenységet naplózni kell.