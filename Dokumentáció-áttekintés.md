Az alábbi oldalak a 3. fázis beadandó dokumentációit tartalmazzák.

# Implementációs megfontolások
Egy éles környezetben a szerveren a Caff állományok és képek tárolása semmiképpen sem ömlesztve, egy mappában a projekt könyvtárában lenne megvalósítva. Jelen alkalmazásban a munkánk megkönnyítése érdekében csináltuk így a feladatot. Egy éles deploy esetén külön telepítve lenne az alkalmazás, ekkor külön ki kellene ezeket az állományokat szervezni (például egy különálló, médiatartalmat kiszolgáló szerverre). Mivel ilyen eszköz jelenleg nem áll rendelkezésünkre, ezért ezt a megoldást választottuk.