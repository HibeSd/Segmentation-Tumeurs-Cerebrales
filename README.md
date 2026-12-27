IRM cérébrale : segmentation des tumeurs et mesure de leur volume
Mini-projet réalisé dans le cadre du module Traitement et analyse des images médicales
Cycle : Cycle Ingénieur – 2ème année
Établissement : SUPTECH Santé
Réalisé par : DAKI Salma, ADADI Nour et SAOUD Hiba
Encadré par : Pr. Sanbouli Hamza
Année universitaire : 2026–2027
1. Présentation du projet
Ce projet porte sur la segmentation automatique des tumeurs cérébrales à partir d'images d'imagerie par résonance magnétique (IRM). Il vise à détecter et délimiter les régions tumorales, estimer leur volume et comparer différentes méthodes de segmentation.

Deux approches principales sont étudiées :
- le seuillage de la séquence FLAIR, avec comparaison au seuillage automatique d'Otsu et à des traitements morphologiques ;
- la segmentation multiclasse par apprentissage supervisé avec l'algorithme Random Forest.
2. Objectifs
- Préparer et normaliser les images IRM.
- Détecter les régions tumorales à l'aide de différentes méthodes de segmentation.
- Améliorer les masques par des opérations morphologiques.
- Distinguer les trois régions tumorales avec Random Forest.
- Estimer les volumes tumoraux en cm³.
- Évaluer les résultats à l'aide du coefficient de Dice et de l'erreur volumétrique.
- Comparer les méthodes et identifier leurs limites.
3. Données utilisées
Les données proviennent de la tâche Task01_BrainTumour du Medical Segmentation Decathlon (MSD), issue du benchmark BraTS.

Le jeu de données contient 484 volumes IRM annotés dans le dossier imagesTr. Pour ce mini-projet, un sous-ensemble de 20 patients est utilisé :
Utilisation	Patients
Réglage des paramètres et apprentissage	BRATS_001 à BRATS_010
Évaluation	BRATS_011 à BRATS_020
Chaque patient dispose de quatre modalités IRM :
- FLAIR : utilisée notamment pour le seuillage et la détection de régions suspectes ;
- T1 : apporte un contraste anatomique ;
- T1ce : aide à repérer les tissus tumoraux rehaussés après injection du produit de contraste ;
- T2 : apporte des informations complémentaires, notamment sur les tissus riches en eau.
Les masques de référence contiennent quatre labels :
- 0 : fond / tissus non tumoraux ;
- 1 : œdème ;
- 2 : tumeur non rehaussée ;
- 3 : tumeur rehaussée.
Les fichiers sont au format NIfTI compressé (.nii.gz), organisés dans imagesTr et labelsTr.
4. Méthodologie
4.1 Prétraitement
Les volumes sont chargés avec NiBabel. Les quatre modalités sont séparées, puis les intensités sont normalisées par la méthode Z-score, pour chaque patient et chaque modalité. Un masque du cerveau est utilisé pour limiter le traitement aux voxels cérébraux.
4.2 Seuillage FLAIR
La séquence FLAIR normalisée est segmentée à l'aide d'un seuil fixe. Plusieurs seuils sont testés sur les dix premiers patients. Le seuil 1.0 est retenu pour la suite des expérimentations.
4.3 Seuillage automatique d'Otsu
La méthode d'Otsu calcule automatiquement un seuil à partir de l'histogramme des intensités. Elle est utilisée comme méthode de comparaison.
4.4 Traitements morphologiques
Deux variantes 3D sont étudiées pour améliorer les masques :
- Ouverture morphologique 3D : érosion suivie d'une dilatation, avec un voisinage de connectivité 1 ;
- Composantes connexes 3D : regroupement des voxels voisins et suppression des composantes contenant moins de 10 voxels.
Des traitements 2D supplémentaires sont également utilisés pour améliorer l'affichage de certaines coupes. Ils ne doivent pas être confondus avec l'évaluation de la segmentation volumétrique 3D.
4.5 Random Forest
Un modèle Random Forest est entraîné sur les patients BRATS_001 à BRATS_010 et évalué sur BRATS_011 à BRATS_020. Les quatre intensités IRM normalisées constituent les caractéristiques d'entrée.

Paramètres principaux :
- Nombre d'arbres : 100
- Profondeur maximale : 15
- Graine aléatoire : 42
- Pondération des classes : balanced
Le modèle prédit les classes 0, 1, 2 et 3, afin de distinguer l'œdème, la tumeur non rehaussée et la tumeur rehaussée.
5. Évaluation
Les performances sont évaluées à l'aide de deux indicateurs principaux.

Coefficient de Dice

Il mesure le recouvrement entre le masque prédit et le masque de référence. Il varie de 0 à 1 (ou de 0 % à 100 %).

Volume tumoral et erreur volumétrique

Le volume est calculé à partir du nombre de voxels et des dimensions physiques d'un voxel, puis exprimé en cm³. L'erreur volumétrique relative mesure l'écart entre le volume estimé et le volume de référence.
6. Résultats principaux
6.1 Choix du seuil
Sur les dix patients de réglage (BRATS_001 à BRATS_010), le seuil FLAIR 1.0 obtient le meilleur Dice moyen parmi les seuils testés : 69,49 %.
6.2 Comparaison des variantes de seuillage sur les patients d'évaluation
Traitement (seuil 1.0)	Dice moyen	Erreur volumétrique moyenne	Erreur volumétrique médiane
Sans filtrage	51,30 %	169,30 %	16,24 %
Ouverture morphologique 3D	55,49 %	83,60 %	17,10 %
Composantes connexes 3D	51,53 %	165,15 %	15,82 %
Dans cette expérience, l'ouverture morphologique améliore le Dice moyen et réduit l'erreur volumétrique moyenne. La médiane est toutefois légèrement plus élevée qu'avant filtrage.
6.3 Random Forest
Sur les dix patients d'évaluation, les Dice moyens par région obtenus avec Random Forest sont :
- Œdème : 32,63 %
- Tumeur non rehaussée : 20,13 %
- Tumeur rehaussée : 36,70 %
L'erreur volumétrique moyenne rapportée pour Random Forest est de 491,14 %, avec une médiane d'environ 143,46 %. Les résultats sont notamment affectés par des faux positifs et des surestimations de volume.
6.4 Interprétation
Dans l'échantillon étudié, le seuillage FLAIR présente de meilleurs résultats globaux que Random Forest selon les indicateurs comparés dans le rapport. Les patients BRATS_012 et BRATS_013 présentent toutefois des erreurs importantes, notamment parce que leurs volumes tumoraux de référence sont faibles.

Ces résultats sont expérimentaux et ne permettent pas de conclure à une fiabilité clinique.
7. Technologies utilisées
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- NiBabel
- SciPy
- scikit-image
- scikit-learn
8. Exécution du notebook
Le notebook est prévu pour être exécuté dans Google Colab.
1. Ouvrir le fichier Segmentation_Tumeurs_Cerebrales2 (3)(1).ipynb dans Google Colab.
2. Exécuter les premières cellules pour télécharger et extraire le dataset Task01_BrainTumour.
3. Vérifier que les dossiers imagesTr et labelsTr sont accessibles au chemin utilisé dans le notebook.
4. Exécuter les cellules dans l'ordre, de haut en bas, afin de charger les données, effectuer la segmentation et calculer les métriques.
Dépendances Python principales :
pip install nibabel numpy pandas matplotlib scipy scikit-image scikit-learn
9. Limites et perspectives
L'étude porte sur un sous-ensemble de 20 patients : les résultats ne peuvent donc pas être généralisés à eux seuls. Le seuillage dépend uniquement de l'intensité FLAIR, tandis que Random Forest exploite les intensités des quatre modalités sans intégrer explicitement le voisinage spatial ou la forme des régions.

Les perspectives proposées sont l'utilisation d'un plus grand nombre de patients, l'amélioration du masque cérébral, l'ajout de caractéristiques spatiales, l'adaptation des paramètres morphologiques aux petites lésions et l'exploration de méthodes d'apprentissage profond telles que U-Net.
10. Références
1. Antonelli, M., Reinke, A., Bakas, S. et al. (2022). The Medical Segmentation Decathlon. Nature Communications, 13, 4128. https://doi.org/10.1038/s41467-022-30695-9
2. Menze, B. H., Jakab, A., Bauer, S. et al. (2015). The Multimodal Brain Tumor Image Segmentation Benchmark (BRATS). IEEE Transactions on Medical Imaging, 34(10), 1993–2024. https://doi.org/10.1109/TMI.2014.2377694
Projet académique – Traitement et analyse des images médicales – SUPTECH Santé
