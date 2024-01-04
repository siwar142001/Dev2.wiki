

![image](https://github.com/siwar142001/Dev2/assets/72788299/f3587a0b-3993-4cec-978f-3be2161f7c1c)


# 2. Classe



![image](https://github.com/siwar142001/Dev2/assets/72788299/5ac774e2-2959-49e2-b60c-3edb12d0f789)



# 3. Email

![image](https://github.com/siwar142001/Dev2/assets/72788299/6e5923ab-126b-4acd-a77a-eac401327a0d)


# les points qui ont été modifié après le dernier passage d'évaluation suite a votre commentaire :

* Relation entre animal et habitat : Plutôt une aggrégation qu'une simple association, puisque l'habitat est une variable d'instance de l'animal.

* Implémentation de classe : Composition non implémentée (il faut un attribut avec une séquence d'"élèves" et un attribut "professeur" au minimum!

* Professeur et élèves : La relation avec le dossier est une composition => aggrégation forte avec cycle de vie lié. Il faut que le dossier soit créé dans le constructeur de l'objet aggrégeant (professeur et élève).

* Email : C'est mieux d'avoir une seule classe "AdresseMail" qu'une classe Destination et une classe Expéditeur. Du coup il y aura deux relations entre AdresseMail et Email.

* Fichier joint : Puisqu'il s'agit d'une composition, l'objet FichierJoint doit être créé dans le constructeur d'email.




