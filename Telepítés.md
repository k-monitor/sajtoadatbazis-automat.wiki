## Előkészületek

Szükség van:
- egy `.env` fájlra, ami tartalmazza a megfelelő adatokat
- egy ssh kulcs-ra, ami az adatbázishoz ad hozzáférést (`autokmdb_key`)
- egy rendszerre, minimum 4 GB szabad RAM-mal, lehet x86_64, arm64
- a git programra
- docker-compose vagy podman-compose

`.env` fájl-ban a következő adatokra van szükség:
```env
# database
MYSQL_HOST=127.0.0.1
MYSQL_PORT=9999
MYSQL_USER=""
MYSQL_PASS=""
MYSQL_DB=""

# turn on for local testing
NO_LOGIN=0

# path for model cache
TRANSFORMERS_CACHE=''

# for paywalls (optional)
COOKIE_444=""
TOKEN_HVG=""
USER_444=""
PASS_444=""
PAYL_444=""
USER_24=""
PASS_24=""
USER_MN=""
PASS_MN=""
USER_PORTFOLIO=""
PASS_PORTFOLIO=""
USER_JELEN=""
PASS_JELEN=""
USER_HANG=""
PASS_HANG=""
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

```bash
cd webapp
docker-compose up
# vagy
podman-compose up
```

4. reverse proxy:

nginx-config:
```nginx
    server {
        listen *:80;
        server_name [szerver címe];
        location /api/ {
                proxy_set_header Host $host;
                proxy_pass http://localhost:8080/api/;
        }
        location /{
                proxy_set_header Host $host;
                proxy_pass http://localhost:8082/autokmdb/;
        }
    }
```

A `[szerver címe]`-t át kell írni az konténert futtató szerver címére.