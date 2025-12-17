# GT4500 fireTorpedo Tesztesetek

## SINGLE mód

| # | Tesztelt követelmény | Előfeltételek (kiindulási állapot) | A teszt lépései | Elvárt kimenet/eredmény |
|---|----------------------|------------------------------------|-----------------|-------------------------|
| 1 | Első lövés az elsődleges tárból történik | Mindkét tár töltve | `GT4500,5,0,5,0` → `TORPEDO,SINGLE` | SUCCESS |
| 2 | Váltakozás a tárak között | Mindkét tár töltve | `TORPEDO,SINGLE` kétszer | Mindkettő SUCCESS |
| 3 | Üres elsődleges esetén a másodlagos tár használata | Elsődleges üres, másodlagos töltve | `GT4500,0,0,5,0` → `TORPEDO,SINGLE` | SUCCESS |
| 4 | Üres másodlagos esetén az elsődleges tár használata | Elsődleges töltve, másodlagos üres | `GT4500,5,0,0,0` → `TORPEDO,SINGLE` kétszer | Mindkettő SUCCESS |
| 5 | Hiba esetén NEM próbálja a másik tárat | Elsődleges hibás (rate=1), másodlagos működik | `GT4500,5,1,5,0` → `TORPEDO,SINGLE` | FAIL |
| 6 | Mindkét tár üres | Nincs torpedó egyik tárban sem | `GT4500,0,0,0,0` → `TORPEDO,SINGLE` | FAIL |

## ALL mód

| # | Tesztelt követelmény | Előfeltételek (kiindulási állapot) | A teszt lépései | Elvárt kimenet/eredmény |
|---|----------------------|------------------------------------|-----------------|-------------------------|
| 7 | Mindkét tárból tüzel | Mindkét tár töltve | `GT4500,5,0,5,0` → `TORPEDO,ALL` | SUCCESS |
| 8 | Legalább egy sikeres elég a sikerhez | Elsődleges hibás, másodlagos működik | `GT4500,5,1,5,0` → `TORPEDO,ALL` | SUCCESS |
| 9 | Mindkét tár hibás | Mindkét tár meghibásodik | `GT4500,5,1,5,1` → `TORPEDO,ALL` | FAIL |
| 10 | Mindkét tár üres | Nincs torpedó egyik tárban sem | `GT4500,0,0,0,0` → `TORPEDO,ALL` | FAIL |
