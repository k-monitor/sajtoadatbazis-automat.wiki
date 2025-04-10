**Ez egyelőre tervezés, még nincsenek implementálva a leírt dolgok.**

A csoportosításhoz a klasszifikációhoz használt bert modell által generált embeddingeket használjuk. Ezeket vector store-ba mentjük, a cikkek id-jával együtt. Amikor új cikk bekerül, a klasszifikáció futtatásakor az embeddinghez megkeressük x érzékenységgel a hozzá hasonló vektorokat (cikkeket). Ha van találat hozzáadunk az `autokmdb_news_groups` táblába új sort az eredeti cikkhez és az új cikkhez is.

Cikkeket csak akkor helyezünk vector store-ba, ha klasszifikáció szerint adatbázisba illik.

Vector store-nak a [ChromaDB](https://trychroma.com/) [perzisztens kliense](https://docs.trychroma.com/docs/run-chroma/persistent-client) egy jó megoldásnak tűnik.

`autokmdb_news_groups` tábla oszlopai: `group_id`, `autokmdb_news_id`, `is_main`

Az `autokmdb_news` táblába bekerül a `group_id`, ami a autokmdb_news_groups `id` értékével van összekötve.

Alapból az időben első cikk kapja meg az `is_main`-re az igaz értéket, de ez utólag módosítható a felületről.

A felületről kiszedhető cikk a csoportokból.

A chromadb alapból nem tud hasonlósági threshold alapján találatok adni, csak a top n találatot. Ezt ki tudjuk küszöbölni azzal, ha mindig megkérjük top n találatra és azokat leszűkítjük azokra, amiknél a hasonlósági score kisebb, mint a threshold.

Csoportosításnál nem csak hasonlóságot akarunk nézni, hanem azt is, hogy azonos napon került ki a cikk.

## Szűrés, megjelenítés

Azt szeretnénk, ha a csoport mindig megjelenne, amikor a csoport egyik cikkére alkalmazható a szűrő.

## Státuszok

A cikk mindaddig jelenjen meg, amíg az egyik cikk benne nincs "pool-ba" helyezve vagyis elismerve, hogy tényleg a fő cikk egy átvétele.

Cikkeket ki is lehet emelni csoportból, ha az nem a fő cikk egy átvétele.