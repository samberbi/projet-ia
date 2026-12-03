# Journal des décisions techniques

Date d'ouverture : 3 décembre 2026. Une décision proposée reste distincte d'une décision appliquée.

| ID | Décision | Justification et alternatives | Statut / contrôle |
|---|---|---|---|
| T001 | Classification binaire : No=0, Yes=1 | Cible définie par l'énoncé ; aucune cible de régression fournie | Adoptée au cadrage ; encodage non exécuté |
| T002 | Préserver les sources et traiter localement | Reproductibilité, protection et demande explicite ; travailler sur des copies si nécessaire | Appliquée : lectures seules |
| T003 | Conserver EmployeeID pour les jointures, l'exclure des prédicteurs | L'identifiant n'est pas une caractéristique métier généralisable | Adoptée ; pipeline à réaliser |
| T004 | Investiguer les profils répétés et séparer par groupes | Évite la présence de profils apparentés dans plusieurs partitions ; déduplication automatique prématurée | Principe adopté ; définition et vérification à réaliser sans utiliser la cible pour construire les groupes |
| T005 | Ajuster les transformations apprises dans chaque partition d'apprentissage | Évite que validation et test influencent imputation, échelle, sélection ou rééquilibrage | Adoptée ; tests de pipeline à prévoir |
| T006 | Déclarer l'exploration globale antérieure au test | Des associations avec la cible ont déjà été consultées ; un test totalement inconnu ne peut être revendiqué | Adoptée et documentée dans le cadrage |
| T007 | Ne pas utiliser l'exactitude comme seul critère | Une règle « reste » atteint déjà 83,88 % ; rappel et précision nécessaires | Adoptée ; métrique principale encore à décider |
| T008 | Retirer les constantes des prédicteurs | Aucun pouvoir discriminant dans ces données ; conserver la valeur contractuelle comme référence si utile | Prévue, non exécutée |

Pour les prochaines décisions, consigner date, problème, options, choix, arguments, conséquences, vérification et éventuelle révision. Ne pas réécrire silencieusement une décision abandonnée.

## Étape utilisateur 2 — 3 décembre 2026

| ID | Décision | Justification et alternatives | Statut / contrôle |
|---|---|---|---|
| T009 | Réutiliser Python, Git et VS Code existants ; installer les paquets dans un venv autonome | Évite les installations système inutiles et les conflits avec le Python global | Appliquée ; `include-system-site-packages=false` |
| T010 | Utiliser les fichiers déjà fournis, confirmés CESI par l'utilisateur | Les cinq URLs CESI, sujet compris, redirigent vers la connexion ; ni contournement ni substitution Kaggle | Appliquée ; déclaration précise dans l'inventaire ; nouveau téléchargement non vérifié |
| T011 | Conserver le ZIP et extraire ses membres à l'identique dans raw | Préserve la source reçue et permet une vérification exacte ; pas de réécriture CSV | Appliquée ; liste des membres, CRC, SHA-256 et test octet pour octet |
| T012 | Enregistrer le kernel avec `--prefix .venv` | Maintient le kernel dans le projet et évite une inscription globale périmée | Appliquée ; réenregistrement nécessaire après recréation du venv |
| T013 | Conserver le nom pandas `Unnamed: 0` à cette étape | L'en-tête brut est vide ; le nom est attribué par le lecteur, pas présent dans le CSV | Appliquée ; comparaison des lecteurs corrigée après un premier échec |
| T014 | Figer les versions directes et conserver un verrou complet Windows | Reproduction et suivi des mises à jour ; le verrou peut comporter des dépendances propres à Windows | Appliquée ; requirements et rapport de versions |
| T015 | Centraliser le suivi actif dans le dossier autonome HumanForYou | Évite la dépendance aux fichiers parents et pièces jointes temporaires | Appliquée ; journaux dans docs, état et plan à la racine |
