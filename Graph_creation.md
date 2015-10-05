#Gráf építés
Ahogy a kocsit irányítjuk egyik celláról a másikra újabb és újabb gráf cellákat hozunk létre és láncolunk egymáshoz.
Kérdés: a nem egymásután bejárt gráf pontok szomszédosságát hogy kezeljük?
A kocsit elindítjuk, ahol van az a 0. pont. 4 irányba körülnéz, felveszünk 4 új pontot. A kocsitól kapott foglaltsági adatok alapján beállítjuk a típusát. Az új pontokat a meglévőhöz láncoljuk a szomszédosságok feltüntetésével.
Ahogy építjük a gráfot, törekszünk az újonnan létrehozott pontok valamennyi szomszédainak felvételére. Ismerve az aktuális pont szomszédait visszalépegetünk. Pl: a most bejárt ponttól jobbra lévő cellára megnézzük, hogy szabad-e. Ehhez új pontot hozunk neki létre. A kérdéses cellával van olyan szomszédos cella, melyet már korábban bejártunk. Az új cellát (pontot) a régiekhez kell láncolni. Ehhez a gráfban járva minden lehetséges szomszédot meg kell keresni a kérdéses cellához, ha van, egymáshoz kell őket láncolni.
Eredmény: a felvett pontokra az éleket felvesszük, ahol azt a szomszédosság indokolja.

## Használt Gráf algoritmusok / adatstruktúra
* megírunk mindent mi - gráf adatstruktúra már nagyjából kész, legrövidebb út keresést macerás lenne megírni magunknak
* használunk kész könyvtárat, pl. [ezt](http://jgrapht.org/javadoc/)