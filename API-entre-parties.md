L'avancement sur le projet se fait sur trois fronts : les contrôleurs et les véhicules, la carte et les routes et l'interface.

Chacune de ces parties a des dépendances sur les autres. Voici les interfaces qu'elles doivent proposer.

### Modèle
Pour `SettingsWindow` :
- Méthode fournissant la liste des scénarios.
    - Done : enum `Scenario`
- Méthode fournissant la liste des contrôleurs.
    - Done : enum `VehicleControllerType`
- Méthode fournissant la liste des comportements possibles pour les véhicules.
    - Done : enum `VehicleBehaviour`
- Méthodes permettant de lancer la boucle principale et de la stopper.
    - Done : `startLoop()` et `stopLoop()`
- Setter pour le `deltaT` (pour les boutons de décélération et d'accélération).
    - Done : `setDetaT()`, (`getDeltaT()` et `getDefaultDeltaT()`)

### Vehicles and controllers
- Méthode fournissant la distance à partir du début de la `Lane`.
    - Done : `getPosition()`
- Méthode fournissant la vitesse du véhicule.
    - Done : `getSpeed()`
- Méthode fournissant le temps d'attente moyen du véhicule.
    - Done : `getWaitingTime()`
- Méthode fournissant le nombre d'accidents du véhicule.
    - Done : `getAccidents()`
- Méthodes fournissant la position en coordonnées du véhicule.
    - Done : `getGlobalPosition()`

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
    - Pour le background (routes et fond dessinés une seule fois) : `getBackgroundSimulationPane()`
- Méthodes fournissant la largeur et la hauteur de la zone de simulation.
    - Done : `getMapWidth()`
    - Done : `getMapHeight()`
- Passage des choix de l'utilisateur dans la fenêtre de paramètres à travers le constructeur de `Simulation`.