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
