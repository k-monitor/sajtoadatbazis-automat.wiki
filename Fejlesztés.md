## Előkészületek

Kell:
- git

repository letöltése

```bash
git clone https://github.com/k-monitor/sajtoadatbazis-automat
cd sajtoadatbazis-automat/webapp
```

## Backend

A backend-hez tartozó file-ok a `webapp/auto_kmdb` mappában találhatók.

kell:
- python 3.9
- wget

### Telepítés

A backend a frontend-től függetlenül futtatható.

1. egyéb fájlok letöltése

Kategória-klasszifikáló modell letöltése:
```bash
wget 'https://huggingface.co/K-Monitor/kmdb_classification_category/resolve/main/svm_classifier_category.joblib?download=true' -O data/models/svm_classifier_category.joblib
```

Szinonímák letöltése Google Sheets-ből:
```bash
wget 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTJLsof1CkRQ4hkw_bPSxtbpk5mo1ucUN0iUvZHHEd2SySJLrGOEsGPSbdsQ1JPJOy2ksgvJVPVxuTw/pub?gid=1567624346&single=true&output=csv' -O auto_kmdb/places_synonym.csv
wget 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTJLsof1CkRQ4hkw_bPSxtbpk5mo1ucUN0iUvZHHEd2SySJLrGOEsGPSbdsQ1JPJOy2ksgvJVPVxuTw/pub?gid=1205893612&single=true&output=csv' -O auto_kmdb/institutions_synonym.csv
```

2. Python környezet felépítése

környezet létrehozása (a `.venv` mappába):
```bash
python -m venv .venv
```

környezet aktiválása:
```bash
source .venv/bin/activate
```

python függőségek telepítése:
```bash
pip install -r auto_kmdb/requirements.txt
```

3. Playwright inicializálása

Bizonyos sütik megszerzéséhez szükség van böngésző automatizálásra, ezt végzi a playwright.

```bash
playwright install firefox
playwright install-deps
```

4. környezeti változók beállítása

A `webapp/.env` fájlban be kell állítani a megfelelő értékeket a szerver működéséhez.

```env
MYSQL_HOST=127.0.0.1
MYSQL_PORT=9999
MYSQL_USER=
MYSQL_PASS=
MYSQL_DB=
USER_444=
PASS_444=
PAYL_444=
TOKEN_HVG=
USER_24=
PASS_24=
COOKIE_444=
NO_LOGIN=1
```

### Futtatás

(a `webapp` mappából)

1. Virtuális környezet aktiválása

aktiváljuk a virtuális python környezetet (ha még nincs aktiválva):
```bash
source .venv/bin/activate
```

2. Felesleges modulok kikapcsolása

Ha nem szükséges minden modul használata a `webapp/auto_kmdb/__init__.py` fájlban kommentezzük ki a nem kellő modulokat.

3. SSH kapcsolatok felállítása

SSH tunnel az adatbázishoz:
```bash
ssh -N -L 9999:127.0.0.1:3306 -p 2267 autokmdb@ahalo.hu
```
Ez azonosítás után hozzáférést ad a mysql adatbázishoz a 127.0.0.1:9999 címen.

SSH socks5 proxy:
```bash
ssh -D 1080 -f -C -q -N -p 2267 autokmdb@ahalo.hu
```
Ez pedig elindít egy SOCKS5 proxy-t a 1080-as porton.

4. futtatás
indítsuk el a szervert:
```bash
gunicorn auto_kmdb:app --bind 0.0.0.0:8000
```

## Frontend

A backend-hez tartozó file-ok a `webapp/frontend` mappában találhatók.

Kell:
- [CORS Everywhere](https://addons.mozilla.org/en-US/firefox/addon/cors-everywhere/) böngésző bővítmény
- git
- yarn

1. yarn függőségek telepítése

(`webapp` mappából futtatva)

```bash
cd frontend
yarn install
```

2. futtatás

a `BASE_URL` környezeti változó adja meg a backend elérését

```bash
BASE_URL=http://localhost:8000 yarn dev
```

Mivel a `http://localhost:8000` (ahol a backend fut) és a `http://localhost:3000` (ahol a frontend megnyílik) nem azonos címek, ezért ez most CORS hibát adna. Ennek kivédésére azt az egyszerű módszert alkalmazom, hogy bekapcsolom a CORS Everywhere bővítményt. Ezt csak külön fejlesztésre használt böngészőben ajánlom, különben ez biztonsági kockázatokat hordoz magában.