## Előkészületek

Kell:
- git
- python 3.9
- wget

## Backend

### Telepítés

A backend a frontend-től függetlenül futtatható.

1. repository letöltése

```bash
git clone https://github.com/k-monitor/sajtoadatbazis-automat
cd sajtoadatbazis-automat/webapp
```

2. egyéb fájlok letöltése

Kategória-klasszifikáló modell letöltése:
```bash
wget 'https://huggingface.co/K-Monitor/kmdb_classification_category/resolve/main/svm_classifier_category.joblib?download=true' -O data/models/svm_classifier_category.joblib
```

Szinonímák letöltése Google Sheets-ből:
```bash
wget 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTJLsof1CkRQ4hkw_bPSxtbpk5mo1ucUN0iUvZHHEd2SySJLrGOEsGPSbdsQ1JPJOy2ksgvJVPVxuTw/pub?gid=1567624346&single=true&output=csv' -O auto_kmdb/places_synonym.csv
wget 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTJLsof1CkRQ4hkw_bPSxtbpk5mo1ucUN0iUvZHHEd2SySJLrGOEsGPSbdsQ1JPJOy2ksgvJVPVxuTw/pub?gid=1205893612&single=true&output=csv' -O auto_kmdb/institutions_synonym.csv
```

3. Python környezet felépítése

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

4. Playwright inicializálása

Bizonyos sütik megszerzéséhez szükség van böngésző automatizálásra, ezt végzi a playwright.

```bash
playwright install firefox
playwright install-deps
```

5. környezeti változók beállítása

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

3. futtatás
indítsuk el a szervert:
```bash
gunicorn auto_kmdb:app --bind 0.0.0.0:8000
```

## Frontend

[todo]