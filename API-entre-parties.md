L'avancement sur le projet se fait sur trois fronts : les contrôleurs et les véhicules, la carte et les routes et l'interface.

Chacune de ces parties a des dépendances sur les autres. Voici les interfaces qu'elles doivent proposer.

### Modèle
Pour `SettingsWindow` :
- Méthode fournissant la liste des scénarios.
- Méthode fournissant la liste des contrôleurs.

### Vehicles and controllers
- Méthode fournissant la distance à partir du début de la `Lane`.
    - Done : `getPosition()`

### Map
- Méthode fournissant la vitesse maximale de la route donnée.
- Méthode retournant la voie actuelle d'un véhicule. (Je pense plutôt que le véhicule devrait avoir un attribut Lane.)
- Méthode indiquant s'il existe une voie sur la gauche / la droite d'une voie.
- Méthode indiquant si la voie sur la gauche / la droite du véhicule et libre ou non.
- Méthode permettant à un véhicule de demander à changer de voie. (Retourne dans ce cas la nouvelle voie.)
- Méthode fournissant les coordonnées d'un véhicule à partir d'une distance en référence au début de la `Lane`.

### GUI
- Méthode fournissant la zone de simulation, sur laquelle la carte et les véhicules doivent être dessinés.
    - Done : `getSimulationPane()`
- Méthodes fournissant la largeur et la hauteur de la zone de simulation.
    - Done : `getMapWidth()`
    - Done : `getMapHeight()`