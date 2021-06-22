# Débuts difficiles
Il a fallut, dans un premier temps, découvrir les bibliothèques utiles au projet :  
- celle pour l'audio,  
- celle pour la carte SD.  

J'ai donc importé les exemples fournis par ST utilisant ces deux bibliothèques pour voir les possibilités. Ensuite, il a fallut importer ces bibliothèques au sein d'un même projet. Et là.. Catastrophe. L'interface utilisateur de STMCube, datant du Moyen-Age (vous sentez que STMCube m'a fait perdre les nerfs ?), ne propose pas de bouton "Add library" comme sur de nombreux IDE. Au bout de 15h de travail, pas moyen de faire fonctionner les deux bibliothèques en même temps via des inclusions de dossiers. Heureusement, le prince charmant Saša m'a délivré en partageant son projet qu'il a réussi à faire fonctionner (en le créant à partir de zéro de ce que j'ai compris puis en reprenant le travail de Rémi B. sur la bibliothèque audio). À ce moment là, on est à 5 jours du possible premier rendu.

# Création des fonctions de lecture/écriture
Maintenant que je peux commencer à coder, je m'attaque à la création des fonctions qui me permettront de mettre en forme des fichiers WAVE dans la carte SD.  
J'utilise le format WAVE pour plusieurs raisons :  
- pas de compression  
- permet une haute qualité audio  
- facilité de création et de lecture  
- lisible sur tous les supports

Un inconvénient serait possiblement la taille du fichier créé pour avoir une bonne qualité audio, mais la carte SD que je possède a une capacité de 32 Go donc ce n'est clairement pas un problème.  

En argument de ces fonctions, j'utilise un pointeur vers la structure [Sample](https://github.com/thomasmong/Looper/wiki/Structures#sample), ce qui me permet de pouvoir gérer plusieurs enregistrements et fichiers à la fois.  

# Métronome
Puisque le but principal de ce projet est de pouvoir faire de la musique, j'ai pensé intéressant de mettre à disposition un métronome donc on peut faire varier le rythme à partir d'un potentiomètre. Par chance, il y en a deux sur la carte, le premier étant réservé au réglage du volume de sortie. Pour faciliter la mise en place des enregistrements pour constituer le son, un enregistrement commence au début d'une mesure. L'utilisateur doit donc appuyer sur le bouton d'enregistrement juste avant le début de la mesure. Cela permettra d'obtenir une boucle qui ne se décalera jamais dans le temps.  
Je créé donc une tâche dont le temps d'attente dépend d'une variable globale commandée par le potentiomètre droit.  
Le métronome fait clignoter des leds sur chaque temps et produit aussi un son sur le haut-parleur (qui se désactive grâce au jumper). Une autre tâche est lancée pour gérer le DAC.