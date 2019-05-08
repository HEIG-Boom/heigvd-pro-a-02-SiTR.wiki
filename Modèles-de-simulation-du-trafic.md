## Intelligent Driver Model
Nous utilisons le modèle de simulation Intelligent Driver Model (IDM) pour calculer l'accélération qu'une voiture va choisir en fonction de paramètres extérieurs (voiture de devant) et de variables propre au controlleur.

Les variables à définir sont les suivantes :
- v0 : vitesse désirée [m/s]
- T : temps d'écart entre les véhicules [s]
- a : accélération maximum [m/s^2]
- b : décélération confortable [m/s^2]
- δ : exposant d'accélération - souvent fixé à 4
- s0 : distance minimum [m]
- longueur du véhicule [m]

L'accélération est calculée ainsi :

![Calcul de l'accélération](https://wikimedia.org/api/rest_v1/media/math/render/svg/c10d790fe496492d0595f5f454238f98f9bf7ae4)

![Calcul de la distance dynamique désirée](https://wikimedia.org/api/rest_v1/media/math/render/svg/6d98267e28d17ceda456c9305fd6021fd526dbc4)

### Conduite prudente / agressive
les variables à définir dans l'IDM nous permettent de représenter une conduite plus ou moins agressive :
- *"careful drivers drive at a high safety time headway T"*
- *"aggressive ("pushy") drivers are characterized by a low T in connection with high values of v0, a, and b"*

Voir : [http://www.mtreiber.de/trafficSimulationDe_html5_2016_06_29/IDM.html](http://www.mtreiber.de/trafficSimulationDe_html5_2016_06_29/IDM.html)

### Véhicules pilotés par des humains
L'Intelligent Driver Model n'est pas par défaut adapté à la simulation de conducteurs humains, cependant il peut être modifié pour le devenir :

*"Since the IDM has no explicit reaction time and its driving behavior is given in term of a continuously differentiable acceleration function, the IDM describes more closely the characteristics of semi-automated driving by adaptive cruise control (ACC) than that of a human driver. However, it can easily be extended to capture human aspects like estimation errors, reaction times,or looking several vehicles ahead (see Chapter 12)"* -- Traffic Flow Dynamics : Data, Models and Simulation

Malheureusement, le Human Driver Model semble trop compliqué à implémenter comme l'atteste Arne Kesting un des créateur du modèle : [Implementation of Human Driver Model](https://github.com/movsim/movsim/issues/1).

Comme alternative, nous pouvons ajouter de l'aléatoire à la fonction d'accélération pour arriver à une version simplifiée du Human Driver Model. Voir : [The Intelligent Driver Model with Stochasticity - New intelligent Driver Model with Stochasticity](https://reader.elsevier.com/reader/sd/pii/S2352146517302880?token=200E239183E3F22559C47438FD5AB29F47593F12DC51D29032F4D0FA57AE6D419DBA2BF571744FCFA0453C751C6321D0)

### Sources
Traffic Flow Dynamics : Data, Models and Simulation par Martin Treiber et Arne Kesting, chapitre 11 et 12

[Congested Traffic States in Empirical Observations and Microscopic Simulations](https://arxiv.org/pdf/cond-mat/0002177.pdf)

[https://en.wikipedia.org/wiki/Intelligent_driver_model](https://en.wikipedia.org/wiki/Intelligent_driver_model)

[http://www.mtreiber.de/trafficSimulationDe_html5_2016_06_29/IDM.html](http://www.mtreiber.de/trafficSimulationDe_html5_2016_06_29/IDM.html)

[Microscopic Modeling of Human and Automated Driving: Towards Traffic-Adaptive Cruise Control](http://tud.qucosa.de/api/qucosa%3A24070/attachment/ATT-0/)
