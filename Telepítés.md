## Előkészületek

Szükség van:
- egy `.env` fájlra, ami tartalmazza a megfelelő adatokat
- egy ssh kulcs-ra, ami az adatbázishoz ad hozzáférést (`autokmdb_key`)
- egy rendszerre, minimum 4 GB szabad RAM-mal, lehet x86_64, arm64
- a git programra
- docker-compose vagy podman-compose

`.env` fájl-ban a következő adatokra van szükség:
```env
MYSQL_HOST=
MYSQL_PORT=    
MYSQL_USER=
MYSQL_PASS=
MYSQL_DB=
USER_444=
PASS_444=
PAYL_444=
COOKIE_444=
TOKEN_HVG=
USER_24=
PASS_24=
LOGFILE=
BASE_URL=
```

## Telepítés

1. Kód letöltése:
```bash
git clone https://github.com/k-monitor/sajtoadatbazis-automat
cd sajtoadatbazis-automat
```

2. Az ssh kulcs elmentése:

Az ssh kulcsot `autokmdb_key` néven a `webapp/secrets` mappába kell másolni.

3. A szerver indítása:

```
cd webapp
docker-compose up
# vagy
podman-compose up
```