## Cikkek gyűjtése

### RSS

A rendszer [RSS feed](https://en.wikipedia.org/wiki/RSS)-ekből olvassa be cikkek url-jét. Egy-két esetben nem volt elérhető RSS feed, ezeknél az adott portálok API-ját használjuk. Mivel a cikkek létrehozásának dátumát is így tudjuk leghatékonyabban megszerezni, azt is az RSS-ből nyerjük ki.

### Manuális hozzáadás

Előfordulhat, hogy az RSS-ből valamiért kimarad egy cikk vagy egy kevésbé aktív portálhoz nem rendeltünk RSS-t. Ilyen esetekben egy cikk manuálisan is hozzáadható url megadásával. Feldolgozáskor ezek a cikkek prioritást élveznek.

## Cikkek letöltése

### html letöltése

A rendszerbe bekerült cikkek sorban letöltésre kerülnek.

Mivel a rendszer külföldi IP-jű szerverről fut - amit pár hírportál nem szeret - proxy-t is alkalmazunk a letöltéshez. Ez a proxy egy magyar szerveren keresztül húzza le a cikkeket. A proxy helyi socks5 protocolon, ssh-val történik.

### Paywall-os cikkek

Bizonyos cikkek paywall mögött vannak, vagy csak bejelentkezéssel érhetők el. Ezekben az esetekben egy virtuális böngésző a rendszer indulásakor bejelentkezik a megadott adatokkal és elmenti a sütiket. A letöltésekkor pedig ezeket a sütiket használjuk.