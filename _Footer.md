# 1. Configuration des formes dans iRVision
Pour configurer les formes dans iRVision, suivez les étapes suivantes :

* Créer un processus de vision
* Aller dans le menu iRVision Setup et sélectionner Créer un processus de vision.
* Sélectionner 2D Single-View Vision Process ou 2D Multi-View Vision Process selon l'application.
* Définir l'Offset Mode (Fixed Frame Offset ou Tool Offset) selon les besoins​R-30iB_Plus_iRVision_2D….
* Définir les outils de localisation (Locator Tools)

* Sélectionner un outil de détection des formes comme GPM Locator Tool (Geometric Pattern Matching).
* Placer la pièce sous la caméra et utiliser la fonction Snap pour capturer une image de référence​R-30iB_Plus_iRVision_2D….
* Ajuster les paramètres de détection Définir les seuils de reconnaissance (contraste, tolérance de position, échelle, etc.).
* Ajuster les paramètres de DOF (Degrees of Freedom) comme l’orientation et l’échelle​R-30iB_Plus_iRVision_2D….
* Enregistrer et tester la configuration

* Valider la détection des formes en exécutant VISION RUN_FIND sur un échantillon de test.
* Vérifier si la reconnaissance est stable avant d'intégrer la solution dans le programme du robot​R-30iB_Plus_iRVision_2D….
# 1. Comment sont traites les diffrenents formes ?
iRVision utilise plusieurs méthodes pour identifier et traiter les différentes formes des objets :

Correspondance de motifs géométriques (GPM - Geometric Pattern Matching)

Reconnait les formes basées sur un modèle enregistré.
Fonctionne bien pour les objets ayant une forme stable et bien définie​R-30iB_Plus_iRVision_2D….
Recherche de contours

Détecte les formes en analysant les contours d’un objet dans l’image.