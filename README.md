# Szívbetegség előrejelzése gépi tanulási módszerekkel

Szakdolgozathoz készült elemzés: a Heart Failure Prediction adathalmazon négy osztályozó
(döntési fa, Gradient Boosting Machine, SVM, neurális háló) összehasonlítása.

## Tartalom

| Fájl | Leírás |
|---|---|
| `heart_disease_classification.ipynb` | A teljes elemzés: adatelőkészítés, feltáró elemzés, modellezés, kiértékelés |
| `requirements.txt` | Csomagfüggőségek |

## Adathalmaz

[Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (Kaggle, fedesoriano) – 918 rekord, 11 jellemző.
Az adatfájl licencfeltételek miatt nincs a repóban. Letöltés után a `heart.csv`-t
a `data/` mappába kell tenni:

```
data/heart.csv
```

Az elérési út a notebook `DATA_PATH` változójában módosítható.

## Futtatás

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook heart_disease_classification.ipynb
```

Google Colabban a `DATA_PATH`-t a feltöltött fájl útvonalára kell állítani.

## Az elemzés menete

1. **Adatelőkészítés** – duplikátumok ellenőrzése, a `RestingBP` és `Cholesterol` nullás
   értékeinek hiányzóként kezelése és törlése, IQR-alapú kiugróérték-szűrés (918 → 692 sor)
2. **Feltáró elemzés** – eloszlások, korrelációs mátrix, khi-négyzet próba és Cramér-V a
   kategorikus változókra
3. **Modellezés** – döntési fa és GBM GridSearch-csel, SVM fix paraméterekkel,
   neurális háló Keras Tuner (Hyperband) hangolással
4. **Jellemzőszelekció** – permutation importance, a negatív fontosságú jellemzők elhagyása
   és a modellek újrafuttatása
5. **Kiértékelés** – accuracy, precision, recall, F1, specificity, ROC-AUC;
   ROC- és PR-görbék, keveredési mátrixok. A neurális hálónál 20 futás átlaga és szórása.