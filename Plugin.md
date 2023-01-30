## Leírás
A Minecraft Server Launcher plugin egy Bukkit/Spigot plugin, melyre szükséged lesz a szerverre való [csatakozáshoz távolról](https://github.com/S3nS3IW00/mcserverlauncher/wiki/T%C3%A1voli-szerverre-csatlakoz%C3%A1s). A plugin nem igényel semmi külső forrást.

## Működése
A plugin egy porton keresztül kommunikál az alkalmazással így a plugin működéséhez a port megnyitása szükséges. Egyes szolgáltatóknál csak az éppen használatban lévő portok vannak nyitva, így ott nem használható a plugin és ezzel a távoli szerveri kapcsolat sem.

## Parancsok
* /mcsl - Kilistázza az összes elérhető argumentumot
* /mcsl adduser <Felhasználónév> <Jelszó> - Felhasználó hozzáadása <Felhasználónév> névvel és <Jelszó> jelszóval
* /mcsl removeuser <Felhasználónév> - <Felhasználónév> nevű felhasználó eltávolítása
* /mcsl addpermission <Csoport> <Jog> - <Jog> hozzáadása a <Csoport> csoporthoz
* /mcsl removepermission <Csoport> <Jog> - <Jog> jog eltávolítása a <Csoport> jogai közül
* /mcsl addgroup <Csoport> - Csoport hozzáadása <Csoport> névvel
* /mcsl removegroup <Csoport> - <Csoport> nevű csoport eltávolítása
* /mcsl changeuserpassword <Felhasználónév> <Jelszó> - <Felhasználónév> nevű felhasználó jelszavának megváltoztatása <Jelszó> jelszóra
* /mcsl changeusergroup <Felhasználónév> <Csoport> - <Felhasználónév> nevű felhasználó áthelyezése <Csoport> csoportba
* /mcsl info - Információk kilistázása(Port, Csatlakozott kliensek/Felhasználók)
* /mcsl togglechatmode <Csoport> - Chat mód ki/be kapcsolása <Csoport> csoportnál
* /mcsl grouplist - A csoportok listájának megtekintése
* /mcsl userlist - A felhasználók listájának megtekintése
* /mcsl onlineuserlist - Az elérhető felhasználók listájának megtekintése (Csatlakozott kliensek)
* /mcsl permissionlist - A csoport jogainak a listájának megtekintése
* /mcsl kick <Felhasználónév> - <Felhasználó> kirúgása a szerverről

## Parancs jogok
* mcserverlauncher.* - Minden argumentumhoz ad jogot
* mcserverlauncher.<argumentum> - Az <argumentum> argumentumhoz ad jogot

## Megjegyzések
A pluginban úgyszintén, mint az alkalmazásban két nyelv érhető el. Az értékek: 'ENG', 'HUN'.