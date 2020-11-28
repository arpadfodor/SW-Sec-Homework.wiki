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