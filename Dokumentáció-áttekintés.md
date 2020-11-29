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
