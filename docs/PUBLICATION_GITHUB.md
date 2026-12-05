# Publication GitHub demandée par l'utilisateur

L'utilisateur a explicitement demandé, à la fin de l'étape 5, un dépôt public « projet ia » sur son compte GitHub et le push du projet. Le nom de dépôt retenu est `projet-ia`, compatible avec une URL sans espaces. Compte authentifié vérifié : `samberbi`.

## Périmètre préparé

- Historique des étapes déjà versionnées, code réutilisable et tests.
- Notebooks exécutés, documentation, journaux et bibliographie.
- Résultats calculés des audits/nettoyages/badgeages et figures, avec les rapports de tests.
- Table annuelle `data/intermediate/employee_attendance_features.csv` et son schéma.

Les exclusions de sources complètes et du venv restent en place : `data/raw/`, les cinq tables nettoyées complètes, modèles et environnement ne sont pas ajoutés. Les notebooks et résultats contiennent des exemples et résumés des données générées ; la publication de ces résultats est maintenant demandée explicitement. Les instructions de récupération des fichiers CESI et de reproduction se trouvent dans le README.

L'accès GitHub utilise le gestionnaire de connexion Git déjà configuré, sans enregistrer de jeton dans un fichier ni dans l'URL du dépôt. Le contenu à pousser et l'historique sont examinés pour des fichiers de connexion et des motifs de secrets avant publication. Aucun push forcé ni modification d'un dépôt tiers n'est prévu.

L'état effectif, l'URL et la vérification du commit distant sont consignés à la fin de la publication dans le suivi du projet. Ce document décrit le périmètre ; il ne revendique pas une diffusion des CSV sources complets.

## Publication effectuée et contrôlée

- Dépôt public : https://github.com/samberbi/projet-ia.
- Branche `main` poussée, avec tout l'historique local des étapes précédentes ; suivi configuré sur `origin/main`.
- Commit des livrables et résultats : `ae8602350267233548351e0e60d6ee76baa2a795`. La présente documentation de contrôle est ajoutée ensuite, sans changement des livrables calculés.
- Vérification sans authentification de l'API publique : visibilité publique et présence du notebook, du rapport et du CSV annuel confirmées ; tête distante identique au commit local envoyé.
- CSV annuel relu depuis GitHub : SHA-256 identique au manifeste et au fichier local, `9179dd919bdc77844f349e8ecd8de99df5f0f0556d83f31335507ecb4b831145`.
- Examen du contenu versionné et de l'historique : aucun motif de secret connu détecté ; aucun fichier du venv ni CSV source complet ajouté. Ce contrôle ne prétend pas constituer une garantie universelle sur toute chaîne possible.
- `.gitattributes` conserve les octets des exports calculés afin que Git ne modifie pas leurs fins de ligne et n'invalide pas les empreintes enregistrées. Les espaces d'alignement générés par `pandas.info()` sont conservés.

Les 45 tests et l'exécution du notebook sont consignés dans `verification_etape_05.json`. Les deux figures ont été ouvertes et revues : titres, axes, unités et corrélations lisibles, constante exclue de la matrice et aucune représentation de la cible.

## Mise à jour de périmètre — étape 6

Le nouveau code, notebook et les rapports de fusion peuvent rejoindre le dépôt. Le consolidé `data/processed/humanforyou_merged.csv`, les matrices X/y, les identifiants/groupes et le manifeste/affectations de séparation restent locaux et ignorés par Git. Les contrôles individuels de `results/metrics/fusion/` restent aussi exclus. Les résumés publiables indiquent seulement les dimensions et comptes de stratification ; les exemples de valeurs du notebook concernent le développement.

La réservation du test s'applique prospectivement : aucune mise à jour publique des nouvelles affectations ni analyse de valeurs du test. Les sorties historiques déjà publiées lors des audits ne sont pas présentées comme n'ayant jamais exposé le jeu globalement.

## Mise à jour de périmètre — étape 7

Notebook exécuté, code, tests, documentation, figures et tableaux EDA de développement ajoutés au suivi public autorisé. Les sorties ne contiennent ni identifiants de test ni affectations. Les partitions et données complètes restent ignorées par Git, ainsi que les planches de revue locales. Aucun nouveau résultat analytique du test n’est publié.
