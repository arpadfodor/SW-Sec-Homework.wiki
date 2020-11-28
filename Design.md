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