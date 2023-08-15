
## 1.	Introduction : 
Objectif du projet : L'objectif principal de ce projet est de développer un système de gestion pour une entreprise de location de voitures et motos. Ce système doit permettre aux employés et au patron de gérer efficacement le stock de véhicules, y compris les détails des réservations. Il devrait également permettre au patron de gérer différents aspects tels que l'ajout ou la suppression de véhicules, l'enregistrement des locations et des ventes, et l'ajout de promotions.
Contexte du projet : L'entreprise est une petite entreprise de location de voitures et motos. Elle possède 30 places de parking pour les voitures et 20 places pour les motos. Actuellement, la gestion du stock de véhicules et des détails des réservations se fait manuellement, ce qui est inefficace et sujet à des erreurs. En outre, le patron souhaite avoir plus de contrôle sur les activités de l'entreprise, notamment la possibilité d'ajouter ou de supprimer des véhicules, d'enregistrer les locations et les ventes, et d'ajouter des promotions.
Description du cahier des charges : Dans ce cahier de charge on décrira les différentes étapes nécessaires pour atteindre l’objectif du projet. 

## 2.	Spécifications fonctionnelles :
Description du problème : L'entreprise de location de voitures et de motos souffre d'une gestion manuelle inefficace de son inventaire et de ses réservations. Le processus actuel est lourd, sujet à des erreurs et prend beaucoup de temps. Cela entraîne également des difficultés pour le patron à superviser les opérations de l'entreprise, notamment la mise à jour de l'inventaire, le suivi des locations et des ventes, et l'ajout de promotions.
L'inventaire est actuellement suivi sur papier, ce qui entraîne des erreurs potentielles dans le recensement des véhicules disponibles. De plus, le suivi des réservations de clients et des transactions de ventes est également manuel, ce qui rend difficile la vérification de la disponibilité et la coordination des réservations. Enfin, il n'y a pas de moyen systématique d'ajouter ou de suivre les promotions en cours, ce qui rend difficile l'offre de ces avantages aux clients.
Dans l'ensemble, le système actuel est inefficace et a un impact négatif sur les opérations de l'entreprise, sa productivité et son service client.
Pour résoudre ce problème, l'entreprise a besoin d'un système de gestion automatisé. Cela permettrait un suivi plus précis et plus efficace de l'inventaire, une gestion simplifiée des réservations et des ventes, et la possibilité pour le patron d'ajouter et de suivre les promotions. De plus, un système automatisé réduirait la charge de travail manuelle pour les employés, améliorant ainsi leur productivité.



Sources de données : Les véhicules sont enregistrés par cette application un par un et le tout est enregistré dans un fichier JSON pour sa réutilisabilité.
Gestion de l’inventaire : 
Le système doit permettre de consigner toutes les voitures et les motos de l'entreprise, y compris leur modèle, leur marque, leur année de fabrication, leur statut de disponibilité et toute autre information pertinente. Les employés doivent pouvoir ajouter, modifier et supprimer des éléments de l'inventaire.
Réservation et ventes :
Le système doit permettre aux clients de réserver des véhicules en ligne. Les employés doivent pouvoir consulter les réservations, confirmer ou annuler des réservations et enregistrer les ventes.
Gestion des promotions : Le système doit permettre au patron d'ajouter et de suivre les promotions. Les clients doivent pouvoir voir les promotions disponibles lors de la réservation d'un véhicule.

Rapports : Le système doit être capable de générer des rapports sur les ventes, les réservations, l'état de l'inventaire et l'efficacité des promotions. Ces rapports aideront le patron à prendre des décisions éclairées sur la gestion de l'entreprise.

Sécurité : Le système doit garantir la sécurité des informations des clients et de l'entreprise. Il doit y avoir des mesures pour empêcher l'accès non autorisé et assurer la confidentialité des informations.










## 3.	Architecture du système :
### Fichier main.py: 
Il s'agit du fichier d'entrée du programme qui est exécuté pour démarrer l'application. Il contient le code principal qui fait appel à d'autres modules et classes pour effectuer certaines tâches. Ce fichier contient également la logique de menu de l'application.
### Fichier classes.py :
Il s'agit du fichier de définition des classes qui contient les classes Vehicule et Parking.
### stock.json : Il s'agit probablement du fichier dans lequel les véhicules en stock sont stockés sous forme de données JSON.
### vendu.json : Il s'agit probablement du fichier dans lequel les véhicules vendus sont stockés sous forme de données JSON.
### credentials.json : Ce fichier contient probablement les identifiants et les mots de passe des utilisateurs enregistrés pour l'application.

## 4.	Gestion de projet
### Ressources humaines :  Ce projet est proposé dans un cadre de projet de classe.
Projet et Cahier des charges élaborés par Salmi Siwar.
### Échéancier : Dans ce projet, nous adopterons une méthode qui permet de travailler un projet de la Programmation Orientée Objets, afin d'améliorer notre efficacité et la qualité des résultats obtenus.

•	**Classe Vehicule (3jours):** Codage de cette classe qui contient :
-	les attributs (type_vehicule,marque, modele, numero_chassis,prix, promotion_appliquee) 

•	**Classe Parking (7jours) :** Codage de cette classe qui comporte :
-	les attributs (voitures, motos) 
-	les méthodes (vendre_vehicule(), ajouter_vehicule(), supprimer_vehicule(), afficher_stock(), chercher_vehicule_par_chassis(), modifier_vehicule(), afficher_vehicule(), enregistrer_vehicules_json(), importer_vehicules_json(), appliquer_promotion())

•	**credentials.json (1 jour) :** Choix des logins et mot de passes pour l’accès du patron et des simples employés vu qu’ils n’ont pas les même droits. 



## 5.	Contraintes techniques
Outils et Environnements :
Python : utilisé comme le langage de programmation pour le développement du projet.
VSCode : environnement de travail.

## 6.	Validation 
Critère de validation : Toutes les fonctionnalités du menu sont opérationnelles et exécutables. 

## 7.	Risque et Limitation 
Risque : Les logins et les mots de passes sont juste très accessibles aux utilisateurs vu qu’il n’y a pas une base de données bien organisée
Limitation : En cas d’ajout d’autres types de véhicules autre que les voitures et les motos cette application ne sera pas apte de fonctionner correctement ou de les enregistrer.
 
## 8.	Conclusion
Récapitulation : 
Au terme de ce projet, j’ai réussi à concevoir un système de gestion de parking efficace et fonctionnel, utilisant les principes de la programmation orientée objet en Python et la manipulation de données JSON. J’ai acquis une meilleure compréhension des concepts clés, renforcé nos compétences en programmation et appris à résoudre des problèmes pratiques. Bien qu'il y ait des opportunités pour des améliorations et des extensions, ce projet a été une expérience précieuse pour le développement de mes compétences en informatique.
