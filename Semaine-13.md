## Avancement
### Simulation
- Implémentation de différents comportements pour les véhicules arrivant en fin d'itinéraire.
- Adaptation pour permettre aux statistiques d'utiliser les données de la simulation.
- Travail sur la génération des véhicules à plusieurs points d'entrée de la carte.

### Véhicules et contrôleurs
- Les véhicules peuvent suivre des routes de type "arc de cercle".
- Travail sur le manque de précision des calculs.

### Carte et réseau routier
- Travail sur les liens entre les routes, permettant de détecter la fin d'un itinéraire, et d'en générer plusieurs.
- Nombre max. de véhicules par scénario.

### Statistiques
- Le module statistiques a été créé, tournant dans une thread annexe et permettant de lire les données de la simulation et d'effectuer des calculs.
- Possibilité d'enregistrer les statistiques en format CSV.

## Autre travaux
- Travail sur le rapport.
- Correction de bugs.
- Travail d'harmonisation du style et de la javadoc pour la première release.
- Travail sur les tests d'intégration pour la première release.