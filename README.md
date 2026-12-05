# HumanForYou — Projet CESI Intelligence artificielle et Machine Learning

Dépôt GitHub public : [samberbi/projet-ia](https://github.com/samberbi/projet-ia), créé et poussé sur demande de l'utilisateur.

Le projet étudie les caractéristiques associées aux départs de salariés et comparera ultérieurement des modèles de classification. **Étape actuelle : fusion terminée et test final réservé par groupes, sans prétraitement statistique ni modèle ajusté.** Les sources sont intactes ; les données consolidées et partitions restent locales dans `data/processed/`.

## Démarrage sur ce PC Windows

Ouvrir PowerShell dans le dossier `HumanForYou`, puis lancer :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/01_collecte_environnement.ipynb
```

Cette commande utilise explicitement le bon Python ; il n'est pas nécessaire d'activer le venv ou de modifier la politique de sécurité PowerShell. Garder ce terminal ouvert pendant l'utilisation. Pour arrêter Jupyter, revenir au terminal, faire `Ctrl+C` et confirmer si demandé.

Dans Jupyter, choisir le kernel **Python (HumanForYou)**. Redémarrer le kernel puis exécuter toutes les cellules. La première cellule de code affiche l'interpréteur : il doit se trouver dans `HumanForYou/.venv/Scripts/python.exe`.

Dans VS Code :

1. Ouvrir le dossier `HumanForYou` avec **Fichier → Ouvrir un dossier**.
2. Ouvrir `notebooks/01_collecte_environnement.ipynb`.
3. Cliquer sur le sélecteur de kernel en haut à droite ; choisir **Python (HumanForYou)** ou **Environnements Python → .venv**.
4. Si nécessaire, utiliser **Python: Select Interpreter** dans la palette et sélectionner `.venv/Scripts/python.exe`.
5. Exécuter toutes les cellules dans l'ordre.

Les extensions Python et Jupyter étaient déjà installées dans VS Code lors de la préparation.

## Recréer l'environnement sur un autre ordinateur

Installer Python 3.12, copier le projet et les sources autorisées, puis ouvrir un terminal dans sa racine. Un venv contient des chemins locaux : **le recréer plutôt que le copier**.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name humanforyou --display-name "Python (HumanForYou)"
.\.venv\Scripts\python.exe -m notebook notebooks/01_collecte_environnement.ipynb
```

`requirements.txt` fixe les versions des dépendances directes. `requirements-lock.txt` fige aussi les dépendances indirectes de l'installation Windows vérifiée. Sur un système différent, installer `requirements.txt` si les dépendances propres à Windows du verrou complet ne conviennent pas, puis relancer les contrôles et consigner les différences. La reproduction sur un autre système n'a pas encore été testée.

Le kernel est enregistré dans `.venv/share/jupyter/kernels/humanforyou`, sans installation globale d'un kernel utilisateur. Après déplacement du projet, recréer le venv et réenregistrer le kernel.

## Données et provenance

Les quatre téléchargements CESI et le sujet redirigent vers une connexion sans authentification. L'utilisateur a confirmé le 3 décembre 2026 que les fichiers déjà fournis proviennent des liens officiels CESI. Ces fichiers ont été copiés octet pour octet ; aucun remplacement Kaggle n'a eu lieu. La date du téléchargement initial est inconnue : l'inventaire indique la date réelle de collecte locale, sans l'inventer.

Les quatre originaux et les deux CSV extraits de l'archive sont dans `data/raw/`. Les six empreintes SHA-256, tailles, provenance, formats CSV et détails des échecs de téléchargement sont dans `docs/inventaire_donnees.json`. Une empreinte protège l'intégrité depuis la collecte ; elle ne certifie pas à elle seule la provenance distante.

Pour retenter l'accès officiel :

```powershell
.\.venv\Scripts\python.exe src/collect_data.py
```

La commande n'utilise pas de connexion navigateur ni de mot de passe. Si la connexion reste nécessaire, télécharger manuellement `general_data.csv`, `manager_survey_data.csv`, `employee_survey_data.csv` et `in_out_time.zip` depuis les liens CESI, puis les importer :

```powershell
.\.venv\Scripts\python.exe src/import_supplied_data.py "CHEMIN_DU_DOSSIER_DES_TELECHARGEMENTS_CESI"
```

Les fichiers actuels étant déjà fournis et confirmés CESI, aucun nouvel envoi n'est nécessaire pour poursuivre. Les scripts refusent d'écraser un fichier brut différent. En cas de changement de version, conserver l'existant et documenter la décision avant une nouvelle collecte. Le script d'import correspond à la confirmation de provenance donnée pour ce projet ; il n'établit pas lui-même l'origine d'un nouveau fichier.

## Vérifications

```powershell
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe src/verify_environment.py
```

La dernière commande exécute les tests, réexécute le notebook dans un noyau neuf et démarre brièvement un serveur Jupyter local pour vérifier son API et son kernel, puis l'arrête. Elle actualise le notebook et le rapport `docs/verification_etape_02.json`. Aucun modèle n'est entraîné.

## Organisation

```text
HumanForYou/
├── .venv/                  Environnement local, ignoré par Git
├── .vscode/                Sélection par défaut de l'interpréteur
├── data/
│   ├── raw/                Originaux et extraction exacte du ZIP
│   ├── intermediate/       Cinq tables nettoyées, schéma et manifeste
│   └── processed/          Réservé aux étapes suivantes
├── notebooks/              Notebook exécuté de collecte
├── src/                    Collecte, import, lecture et vérification
├── tests/                  Tests de collecte et de fonctionnement
├── models/                 Vide : aucun modèle entraîné
├── results/
│   ├── figures/            Réservé aux figures
│   └── metrics/            Rapport XML des tests, pas de métrique ML
├── docs/                   Cadrage, pédagogie, journaux et inventaires
│   └── sources/            Réservé aux sources documentaires
├── livrables/
│   ├── ethique/
│   ├── bibliographie/
│   └── soutenance/
├── README.md
├── requirements.txt
├── requirements-lock.txt
├── pytest.ini
├── .gitignore
├── ETAT_PROJET.md
└── PLAN_PROJET.md
```

Les dossiers réservés contiennent un `.gitkeep` pour conserver l'arborescence dans Git. Sur demande de l'utilisateur, la publication GitHub inclut le code, les notebooks exécutés, les documents, les résultats calculés, les figures et `employee_attendance_features.csv` avec son schéma. Les sources brutes, les cinq tables nettoyées complètes, modèles et venv restent ignorés ; leur collecte et leur reconstruction sont décrites ici. Voir `docs/PUBLICATION_GITHUB.md`.

Pour suivre les étapes suivantes depuis la racine :

```powershell
git status
git diff
git add README.md ETAT_PROJET.md PLAN_PROJET.md docs src tests notebooks
git diff --cached
git commit -m "Decrire ici l'etape realisee"
```

`status` liste les changements, `diff` montre leur contenu et `commit` enregistre localement une version des fichiers ajoutés. Examiner les changements avant chaque enregistrement et ne pas utiliser `git add -f` pour forcer l'ajout des données ignorées. Le dépôt contient un premier enregistrement de la collecte et de l'environnement.

## Suivi et pédagogie

Le dernier notebook est `notebooks/04_Fusion_Datasets.ipynb` :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/04_Fusion_Datasets.ipynb
```

Rapport : `docs/RAPPORT_FUSION.md` ; pédagogie : `docs/ETAPE_06_PEDAGOGIE.md` ; contrôle réel : `docs/verification_etape_06.json`. Le consolidé local `data/processed/humanforyou_merged.csv` contient 4 410 salariés et 40 colonnes. Les versions X_A (27 variables) et X_B (38) partagent les mêmes lignes, y, identifiants/groupes et partitions.

Le découpage 80/20 est stratifié au niveau des 1 470 groupes de trois, avec graine 42 : 3 528 salariés de développement et 882 réservés au test. Les affectations et empreintes sont figées dans `data/processed/split_assignments.csv` et `split_manifest.json`. La réexécution conserve ces affectations ; aucune graine ni frontière ne doit être changée pour obtenir de meilleurs scores. Les contrôles individuels de fusion et toutes les données traitées/partitions restent exclus de Git.

Pour les prochaines analyses, depuis la racine du projet :

```python
from pathlib import Path
import sys
ROOT = Path.cwd()
sys.path.insert(0, str(ROOT / "src"))
from merge_datasets import load_development
X_A, X_B, y, controls = load_development(ROOT)
```

Ce chargeur ne lit aucun fichier de test. Le consolidé complet et les anciens notebooks globaux servent à la traçabilité, pas à guider la prochaine EDA. Le test ne servira ni aux imputations, ni aux échelles, variables, algorithmes, hyperparamètres ou seuils. L'audit global antérieur reste une limite déclarée : le test n'était pas aveugle depuis le début. Les plis de validation du développement devront aussi respecter les groupes.

```powershell
.\.venv\Scripts\python.exe src/verify_merging.py
```

Cette commande contrôle les jointures, l'exécution du notebook et la stabilité des exports figés. Elle ne lance aucun modèle ni analyse des caractéristiques du test.

Le dernier notebook est `notebooks/03_Feature_Engineering_Badgeages.ipynb` :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/03_Feature_Engineering_Badgeages.ipynb
```

Sélectionner **Python (HumanForYou)**. Le rapport qualité est `docs/RAPPORT_BADGEAGES.md`, les explications `docs/ETAPE_05_PEDAGOGIE.md`. L'export `data/intermediate/employee_attendance_features.csv` contient une ligne par salarié et les onze indicateurs demandés. Les types et le seuil de longue journée sont décrits par le schéma associé. Le rapprochement des journées utilise employee_id + date, une jointure externe et des contrôles d'unicité ; aucune durée inconnue n'est remplacée par zéro.

```powershell
.\.venv\Scripts\python.exe src/verify_attendance.py
```

Cette commande réexécute le notebook et les tests. La vérification datée est `docs/verification_etape_05.json`. Les statistiques, exemples réels et diagnostics de redondance sont dans `results/metrics/badgeages/` ; les figures dans `results/figures/badgeages/`. Les conclusions sur Attrition et les comparaisons de modèles avec/sans ces variables sont différées.

Après un clone GitHub, la table des indicateurs et les résultats sont consultables directement. Pour **recalculer** les notebooks, il faut récupérer les quatre fichiers CESI comme décrit plus haut, créer le venv, réenregistrer le kernel, importer les sources, puis exécuter collecte/audit/nettoyage/feature engineering dans l'ordre. Un clone ne contient pas les originaux ni le venv ; il ne faut pas remplacer les sources CESI par une autre version sans le déclarer.

Le dernier notebook est `notebooks/02_Nettoyage_Donnees.ipynb`, avec le kernel **Python (HumanForYou)** :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/02_Nettoyage_Donnees.ipynb
```

Le rapport comparatif est `docs/RAPPORT_NETTOYAGE.md`, les explications `docs/ETAPE_04_PEDAGOGIE.md`. Les cinq CSV nettoyés, `schema_nettoyage.json` et `manifest_nettoyage.json` sont dans `data/intermediate/`. Pour récupérer les types exacts, utiliser `load_intermediate(ROOT)` dans `src/clean_data.py` ; les CSV seuls ne portent pas les types pandas. Les valeurs manquantes sont conservées, pas imputées. Les données ne sont pas fusionnées et les profils répétés sont conservés.

```powershell
.\.venv\Scripts\python.exe src/verify_cleaning.py
```

Cette commande réexécute le notebook dans un noyau neuf, vérifie les exports et lance la suite de tests. Son résultat est `docs/verification_etape_04.json`. Les journaux détaillés sont dans `results/metrics/nettoyage/` et les deux graphiques avant/après dans `results/figures/nettoyage/`.

L'audit complet est dans `notebooks/01_Audit_Donnees.ipynb`, exécuté avec le kernel **Python (HumanForYou)** :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/01_Audit_Donnees.ipynb
```

Le rapport est `docs/RAPPORT_AUDIT.md`, le dictionnaire complet `docs/DICTIONNAIRE_DONNEES.html` et les explications détaillées `docs/ETAPE_03_PEDAGOGIE.md`. Les tableaux et toutes les valeurs uniques se trouvent dans `results/metrics/audit/` ; les 13 graphiques dans `results/figures/audit/`. Les cinq fichiers `*_value_counts.csv.gz` conservent toutes les fréquences ; pandas peut les lire avec `pd.read_csv(...)` sans décompression manuelle.

Pour réexécuter l'audit depuis un noyau neuf et tous les contrôles :

```powershell
.\.venv\Scripts\python.exe src/verify_audit.py
```

Le résultat daté est enregistré dans `docs/verification_etape_03.json`. Les notebooks et les résultats versionnés contiennent des extraits des données générées : leur publication est maintenant demandée explicitement par l'utilisateur. Les CSV sources complets et le venv restent exclus. Le périmètre de publication figure dans `docs/PUBLICATION_GITHUB.md`.

Lire `ETAT_PROJET.md` puis `PLAN_PROJET.md` pour reprendre le travail. La documentation détaillée de cette étape est dans `docs/ETAPE_02_COLLECTE_ENVIRONNEMENT.md`. Les journaux de décisions, la bibliographie et le cadrage sont dans `docs/`. Les documents situés un niveau au-dessus de `HumanForYou` sont les documents de cadrage initiaux ; le suivi actuel est désormais dans ce dossier autonome.

Le notebook principal final `HumanForYou_Final.ipynb` sera consolidé plus tard. Il n'est pas créé prématurément à cette étape.

## EDA de développement — étape 7 terminée

Notebook actuel : `notebooks/05_EDA_HumanForYou.ipynb`. Sélectionner **Python (HumanForYou)** puis tout exécuter dans l’ordre.

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/05_EDA_HumanForYou.ipynb
# Vérification automatisée et tests EDA :
.\.venv\Scripts\python.exe src/verify_eda.py
```

Rapport : `docs/RAPPORT_EDA.md` ; explications : `docs/ETAPE_07_PEDAGOGIE.md`. Les 57 figures sont dans `results/figures/eda/`, les tableaux dans `results/metrics/eda/`. Les partitions locales doivent exister après les étapes précédentes ; elles ne figurent pas dans un clone public. Aucun prétraitement appris ni modèle. Ne pas charger le consolidé ou le test pour cette EDA.
