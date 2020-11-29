Az alábbi dokumentáció a teljes rendszer állományainak leírását tartalmazza alkalmazáskomponensenként (kliens, szerver, parser).

# Áttekintés

## Felhasznált technológiák
* Adatbázis: Microsoft SQL Szerver
* Szerver: ASP.NET Core (C#)
* Kliens: JavaScript vékonykliens
* Parser: C nyelven írt külsőleg importálható DLL

## Rendszerarchitektúra

A rendszer kliens-szerver architektúra alapján épül fel. A kliensek böngésző alapú webalkalmazások, a szerver pedig API-t biztosít ezek számára. A feltöltött CAFF állományok a szerveren tárolódnak, a kliensek ide tudnak feltölteni új file-okat, vagy megnézni az eddigieket. A parser a szerveren belül felhasznált, natív komponens. A kommunikáció HTTPS protokollon keresztül történik. Az alábbi ábrán látható a kliens-szerver architektúra egyszerűsített ábrája.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Architektura.png)

1. ábra: kliens-szerver architektúra

## Éles környezetben kiadás
* Egy éles környezetben a szerveren a Caff állományok és képek tárolása semmiképpen sem ömlesztve, egy mappában a projekt könyvtárában lenne megvalósítva. Jelen alkalmazásban a munkánk megkönnyítése érdekében csináltuk így a feladatot. Egy éles deploy esetén külön telepítve lenne az alkalmazás, ekkor külön ki kellene ezeket az állományokat szervezni (például egy különálló, médiatartalmat kiszolgáló szerverre). Mivel ilyen eszköz jelenleg nem áll rendelkezésünkre, ezért ezt a megoldást választottuk.
* HTTPS kommunikáció esetében éles környezetben nem a self-signed certificate használata lenne a megfelelő megoldás, hanem egy megbízható CA (Certificate Authority) által hitelesítetté. Bizonyos host környezetek (például a Heroku) biztosítanak Certificate Management szolgáltatásokat. Amennyiben ebben a környezetben élesben futtatás mellett döntenénk, a [Heroku SSL](https://devcenter.heroku.com/articles/ssl) konfigurálása után megfelelően hitelesített certificate használatára is lehetőség lenne.


# Szerver

A szervert az ASP.NET keretrendszerben implementáltuk C# nyelven. A backend lokálisan kommunikál a külső DLL-ként behivatkozott C alapú parser-rel, ami el tudja végezni a CAFF formátumú file-ok átalakítását. Ez a komponens egy API-t ajánl a kliensek számára, melyen keresztül a felhasználókezelés és a file-okkal kapcsolatos műveletek (feltöltés, letöltés, kommentelés) zajlik.

## Felépítés
A szerver magasszintű architekturális felépítését az alábbi ábra szemlélteti.

![high level class diagram](https://user-images.githubusercontent.com/37120889/100540755-a2c3c700-323f-11eb-8886-c04e149e96ed.png)
2. ábra: A szerver magasszintű felépítése

### Controller
A `Controller` osztályok kiajánlják az API végpontokat, és azokat függvényhívásokban kezelik. A `Controller` osztályok API végpont típus szerint lettek csoportokba sorolva (Admin, User, Caff, Comment). A `DTO` osztályok JSON-ból történő parse-olását is ezek végzik el, illetve válasz esetén a JSON szerializálás is itt történik.

### DTO
A `DTO` a Data Transfer Object kifejezést rövidíti. Itt találhatóak azok az osztályok, amiket az API kommunikáció során használ a kliens és a szerver. Ezek tárolják a User adatokat (`UserDTO`), a Caff-ok metaadatait (`CaffDTO`), a raw Caff adatokat (`FormModel` struktúrába csomagolva), illetve a kommentek adatait (`CommentDTO`).

### Services
A `Services` szinten vannak az egyes üzleti logikai komponensek. A `Controllerek` a hozzájuk tartozó megfelelő `Service`-be hívnak tovább. Itt történnek az egyes `DTO` osztályok transzformációi az adatbázisban tárolt Entities kapcsolódó adatosztályaira, valamint az adatbázis írási- és olvasási műveletek.

### Entities
Az `Entities` rétegben vannak azon osztályok, melyek konkrétan az adatbázisban eltárolásra kerülnek. Ezek általában a `DTO`-hoz kapcsolódó osztályukhoz képest több mezővel rendelkeznek, amik olyan belső, a szerver működése szempontjából fontos adatok (például generált adatbázis azonosító Id-k, jelszavak), amik a kliensek számára rejtettek maradnak. Ezek az osztályok szemléltetik az adatbázis relációs sémáját.

## API
![DTOs](https://user-images.githubusercontent.com/37120889/100540702-27621580-323f-11eb-8b27-dc8596e6da3a.PNG)

3. ábra: Az API adatmodelljei

### Admin
Az adminisztrátorok felülete ezen az API ponton keresztül elérhető. Az alábbi műveletek végezhetők el innen:

#### Felhasználó törlése
* _/Admin/{id}_
* HTTP Delete. User Id alapján törlése.

#### Felhasználó id alapján keresése
* _/Admin/{id}_
* HTTP Get. User Id alapján keresése.

#### Összes felhasználó lekérése
* _/Admin/all_
* HTTP Get. Az összes felhasználó lekérése.

#### Felhasználó keresése név alapján
* _/Admin/search_
* HTTP Post. User név alapján történő keresésére.

#### Felhasználói engedélyek módosítása
* _/Admin_
* HTTP Put. Egy felhasználó engedélyének módosításai (például deaktiválása).

### User
A User-ek API-n át történő regisztrálása, módosítása, stb. általában `UserDTO` példányokon keresztül történik. Az alábbi műveletek lehetségesek:

#### Felhasználó regisztráció
* _/User/register_
* HTTP Post. Új felhasználó regisztrálása, amit bárki engedélyek nélkül megtehet.

#### User bejelentkezés
* _/User/login_
* HTTP Post. Egy regisztrált felhasználó bejelentkezése a rendszerbe. Egy token válasz érkezik, ami a felhasználói session-t szemlélteti, és amivel a szerver a későbbiekben azonosít.

#### User kijelentkezés
* _/User/logout_
* HTTP Post. A felhasználói session lezárása, token érvénytelenítése.

#### User saját adatok lekérése
* _/User_
* HTTP Get. Egy User saját adatainak lekérdezése.

#### User saját frissítése
* _/User_
* HTTP Put. Egy User saját adatainak frissítése.

#### User saját jelszó megváltoztatása
* _/User/editpassword_
* HTTP Put. Egy User saját jelszavának frissítése.

### Caff
Ez az endpoint felelős a Caff metaadatok és állományok kezeléséért. A `CaffDTO` adatosztály a Caff metaadatait tartalmazza (azonosító, név, előnézeti kép, feltöltő azonosítója, feltöltés ideje). A `FormModel` adatosztály magát a Caff állományt csomagolja. Az alábbi hívásokat teszi lehetővé az API:

#### Caff-ok lekérése
* _/Caff/all_
* HTTP Get. Az összes Caff metaadat lekérése.

#### Caff lekérése filenév alapján
* _/Caff​/search_
* HTTP Get. Egy Caff lekérése a file neve alapján.

#### Caff lekérése Id alapján
* _/Caff/{id}_
* HTTP Get. Egy Caff lekérése Id alapján.

#### Caff törlése az Id alapján
* _/Caff/{id}_
* HTTP Delete. Egy Caff törlése az Id-ja alapján. Ezt csak adminisztrátor teheti meg.

#### Caff letöltése az Id alapján
* _/Caff/{id}/download_
* HTTP Get. Egy Caff Id-hoz tartozó raw .CAFF kiterjesztés letöltése.

#### Caff feltöltése
* _/Caff_
* HTTP Post. Egy új Caff állomány feltöltése a szerverre.

### Comment
Egy Caff file-hoz több megjegyzés is fűzhető. Egy kommentet reprezentál egy `CommentDTO` osztály. Ezek az API-n keresztül külön érhetőek el. Tartozik hozzájuk azonosító, szöveg, timestamp, és a kommentelő azonosítója is. Az alábbi komment API pontok léteznek:

#### Kommentek lekérése egy Caff file-hoz
* _/Comment/all/{caffid}_
* HTTP Get. Az összes komment egy Caff Id-hoz.

#### Kommentelés
* _/Comment/{caffid}_
* HTTP Post. Caff file-hoz komment fűzése.

#### Komment törlése
* _/Comment/{id}_
* HTTP Delete. Egy komment Id alapján törlése. Csak adminisztrátor teheti ezt meg.


## Adatbázis
A szerveralkalmazás egy MSSQL relációs adatbázist használ a perzisztens adattároláshoz. Ennek elérése Linq műveletek segítségével történik, illetve az ASP Identity API-n keresztül.

![entities](https://user-images.githubusercontent.com/37120889/100540708-35179b00-323f-11eb-84b0-3aea897258d9.PNG)

4. ábra: Az adatbázis relációs adatmodellje

A szerver az AspNetCore.Identity modul felhasználásával tárolja a felhasználók adatait. Ezáltal olyan előre implementált AaaS (Authentication as a Service) megoldásokat használ, ami például a felhasználói jelszavakat automatikusan titkosított formában tárolja.

Fontos megjegyezni, hogy a szerveren lévő Caff file-ok nem az adatbázisban vannak tárolva. Azokat a szerver a saját filerendszerébe menti, és a kiszolgálás is onnan történik, mivel egy relációs adatbázis táblában a nagyméretű médiafile-ok rekord alapú tárolása nem hatékony.

## Együttműködés a natív komponenssel

A natív parsert a `CaffService` osztály használja C# környezetből. Ez a Caff parser C nyelven készült el, amit DLL formájában lehetőség van az ASP.NET alkalmazásban importálni, majd használni. A C kód metódushívásához a Cdecl (C declaration) hívási konvenciót alkalmaztuk. A hívni kívánt C metódushoz deklarálni kell egy C# ekvivalens függvényt, amit el kell látni a szükséges meta információkkal (`[DllImport("caff_parser.dll", EntryPoint = "parse", CallingConvention = CallingConvention.Cdecl)]`), valamint az `extern` kulcsszóval (ez jelzi a fordítónak, hogy a metódus implementációja a managed környezeten kívül esik). 

A parse függvény a Caff állomány elérési útját várja a bemenetén. Miután végzett, egy státuszkóddal tér vissza:
* 0: A feldolgozás sikeres volt, az előnézeti kép generálva lett.
* 2: A Caff állomány megnyitása sikertelen volt.
* egyéb: A parse-olás közben hiba lépett fel.

![cd-caff](https://user-images.githubusercontent.com/37120889/100540723-495b9800-323f-11eb-9212-861ea203228e.PNG)

5. ábra: A Caff Service, Interface és Controller metódusai

## Biztonsági megfontolások

### Cross-site request forgery
Ezen támadás alapja, hogy egy illetéktelen felhasználó kéréseket küld a webszerver felé egy olyan böngészőből, amiben a szerver alapvetően megbízik. A baj például úgy történhet meg, hogy egy rosszindulatú weboldal meglátogatásakor az a böngészőt ráveszi a kommunikációra a naív szerverrel. Ennek elkerülésére a rendszer JWT token alapú azonosítást használ, és a backend csak akkor szolgál ki bármilyen kérést, ha az adott kéréshez tartozó token azonosítása sikeres. Tehát nem elég kompromittálni a böngészőt, a token is kell, ezért ilyen módon a szerver nem befolyásolható.

### SQL injection
Az SQL injektálás veszélye általában akkor áll fenn, amikor a felhasználótól valamilyen olyan bemenetet vár a rendszer, ami egy SQL lekérdezésben ellenőrizetlen módon szerepelni fog. Például könnyedén lehet ártalmas kódot injektálni, ha bekérjük a user felhasználónevét/azonosítóját, de az helyette SQL-utasítást ad, ami megváltoztatja az eredeti lekérdezést (például `105; DROP TABLE Suppliers`). Mivel a szerver adateléréseihez nem írunk SQL utasításokat, hanem Linq-t (Language Integrated Query) használunk, ez a támadás nem lehetséges. Linq-ban ugyanis kódból függvényhívások és property-k segítségével gyárthatunk lekérdezéseket, amik viselkedése trükkös paraméternevekkel nem módosítható.

### Szerepalapú engedélyek
A tárolt adatok jellegéből adódóan szerepalapú engedélykezelés van a rendszerben. A meghatározott szerepkörrel rendelkező felhasználók különféle műveletek végrehajtására jogosultak. Alapesetben ezen rendszer biztosítja, hogy az API-t a klienseken kívülről ne lehessen használni, illetve, hogy az adminisztrátorok a felhasználói viselkedés függvényében hangolhassák az egyes engedélyeket.

ADMIN, és API felhasználó engedélyek vannak.

* Az API engedély lehetővé teszi egy engedélyezett fiók számára a letöltéseket, új file-ok feltöltését, kommentek hozzáadását.
* Az ADMINISTRATOR felhasználó bármikor módosíthatja a szervert és a felhasználók engedélyeit, valamint a feltöltött file-okat. Ha valaki viselkedése gyanús, az adminisztrátor visszavonhatja az engedélyeit, törölheti, vagy letilthatja azt. Az ADMINISZTRÁTOR új felhasználót is regisztrálhat tetszőleges engedélyekkel.
* A kliensalkalmazás alapértelmezett felhasználója csak API szerepkörrel rendelkezik. Ez lehetővé teszi az újonnan érkezők számára új fiókjuk regisztrálását. Új felhasználó regisztrálásakor csak API engedélyű usert tud létrehozni.

## Tesztelés és kódellenőrzés

A szerveralkalmazást az alábbi eszközökkel és módokon teszteltük:

### Swagger

A fejlesztés korai fázisában a Swagger UI-t használtuk leginkább az API kérések indításához. Ezzel könnyedén tesztelhetőek a különböző API hívások és a rájuk adott válaszok, illetve ez egy jól átlátható interface leírást is biztosít. A Swagger segítségével a legtöbb kérést ki tudtunk próbálni.

![swagger-test](https://user-images.githubusercontent.com/37120889/100528095-2bf3e300-31d9-11eb-8b51-cfcef85cb6d0.PNG)

6. ábra: Swagger UI tesztelési folyamat

### Postman

A Swagger mellett a Postman-t használtuk még az API tesztelésére. Ezzel már alaposabb finomhangolás is lehetővé vált, így a be- és kijelentkezés funkciók is kipróbálhatók voltak vele. Ezt az eszközt leginkább a fejlesztés utolsó szakaszában használtuk.

![postman-test](https://user-images.githubusercontent.com/37120889/100528233-b0933100-31da-11eb-8db3-84470216b3a1.PNG)

7. ábra: Postman tesztelési folyamat

### SonarQube

A SonarQube statikus analízis eszköz segítségével kerestünk a szerveralkalmazásban code smelleket és lehetséges hibákat. Az analízis bug-ot nem talált, de 152 code smell-t igen.

![sonar-analysis](https://user-images.githubusercontent.com/37120889/100548758-d407bb80-326e-11eb-9ef8-c63b5c10045b.PNG)

8. ábra: kódanalízis összesítő eredménye

Az elemzésből az alábbiak rajzolódtak ki:
* Az összesen 1304 sor kódban 53 duplikált kódsort lett detektálva, ami 2 blokkra vezethető vissza a Controllers/CaffController file-ban. Ezek azon blokkok, melyek a Caff file-ok hibakezelését és az ezzel kapcsolatos loggolást végzik. Ezen blokkok a `GetAllCaff()` és `GetCaffSearch()` metódusokban vannak.
* A 152 code smell eloszlása:
  * 98 fontosabbnak vélt optimalizálási lehetőség. Ezek között leginkább olyan észrevételek szerepeltek, mint a nem használt `using`-ok eliminálása, valamint az egyes osztályszintű változók priváttá és `readonly`-vé konvertálása. Tipikus üzenet volt még, hogy sok helyen túl általános kivételek vannak elkapva, amit az analízis szerint jobban specializálhattunk volna.
![smell1](https://user-images.githubusercontent.com/37120889/100549188-b5ef8a80-3271-11eb-9c26-b181e6efb12f.PNG)
  * 53 kisebb javítási lehetőséget is feltárt az analízis. A legtöbb elem itt is a nem használt `using`-ok eliminálása volt. Bizonyos névkonvencionális javaslatok is előjöttek (például a CAFFDTO elnevezés helyett a Caffdto, ami a PascalCase elnevezési konvenciót hiányolta - ebben csupa nagybetűk nem ajánlottak).
  * A legutolsó, információs kategóriába 1 elem került. Ez arra tett javaslatot, hogy az unmanaged függvény hívásakor a metaadatok megadásánál string marshalling alkalmazása megfontolandó lehet. A jelenlegi megoldásban alacsony biztonsági kockázatot lát a SonarQube, hogy "raw" stringként adjuk meg az assembly nevét és belépési pontját.
![string-marshall](https://user-images.githubusercontent.com/37120889/100549640-5fd01680-3274-11eb-82b8-a28f9b258eb7.PNG)

Biztonsági szempontból vizsgálva az alkalmazást, a SonarQube nem talált az [OWASP Top10](https://owasp.org/www-project-top-ten/) kategóriába tartozó sérülékenységet. A [SANS TOP 25 szoftverhiba](https://www.sans.org/top25-software-errors/) kategóriába eső sérülékenységre utaló jel sem lett feltárva. Egyetlen alacsony prioritású biztonsági jellegű figyelmeztetést kaptunk: ebben az analízis arra hívja fel a figyelmet, hogy a `UserServices` osztályban a `ClaimsIdentity()` példányosításakor a hozzáférés kontrollálása kényes pontja az alkalmazásnak, és a példányosításkor annyira szűkítsük a szükséges engedélyek körét, amennyire csak lehet. Máskülönben a [CVE-2018-12999](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-12999), [CVE-2018-10285](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-10285), [CVE-2017-7455](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-7455) sérülékenységek veszélye állhat fenn. Mivel a kérdéses metódusban (`Login`) a bejelentkező User számára biztosított engedélyek nem kívülről, hanem a szerver adatbázisából jönnek (User-hez rendelt engedélyek), így itt nem találtunk valódi veszélyforrást.
![security-hotspot](https://user-images.githubusercontent.com/37120889/100550099-e0444680-3277-11eb-9372-fd702c97a40d.PNG)
9. ábra: biztonsági gócpont figyelmeztetés

A teljes kódanalízis statisztikái az alábbi ábrán láthatók:

![stats](https://user-images.githubusercontent.com/37120889/100550171-5cd72500-3278-11eb-8eb6-65bdd369797a.PNG)
10. ábra: analízis statisztikák


# Kliens
A kliensalkalmazás elkészítéséhez JavaScript alapú, böngészőben futó vékonykliens készült. Az front-end alapvető felépítése egy többrétegű architektúrát követ. Az API kommunikáció a szervernél már ismertetett JSON objektumokkal történik, az egyes kliensek azonosítása token alapú.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Client.png)

11. ábra: a kliensalkalmazás felépítése

## API kommunikáció

A webalkalmazás funkciók regisztráció és bejelentkezés után érhetőek el. A regisztráció során a rendszer ellenőrzi, hogy a felhasználónév elérhető-e, valamint hogy a jelszó megfelel-e a minimum követelményeknek. 

A sikeres bejelentkezést a szerver egy JWT token válasszal jelzi a front-end felé. Ezt a kliens eltárolja, és a későbbi kérések során ezzel azonosítja magát.

## Biztonsági megfontolások

Néhány funkció (például CAFF file-ok módosítása, felhasználó törlése) csak adminisztrátorok számára látható.

A JWT token alapú azonosítás előnye, hogy a szerver így anélkül tudja authentikálni a felhasználót, hogy kérésenként a jelszó/felhasználónév a hálózaton átküldésre kerülne, illetve hogy hívásonként az adatbázisban tárolt sensitive adatok kiolvasására szükség lenne. Ezzel csökken a felhasználónév/jelszó kompromittálódásának lehetősége.

## Tesztelés

A kliens teszteléséhez az OWASP ZAP szoftverét használtuk, mely egy kényelmes felületet és automatikus tesztelést biztosít a rendszer publikus címén keresztül. A program 157208 kérést indított futása során.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap2.PNG)

12. ábra: OWASP ZAP tesztelés

Ezek közben 5 figyelmeztetést adott, melyek közül egyik sem jelent jelentős veszélyt és a rendszer telepítésekor helyes beállításokkal elkerülhetőek a ZAP által jelzett támadások.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/zap1.PNG)

13. ábra: OWASP ZAP tesztelés eredménye


# Parser

A natív parser C nyelven lett megvalósítva. Ez a komponens egy külsőleg behivatkozható DLL-be csomagolva érhető el managed környezetből (C# kód).

## CAFF kezelés
A parser a bemenetén egy inputot vár, mely a parsolni kívánt fájl elérési útjára kell, hogy mutasson. Ennek hiányában hibaüzenetet dob és a program futása leáll. Hibát jelez továbbá a parser abban az esetben, ha a fájl nem nyitható meg, mert nem létezik, írásvédett, vagy valamilyen egyéb probléma adódik a megnyitással és ebben az esetben is szintén leáll. A harmadik típusú hibaüzenet az mikor a parser feldolgozás közben a CAFF vagy CIFF dokumentációban található adatoktól eltérőt észlel és ennek fejében parsolási hibát jelez a kimenetén.

## Tesztelés
Teszteléshez az ajánlott american fuzzy lop és valgrind eszközt is használtuk.
## American fuzzy lop
A tesztelés virtuális gépen történt ezért néhány ponton a nagyméretű caff fájlok miatt lassan futott az afl, ennek kompenzálásaképpen hosszabb futtatást engedélyeztünk a programnak. Bemenetként teszteltük továbbá az afl által alapból biztosított test-cases mappával is a programot.

AFL 35 perc futás után bemenetén a három teszt caff file-lal:

![AFL 35 perc futás után bemenetén a három teszt caff file-lal](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/afl.PNG)

14. ábra: AFL 35 perc futás után bemenetén a három teszt caff file-lal
 
### Valgrind
Valgrind-ot az AFL által fordított állományon futtattuk. Eredményként feltárva, hogyha egy formailag helyes caff file érkezik a bemeneten, akkor gond nélküli a program futása, viszont ha formailag hibás caff file érkezik, akkor memória szivárgás történik. Ebből egy arra következtettünk, hogy ha parsolási hibát észlelünk, akkor valószínűleg a egy file stream nem kerül lezárásra.

1.caff fájl futtatási eredménye:

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/valgrind1.PNG)

15. ábra: 1. caff fájl futtatási eredménye

2.caff fájl futtatási eredménye:

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/valgrind2.PNG)

16. ábra: 2. caff fájl futtatási eredménye

3.caff file futtatási eredménye:

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/valgrind3.PNG)

17. ábra: 3. caff file futtatási eredménye