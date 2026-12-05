# HumanForYou — Projet CESI Intelligence artificielle et Machine Learning

Le projet étudie les caractéristiques associées aux départs de salariés et comparera ultérieurement des modèles de classification. **Étape actuelle : nettoyage structurel terminé, sans imputation statistique. Aucun modèle n'est entraîné.** Les originaux sont intacts ; les versions harmonisées sont dans `data/intermediate/`.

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

Les dossiers réservés contiennent un `.gitkeep` pour conserver l'arborescence dans Git. Les données, modèles, sorties et le venv sont ignorés. Le dépôt est local ; aucun service distant n'est configuré et aucune publication n'est réalisée.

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

Le résultat daté est enregistré dans `docs/verification_etape_03.json`. Le notebook contient les premières observations et des résumés : ces sorties peuvent contenir des extraits de données, même si les CSV bruts et les exports par salarié sont ignorés par Git. Le dépôt reste local ; revoir ces extraits avant tout partage futur.

Lire `ETAT_PROJET.md` puis `PLAN_PROJET.md` pour reprendre le travail. La documentation détaillée de cette étape est dans `docs/ETAPE_02_COLLECTE_ENVIRONNEMENT.md`. Les journaux de décisions, la bibliographie et le cadrage sont dans `docs/`. Les documents situés un niveau au-dessus de `HumanForYou` sont les documents de cadrage initiaux ; le suivi actuel est désormais dans ce dossier autonome.

Le notebook principal final `HumanForYou_Final.ipynb` sera consolidé plus tard. Il n'est pas créé prématurément à cette étape.
