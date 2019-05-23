## Considérations sur la concurrence
### Acteurs et flux
Il a été clair depuis le début des recherches que nous avons effectuées que la performance fera partie des défis du projet.

En effet, représenter le monde réel, et spécialement dans le cas d'une microsimulation, demande beaucoup de ressources (voir citation ci-dessous). Il est donc naturel de vouloir rendre notre programme concurrent, afin de faire meilleure utilisation de nos ressources hardware. Cela ajoute cependant beaucoup de complexité dans un projet déjà plein d'inconnu.

_"From the reviewed traffic simulation applications we have found that microsimulation models for example can have issues with the use of computer memory [...] it is also important to note that even microscopic simulators with a limited system in terms of memory and CPU power can cope with extremely large networks, but these simulations would not run in real-time."_

Le Dr Jonas Chapuis nous a chaudement recommandé le [toolkit akka](https://akka.io/), afin de faire usage d'acteurs et de flux pour gérer la concurrence. Il serait cependant compliqué d'inclure de telles modifications de paradigme à un stage avancé du projet, et d'apprendre l'utilisation d'un tel toolkit.

En considérant toutes ces choses, et pour rester réalistes quant aux objectifs pour un projet de semestre, nous avons décidé, pour le moment en tout cas, de garder nos attentes initiales en matière d'échelle du programme. Les réseaux routiers que nous permettrons de représenter seront de petites tailles, et le nombre de véhicules sera donc adapté.

### Ne pas tout recalculer
[Conseils de M. Peña] Rechercher des méthodes pour alléger la simulation, en privilégiant les calculs qui amèneront de vrais changement dans la situation. (Étudier les frameworks de simulation existants.)