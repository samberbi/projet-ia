# Revue visuelle des figures de l'audit

Revue effectuée après l'exécution réussie de `01_Audit_Donnees.ipynb` ; horodatages et liste des PNG dans `verification_etape_03.json`.

Treize figures de fond ont été examinées dans une planche de contrôle : histogramme/boxplot des amplitudes, corrélation de manque entre dates, courbe calendaire, grille des dix boxplots RH, trois barres de complétude, cinq matrices Missingno et heatmap des manquants RH. La grille des boxplots RH a aussi été ouverte en résolution complète pour vérifier les libellés et les échelles.

Les titres, axes et repères sont présents ; aucun graphique n'est vide ou cassé. Les variables quantitatives ont leurs propres échelles, le revenu est explicitement en INR/mois selon CESI, les amplitudes sont en heures et la courbe de manque en pourcentage. Les repères mensuels évitent 261 libellés superposés dans les matrices de badgeage.

Les matrices des fichiers sans manque sont naturellement pleines. Les manquants isolés peuvent être peu visibles lorsque 4 410 lignes sont réduites à une image ; les comptes exacts par colonne et la liste des valeurs brutes restent dans les tableaux. Une couleur ou une résolution de figure ne remplace pas ces contrôles.

Les PNG sont dans `results/figures/audit/`. `contact_sheet.png` est une planche de travail, pas une quatorzième analyse. Les treize fichiers de fond sont vérifiés par lecture PNG dans le script, en complément de cette revue visuelle.
