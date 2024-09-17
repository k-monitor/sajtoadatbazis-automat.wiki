## Adatbázisba illőség

[K-Monitor/kmdb_classification_hubert](https://huggingface.co/K-Monitor/kmdb_classification_hubert)

Cikkeknél ezzel döntjük el, hogy illik-e az adatbázisba.

A [hubert](https://huggingface.co/SZTAKI-HLT/hubert-base-cc) finomhangolásával keletkezett.

### Adathalmaz

A felhasznált adathalmaz: [K-Monitor/kmdb_classification](https://huggingface.co/datasets/K-Monitor/kmdb_classification)

Ez a [K-Monitor/kmdb_base](https://huggingface.co/datasets/K-Monitor/kmdb_base) adathalmazon (az adatbázisba felvitt cikkek gyűjteményén) alapszik. Ezek adják a pozitív mintákat.

A negatív minták egy része manuálisan lett gyűjtve (random cikkek emberi osztályozásával). Egy másik részét egy korábbi kezdetleges modell gyűjtötte automatikusan. A maradékot pedig az autokmdb használata közben keletkezett elutasított minták adják.

A klasszifikációhoz a cikk címe és a rövid leírása (lead) van felhasználva.

### Tanítás

[Tanító notebook](https://github.com/k-monitor/sajtoadatbazis-automat/blob/main/train/train_article_classification.ipynb)

## Kategória klasszifikáció

[K-Monitor/kmdb_classification_category](https://huggingface.co/K-Monitor/kmdb_classification_category)

Ez egy SVM klasszifikáló modell, ami a kmdb_classification_hubert modell kimeneti logit-jai felett lett tanítva.

### Adathalmaz

A [K-Monitor/kmdb_base](https://huggingface.co/datasets/K-Monitor/kmdb_base) tartalmazza a cikkek kategóriáit. Mivel a logitok alapján klasszifikál a modell, azokat le kell generálni a cikk cím+lead-ből.

### Tanítás

[tanító notebook](https://github.com/k-monitor/sajtoadatbazis-automat/blob/main/train/train_category_classification.ipynb)