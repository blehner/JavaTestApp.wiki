
## Elsődleges teendők

* Létre kell hozni egy USER osztályt, amely tartalmazza az alapvető adatokat
* A USER osztály jelszót is tárol, amit HASH kódolással kell majd tárolni
* Kell egy ENUM, amely a felhasználók típusait tartalmazza

* Kell egy LogIn osztály, amely a bejelentkezett felhasználót adatait tárolja a SINGLETON tervezési minta szerint
* Ez az osztály tárolja a regisztrált felhasználókat, egyenlőre hardcoded megoldással, később a regisztrált felhasználókat az adatbázisból olvassa be

* Létrehozunk egy PERSON osztályt, amely tartalmazza tárolandó személyek adatait
* A PERSON osztály DECORATOR tervezési mintával lesz paraméterezhető
