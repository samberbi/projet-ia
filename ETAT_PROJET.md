# État du projet — HumanForYou

Dernière mise à jour : après l’EDA du 5 décembre 2026 ; horodatage UTC dans `docs/verification_etape_07.json`.

## Position actuelle

Les étapes jusqu’à l’étape utilisateur 7 (EDA de développement) sont réalisées. Le projet autonome se trouve dans `HumanForYou/`. Le dataset est consolidé et le split par groupes est figé ; aucun prétraitement statistique ni modèle n'a été ajusté. Le dépôt public est https://github.com/samberbi/projet-ia ; les données traitées, affectations et fichiers du test final restent locaux et exclus de Git.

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

## Étape utilisateur 6 — fusion et séparation terminées

- Notebook `notebooks/04_Fusion_Datasets.ipynb` exécuté dans un noyau neuf : 7 cellules de code sans erreur ; suite de 58 tests réussie.
- Code `src/merge_datasets.py`, tests `tests/test_merging.py`, vérification `src/verify_merging.py`.
- Quatre sources annuelles : clés string présentes, uniques, mêmes ensembles. Les six comparaisons externes n'ont trouvé aucun identifiant propre à un seul côté.
- Trois LEFT JOIN par employee_id avec validate=one_to_one : 4 410 lignes à chaque étape, colonnes 24→26→29→40. Aucun salarié multiplié, correspondance manquante ou changement de cible.
- Consolidé demandé : `data/processed/humanforyou_merged.csv` (4 410 × 40), sans imputation, cible textuelle conservée pour traçabilité. Ne pas le charger pour l'EDA suivante.
- A : 27 caractéristiques RH/managers/satisfaction ; B : mêmes 27 + 11 badgeages, soit 38. Identifiant, cible, groupe et partition exclus des X ; y encodé No=0/Yes=1 séparément, identifiants et groupes gardés pour les contrôles.
- Même split pour A/B, stratifié sur les 1 470 groupes de trois : développement 3 528 salariés / 1 176 groupes (570 départs) ; test 882 salariés / 294 groupes (141 départs). Graine 42, aucun groupe partagé, aucune recherche de graine.
- Groupes construits sur le noyau de 22 caractéristiques déjà défini dans l'audit, sans cible, ID ou badgeages. Les groupes après harmonisation correspondent exactement aux groupes de l'audit ; la cible sert seulement au contrôle de cohérence et à la stratification.
- Affectations et verrou : `data/processed/split_assignments.csv`, `split_manifest.json`. Réexécution sans nouveau tirage ; données, politique ou artefacts figés modifiés entraînent un blocage, pas une nouvelle séparation.
- Développement : `data/processed/development/` ; test final : `data/processed/final_test/`. Les deux contiennent X_A, X_B, y et ids_and_groups séparés. Tous ces fichiers sont ignorés par Git.
- Entrée obligatoire de la prochaine EDA : `load_development(ROOT)` dans `src/merge_datasets.py`, qui ne lit aucun fichier de test. La validation croisée ultérieure devra aussi respecter les groupes.
- Chronologie badgeages vérifiée intégralement en 2015. RH/enquêtes datés par le sujet ; disponibilité individuelle non certifiable indépendamment faute d'horodatages. Aucun prédicteur explicitement postérieur à 2015 ajouté.
- Aucun exemple individuel de test affiché ; contrôle de valeurs sources pour trois salariés de développement. Les comptes de classes de constitution ne sont pas des scores de modèle.
- Rapport `docs/RAPPORT_FUSION.md`, pédagogie `docs/ETAPE_06_PEDAGOGIE.md`, synthèse `docs/fusion_summary.json`, preuve d'exécution `docs/verification_etape_06.json`. Contrôles détaillés locaux dans `results/metrics/fusion/`.
- Sources brutes et intermédiaires inchangées ; les affectations et exports déjà figés restent identiques après réexécution. Aucun imputeur, scaler, encodeur appris, choix de variables ou modèle sur le test.
- Limite à conserver : le jeu a été exploré et audité globalement avant sa réservation ; le test n'était pas inconnu depuis l'origine. Désormais, aucune sélection ou EDA guidant la modélisation ne doit l'utiliser. Les anciens notebooks globaux restent des traces historiques, pas le point de départ analytique des prochaines étapes.

## Étape utilisateur 7 — EDA terminée

- Notebook `05_EDA_HumanForYou.ipynb`, sept cellules exécutées dans un noyau neuf. Workshop officiel non fourni ; création selon toutes les notions demandées.
- Développement exclusivement : 3 528 salariés, 1 176 groupes et 38 caractéristiques ; quatre constantes en tableau, 57 figures avec cinq commentaires sous chaque image.
- Statistiques exhaustives, taux et effectifs, Pearson/Spearman, scatter/pairplot ciblés et analyses multivariées ; exports `results/metrics/eda/` et `results/figures/eda/`.
- 570 départs (16,16 %). Présence moyenne 8,326 h chez les partants contre 7,551 h chez les restants, sans causalité ni assimilation au travail effectif. Salaires : moyennes différentes, médianes proches et contrastes variables selon les niveaux.
- Chi-deux sur groupes complets/cohérents, 14 admissibles sur 15, correction Holm. Aucun filtre automatique de sélection ; variables personnelles non légitimées par une association.
- Rapport `docs/RAPPORT_EDA.md`, explications `docs/ETAPE_07_PEDAGOGIE.md`, synthèse `docs/eda_summary.json`, preuves `docs/verification_etape_07.json`.
- 11 tests ciblés réussis. Lecture analytique de test/raw/intermédiaires/consolidé bloquée durant l’exécution ; tous les fichiers traités et le split inchangés par empreintes. Aucun audit global relancé.
- Débordement des taux Int8 et conversion nullable de heatmap corrigés, tests de non-régression. Paragraphes sous images et p-values affichées correctement.
- 57 PNG valides et revue visuelle. Aucun modèle, imputation, standardisation ou sélection finale. Test réservé ; exposition historique toujours déclarée.

## Décisions ouvertes après réservation du test

Validation croisée par groupes au sein du développement ; variables personnelles et redondances à retenir après EDA de développement ; métrique principale, coûts métier, algorithmes et budgets d'optimisation. La proportion 80/20, la graine 42 et l'affectation des groupes sont désormais figées ; ne pas les changer pour améliorer un résultat. Date de soutenance et éventuels formats imposés encore inconnus.

## Prochaine action

Attendre les instructions de prétraitement et validation sur développement. L’EDA est terminée ; aucun choix final de variables ni modèle. Ne pas ajuster d'imputation, standardisation, sélection, modèle, hyperparamètres ou seuil sur le test final. Ne pas créer une nouvelle séparation. Aucun entraînement avant les étapes autorisées.

## Reprise par une nouvelle session

Lire ce fichier, `PLAN_PROJET.md`, `docs/CADRAGE_PROJET.md` puis les journaux actifs de `docs/`. Les documents du dossier parent conservent l'état initial et renvoient ici. Vérifier l'existence et l'intégrité des sources avant toute opération. Ne jamais présenter une tâche prévue comme réalisée. Après chaque étape autorisée, mettre à jour cet état et les décisions ou expériences concernées. Consolider finalement le travail dans `HumanForYou_Final.ipynb`, qui n'est pas encore créé.
