# État du projet — HumanForYou

Dernière mise à jour : après l'audit exécuté le 5 décembre 2026 ; horodatage UTC exact dans `docs/verification_etape_03.json`.

## Position actuelle

Le cadrage, la collecte et l'environnement, puis l'étape utilisateur 3 « Audit complet et qualité des données » sont réalisés. Le projet autonome se trouve dans `HumanForYou/`. Le nettoyage définitif n'est pas commencé ; aucun modèle n'a été entraîné. Attendre les instructions détaillées de l'utilisateur avant de poursuivre.

## Réalisé

- Lecture de l'énoncé CESI et de la demande détaillée de l'utilisateur.
- Inspection locale des trois CSV et de l'archive de badgeages, sans modification des sources.
- Pré-audit : dimensions, identifiants, valeurs manquantes, constantes, répétitions de profils, cible et cohérence des durées.
- Analyse descriptive préliminaire globale déjà montrée à l'utilisateur ; cette exposition doit rester explicite dans le protocole de validation.
- Création du cadrage, du plan, des journaux et de la bibliographie initiale.

## Étape 2 réalisée

- Python 3.12.10, Git 2.52.0.windows.1 et VS Code 1.148.0 déjà installés ; extensions Python et Jupyter déjà présentes, aucune réinstallation système.
- Environnement `.venv/` isolé et dix dépendances directes installées, versions figées dans `requirements.txt` et dépendances complètes dans `requirements-lock.txt`. SHAP et Imbalanced-learn absents.
- Kernel local `humanforyou`, affiché **Python (HumanForYou)**, enregistré dans le venv.
- Arborescence demandée créée ; code de collecte, d'import, de lecture et de vérification disponible dans `src/`.
- Téléchargements des quatre fichiers CESI et du sujet testés : redirection vers une connexion. Aucun remplacement Kaggle.
- Confirmation explicite par l'utilisateur que les fichiers fournis viennent de CESI. Copie des quatre originaux dans `data/raw/` ; nouveau téléchargement authentifié non réalisé.
- ZIP vérifié avant extraction ; deux CSV extraits à l'identique. Six fichiers physiques pour cinq tables.
- Inventaire des provenances, tailles, dates de collecte locale, formats et six SHA-256 dans `docs/inventaire_donnees.json`. Date de téléchargement initial inconnue.
- Notebook pédagogique exécuté : `notebooks/01_collecte_environnement.ipynb`.
- Dépôt Git local indépendant sur `main`, sans dépôt distant ; données, sorties et venv ignorés.

## Vérifications de l'étape 2

Douze tests Pytest passent. `pip check` ne trouve aucune incompatibilité déclarée. Les quatre cellules de code du notebook ont été exécutées dans un noyau neuf depuis `notebooks/`. Le serveur Jupyter local répond HTTP 200 et expose le kernel attendu ; il a ensuite été arrêté. Les empreintes des données brutes sont inchangées avant et après ces opérations. Le rapport daté est `docs/verification_etape_02.json` ; le XML des tests est dans `results/metrics/tests_etape_02.xml`.

Le premier passage a donné 11 réussites et un échec de comparaison d'en-têtes : la première colonne des badgeages a un en-tête brut vide, que pandas nomme `Unnamed: 0`. Le test a été corrigé pour tenir compte de ce comportement, sans changer les sources. L'exécution automatisée sous Windows a émis des avertissements de fonctionnement Jupyter/ZeroMQ, sans erreur ni échec ; voir la documentation de l'étape.

## Repères vérifiés à reproduire

Ces repères sont désormais reproduits et complétés par l'audit de l'étape 3.

4 410 identifiants ; 711 départs (16,12 %) ; fusion RH/enquêtes : 29 colonnes ; 111 valeurs manquantes sur 110 lignes. Sur les caractéristiques complètes hors identifiant et cible : 1 470 groupes de trois profils et aucune divergence de cible au sein de ces groupes. Les badgeages n'ont pas encore été comparés pour décider du traitement de ces répétitions.

L'archive contient `in_time.csv` et `out_time.csv` : chacun a 261 colonnes de dates et une colonne d'identifiant. Douze dates sont entièrement vides. La présence n'est pas un temps de travail effectif.

## Sources et environnement

- Dossier autonome : `C:/Users/samyb/OneDrive/Bureau/projet ia/HumanForYou` ; tous les chemins du code sont construits relativement au projet.
- Originaux conservés dans `data/raw/`, copies identiques des fichiers déjà fournis dans le dossier Téléchargements.
- Énoncé initial copié dans `docs/sources/enonce_cesi_transmis.txt`, demande initiale dans `docs/sources/demande_initiale_utilisateur.txt`.
- Mode d'emploi, recréation du venv et choix du kernel : `README.md`.
- Documentation pédagogique : `docs/ETAPE_02_COLLECTE_ENVIRONNEMENT.md`.
- Les contrôles de qualité préliminaires sont désormais reproduits dans le notebook d'audit ; il ne réalise pas une EDA prédictive ni une optimisation.

## Étape 3 — audit terminé

- Notebook `notebooks/01_Audit_Donnees.ipynb` : 10 cellules de code exécutées sans erreur dans un noyau neuf.
- Rapport complet `docs/RAPPORT_AUDIT.md`, dictionnaire de 555 occurrences de colonnes `docs/DICTIONNAIRE_DONNEES.html`, explications `docs/ETAPE_03_PEDAGOGIE.md`.
- Résultats : `results/metrics/audit/` contient les tables exhaustives et cinq exports compressés de toutes les fréquences ; `results/figures/audit/` contient 13 figures de fond. L'inventaire de vérification référence 65 artefacts de tableaux/texte/JSON/fréquences et figures, hors planche de revue.
- 82 règles de format/domaine/plausibilité ; une seule non nulle : Over18=Y avec Age=18 pour 24 salariés. La convention >18/>=18 reste ouverte, sans correction.
- 111 manquants RH/enquêtes sur 110 salariés ; seul marqueur brut de manque observé : `NA`. Mécanismes MCAR/MAR/MNAR non identifiés avec certitude.
- 1 573 profils stricts hors identifiant et cible ; 2 837 occurrences excédentaires et 4 306 salariés dans des profils strictement répétés. Noyau complet : 1 470 groupes de trois ; 102 groupes diffèrent par le motif de manque, zéro conflit de valeur renseignée. Ne pas confondre ces comptes.
- Les badgeages diffèrent dans les groupes RH ; aucune suppression de salarié n'est effectuée. Le groupage de diagnostic n'utilise ni cible ni identifiant comme caractéristiques.
- Badgeages : 261 dates, 12 dates entièrement manquantes, 109 080 `NA` par fichier, 1 041 930 paires valides ; zéro entrée/sortie isolée, horodatage invalide ou durée négative. Les durées sont des amplitudes de présence, pas des heures travaillées.
- Atypiques IQR conservés, dont 342 salaires et 13 334 paires de badgeage ; aucune erreur n'est déduite du seul IQR.
- 23 tests réussis ; intégrité des six sources confirmée ; 13 PNG valides et revus visuellement. Vérification complète : `docs/verification_etape_03.json` (durée observée 58,75 s, sans valeur énergétique implicite).
- Aucun fichier traité dans `data/processed`, aucune partition d'entraînement/test, aucun modèle. L'audit global doit rester déclaré dans le futur protocole d'évaluation.

## Décisions ouvertes après audit

Traitement final des répétitions ; construction des groupes ; règles de badgeage ; variables personnelles utilisées pour prédire ou auditer ; proportions des partitions ; validation ; métrique principale ; coûts métier des erreurs ; modèles et budgets d'optimisation. La date de soutenance et les éventuels formats imposés restent inconnus et ne bloquent pas le cadrage.

## Prochaine action

S'arrêter après l'audit documenté. Attendre les instructions de nettoyage. Ne pas commencer imputation définitive, suppression, fusion finale de modélisation, séparation des données ou entraînement.

## Reprise par une nouvelle session

Lire ce fichier, `PLAN_PROJET.md`, `docs/CADRAGE_PROJET.md` puis les journaux actifs de `docs/`. Les documents du dossier parent conservent l'état initial et renvoient ici. Vérifier l'existence et l'intégrité des sources avant toute opération. Ne jamais présenter une tâche prévue comme réalisée. Après chaque étape autorisée, mettre à jour cet état et les décisions ou expériences concernées. Consolider finalement le travail dans `HumanForYou_Final.ipynb`, qui n'est pas encore créé.
