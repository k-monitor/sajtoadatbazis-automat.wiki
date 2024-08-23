## Az adatbázis elérése

SSH tunnel az adatbázishoz:
```bash
ssh -N -L 9999:127.0.0.1:3306 -p 2267 autokmdb@ahalo.hu
```

csatlakozás a mysql adatbázisra:
```bash
mysql -h 127.0.0.1 -P 9999 -u autokmdb -p autokmdb
```

## Adatbázis táblák

> [!NOTE]  
> A dokumentáció ezen részében LLM segítségét vettem igénybe. Minden generált szöveg át lett nézve és a kezdeti tévedések javítva lettek.

### kmdb

> [!WARNING]  
> Ez még nem teljes.

#### news_categories tábla

A `news_categories` tábla a hírkategóriákról tartalmaz adatokat.

##### Oszlopok

1. **cid** (Category ID)
   - Típus: INT
   - Leírás: A kategória egyedi azonosítója.

2. **cid_path**
   - Típus: VARCHAR
   - Leírás: A kategória hierarchikus útvonalát tartalmazza.

3. **pubid**
   - Típus: INT
   - Leírás: Ismeretlen funkció. Mindenhol 1 az értéke.

4. **parentid**
   - Típus: INT
   - Leírás: A szülő kategória azonosítója. A '0' érték valószínűleg azt jelzi, hogy ez egy főkategória.

5. **status**
   - Típus: CHAR(1)
   - Leírás: A kategória aktív állapotát jelzi. 'Y' aktív kategóriát jelent.

6. **rights**
   - Típus: INT
   - Leírás: Ismeretlen funkció. Mindenhol 0 az értéke.

7. **orderby**
   - Típus: INT
   - Leírás: Ismeretlen funkció. Mindenhol 1 az értéke.

8. **cre_time** (Creation Time)
   - Típus: INT (UNIX timestamp)
   - Leírás: A kategória létrehozásának időpontja UNIX időbélyegként tárolva.

9. **mod_time** (Modification Time)
   - Típus: INT (UNIX timestamp)
   - Leírás: A kategória utolsó módosításának időpontja UNIX időbélyegként tárolva.

10. **cre_id** (Creator ID)
    - Típus: INT
    - Leírás: A kategóriát létrehozó felhasználó azonosítója.

11. **mod_id** (Modifier ID)
    - Típus: INT
    - Leírás: A kategóriát utoljára módosító felhasználó azonosítója.

12. **style**
    - Típus: INT
    - Leírás: Ismeretlen funkció. Mindenhol 1 az értéke.

13. **image**
    - Típus: VARCHAR, NULL értéket is felvehet
    - Leírás: Ismeretlen funkció. Mindenhol NULL az értéke.

#### news_categories_lang tábla

A `news_categories_lang` tábla a hírkategóriák nyelvi verzióit tartalmazza.

##### Oszlopok

1. **lcid** (Language Category ID)
   - Típus: INT
   - Leírás: A nyelvi kategória egyedi azonosítója.

2. **cid** (Category ID)
   - Típus: INT
   - Leírás: A kapcsolódó kategória azonosítója a `news_categories` táblából.

3. **lang**
   - Típus: CHAR(2)
   - Leírás: A nyelv kódja (pl. 'hu' magyar, 'en' angol).

4. **name**
   - Típus: VARCHAR
   - Leírás: A kategória neve az adott nyelven.

5. **description**
   - Típus: TEXT
   - Leírás: A kategória leírása. Az adatok alapján ez az oszlop üres.

6. **alias**
   - Típus: VARCHAR
   - Leírás: A kategória URL-barát neve.

7. **seo_url_default**
   - Típus: VARCHAR
   - Leírás: A kategória alapértelmezett SEO-barát URL path-ja.

8. **meta_description**
   - Típus: TEXT
   - Leírás: A kategória meta leírása SEO célokra. Az adatok alapján ez az oszlop üres.

9. **meta_keywords**
   - Típus: VARCHAR
   - Leírás: A kategóriához tartozó meta kulcsszavak SEO célokra. Az adatok alapján ez az oszlop üres.

#### news_categories_rel tábla

A `news_categories_rel` tábla a hírek és kategóriák közötti kapcsolatokat tartalmazza.

##### Oszlopok

1. **news_id**
   - Típus: INT
   - Leírás: A hír egyedi azonosítója a `news_news` táblából.

2. **cid** (Category ID)
   - Típus: INT
   - Leírás: A kategória azonosítója, amelyhez a hír tartozik.

3. **head**
   - Típus: CHAR(1)
   - Leírás: Ismeretlen funkció. Mindenhol 'Y' az értéke.

#### news_files tábla

A `news_files` tábla az aktákat és azok részletes információit tárolja.

##### Oszlopok

1. **file_id**
   - Típus: INT
   - Leírás: Az akta egyedi azonosítója.

2. **status**
   - Típus: CHAR(1)
   - Leírás: Az akta státusza. 'Y' valószínűleg aktív státuszt jelent.

3. **file_type**
   - Típus: CHAR(1)
   - Leírás: Az akta típusa. 'F' értéke feltehetően "File" (akta) jelentéssel bír. Lehet 'A' is az értéke.

4. **name**
   - Típus: VARCHAR
   - Leírás: Az akta neve vagy címe.

5. **name_hu**
   - Típus: VARCHAR
   - Leírás: Az akta magyar neve vagy címe.

6. **name_en**
   - Típus: VARCHAR
   - Leírás: Az akta angol neve vagy címe.

7. **teaser**
   - Típus: TEXT
   - Leírás: Rövid bevezető vagy összefoglaló szöveg az akta tartalmáról, HTML formátumban.

8. **bodytext**
   - Típus: TEXT
   - Leírás: Az akta teljes leírása szöveges tartalma, HTML formátumban.

9. **amount_of_corruption**
   - Típus: INT
   - Leírás: A korrupció becsült összege vagy mértéke az adott ügyben.

10. **orderby**
    - Típus: INT
    - Leírás: Valószínűleg a megjelenítési sorrendet szabályozza.

11. **cre_time**
    - Típus: INT
    - Leírás: Az akta létrehozásának időpontja UNIX timestamp formátumban.

12. **mod_time**
    - Típus: INT
    - Leírás: Az akta utolsó módosításának időpontja UNIX timestamp formátumban.

13. **cre_id**
    - Típus: INT
    - Leírás: Az aktát létrehozó felhasználó azonosítója.

14. **mod_id**
    - Típus: INT
    - Leírás: Az aktát utoljára módosító felhasználó azonosítója.

15. **import_id**
    - Típus: INT
    - Leírás: Ismeretlen funkció.

#### news_files_link tábla

A `news_files_link` tábla a hírek és az akták közötti kapcsolatokat tárolja.

##### Oszlopok

1. **news_id**
   - Típus: INT
   - Leírás: A hír egyedi azonosítója a `news_news` táblából.

2. **file_id**
   - Típus: INT
   - Leírás: Az akta egyedi azonosítója.

#### news_institutions tábla

A `news_institutions` tábla az intézményekkel kapcsolatos információkat tárolja.

##### Oszlopok

1. **institution_id**
   - Típus: INT
   - Leírás: Az intézmény egyedi azonosítója.

2. **status**
   - Típus: CHAR(1)
   - Leírás: Az intézmény státusza (Y = aktív).

3. **name**
   - Típus: VARCHAR
   - Leírás: Az intézmény neve.

4. **teaser**
   - Típus: TEXT
   - Leírás: Rövid bevezető vagy összefoglaló szöveg az intézményről.

5. **bodytext**
   - Típus: TEXT
   - Leírás: Az intézmény részletes leírása.

6. **cre_time**
   - Típus: INT
   - Leírás: A rekord létrehozásának időbélyege (Unix timestamp formátumban).

7. **mod_time**
   - Típus: INT
   - Leírás: A rekord utolsó módosításának időbélyege (Unix timestamp formátumban).

8. **cre_id**
   - Típus: INT
   - Leírás: A rekordot létrehozó felhasználó azonosítója.

9. **mod_id**
   - Típus: INT
   - Leírás: A rekordot utoljára módosító felhasználó azonosítója.

10. **import_id**
    - Típus: INT
    - Leírás: Ismeretlen funkció.

#### news_institutions_link tábla

A `news_institutions_link` tábla a hírek és az intézmények közötti kapcsolatokat tárolja.

##### Oszlopok

1. **news_id**
   - Típus: INT
   - Leírás: A hír egyedi azonosítója a `news_news` táblából.

2. **institution_id**
   - Típus: INT
   - Leírás: Az intézmény egyedi azonosítója a `news_institutions` táblából.

#### news_lang tábla

A `news_lang` tábla a hírek különböző nyelvi verzióit tárolja.

##### Oszlopok

1. **nlid**
   - Típus: INT
   - Leírás: A nyelvi hír egyedi azonosítója.

2. **news_id**
   - Típus: INT
   - Leírás: A hír egyedi azonosítója a `news_news` táblából.

3. **lang**
   - Típus: VARCHAR
   - Leírás: A nyelvi kód, amely a rekord nyelvét jelöli (pl. 'hu' a magyar nyelvhez).

4. **name**
   - Típus: VARCHAR
   - Leírás: A hír címe.

5. **subhead**
   - Típus: TEXT
   - Leírás: ?

6. **lead**
   - Típus: TEXT
   - Leírás: ?

7. **teaser**
   - Típus: TEXT
   - Leírás: A hír rövid kivonata/bevezetője.

8. **bodytext**
   - Típus: TEXT
   - Leírás: ?

9. **articletext**
   - Típus: TEXT
   - Leírás: A hír teljes cikk szövege.

10. **alias**
    - Típus: VARCHAR
    - Leírás: A hír alias neve, amely az URL-ben használható.

11. **seo_url_default**
    - Típus: VARCHAR
    - Leírás: A hír alapértelmezett SEO URL-je.

12. **meta_description**
    - Típus: TEXT
    - Leírás: ?

13. **meta_keywords**
    - Típus: TEXT
    - Leírás: ?

... [todo]

### autokmdb

#### autokmdb_news tábla

Az `autokmdb_news` tábla a rendszer által látott híreket tartalmazza.

##### Oszlopok

1. **id** (Hír ID)
   - Típus: INT
   - Leírás: A hír egyedi azonosítója.

2. **news_id**
   - Típus: INT (opcionális)
   - Leírás: Amennyiben a hír bekerült a `news_news` táblába (mert adatbázisba illőnek lett megjelölve), ez az id jelöli a `news_news` beli `news_id`-t. Egyéb esetben NULL.

3. **source**
   - Típus: INT
   - Leírás: Azt jelöli, hogy milyen forrásból került a rendszerbe a hír. `0`: automatikusan rss-ből, `1`: manuálisan hozzáadott.

4. **source_url**
   - Típus: VARCHAR(512)
   - Leírás: A forrás url, amivel a cikk bekerült a rendszerbe. RSS esetén az RSS-ben megadott url, manuális esetben az az URL, amit a felhasználó megadott.

5. **clean_url**
   - Típus: VARCHAR(512)
   - Leírás: A tisztított url, ami a source_url tisztított változata. Például a query paraméterek el lettek távolítva és a http le lett cserélve https-re.

6. **newspaper_name**
   - Típus: VARCHAR(512)
   - Leírás: Hírportál neve, amiben a cikk megjelent.


7. **newspaper_id**
   - Típus: INT
   - Leírás: Hírportál id-je, amiben a cikk megjelent.

8. **text**
   - Típus: MEDIUMTEXT
   - Leírás: A cikk teljes szövegtörzse.

9. **title**
   - Típus: VARCHAR(512)
   - Leírás: A cikk címe.

10. **author**
   - Típus: VARCHAR(512)
   - Leírás: A cikk szerzője/szerzői.

11. **description**
   - Típus: VARCHAR(1024)
   - Leírás: A cikk röveid bevezetője/lead-je.

12. **classification_score**
   - Típus: DOUBLE (0 és 1 között)
   - Leírás: A klasszifikációs pontszám, ami azt jelöli, hogy a cikk a klasszifikációs modell szerint mennyire illik az adatbázisba. (1: nagyon, 0: nagyon nem)

13. **classification_label**
   - Típus: INT (0 vagy 1)
   - Leírás: A klasszifikációs címke, ami a modell végső döntését mutatja a cikk klasszifikációjával kapcsolatban. A score alapján számítja ki a modell: `ha classification_score > x, akkor 1, egyébként 0`

14. **annotation_label**
   - Típus: INT (0 vagy 1)
   - Leírás: Az annotációs címke, ami az emberi döntést mutatja a cikkel kapcsolatban.

15. **skip_reason**
   - Típus: INT
   - Leírás: Azt mutatja, hogy a cikk ki lett-e hagyva és ha igen, akkor miért. `NULL`: nincs kihagyva `2`: átvett cikk. `3`: letöltési hiba. `4`: feldolgozási hiba. 

16. **processing_step**
   - Típus: INT
   - Leírás: Feldolgozási lépés. 0: hozzá lett adva. 1: le van töltve. 2: klasszifikálva van. 3: entitások ki vannak nyerve. 4: kulcsszavak ki vannak nyerve. 5: kész (emberi felülbírálat megtörtént)

17. **cre_time**
    - Típus: TIMESTAMP
    - Leírás: A cikk létrehozásának időpontja.

18. **mod_time**
    - Típus: TIMESTAMP
    - Leírás: A cikk utolsó módosításának időpontja.

19. **mod_id**
    - Típus: INT
    - Leírás: A cikket utoljára módosító felhasználó azonosítója.

20. **version_number**
    - Típus: INT
    - Leírás: Az adatbázis verziózásához szükséges szám.

21. **negative_reason**
    - Típus: INT
    - Leírás: Azt mutatja, hogy a cikk milyen okból lett elutasítva emberi felülvizsgálat során. 0: Nem releváns (nem illik az adatbázisba), 1: Átvett (már szerepel azonos cikk az adatbázisban olyan hírportálról, amit követünk). 2: külföldi, 3: Már szerepel (az eredeti cikknek - amitől ez a cikk át lett véve - a hírportálját nem követjük, de máshonnan már szerepel a cikk). 100: egyéb

22. **is_paywalled**
    - Típus: INT
    - Leírás: Az adott cikk paywall mögött van.

#### autokmdb_persons tábla

A `autokmdb_persons` tábla az autokmdb-ben tárolt hírekhez tartozó személyeket tartalmazza.

##### Oszlopok

1. **id**
   - Típus: INT
   - Leírás: A személy id-je.

2. **autokmdb_news_id**
   - Típus: INT
   - Leírás: Az autokmdb beli hír id-je, amihez a személy tartozik.

3. **person_name**
   - Típus: VARCHAR(512)
   - Leírás: A személy neve, ahogy a kmdb-ben szerepel (majd).

4. **person_id**
   - Típus: INT
   - Leírás: A személy kmdb beli id-je.

5. **found_name**
   - Típus: VARCHAR(512)
   - Leírás: A személy neve, ahogy a cikkben szerepel.

6. **found_position**
   - Típus: INT
   - Leírás: A személy cikkben talált pozíciója karakter számban.

7. **name**
   - Típus: VARCHAR(512)
   - Leírás: A személy neve feldolgozás közbeni megjelenítésre.

8. **classification_score**
   - Típus: DOUBLE (0 és 1 között)
   - Leírás: A személy klasszifikációs értéke, 1: a modell szerint köze lehet korrupcióhoz, 0: egyéb okból szerepel a cikkben.

9. **classification_label**
   - Típus: INT (0 vagy 1)
   - Leírás: A modell döntése arról, hogy a személy korrupcióhoz kötődik.

10. **annotation_label**
   - Típus: INT (0 vagy 1)
   - Leírás: Az ellenőrző ember döntése arról, hogy a személy korrupcióhoz kötődik.

11. **cre_time**
   - Típus: TIMESTAMP
   - Leírás: A személy létrehozásának ideje.

12. **mod_time**
   - Típus: TIMESTAMP
   - Leírás: A személy módosításának ideje.

13. **mod_id**
   - Típus: INT
   - Leírás: A személyt utoljára módosító felhasználó id-je.

14. **version_number**
   - Típus: INT
   - Leírás: Nincs használva.

#### autokmdb_institutions tábla

A `autokmdb_institutions` tábla az autokmdb-ben tárolt hírekhez tartozó intézményeket tartalmazza.

##### Oszlopok

1. **id**
   - Típus: INT
   - Leírás: Az intézmény id-je.

2. **autokmdb_news_id**
   - Típus: INT
   - Leírás: Az autokmdb beli hír id-je, amihez az intézmény tartozik.

3. **institution_name**
   - Típus: VARCHAR(512)
   - Leírás: Az intézmény neve, ahogy a kmdb-ben szerepel (majd).

4. **institution_id**
   - Típus: INT
   - Leírás: Az intézmény kmdb beli id-je.

5. **found_name**
   - Típus: VARCHAR(512)
   - Leírás: Az intézmény neve, ahogy a cikkben szerepel.

6. **found_position**
   - Típus: INT
   - Leírás: Az intézmény cikkben talált pozíciója karakter számban.

7. **name**
   - Típus: VARCHAR(512)
   - Leírás: Az intézmény neve feldolgozás közbeni megjelenítésre.

8. **classification_score**
   - Típus: DOUBLE (0 és 1 között)
   - Leírás: Az intézmény klasszifikációs értéke, 1: a modell szerint köze lehet korrupcióhoz, 0: egyéb okból szerepel a cikkben.

9. **classification_label**
   - Típus: INT (0 vagy 1)
   - Leírás: A modell döntése arról, hogy az intézmény korrupcióhoz kötődik.

10. **annotation_label**
   - Típus: INT (0 vagy 1)
   - Leírás: Az ellenőrző ember döntése arról, hogy az intézmény korrupcióhoz kötődik.

11. **cre_time**
   - Típus: TIMESTAMP
   - Leírás: Az intézmény létrehozásának ideje.

12. **mod_time**
   - Típus: TIMESTAMP
   - Leírás: Az intézmény módosításának ideje.

13. **mod_id**
   - Típus: INT
   - Leírás: Az intézményt utoljára módosító felhasználó id-je.

14. **version_number**
   - Típus: INT
   - Leírás: Nincs használva.

#### autokmdb_places tábla

A `autokmdb_places` tábla az autokmdb-ben tárolt hírekhez tartozó helyszínket tartalmazza.

##### Oszlopok

1. **id**
   - Típus: INT
   - Leírás: A helyszín id-je.

2. **autokmdb_news_id**
   - Típus: INT
   - Leírás: Az autokmdb beli hír id-je, amihez a helyszín tartozik.

3. **place_name**
   - Típus: VARCHAR(512)
   - Leírás: A helyszín neve, ahogy a kmdb-ben szerepel (majd).

4. **place_id**
   - Típus: INT
   - Leírás: A helyszín kmdb beli id-je.

5. **found_name**
   - Típus: VARCHAR(512)
   - Leírás: A helyszín neve, ahogy a cikkben szerepel.

6. **found_position**
   - Típus: INT
   - Leírás: A helyszín cikkben talált pozíciója karakter számban.

7. **name**
   - Típus: VARCHAR(512)
   - Leírás: A helyszín neve feldolgozás közbeni megjelenítésre.

8. **classification_score**
   - Típus: DOUBLE (0 és 1 között)
   - Leírás: A helyszín klasszifikációs értéke, 1: a modell szerint köze lehet korrupcióhoz, 0: egyéb okból szerepel a cikkben.

9. **classification_label**
   - Típus: INT (0 vagy 1)
   - Leírás: A modell döntése arról, hogy a helyszín korrupcióhoz kötődik.

10. **annotation_label**
   - Típus: INT (0 vagy 1)
   - Leírás: Az ellenőrző ember döntése arról, hogy a helyszín korrupcióhoz kötődik.

11. **cre_time**
   - Típus: TIMESTAMP
   - Leírás: A helyszín létrehozásának ideje.

12. **mod_time**
   - Típus: TIMESTAMP
   - Leírás: A helyszín módosításának ideje.

13. **mod_id**
   - Típus: INT
   - Leírás: A helyszínt utoljára módosító felhasználó id-je.

14. **version_number**
   - Típus: INT
   - Leírás: Nincs használva.

#### autokmdb_others tábla

A `autokmdb_others` tábla az autokmdb-ben tárolt hírekhez tartozó egyéb címkéket tartalmazza.

##### Oszlopok

1. **id**
   - Típus: INT
   - Leírás: Az egyéb címke id-je.

2. **autokmdb_news_id**
   - Típus: INT
   - Leírás: Az autokmdb beli hír id-je, amihez az egyéb címke tartozik.

3. **other_id**
   - Típus: INT
   - Leírás: Az egyéb címke kmdb beli id-je.

4. **name**
   - Típus: VARCHAR(512)
   - Leírás: Az egyéb címke neve feldolgozás közbeni megjelenítésre.

5. **classification_score**
   - Típus: DOUBLE (0 és 1 között)
   - Leírás: Az egyéb címke klasszifikációs értéke, 1: a modell szerint köze lehet korrupcióhoz, 0: egyéb okból szerepel a cikkben.

6. **classification_label**
   - Típus: INT (0 vagy 1)
   - Leírás: A modell döntése arról, hogy az egyéb címke korrupcióhoz kötődik.

7. **annotation_label**
   - Típus: INT (0 vagy 1)
   - Leírás: Az ellenőrző ember döntése arról, hogy az egyéb címke korrupcióhoz kötődik.

8. **cre_time**
   - Típus: TIMESTAMP
   - Leírás: Az egyéb címke létrehozásának ideje.

9. **mod_time**
   - Típus: TIMESTAMP
   - Leírás: Az egyéb címke módosításának ideje.

10. **mod_id**
   - Típus: INT
   - Leírás: Az egyéb címkét utoljára módosító felhasználó id-je.

11. **version_number**
   - Típus: INT
   - Leírás: Nincs használva.

#### autokmdb_keyword_synonyms tábla

A `autokmdb_keyword_synonyms` tábla a rendszerben használt egyéb kulcsszavakhoz tartozó szinonímákat tárolja.

##### Oszlopok

1. **id**
   - Típus: INT
   - Leírás: Az összekapcsolás id-je.

2. **synonym**
   - Típus: VARCHAR(255)
   - Leírás: A szinoníma szövege.

3. **synonym**
   - Típus: VARCHAR(255)
   - Leírás: Az eredeti kulcsszó szövege.

4. **db_id**
   - Típus: INT
   - Leírás: Az eredeti kulcsszó kmdb beli id-je.