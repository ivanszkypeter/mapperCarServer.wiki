#Gráf építés
Ahogy a kocsit irányítjuk egyik celláról a másikra újabb és újabb gráf cellákat hozunk létre és láncolunk egymáshoz.
Kérdés: a nem egymásután bejárt gráf pontok szomszédosságát hogy kezeljük?
A kocsit elindítjuk, ahol van az a 0. pont. 4 irányba körülnéz, felveszünk 4 új pontot. A kocsitól kapott foglaltsági adatok alapján beállítjuk a típusát. Az új pontokat a meglévőhöz láncoljuk a szomszédosságok feltüntetésével.
Ahogy építjük a gráfot, törekszünk az újonnan létrehozott pontok valamennyi szomszédainak felvételére. Ismerve az aktuális pont szomszédait visszalépegetünk, a pontok szomszédaihoz tároljuk, hogy az adott szomszéd milyen irányba szomszéd.
Eredmény: a felvett pontokra az éleket felvesszük, ahol azt a szomszédosság indokolja.