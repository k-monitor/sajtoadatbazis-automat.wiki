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