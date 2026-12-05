# Bibliographie évolutive et registre des sources

Ouvert le 3 décembre 2026. Distinguer les documents réellement lus des références à consulter. Les références ci-dessous n'établissent pas à elles seules une revue de littérature ni une vérification de licence.

## Sources consultées

### S001 — Énoncé CESI : IA for HumanForYou

- Support consulté : texte fourni par l'utilisateur dans `C:/Users/samyb/.codex/attachments/03617666-38db-4221-9464-09e43ba9c92a/Pasted text.txt`.
- Adresse indiquée : https://scenari.cesi.fr/scenari/cas/Diffusion_FISE_INFO_A3_Intelligence_artificielle__machine_learning__26_27_ETU/_4_-_Projet.html
- Apport : contexte, dictionnaire des données, chronologie, origine générée, livrables et sept exigences éthiques.
- Impact : définition du problème et des livrables dans le cadrage.
- Limites : seul le contenu transmis a été consulté ; la page distante et ses ressources liées n'ont pas été vérifiées. Auteur précis, date de publication et licence non établis.

### S002 — Demande détaillée de l'utilisateur

- Support consulté : `C:/Users/samyb/.codex/attachments/ba1c5993-b0da-4ae7-9225-4850aabca2c0/Pasted text.txt`.
- Apport : progression par étapes, explications pédagogiques, traçabilité permanente et interdiction d'entraîner les modèles à ce stade.
- Impact : organisation du travail et limites de la phase actuelle.
- Nature : cahier des charges de travail, pas une source scientifique.

### D001 — Données locales fournies

- Emplacement : `C:/Users/samyb/Downloads/`.
- Fichiers : `general_data.csv`, `manager_survey_data.csv`, `employee_survey_data.csv`, `in_out_time.zip` contenant `in_time.csv` et `out_time.csv`.
- Apport : seuls fondements des statistiques préliminaires annoncées.
- Impact : signalement du déséquilibre de cible, des valeurs manquantes et des profils répétés.
- Provenance : attribuée au cas Kaggle ci-dessous par l'énoncé ; version exacte, empreintes et licence à vérifier. Aucun droit de redistribution n'est présumé.

## Références identifiées, non encore consultées

| Référence | Lien indiqué par l'énoncé | Utilité prévue | État |
|---|---|---|---|
| HR Analytics Case Study, Kaggle | https://www.kaggle.com/vjchoudhary7/hr-analytics-case-study | Provenance, limites, licence et nature du jeu | Non consultée |
| Assessment List for Trustworthy Artificial Intelligence — ALTAI | https://digital-strategy.ec.europa.eu/en/library/assessment-list-trustworthy-artificial-intelligence-altai-self-assessment | Structuration de l'analyse éthique | Non consultée |

## À documenter lors des étapes techniques

Rechercher des sources primaires pour la validation par groupes, les fuites de données, les pipelines, le déséquilibre de classes, les métriques, les algorithmes effectivement employés, l'interprétation et l'équité. Consulter les documentations officielles correspondant aux versions installées. Ne pas citer une source comme justification d'un résultat avant l'avoir lue.

Chaque nouvelle entrée indiquera : auteur ou organisme, titre, date si disponible, lien et date de consultation, thème, apport concret, choix influencé, limites et droits/licence lorsqu'applicables. Les citations courtes doivent rester attribuées ; privilégier une reformulation personnelle.

## Mise à jour de l'étape 2 — 3 décembre 2026

Les copies autonomes des textes S001 et S002 sont dans `sources/enonce_cesi_transmis.txt` et `sources/demande_initiale_utilisateur.txt`. Les données D001 sont dans `../data/raw/` ; leurs empreintes et leur provenance déclarée se trouvent dans `inventaire_donnees.json`. Les quatre ressources et le sujet CESI ont été testés : une connexion est requise. L'utilisateur a confirmé que les fichiers déjà fournis proviennent des liens CESI. La page du sujet n'a pas été obtenue par un accès authentifié.

La page Kaggle a été ouverte par le lecteur web, mais son contenu exploitable, sa licence et la version du jeu n'ont pas pu être examinés. Elle ne fonde aucun traitement et aucune donnée n'y a été téléchargée. Le statut « non consultée » du registre initial signifie ici « contenu non étudié » ; il ne faut pas revendiquer une vérification de licence.

| ID | Organisme et référence technique | Apport et choix influencé | Limites et droits |
|---|---|---|---|
| S003 | Python Software Foundation, [venv — Python 3.12](https://docs.python.org/3.12/library/venv.html), consulté le 03/12/2026 | Isolation et recréation du venv sur un autre PC | Documentation de branche 3.12 ; version locale 3.12.10 ; licence de documentation non vérifiée ici, aucun code tiers reproduit |
| S004 | Projet IPython, [Installing the IPython kernel](https://ipython.readthedocs.io/en/stable/install/kernel_install.html), consulté le 03/12/2026 | Enregistrement du kernel avec un préfixe d'environnement et un nom distinct | Documentation évolutive ; comportement testé localement ; licence non vérifiée ici |
| S005 | Projet pandas, [pandas.read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html), consulté le 03/12/2026 | Lecture explicite par séparateur, encodage et type des identifiants | Référence pandas 3.1.2 ; ne prouve pas la qualité métier ; licence non vérifiée ici |
| S006 | Projet Pytest, [How to invoke pytest](https://docs.pytest.org/en/stable/how-to/usage.html), consulté le 03/12/2026 | Exécution des contrôles avec `python -m pytest` dans le bon environnement | Documentation évolutive ; résultats consignés localement ; licence non vérifiée ici |

Les explications et le code ont été rédigés pour ce projet ; aucune solution Kaggle n'a été copiée. Les licences et obligations de redistribution des bibliothèques et données devront être vérifiées avant une éventuelle diffusion publique.

## Sources utilisées pour l'étape 3 — audit

Consultation pendant la réalisation de l'audit ; horodatages d'exécution dans `verification_etape_03.json`. Les explications sont reformulées pour ce projet et aucun module d'imputation supplémentaire n'est installé.

| ID | Référence primaire ou officielle | Apport concret | Limites et impact sur les choix |
|---|---|---|---|
| S007 | Projet pandas, [DataFrame.describe](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html) | Statistiques selon les types, `include='all'`, effectifs et quartiles | Un type numérique ne prouve pas un sens quantitatif ; distinction dictionnaire/stockage conservée |
| S008 | Projet Missingno, [documentation du dépôt](https://github.com/ResidentMario/missingno) | Matrices, barres, corrélations d'indicatrices et exclusion des variances nulles dans la heatmap | Un graphique de manque ne démontre pas MCAR/MAR/MNAR ; matrices sur toutes les lignes, repères mensuels pour les 261 dates |
| S009 | NIST/SEMATECH, [What are outliers in the data?](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm) | Quartiles et bornes IQR à 1,5 fois l'écart interquartile | Convention de signalement, pas une preuve d'erreur ; aucun filtrage automatique |
| S010 | Stef van Buuren, Flexible Imputation of Missing Data, [§1.2 MCAR, MAR, MNAR](https://stefvanbuuren.name/fimd/sec-MCAR.html) | Cadre conceptuel des mécanismes de manque et de leurs hypothèses | Les seuls fichiers observés ne permettent pas une identification certaine ; recommandations de clarification et de sensibilité, aucune imputation définitive |
| S011 | Projet scikit-learn, [Common pitfalls — data leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage) | Nécessité de séparer les informations d'apprentissage et d'évaluation | La formule de risque de partage de groupes est dérivée dans le projet sous hypothèse indépendante ; pas une performance ni un résultat publié attribué à cette page |
| S012 | Projet Jupyter, [Executing notebooks — NBClient](https://nbclient.readthedocs.io/en/latest/client.html) | Exécution dans un noyau neuf, dossier de travail, délais et hooks de progression | Le contrôle exécute réellement les cellules ; la validation visuelle des figures reste complémentaire |

Les licences de redistribution documentaire ne sont pas auditées ici ; les liens identifient les sources et aucun long extrait ni code de projet externe n'a été reproduit. Le référentiel ALTAI n'est toujours pas déclaré étudié au-delà des exigences déjà citées dans l'énoncé.

## Étape 4 — sources officielles consultées le 5 décembre 2026

| ID | Référence | Apport concret et effet sur les choix | Limites |
|---|---|---|---|
| S013 | pandas, [Nullable integer data type](https://pandas.pydata.org/docs/user_guide/integer_na.html) | Choix Int64 nullable pour garder des entiers et pd.NA sans faux zéro | Type de stockage distinct du sens ordinal ; exemples du projet rédigés localement |
| S014 | pandas, [to_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html) | Format explicite et contrôle des conversions renseignées devenant NaT | Une conversion ne fournit pas une date vraie de remplacement ; aucun fuseau ajouté |
| S015 | scikit-learn, [Imputation of missing values](https://scikit-learn.org/stable/modules/impute.html) | Documentation des stratégies simple, KNN, itérative et indicateur | Méthodes comparées dans la pédagogie mais aucune appliquée ; adaptation aux variables ordinales à décider |
| S011, reconsultée | scikit-learn, [Data leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage) | Différer l'ajustement des imputeurs aux données d'apprentissage dans le pipeline | Le jeu a déjà été audité globalement ; cette exposition reste déclarée |

Ces références documentent les API et hypothèses, pas une preuve de performance ni une vérité sur les valeurs absentes. Le code de nettoyage est propre au projet ; aucune solution Kaggle n'est reprise et aucun composant supplémentaire n'est installé.

## Étape 5 — références consultées le 5 décembre 2026

| ID | Référence primaire | Apport | Limite |
|---|---|---|---|
| S016 | pandas, [melt](https://pandas.pydata.org/docs/reference/api/pandas.melt.html) | Passage wide/long avec id_vars, value_vars et noms explicites | La réorganisation ne valide pas les timestamps et ne doit pas supprimer les NA sans justification |
| S017 | pandas, [merge](https://pandas.pydata.org/docs/reference/api/pandas.merge.html) | Jointure externe, clé composée, validate et indicator | L'indicateur de clé ne mesure pas la présence des valeurs ; clés nulles refusées avant rapprochement |
| S018 | GitHub, [REST API repositories](https://docs.github.com/en/rest/repos/repos#create-a-repository-for-the-authenticated-user) | Création du dépôt public demandé avec le compte authentifié | Source technique de publication, pas une justification de choix statistique |

Les liens directs essayés vers deux variantes de page d'agrégation pandas n'étaient pas accessibles ; aucune consultation de leur contenu n'est revendiquée. Les conventions de moyenne, médiane, std et ratios sont explicitées et testées sur des exemples calculables à la main.

## Étape 6 — références officielles consultées le 5 décembre 2026

| ID | Référence | Apport | Limites et choix influencés |
|---|---|---|---|
| S017, reconsultée | pandas, [merge](https://pandas.pydata.org/docs/reference/api/pandas.merge.html) | LEFT/OUTER, validate, indicator et traitement des clés nulles | Clés nulles rejetées ; cardinalité et conservation de cible contrôlées explicitement |
| S019 | scikit-learn, [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) | Graine, proportion et stratification | Fonction appliquée aux unités de groupes, pas directement aux lignes ; aucun support de groupe prétendu dans cet appel |
| S020 | scikit-learn, [validation pour données groupées](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data) | Nécessité de séparer les groupes entre entraînement et évaluation | Adaptation au jeu actuel par groupes de même taille et cible cohérente ; futures validations croisées aussi groupées |

La stratégie concrète est justifiée par les 1 470 groupes de trois réellement vérifiés, pas reprise aveuglément d'un exemple externe. Aucun papier n'est invoqué pour prétendre à une indépendance totale ou à une validation externe du jeu généré.

## Étape 7 — références primaires consultées le 5 décembre 2026

| ID | Source | Apport | Limites |
|---|---|---|---|
| S021 | SciPy, [chi2_contingency](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2_contingency.html) | Attendus, degrés de liberté et hypothèses du chi-deux | Tous les attendus ≥5 ; groupes cohérents, indépendance résiduelle supposée |
| S022 | SciPy, [association](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.contingency.association.html) | Sens et normalisation du V de Cramér | Formule locale vérifiée sur une contingence connue ; mesure non causale et sans signe |
| S023 | pandas, [DataFrame.corr](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html) | Pearson/Spearman et observations connues par paire | Effectifs exportés ; aucune p-value naïve sur copies répétées |
| S024 | NIST, [Skewness and Kurtosis](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35b.htm) | Lecture et limites de l’asymétrie | Fisher ajusté calculé par pandas ; pas de diagnostic automatique de normalité |
| S025 | Projet R, [p.adjust](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/p.adjust.html) | Holm et comparaisons multiples | Algorithme Python local testé à la main ; R non installé, papier original non revendiqué comme lu |
| S026 | Seaborn, [pairplot](https://seaborn.pydata.org/generated/seaborn.pairplot.html) | Relations par paires et hue | Trois variables ciblées ; pas de preuve causale |

Le workshop officiel n’a pas été fourni ou retrouvé. Le notebook 05 est créé selon les notions demandées, sans revendiquer une consultation du support CESI. Les unités et ambiguïtés restent celles du dictionnaire et du sujet transmis.
