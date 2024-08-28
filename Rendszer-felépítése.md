Ez a rendszernek egy magasabb szintű, technikai részleteket csak alacsonyabb mértékben bemutató leírása.

![cikk fázisainak folyamatábrája](https://raw.githubusercontent.com/k-monitor/sajtoadatbazis-automat/main/assets/article_states.drawio.png)

## Cikkek gyűjtése

### RSS

A rendszer [RSS feed](https://en.wikipedia.org/wiki/RSS)-ekből olvassa be cikkek url-jét. Egy-két esetben nem volt elérhető RSS feed, ezeknél az adott portálok API-ját használjuk. Mivel a cikkek létrehozásának dátumát is így tudjuk leghatékonyabban megszerezni, azt is az RSS-ből nyerjük ki.

Amint egy url-t beolvasott a rendszer - és az még nem szerepel benne - azonnal bekerül az adatbázisba.

### Manuális hozzáadás

Előfordulhat, hogy az RSS-ből valamiért kimarad egy cikk vagy egy kevésbé aktív portálhoz nem rendeltünk RSS-t. Ilyen esetekben egy cikk manuálisan is hozzáadható url megadásával. Feldolgozáskor ezek a cikkek prioritást élveznek.

## Cikkek letöltése

### html letöltése

A rendszerbe bekerült cikkek sorban letöltésre kerülnek.

Mivel a rendszer külföldi IP-jű szerverről fut - amit pár hírportál nem szeret - proxy-t is alkalmazunk a letöltéshez. Ez a proxy egy magyar szerveren keresztül húzza le a cikkeket. A proxy helyi socks5 protocolon, ssh-val történik.

### Paywall-os cikkek

Bizonyos cikkek paywall mögött vannak, vagy csak bejelentkezéssel érhetők el. Ezekben az esetekben egy virtuális böngésző a rendszer indulásakor bejelentkezik a megadott adatokkal és elmenti a sütiket. A letöltésekkor pedig ezeket a sütiket használjuk.

### Cikkek értelmezése

A cikkeknek elsősorban a címére, leírására (lead), teljes szövegére van szükség.

A letöltött html kódot alap esetben a newspaper4k könyvtárral parsoljuk. Ám ez nem tökéletes, ezért van külön parsoló kód írva pár hírportálhoz.

A cikk szerzőit is eltárolja a rendszer, bár ehhez még több custom parsolásra lesz szükség, mert a newspaper4k ebben nagyon gyenge pontosságot hoz. Elsősorban a nehézség abból fakad, hogy a hírportálok nem adják meg metaadatban, vagy ami mégrosszabb, értelmetlen adatot adnak meg.

Ha a cikk manuálisan lett hozzáadva, akkor ezen a ponton még nincs meg a publikálás dátuma, ezt ilyenkor szintén a newspaper4k-val tudjuk kinyerni.

Időnként a feldolgozás hibára fut. Ezt az adatbázisban el kell menteni és egy idő után újra próbálkozik a rendszer, ezt pár alkalommal teszi, míg végül feladja.

## Cikkek klasszifikációja

### Adatbázisba illőség

A rendszer elsődleges feladata, hogy az adatbázisba illő cikkeket gyűjtse.

Ezt egy bináris (két osztályos) klasszifikációra tanított BERT modell végzi. Ez egy 0 és 1 közötti számmal jelzi, hogy mennyire érzi adatbázisba illőnek a cikket. A rendszerhez meg lett állapítva egy küszöbérték, ami felett a döntés az, hogy adatbázisba illik és alatta az, hogy nem illik bele.

Az osztályozáshoz csak a cikk címét és rövid leírását (lead) veszi figyelembe a modell.

Manuálisan hozzáadott cikkeknél feltételezhető, hogy a felhasználó azért adja hozzá a cikket, mert az az adatbázisba illik. Ebben az esetben az automatikus osztályozás eredményét nem vesszük figyelembe.

### Cikk kategóriája

Az adatbázis a cikkek kategóriájánál megkülönböztet magyar, EU-s és világ híreket, ezt a besorolást is a korábban említett BERT modell végzi.

## Entitások

### Entitáskinyerő

Az entitások kinyerését egy finomhangolt BERT modell végzi. Ez megadja az entitás pozícióját, típusát és a típus valószínűségét. A típus lehet: -személy, +személy, -intézmény, +intézmény, -hely, +hely (ahol a `+` jelenti a korrupcióhoz kötődő és negatív a cikkben egyéb okból előforduló entitást).

Voltak esetek, amikor rövid szórészeket vagy toldalékokat külön entitásként érzékelt a modell. Másik gyakori hiba pedig az volt, hogy szétválasztott egybeírt szavakat. Mindkét típusú hibát utófeldolgozással sikerült javítani. 

### Entitások linkelése

TODO

## Kulcsszavak

A kulcsszavak meghatározására jelenleg nincsen gépi tanulás alapú modellünk. Helyette egyszerű szó-szerinti egyezés alpaján ismeri fel a rendszer. Ehhez egy szinonímaszótárat is alkalmazunk.

## Emberi felülbírálás

A talált - potenciálisan adatbázisba illő - cikkeket egy webes felületen jelenítjük meg. Ennek elsősorban az a feladata, hogy a cikkeket az AI után le lehessen ellenőrizni, és szükség esetén javítani is lehessen. A jelenlegi változatban még aktív emberi felügyelet kell és nem is minden opcióból jelöli ki automatikusan a modell szerint helyes verziót.

### Cikk fázisai

