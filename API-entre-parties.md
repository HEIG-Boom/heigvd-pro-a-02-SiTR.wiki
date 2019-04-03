L'avancement sur le projet se fait sur trois fronts : les contrôleurs et les véhicules, la carte et les routes et l'interface.

Chacune de ces parties a des dépendances sur les autres. Voici les interfaces qu'elles doivent proposer.

### Modèle
- Méthode fournissant la liste des scénarios.
- Méthode fournissant la liste des contrôleurs.

### Vehicles and controllers
- (Dans `Lane` ou `Road` ??) Méthode fournissant les coordonnées du véhicule.
- Méthode fournissant la distance à partir du début de la `Lane`.

### Map
- Méthode fournissant la vitesse maximale de la route donnée.
- Méthode retournant la voie actuel d'un véhicule.
- Méthode indiquant si il existe une voie sur la gauche d'une voie.
- Méthode indiquant si la voie sur la gauche du véhicule et libre ou non.
- Méthode permettent à un véhicule de demander à changer de voie.

### GUI
- Méthode fournissant la zone de simulation, sur laquelle la carte et les véhicules doivent être dessinés.
- Méthodes fournissant la largeur et la hauteur de la zone de simulation.
