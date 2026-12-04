# Colis Express

**Bases :** Cassandra + Neo4j. **Accent :** événements hors ordre, horloges.

**Contexte.** Un transporteur fictif achemine des colis entre 50 agences. Chaque scan (dépôt, transit, arrivée, livraison) produit un événement envoyé par un terminal dont l'horloge peut dériver.

**Fonctionnalités.**
- **F1** Événements de suivi dans Cassandra : une table par colis, une table par agence et par jour (dénormalisation guidée par les requêtes).
- **F2** Réseau des agences et des liaisons dans Neo4j ; itinéraire le plus court pondéré (Dijkstra).
- **F3** Suivi public d'un colis par son numéro.
- **F4** Détection des colis en souffrance (plus de 72 heures sans scan).

**Requêtes minimales.** 
- Q1 historique d'un colis ;
- Q2 colis arrivés dans une agence un jour donné ;
- Q3 itinéraire entre deux agences ;
- Q4 colis en souffrance ;
- Q5 agences de transit saturées.

**Distribution et cohérence.** Cluster Cassandra à 3 nœuds ; arrêt d'un nœud, `nodetool repair` au retour.

**Concurrence.** 
Événements arrivés hors ordre : comparer l'ordre par horodatage du terminal et par `timeuuid`, puis proposer une horloge de Lamport.

**Analytique.** 
Délai moyen par liaison, taux de livraison en moins de 48 heures, agences les plus centrales.

**Volume.** 50 agences, 500 000 colis, 3 millions d'événements.

**Pour aller plus loin.** Réacheminement automatique quand une liaison est coupée.
