# État du projet — HumanForYou

Dernière mise à jour : après le feature engineering du 5 décembre 2026 ; horodatage UTC exact dans `docs/verification_etape_05.json`.

## Position actuelle

Le cadrage, la collecte, l'environnement, l'audit, le nettoyage structurel et l'étape 5 de feature engineering des badgeages sont réalisés. Le projet autonome se trouve dans `HumanForYou/`. Aucune imputation statistique, fusion de modélisation, séparation ni aucun entraînement n'ont été effectués. L'utilisateur a aussi demandé la création et le push d'un dépôt GitHub public `projet-ia` sur son compte `samberbi` ; voir `docs/PUBLICATION_GITHUB.md` pour le périmètre.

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

## Étape 4 — nettoyage structurel terminé

- Notebook exécuté `notebooks/02_Nettoyage_Donnees.ipynb` : 7 cellules de code dans un noyau neuf, sans erreur.
- Fonctions dans `src/clean_data.py`, contrôles dans `tests/test_cleaning.py`, exécution complète par `src/verify_cleaning.py`.
- Rapport comparatif `docs/RAPPORT_NETTOYAGE.md` et explications détaillées `docs/ETAPE_04_PEDAGOGIE.md`, incluant les neuf familles de stratégies de traitement des manquants, sans les appliquer.
- Cinq CSV dans `data/intermediate/` avec `schema_nettoyage.json` et `manifest_nettoyage.json`. Utiliser `load_intermediate(ROOT)` pour restaurer exactement les types ; aucun fichier dans `data/processed/`.
- 33 noms harmonisés, dont la clé `employee_id` commune et l'alias `years_with_current_manager` ; les 522 labels de date restent ISO. Catégories et identifiants en string, comptages/scores en Int64 nullable, quantités continues en Float64 nullable, horaires en datetime64[ns] naïf.
- Les cinq tables gardent chacune 4 410 salariés, le même nombre de colonnes, toutes les valeurs renseignées et les mêmes positions de manque. Pas de suppression, cellule invalide remplacée, espace de bord à corriger ou variante catégorielle attestée à fusionner.
- Les NA existants sont normalisés en mémoire et écrits NA dans les CSV ; aucune moyenne, médiane ou autre valeur n'est utilisée pour les remplacer. Ne pas confondre les quartiles descriptifs de contrôle et un ajustement d'imputeur.
- Les 1 470 noyaux de profils répétés, les constantes, les 24 ambiguïtés Over18 et les atypiques sont conservés. Les 342 salaires signalés IQR restent inchangés, comme les horodatages renseignés.
- Journaux et contrôles complets : `results/metrics/nettoyage/`. Deux graphiques avant/après dans `results/figures/nettoyage/`, validés et examinés visuellement.
- 31 tests réussis ; relecture des exports exactement identique en valeurs et types ; les six sources brutes inchangées. Preuve : `docs/verification_etape_04.json` (exécution observée 65,67 secondes sur ce PC).

## Étape 5 — feature engineering des badgeages terminé

- Notebook `notebooks/03_Feature_Engineering_Badgeages.ipynb` exécuté : 7 cellules de code sans erreur dans un noyau neuf ; 45 tests réussis.
- Fonctions `src/attendance_features.py`, tests `tests/test_attendance_features.py` et vérification `src/verify_attendance.py`.
- Melt des deux tables en 1 151 010 lignes chacune, toutes les cellules NA conservées. Clé employee_id + date unique ; jointure externe un-à-un sur cette clé, pas sur le salarié seul.
- 1 041 930 paires valides ; 109 080 paires sans événement, dont les douze dates entièrement vides déjà identifiées. Aucun événement incomplet, timestamp invalide, durée négative/nulle/>24 h ni poste de nuit observé.
- Export `data/intermediate/employee_attendance_features.csv` : 4 410 lignes × 12 colonnes, une clé unique employee_id et les 11 indicateurs demandés. Schéma associé et manifeste `docs/attendance_features_manifest.json`.
- Seuil strict de longue journée >9 h descriptif, fixé sans consulter la cible ; sensibilité aux seuils 8/10 h documentée. Dénominateur des ratios : journées valides seulement, NA si zéro.
- Les heures moyennes sont en heures décimales depuis minuit sur les paires valides. Les cas de nuit potentiels seraient signalés sans correction automatique de 24 h et exclus jusqu'à clarification de la convention.
- Variables redondantes documentées, IncompletePunchCount constante à zéro. Les onze colonnes sont un export de diagnostic, pas une sélection définitive ; point de départ compact proposé : AverageDailyHours, StdDailyHours, LongDaysRatio.
- Rapport `docs/RAPPORT_BADGEAGES.md`, pédagogie `docs/ETAPE_05_PEDAGOGIE.md`, exemples réels et statistiques dans `results/metrics/badgeages/`, deux figures revues visuellement dans `results/figures/badgeages/`.
- Originaux et données nettoyées inchangés ; aucune comparaison à Attrition ni modèle. L'apport des variables devra être testé plus tard avec/sans badgeages sous un protocole identique.

## Décisions encore ouvertes après feature engineering

Traitement final des répétitions ; construction des groupes ; règles de badgeage ; variables personnelles utilisées pour prédire ou auditer ; proportions des partitions ; validation ; métrique principale ; coûts métier des erreurs ; modèles et budgets d'optimisation. La date de soutenance et les éventuels formats imposés restent inconnus et ne bloquent pas le cadrage.

## Prochaine action

Terminer la publication publique demandée, puis attendre les instructions de l'étape suivante (fusion des données). Ne pas lancer imputation statistique, fusion finale de modélisation, séparation ou entraînement sans ces instructions.

## Reprise par une nouvelle session

Lire ce fichier, `PLAN_PROJET.md`, `docs/CADRAGE_PROJET.md` puis les journaux actifs de `docs/`. Les documents du dossier parent conservent l'état initial et renvoient ici. Vérifier l'existence et l'intégrité des sources avant toute opération. Ne jamais présenter une tâche prévue comme réalisée. Après chaque étape autorisée, mettre à jour cet état et les décisions ou expériences concernées. Consolider finalement le travail dans `HumanForYou_Final.ipynb`, qui n'est pas encore créé.
