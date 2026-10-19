# sign-language-cnn

-Objectif du projet: L'objectif est de développer un modèle capable de reconnaître les lettres de l’alphabet à partir d’images de mains (Sign Language). Le modèle doit apprendre à classifier chaque lettre en utilisant des images issues d’un dataset avec 26 classes (A à Z).

-Dataset et Preprocessing
Dataset : Sign Language hébergé sur Hugging Face : (dataset = load_dataset("NAM27/sign-language") (121769 images)

-Problème:les datasets Hugging Face sont stockés non en fichiers classiques mais encapsulés dans un objet Python ce qui ajoute un surcoût en temps pendant le preprocessing.

-Solution proposée: Redimensionnement des images à 128x128 pixels et ne prétraiter qu'une portion des images(1/10), et aussi l'utilisation d'un modèle pré-entraîné MobileNetV2.

-Instructions pour exécution
1. Ouvrir le fichier .ipynb dans google colab
2. Pour avoir un entraînement rapide, il faut utiliser le GPU. Pour cela, il faut aller dans la barre de menu en haut, cliquer sur "Runtime", sélectionner "Change runtime type",choisir GPU et relancer le notebook.
2. Dans Google Colab, cliquer sur l’icône dossier situé dans la barre de menu à gauche pour ouvrir 'Files' et uploader les fichiers .npz dans le répertoire content.
3. Après chargement des fichiers qui peut prendre quelques minutes à cause de la taille des fichiers, exécuter les cellules dans l’ordre.

