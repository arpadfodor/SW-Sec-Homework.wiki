A natív parser C nyelven lett megvalósítva. Ez a komponens egy külsőleg behivatkozható DLL-be csomagolva érhető el managed környezetből (C# kód).

# CAFF kezelés
A parser a bemenetén egy inputot vár, mely a parsolni kívánt fájl elérési útjára kell, hogy mutasson. Ennek hiányában hibaüzenetet dob és a program futása leáll. Hibát jelez továbbá a parser abban az esetben, ha a fájl nem nyitható meg, mert nem létezik, írásvédett, vagy valamilyen egyéb probléma adódik a megnyitással és ebben az esetben is szintén leáll. A harmadik típusú hibaüzenet az mikor a parser feldolgozás közben a CAFF vagy CIFF dokumentációban található adatoktól eltérőt észlel és ennek fejében parsolási hibát jelez a kimenetén.

# Tesztelés
Teszteléshez az ajánlott american fuzzy lop és valgrind eszközt is használtuk.
## American fuzzy lop
A tesztelés virtuális gépen történt ezért néhány ponton a nagyméretű caff fájlok miatt lassan futott az afl, ennek kompenzálásaképpen hosszabb futtatást engedélyeztünk a programnak. Bemenetként teszteltük továbbá az afl által alapból biztosított test-cases mappával is a programot.
 
## Valgrind