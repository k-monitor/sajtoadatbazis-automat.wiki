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

### kmdb

`news_categories`:
a kategóriákról tartalmaz adatokat

oszlopok:
- cid: kategória id-je
- cid_path: ?
- pubid: ?
- parentid: szülő kategória id-je
- status: aktiválva van-e a kategória ('Y'/'N')
- rights: ?
- orderby: ?
- cre_time: létrehozás unix timestampje
- mod_time: módosítás unix timestampje
- cre_id: létrehozó felhasználó id-je
- mod_id: módosító felhasználó id-je
- style: ?
- image: ?

