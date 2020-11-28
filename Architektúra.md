A rendszert kliens-szerver architektúra alapján tervezzük megvalósítani. A kliensek böngésző alapú webalkalmazások, a szerver pedig egy REST API-t biztosít ezek számára. A feltöltött CAFF állományok a szerveren tárolódnak, a kliensek ide tudnak feltölteni új dolgokat, vagy megnézni az eddigieket. A kommunikáció HTTPS protokollon keresztül történik, a felhasználók azonosítása pedig HTTP Basic autentikációval történik. Az alábbi ábrán látható a kliens-szerver architektúra egyszerűsített ábrája. A kliens egy vékonykliens alkalmazás, míg a szerver háromrétegű architektúra alapján épül fel.

![](https://github.com/arpadfodor/SW-Sec-Homework/blob/main/Images/Design-Architektura.png)

## A támadási felület csökkentése

A tárolt adatok jellegéből adódóan, illetve a támadási felület csökkentésének érdekében szigorú szerepalapú engedélykezelés van a rendszerben. A meghatározott szerepkörökkel rendelkező felhasználók különféle műveletek végrehajtására jogosultak. Alapesetben ezen rendszer biztosítja, hogy az API-t a klienseken kívülről ne lehessen használni, illetve, hogy az adminisztrátorok a felhasználói viselkedés függvényében hangolhassák az egyes engedélyeket.

ADMINISTRATOR, API_REGISTER, SELF_MODIFY, API_GET és API_SEND engedélyek vannak.

* Az API_GET lehetővé teszi egy engedélyezett fiók számára a letöltéseket.
* Az API_SEND lehetővé teszi új file-ok feltöltését, kommentek hozzáadását.
* A SELF_MODIFY engedélyre azért van szükség, hogy a letiltott felhasználók ne tudjanak ugyanazon email címmel fiókot törölni, majd újra regisztrálni a rendszerbe. Ha valakitől megvonjuk ezt a jogot, az a felhasználó nem tudja törölni magát.
* Az ADMINISTRATOR felhasználó bármikor módosíthatja a szervert és a felhasználók engedélyeit, valamint a feltöltött file-okat. Ha valaki viselkedése gyanús, az adminisztrátor visszavonhatja az engedélyeit, törölheti, vagy letilthatja azt. Az ADMINISZTRÁTOR új felhasználót is regisztrálhat tetszőleges engedélyekkel.
* A kliensalkalmazás alapértelmezett felhasználója csak API_REGISTER szerepkörrel rendelkezik. Ez lehetővé teszi az újonnan érkezők számára új fiókjuk regisztrálását. Ha valaki bejelentkezés nélkül megpróbálja használni a rendszert, valójában ezt a felhasználót használja. Ez az API_REGISTER szerepkör megakadályozza, hogy a webalkalmazáson kívülről bárki regisztráljon (illetéktelenek használják az API-t). Az alapértelmezett felhasználó új felhasználót hozhat létre csak SELF_MODIFY, API_GET és API_SEND engedélyekkel.