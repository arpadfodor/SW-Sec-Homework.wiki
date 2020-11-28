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