## Leírás
A csoport-és jogrendszer a szerver védelmének megtartása mellett lehetőséget ad arra, hogy különböző felhasználóknak különböző jogokat biztosíts. Végtelen sok csoportot és felhasználót hozhatsz létre.

## Működése
Minden felhasználónak tartoznia kell valamelyik csoportba. A jogokat csoportonként lehet beállítani. Minden felhasználóhoz külön jelszó tartozik, mely titkosított állapotban kerül tárolásra. Ezekkel a felhasználókkal lehet csatlakozni távolról a szerverre.

## Jogok
* server.* - Engedélyt ad mindenre.
* server.sendcommand - Engedélyezi a csoport számára a parancs küldést.
* server.command.&#60;parancs> - Engedélyezi a csoport számára a &#60;parancs> parancs használatát.
* server.command.* - Engedélyezi a csoportnak az összes parancs használatát(= Operátor)