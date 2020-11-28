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

## Threat Assessment

A Threat, Risk, Vulnerability Analysis során elkülöníthetünk fizikai asseteket, emberi asseteket és logikai asseteket.

### Fizikai asset-ek

A rendszer üzemeltetéséhez szükség van fizikai asset-ekre. Ide tartozik a szerver és a fizikai gépek, amin a szoftvert futtatjuk. Ezeken kívül szükség van távoli elérést biztosító hálózati eszközökre.

### Emberi asset-ek

Emberi asset-ek közé tartozik minden típusú felhasználója a rendszernek, azaz az egyszerű felhasználók, illetve az adminisztrátorok.

### Logikai asset-ek

A rendszernek számtalan logikai asset-je van. Szükség van egy autentikációt megvalósító komponensre, aminek szüksége van a felhasználók adataira. Ezeket a felhasználói adatokat egy adatbázisban tároljuk. A felhasználói adatok eléréséhez szükség van egy felhasználói adatkezelő komponensre. A felhasználók szerkeszthetik és megtekinthetik a fiókjukhoz tartozó adatokat, valamint az adminisztrátorok deaktiválhatnak felhasználói fiókokat és módosíthatják a felhasználók jogosultságait ennek a komponensnek a segítségével. A felhasználók feltölthetnek és letölthetnek CAFF fájlokat, illetve írhatnak megjegyzést egy adott CAFF fájlhoz, az adminisztrátorok pedig törölhetnek fájlokat és megjegyzéseket. Ezekhez a műveletekhez szükség van egy CAFF kezelő komponensre. A CAFF fájlok adatait szintén adatbázisban tároljuk.

### A rendszer adatfolyam ábrája

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Requirements-Adatfolyam.png)

### A támadó modell kidolgozása

A támadói modell kidolgozásához számba kell vennünk az egyes asset-ek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer. A STRIDE pontjai alapján néhány lehetséges abuse case:

* Megszemélyesítés
  * Egy felhasználó megpróbál hozzáférni egy másik felhasználó adataihoz.
  * Egy felhasználó megpróbálja deaktiválni egy másik felhasználó fiókját.
  * Egy felhasználó megpróbálja törölni egy másik felhasználó CAFF fájlját vagy megjegyzését.

* Hamisítás
  * Hamis adatok elhelyezése az adatbázisban, például nem igazi megjegyzések, fájlok hozzáadása az adatbázishoz.
  * Deaktivált fiók aktívra állítása.

* Tevékenységek letagadása
  * Egy felhasználó egy nem megengedett műveletet elvégez és a rendszer nem naplózza a műveletet, így nem visszakövethető a művelet és nem azonosítható a műveletet elvégző felhasználó.

* Információ szivárgás
  * Felhasználói adatok vagy jelszavak szivárgása, illetéktelen felhasználóhoz kerülése.

* Szolgáltatás-megtagadás
  * A rendszer túlterhelése kérésekkel.

* Jogosultsági szint emelése
  * Az adatbázisban tárolt jogosultságát egy felhasználó hamis adat elhelyezésével megváltoztatja.

## Szükséges biztonsági funkcionalitások
A rendszer megvalósításához autentikációt kell megvalósítani. Mivel böngészőből érhető el a szolgáltatás, jelszó alapú autentikációt valósít meg a webshop. A jelszavakhoz tartozik biztonsági követelmény (minimum 8 karakter hosszú, tartalmaz kisbetűt, nagybetűt és számot is).
A különböző tevékenységek elvégzése szerepkörhöz kötött, ezért minden művelet előtt ellenőrizni kell, hogy az adott felhasználó jogosult-e az adott műveletet elvégezni. Ez egy szerep alapú autorizációs folyamatot jelent.
Minden felhasználó tevékenységeit naplózni kell, hogy minden elvégzett művelet visszavezethető legyen.
Szivárgás ellen védenünk kell a felhasználók adatait és a belépéshez szükséges jelszavukat. A felhasználói adatokat titkosítottan kell tárolni és kezelni, a jelszavakat pedig hash-elni és sózni.