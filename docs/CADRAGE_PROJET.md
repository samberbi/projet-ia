# Cadrage — HumanForYou

Date : 3 décembre 2026. Statut : cadrage initial, avant les étapes techniques détaillées.

## 1. Besoin et objectif

HumanForYou, entreprise pharmaceutique située en Inde, souhaite comprendre les départs de ses salariés et identifier des pistes de fidélisation. Le contexte pédagogique annonce environ 4 000 salariés et 15 % de départs annuels.

Le travail poursuit deux objectifs complémentaires : identifier des caractéristiques associées aux départs et comparer des modèles capables d'estimer un risque de départ. Un résultat prédictif ne démontre pas qu'une intervention sur une caractéristique réduira les départs.

Le problème est une classification binaire supervisée : `Attrition = No` devient 0 et `Attrition = Yes` devient 1. Une observation correspond à un identifiant salarié. Les caractéristiques décrivent principalement 2015 et la cible indique un départ en 2016 selon l'énoncé. Cette chronologie devra être respectée et ses limites rappelées.

## 2. Périmètre et sources

Les données originales se trouvent dans `C:/Users/samyb/Downloads/` :

| Fichier | Rôle | Vérification préliminaire effectuée |
|---|---|---|
| general_data.csv | Caractéristiques RH et cible | 4 410 lignes, 24 colonnes |
| manager_survey_data.csv | Implication et performance | 4 410 lignes, 3 colonnes |
| employee_survey_data.csv | Satisfaction et équilibre de vie | 4 410 lignes, 4 colonnes |
| in_out_time.zip → in_time.csv | Horaires d'entrée | 4 410 lignes, identifiant et 261 dates |
| in_out_time.zip → out_time.csv | Horaires de sortie | 4 410 lignes, identifiant et 261 dates |

Les trois CSV ont les mêmes 4 410 identifiants uniques. Leur fusion préliminaire par `EmployeeID` donne 29 colonnes. La première colonne des badgeages est nommée `Unnamed: 0` et correspond aux identifiants salariés ; ce point a été vérifié.

L'énoncé précise que les données sont générées et issues d'un cas Kaggle. Le projet démontrera une démarche sur ce jeu ; il ne validera pas directement un usage dans une entreprise réelle.

Les originaux ne seront jamais modifiés. Les traitements seront locaux ; aucune transmission à un service externe n'est nécessaire. Les copies de travail et éventuels exports devront avoir une provenance documentée.

## 3. Constats préliminaires et conséquences

Ces constats proviennent de lectures et calculs réalisés dans la session précédente. Ils ne remplacent pas un audit reproductible dans le futur notebook.

- 711 départs et 3 699 non-départs, soit 16,12 % de départs. Une prédiction constante « reste » atteint 83,88 % d'exactitude : l'exactitude seule sera insuffisante.
- 111 cellules manquantes sur 110 lignes après fusion des trois CSV. Les colonnes concernées sont `NumCompaniesWorked` (19), `TotalWorkingYears` (9), `EnvironmentSatisfaction` (25), `JobSatisfaction` (20) et `WorkLifeBalance` (38).
- `EmployeeCount`, `Over18` et `StandardHours` sont constantes. Leur exclusion des prédicteurs est prévue. `StandardHours` peut rester une référence descriptive documentée ; `EmployeeID` reste une clé de jointure, pas un prédicteur.
- En comparant les caractéristiques sans valeurs manquantes, hors identifiant et cible, on trouve 1 470 groupes de trois profils identiques. La cible est identique dans chaque groupe. Cela ne prouve pas que les badgeages ou tous les champs manquants sont identiques.
- Les badgeages comprennent 12 dates entièrement vides. Les absences d'entrée et de sortie concordent ; aucune durée calculée n'est négative ou supérieure à 24 h.
- Les scores `PerformanceRating` observés sont seulement 3 et 4, malgré une échelle annoncée de 1 à 4.

La répétition des profils interdit de considérer les 4 410 lignes comme autant d'observations indépendantes sans investigation. Avant tout entraînement, il faudra définir les groupes à partir des caractéristiques, sans utiliser la cible pour les construire, puis empêcher qu'un groupe soit partagé entre apprentissage et évaluation. La conservation ou la réduction des répétitions devra être justifiée après examen des cinq fichiers.

## 4. Principes de validation

Le protocole détaillé sera fixé avant l'entraînement. Les pourcentages de séparation, graines aléatoires et critères de sélection ne sont pas encore arrêtés.

- Réaliser d'abord les contrôles structurels et les transformations déterministes nécessaires à la définition des observations et groupes.
- Réserver un ensemble de test par groupes et conduire l'EDA guidant les choix sur les données de développement.
- Ajuster les imputations, encodages appris, normalisations, sélections de variables et éventuels rééquilibrages uniquement sur les partitions d'apprentissage, dans les plis de validation.
- Utiliser une validation tenant compte des groupes ; stratifier la cible lorsque la méthode et les effectifs le permettent.
- Choisir les hyperparamètres et le seuil de décision sur le développement, puis figer la procédure avant le test final.
- Comparer les modèles à une référence naïve et examiner précision, rappel, F1, matrice de confusion et mesures fondées sur les scores, dont la précision moyenne (AP). La métrique principale sera choisie selon un compromis métier explicite.
- Examiner la calibration si les scores sont présentés comme des probabilités. Documenter la variabilité des résultats et les limites de l'échantillon.

Une analyse descriptive globale a déjà été réalisée avant ce cadrage, notamment des taux de départ par catégorie et par durée de présence. Le futur test ne pourra donc pas être présenté comme totalement inconnu depuis le début du projet. Cette exposition sera déclarée ; aucune optimisation ne devra ensuite utiliser le test réservé. Les fichiers couvrent une seule cohorte : une séparation interne ne constitue pas une validation sur une année future.

## 5. Badgeages : sens des variables

La différence entre sortie et entrée mesure une amplitude de présence, pas un temps de travail effectif. Les pauses ne sont pas connues. Une valeur absente ne sera pas assimilée automatiquement à une absence injustifiée : congés, jours non travaillés, déplacements et problèmes de badgeage restent possibles.

Des agrégats par salarié pourront être étudiés : moyenne et médiane des amplitudes, dispersion, nombre de paires valides et part de journées dépassant un seuil explicitement défini. Leur construction et leur intérêt devront être testés ; aucun indicateur ne sera ajouté pour augmenter artificiellement la performance.

## 6. Démarche pédagogique

Chaque étape produira une explication française accessible à un débutant : problème, notions, méthodes possibles, choix et justification, bibliothèques et fonctions, explication des blocs de code et des lignes difficiles, résultats calculés, lecture des tableaux et graphiques, erreurs réellement rencontrées, contrôles, limites et questions du jury avec réponses.

La reproductibilité signifie qu'une autre personne doit pouvoir relancer le travail à partir des mêmes sources, avec les versions et paramètres documentés, et retrouver les résultats dans les limites explicitées. Un pipeline regroupe les traitements pour les ajuster sur l'apprentissage et les appliquer de façon cohérente à la validation ou au test.

## 7. Éthique et durabilité

L'usage envisagé est une aide à l'analyse et à la prévention collective. Les scores ne doivent pas déclencher automatiquement une sanction ou une décision défavorable envers un salarié. Les variables personnelles comme l'âge, le genre et la situation matrimoniale appellent une justification distincte pour l'audit d'équité et pour la prédiction ; leur usage final reste à décider et à documenter. Leur retrait seul ne garantit pas l'absence de biais.

Les contrôles incluront confidentialité, minimisation des données, transparence, supervision humaine, écarts de performance entre groupes lorsque les effectifs le permettent et traçabilité des décisions. Les sept axes cités par l'énoncé serviront de grille : autonomie humaine, robustesse et sécurité, confidentialité et gouvernance, transparence, diversité et équité, bien-être environnemental et sociétal, responsabilité. Il s'agit ici d'un cadrage de projet, pas d'une certification de conformité juridique.

La sobriété reposera sur des modèles de référence simples, des recherches d'hyperparamètres limitées et des mesures de temps d'exécution. Aucune consommation énergétique ou empreinte carbone ne sera inventée à partir du seul temps de calcul.

## 8. Livrables et limites de la phase actuelle

Les livrables finaux sont un notebook principal `HumanForYou_Final.ipynb`, un document éthique, une bibliographie annotée et une présentation de 20 minutes. Le notebook devra être transmis la veille de la soutenance ; sa date n'est pas encore connue. L'envoi n'est pas réalisé par ce cadrage.

Cette phase produit uniquement le cadrage, le plan et les documents de suivi. Aucun entraînement, optimisation, sélection de modèle, application web, API ou infrastructure supplémentaire n'est engagé. L'environnement technique et les traitements détaillés attendent les instructions de l'utilisateur.
