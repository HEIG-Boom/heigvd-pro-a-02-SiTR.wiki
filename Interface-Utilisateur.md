Pour le développement de notre interface graphique en swing, nous allons utiliser le constructeur mit à disposition dans IntelliJ.

Nous avons trouvé une petite démonstration de l'utilisation de cet outils sur Youtube à l'adresse suivante :

https://www.youtube.com/watch?v=5vSyylPPEko

Après quelques recherche, nous avons décidé d'utiliser le GridBagLayout car il nous permet d'obtenir facilement un résultat semblable à notre mockup. Notre décision s'est basée sur les exemples de ce site web :

https://examples.javacodegeeks.com/desktop-java/swing/java-swing-layout-example/

Suite au développement de la fenêtre de paramètres sur IntelliJ, nous obtenons ce résultat :

![Fenêtre de paramètres](img/prototype_settings_window.png)

Comme l'image le montre, l'interface est très ressemblante à la maquette proposée. Cependant, nous avons remarqué que l'outil d'IntelliJ propose une solution statique pour notre fenêtre. C'est-à-dire que lorsque l'on ajoute un contrôleur, il faut retourner dans l'outil d'IntelliJ afin de modifier le nombre de lignes de contrôleurs proposées.

Pour ces raisons, nous avons décidé que l'outil d'IntelliJ nous servirait de prototype et que l'interface utilisée par le programme serait refaite "à la main".

Pour le faire : <https://www.geeksforgeeks.org/java-awt-gridbaglayout-class/>

Peut-être pas : <https://intellij-support.jetbrains.com/hc/en-us/community/posts/206757989-GUI-Designer-Where-I-will-find-the-generated-code->