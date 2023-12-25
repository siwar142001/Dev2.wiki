# Cahier des charges
## 1.	Introduction : 
### Contexte du projet :
 L'entreprise est une petite entreprise de location de voitures et motos. Elle possède 30 places de parking pour les voitures et 20 places pour les motos. Actuellement, la gestion du stock de véhicules et des détails des réservations se fait manuellement, ce qui est inefficace et sujet à des erreurs. En outre, le patron souhaite avoir plus de contrôle sur les activités de l'entreprise, notamment la possibilité d'ajouter ou de supprimer des véhicules, d'enregistrer les locations et les ventes, et d'ajouter des promotions.

### Objectif du projet : 
L'objectif principal de ce projet est de développer un système de gestion pour une entreprise de location de voitures et motos. Ce système doit permettre aux employés et au patron de gérer efficacement le stock de véhicules, y compris les détails des réservations. Il devrait également permettre au patron de gérer différents aspects tels que l'ajout ou la suppression de véhicules, l'enregistrement des locations et des ventes, et l'ajout de promotions.

### Intervenants :
-	Le client, Monsieur Aire
-	 Siwar Salmi
-	Les personnes qui utiliseront l’application (les employés de Mr. Aire)

### Cible/Utilisateurs :
Les personnes qui utiliseront cette application seront notre client Monsieur Aire et ses employés de la concession.

## 2.	Demandes fonctionnelles :

### Description du problème : 
L'entreprise de location de voitures et de motos souffre d'une gestion manuelle inefficace de son inventaire et de ses réservations. Le processus actuel est lourd, sujet à des erreurs et prend beaucoup de temps. Cela entraîne également des difficultés pour le patron à superviser les opérations de l'entreprise, notamment la mise à jour de l'inventaire, le suivi des locations et des ventes, et l'ajout de promotions.
L'inventaire est actuellement suivi sur papier, ce qui entraîne des erreurs potentielles dans le recensement des véhicules disponibles. De plus, le suivi des réservations de clients et des transactions de ventes est également manuel, ce qui rend difficile la vérification de la disponibilité et la coordination des réservations. Enfin, il n'y a pas de moyen systématique d'ajouter ou de suivre les promotions en cours, ce qui rend difficile l'offre de ces avantages aux clients.

Dans l'ensemble, le système actuel est inefficace et a un impact négatif sur les opérations de l'entreprise, sa productivité et son service client.
Pour résoudre ce problème, l'entreprise a besoin d'un système de gestion automatisé. Cela permettrait un suivi plus précis et plus efficace de l'inventaire, une gestion simplifiée des réservations et des ventes, et la possibilité pour le patron d'ajouter et de suivre les promotions. De plus, un système automatisé réduirait la charge de travail manuelle pour les employés, améliorant ainsi leur productivité.

Sources de données : Les véhicules sont enregistrés par cette application un par un et le tout est enregistré dans un fichier JSON pour sa réutilisabilité.

## Gestion du Stock :

Les employés auront la possibilité de consulter le stock actuel de voitures et motos, y compris les détails tels que le type, le numéro de châssis, la marque, le modèle, la couleur, le nombre de portes, le kilométrage, le carburant, le prix en euro, et le statut de location ou de vente.
Le patron pourra effectuer les opérations suivantes :

•	Ajouter un nouveau véhicule en spécifiant ses caractéristiques.

•	Supprimer un véhicule du stock.

•	Modifier les détails d'un véhicule existant.


## Gestion des promotions : 

Le patron pourra ajouter des promotions, spécifiques à la marque et au modèle des voitures. Cela pourrait inclure des réductions de prix, des offres spéciales, etc.

## Gestion des Transactions :

Le patron aura la possibilité d'enregistrer les locations de véhicules, y compris les détails du client et la durée de location.
Le patron pourra également enregistrer les ventes de véhicules, en spécifiant les détails du client et le montant de la vente.

## Rapports : 

Les employés et le patron auront la possibilité de générer des rapports sur le stock actuel, les locations, les ventes et l'efficacité des promotions.

## Sécurité et Gestion de l'Accès : 

L'accès à la plateforme sera différencié entre les employés et le patron. Les employés auront un accès en lecture seule, leur permettant de consulter le stock actuel sans la possibilité de modification. Le patron, en revanche, aura un accès complet, lui permettant de réaliser toutes les opérations nécessaires.

## 3.	Contraintes du Projet :

Le développement du système de gestion pour l'entreprise de location de voitures et motos peut être soumis à certaines contraintes qui doivent être prises en considération pour assurer la réussite du projet.

•	 Contraintes Temporelles : Le respect des délais est crucial pour le client. Des contraintes temporelles strictes peuvent être imposées par des facteurs tels que des événements saisonniers ou des obligations contractuelles.

•	Contraintes Réglementaires : Respecter les lois et réglementations locales en matière de protection des données, de transactions commerciales, et d'autres aspects juridiques peut imposer des restrictions spécifiques.

•	Contraintes d'Évolutivité : Le système doit être conçu pour permettre des évolutions futures tout en maintenant la stabilité. Des contraintes liées à la flexibilité et à la maintenance doivent être prises en compte.

En mettant en œuvre ces fonctionnalités spécifiques, le système devrait répondre de manière optimale aux besoins de votre petite entreprise de location de voitures et motos, en améliorant la gestion du stock et des transactions tout en offrant des fonctionnalités spécifiques au patron pour un contrôle total.

## 4.	Charte Graphique / Ergonomie :

La conception visuelle et l'ergonomie de l'interface utilisateur joueront un rôle crucial dans l'efficacité et la convivialité du système. La charte graphique doit refléter l'identité de l'entreprise, avec des couleurs, des logos et des polices alignés sur sa marque. Pour garantir une expérience utilisateur optimale, il est essentiel de concevoir une interface intuitive, facilitant la navigation et l'interaction pour les employés et le patron.

## 5.	Enveloppe budgétaire

Le prestataire et le client ont conclu un accord budgétaire de 6000€ Hors TVA. Cette somme sera réglée via un système d’acomptes qui se feront au fur et à mesure de l’avancement du projet, ce qui laissera donc une garantie au client et un budget aux prestataires pour le bon déroulement de ce projet.

## 6.	Planification:

Le projet devra être réalisé dans un délai de 2 mois. Un calendrier détaillé, incluant les jalons importants, sera élaboré en collaboration avec l'équipe de développement.
Mois 1 :

•	Semaine 1-2 : Réunion de lancement du projet

•	Semaine 3-4 : Conception et planification détaillée

•	Semaine 5 : Approbation du cahier des charges

Mois 2 :

•	Semaine 1-2 : Développement

•	Semaine 3-4 : Test et débogage et Tests finaux et validation

•	Semaine 5 : Mise en production

•	Fin : Clôture du projet

