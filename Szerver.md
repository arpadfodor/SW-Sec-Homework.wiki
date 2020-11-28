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