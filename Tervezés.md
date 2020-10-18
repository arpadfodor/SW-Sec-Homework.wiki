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


# Design

## Architektúra

A rendszert kliens-szerver architektúra alapján tervezzük megvalósítani. A kliensek böngésző alapú webalkalmazások, a szerver pedig egy REST API-t biztosít ezek számára. A feltöltött CAFF állományok a szerveren tárolódnak, a kliensek ide tudnak feltölteni új dolgokat, vagy megnézni az eddigieket. A kommunikáció HTTPS protokollon keresztül történik, a felhasználók azonosítása pedig HTTP Basic autentikációval történik. Az alábbi ábrán látható a kliens-szerver architektúra egyszerűsített ábrája.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Architektura.png)

## Struktúra

A kliens egy vékonykliens alkalmazás, míg a szerver háromrétegű architektúra alapján épül fel. Az alábbi alfejezetekben található ábrák szemléltetik az egyes komponensek struktúráját.

### Kliens

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Client.png)

### Szerver

Mivel a szerver feladata az API szolgáltatás és az adattárolás, külön felhasználói felülettel nem rendelkezik. A megjelenítési réteg helyett viszont megtalálható benne egy kommunikációs szint, amin keresztül az API szolgáltatás elérhető. Mivel ez egy külön réteg, lazábban csatolt az üzleti logika és az adatelérési rétegekkel, ami ezáltal csökkentheti annak esélyét, hogy kompromittálódás esetén információt szivárogtasson a többi osztályról. 

Az üzleti logika és a külső hívások között az Authentication modul ellenőrzi a kéréseket, és szükség esetén nem szolgálja ki azokat. Az Interactor tartalmazza a fő üzleti logikát (üzenetek kezelése, keresés). A Parser a natív komponens. Segítségével a CAFF állományok az adatbázisba írható formára hozhatók (meta információk kinyerése, előnézet készítése). Ugyanezt a folyamatot visszafelé is elvégzi, és az adatbázisban tárolt információt CAFF formátumra képes konvertálni (pl., ha letöltené valaki).

Az adatelérési rétegben találhatók a Repository komponensek, melyek feladata, hogy összefogják a különböző táblákat, és egységes elérési felületet biztosítsanak adatok lekérésére/írására. Hét különböző tábla szerepel az adatbázisban:

* CAFF táblák
  * CAFF: CAFF Állományok relációs modellre leképezett formában. Az aktuális, felhasználók által látható állományok, amik törölhetők.
  * CAFF history: Nem törlődő tár, ahol rendszervisszaállítás céljából verziózva eltárolásra kerülnek az egyes CAFF állományok. Mivel idővel nagyon nagy táblává nőhet, nem innen érdemes az API-t kiszolgálni, mert az lassú lenne. Innen érdemes visszaállítani a rendszert, illetve ez szolgál a letagadhatatlanság biztosítására is (követhető, ki-mikor-mit csinált).

* Message táblák
  * Message: Az egyes file-okhoz tartozó felhasználói megjegyzések.
  * Message history: Histórikus, verziózott felhasználói megjegyzések a visszaállítás és a visszakövethetőség biztosítására.

* Felhasználókezelési táblák
  * User: A titkosított felhasználói információk tárolására szolgáló tábla (csak az Authenticator éri el, a jelszavak hash-elt formában kerülnek tárolásra).

* Adminisztációs táblák
  * Log: Rendszeresemények, naplóbejegyzések.
  * Meta: Az adatbázisban lévő táblák meta információit tartalmazó tábla (méretek, módosítási timestamp-ek).

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Server.png)

## Használt technológiák

* Adatbázis: Microsoft SQL Szerver
* Szerver: .NET Core
* Kliens: HTML, JavaScript

## A támadási felület csökkentése

A tárolt adatok jellegéből adódóan, illetve a támadási felület csökkentésének érdekében szigorú szerepalapú engedélykezelés van a rendszerben. A meghatározott szerepkörökkel rendelkező felhasználók különféle műveletek végrehajtására jogosultak. Alapesetben ezen rendszer biztosítja, hogy az API-t a klienseken kívülről ne lehessen használni, illetve, hogy az adminisztrátorok a felhasználói viselkedés függvényében hangolhassák az egyes engedélyeket.

ADMINISTRATOR, API_REGISTER, SELF_MODIFY, API_GET és API_SEND engedélyek vannak.

* Az API_GET lehetővé teszi egy engedélyezett fiók számára a letöltéseket.
* Az API_SEND lehetővé teszi új file-ok feltöltését, kommentek hozzáadását.
* A SELF_MODIFY engedélyre azért van szükség, hogy a letiltott felhasználók ne tudjanak ugyanazon email címmel fiókot törölni, majd újra regisztrálni a rendszerbe. Ha valakitől megvonjuk ezt a jogot, az a felhasználó nem tudja törölni magát.
* Az ADMINISTRATOR felhasználó bármikor módosíthatja a szervert és a felhasználók engedélyeit, valamint a feltöltött file-okat. Ha valaki viselkedése gyanús, az adminisztrátor visszavonhatja az engedélyeit, törölheti, vagy letilthatja azt. Az ADMINISZTRÁTOR új felhasználót is regisztrálhat tetszőleges engedélyekkel.
* A kliensalkalmazás alapértelmezett felhasználója csak API_REGISTER szerepkörrel rendelkezik. Ez lehetővé teszi az újonnan érkezők számára új fiókjuk regisztrálását. Ha valaki bejelentkezés nélkül megpróbálja használni a rendszert, valójában ezt a felhasználót használja. Ez az API_REGISTER szerepkör megakadályozza, hogy a webalkalmazáson kívülről bárki regisztráljon (illetéktelenek használják az API-t). Az alapértelmezett felhasználó új felhasználót hozhat létre csak SELF_MODIFY, API_GET és API_SEND engedélyekkel.

## Szekvencia diagrammok

Az alábbi szekvencia diagrammok szemléltetik az egyes objektumok/almodulok közti interakciókat a legfontosabb use case-ek esetén időrendben.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence1.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence2.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence3.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence4.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence5.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence6.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence7.png)

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Sequence8.png)


# Tesztelési terv

## Tesztelés céljai

A különböző, általunk elkészített komponensek tesztelése. Így a parser, a szerver és a webes felület tesztelését is elvégezzük.

## Tesztelést végző csapattagok 

* Fodor Árpád 
* Pleesz Hanna 
* Szalóky Ádám 

## Módszertan

### Kliens oldali tesztelés

A folyamat során a tesztelő a felhasználói felülettel lép közvetlen kapcsolatba és az ott található bemeneteken próbál meg hibás bemeneti sorozatot megadni manuálisan és automatizált eszközök segítségével.

### Design tesztelés

A rendszer komponenseinek tesztelése, hogy a tervezéskor megfelelő működéssel lettek-e azok megtervezve, vagy valamilyen biztonsági kockázat került a modellbe tervezéskor. 

### Implementáció tesztelés

A rendszert alkotó komponensek helyes implementációjának vizsgálata különböző eszközökkel, hogy feltárjuk az implementáció során a rendszerbe kerülő sebezhetőségeket. 

## Tesztelési terület 

Funkciók, komponensek, melyek tesztelve lesznek: 
* Parser 
* Szerver 
* Kliens 

## Tesztelés végrehajtásának követelményei 

Tesztelni a végleges beadás előtt, az feladat utolsó lépésében kell. Ettől függetlenül az architektúrális és követelmények ellenőrzésére, illetve a C parser tesztelésére a korábbi lépésekben is van lehetőség. 

A tesztelés akkor tekinthető befejezettnek, ha: 
* Minden teszt lefutott 
* Minden teszt eredménye dokumentálva lett 
* A biztonsági szempontból kritikus hibák kijavításra kerültek, utánuk pedig a tesztek már nem jelezték az adott hibát 

## Tesztelési stratégia

A szoftver fejlesztési életciklusába épített biztonsági tesztelések a következő lépésekből állnak: 

### Követelmények fázis

A követelményvizsgálat során ellenőrizni kell az alábbi biztonsági követelményeket: 
* Bizalmasság 
* Integritás 
* Elérhetőség 
* Authentikáció 
* Authorizáció 
* Auditálás 

Minden követelményt minden csapattag ellenőriz a tervezéskor, majd a komponensek elkészültekor is, hogy a felállított követelmények meg is valósultak-e. 

### Design fázis 

A fázis során az alábbi feladatokat kell ellátni: 
* Design és architektúra kialakítása 
* UML diagramok készítése és ellenőrzése más csapattagok által 
* Manuálisan ellenőrizni, hogy minden elem elkészült-e az architektúrából és az előre lefektetett protokollok szerint megy-e végbe a kommunikáció 

### Megvalósítás fázis 

A komponensek megvalósítása közben és után is végzünk teszteléseket, annak érdekében, hogy a programozás során a rendszerbe került és egyéb hibákat, illetve hiányosságokat feltárjuk. 

**Parser ellenőrzése**

A parser tesztelésére két, a tárgy gyakorlata során megismert eszközt fogunk alkalmazni: 
* American Fuzzy Lop 
* Valgrind

**Automatizált tesztelés**

Automatizált hibakeresésre az alábbi eszközöket tervezzük használni: 
* OWASP ZAP 
* Skipfish 
* Nikto 

**Forráskód elemzés**

A forráskódok elemzéséhez a következő eszközöket fogjuk alkalmazni: 
* Manuális kódvizsgálat a csapattagok által 
* FxCop 
* SonarQube 

**Hálózati vizsgálat (opcionális)**

Ha valamilyen okból szükségünk lenne kérések vagy a végpontok vizsgálatára, abban az esetben azt két eszköz segítségével kívánjuk végeni: 
* Burp Suite 
* Postman 

Mivel előbbiből ingyenesen csak korlátozott számú funkció elérhető, ezért teljesen kihasználni sem tudjuk az alkalmazást. Abban az esetben, ha ebből kifolyólag valamilyen akadályba ütköznénk használat során, akkor fordulunk az utóbbi eszközhöz a kérések ellenőrzésére. 

## Eszközkészlet

Eszköz neve  | Elérhetőség
------------- | -------------
American Fuzzy Lop | https://lcamtuf.coredump.cx/afl/ 
Valgrind | https://valgrind.org/ 
OWASP ZAP | https://owasp.org/www-project-zap/ 
Skipfish | https://code.google.com/archive/p/skipfish/
Nikto | https://cirt.net/Nikto2
FxCop | https://docs.microsoft.com/en-us/visualstudio/code-quality/install-fxcopanalyzers?view=vs-2019 
SonarQube | https://www.sonarqube.org/
Burp Suite | https://portswigger.net/burp 
Postman | https://www.postman.com/ 

