# Journal des décisions éthiques

Date d'ouverture : 3 décembre 2026. Les décisions ci-dessous sont des engagements de cadrage ; leur mise en œuvre sera vérifiée au fil du projet.

| ID | Enjeu | Décision ou question | Contrôle prévu / état |
|---|---|---|---|
| E001 | Confidentialité et gouvernance | Traitement local ; aucune diffusion inutile des données | Sources uniquement lues localement à ce stade |
| E002 | Autonomie humaine | Orienter les résultats vers la prévention ; aucune décision individuelle défavorable automatisée | Vérifier les recommandations et la présentation finale |
| E003 | Équité | Justifier séparément l'usage de l'âge, du genre et de la situation matrimoniale pour prédire ou auditer | Choix encore ouvert ; examiner les écarts avec effectifs et incertitude |
| E004 | Transparence | Distinguer association, prédiction et causalité ; annoncer l'origine générée des données | Mention intégrée au cadrage ; vérifier les conclusions |
| E005 | Respect de la vie privée | Ne pas interpréter les badgeages manquants comme des fautes ni la présence comme une productivité | Vérifier les noms des variables, les traitements et les commentaires |
| E006 | Robustesse et responsabilité | Signaler les répétitions et l'exposition préalable aux données ; ne pas gonfler les performances | Protocole de séparation et limites à vérifier avant entraînement |
| E007 | Durabilité | Modèles simples en référence, expériences limitées et temps mesurés | Aucun entraînement lancé ; ne pas inventer de mesure carbone |

Cette grille s'appuie sur les sept exigences citées dans l'énoncé. Le référentiel ALTAI lui-même n'a pas encore été consulté dans ce projet. Aucune discussion d'équipe ni validation collective n'est inventée : lorsqu'un arbitrage collectif aura lieu, consigner les positions réellement exprimées et la décision prise.

## Étape utilisateur 2 — 3 décembre 2026

| ID | Enjeu | Décision appliquée | Preuve ou limite |
|---|---|---|---|
| E008 | Provenance et transparence | Déclarer le blocage d'authentification et la confirmation CESI donnée par l'utilisateur | L'inventaire ne revendique pas un téléchargement officiel automatique réussi |
| E009 | Minimisation de diffusion | Exclure les données et environnements de Git ; aucun dépôt distant | `.gitignore` ; aucun envoi à Kaggle ou autre service |
| E010 | Exactitude des traces | Distinguer date de collecte locale et date inconnue du téléchargement initial | Horodatages UTC explicites ; aucune date d'origine inventée |
| E011 | Sobriété technique | Conserver les logiciels déjà présents ; ne pas installer SHAP ni Imbalanced-learn | Installation limitée au venv et aux dépendances nécessaires |

Le dossier de travail se trouve dans l'espace OneDrive préexistant de l'utilisateur. La synchronisation OneDrive n'a pas été modifiée et n'est pas assimilée à une garantie d'absence de synchronisation distante.
