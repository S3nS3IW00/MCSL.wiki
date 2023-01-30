## Leírás
Az időzített feladatok megkönnyítik a szerver irányítását, hisz előre beállíthatod, hogy mikor és mit szeretnél tenni a szervereddel. Beállíthatsz egyszeri, illetve napi feladatokat. Napi feladatok esetén dátumnak elég megadnod az órát, percet és másodpercet, hisz ezek alapján fog minden nap teljesülni a feladat.

## Működés
Ahhoz, hogy a feladatok teljesülni tudjanak, az alkalmazásnak a feladat időpontjában futnia kell. Egyes parancsokhoz a szerver futása is szükséges lehet.

## Parancsok
A parancsok szerverfüggőek, hisz ott kerülnek kezelésre, viszont vannak egyedi parancsok, melyek csak az alkalmazásban működnek, a szerveren nem. Lehetőség van egyidőben több parancsot futtatni, ehhez csak el kell választanod a parancsokat egy-egy ';'-al. (Például: parancs1;parancs2)

### Egyedi parancsok
* start: Indítás (csak helyi szerver esetén)
* connect: Csatlakozás (csak távoli szerver esetén)
* stop: Leállítás/lecsatlakozás (ez alapból megtalálható a szerverek parancslistája között is)
* restart: Újraindítás/újracsatlakozás