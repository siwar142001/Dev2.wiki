# 1.Animaux:
class Animal:
    def __init__(self, nom, habitat):
        self.nom = nom
        self.habitat = habitat
        self.tete = True
        self.corps = True
        self.membres = True
        

    def __str__(self):
        return(f"{self.nom} est un animal qui habite dans {self.habitat}. Il a une tête, un corps et des membres.")

class Herbivore(Animal):
    def __init__(self, nom, habitat,reg_alimentaire='herbivore'):
        super().__init__(nom, habitat)
        self.reg_alimentaire=reg_alimentaire 
        
class Carnivore(Animal):
    def __init__(self, nom, habitat,reg_alimentaire='carnivore'):
        super().__init__(nom, habitat)
        self.reg_alimentaire=reg_alimentaire        
        
class Habitat:
    def __init__(self, nom):
        self.nom = nom
    
    def __str__(self):
        return f"{self.nom}"
        
       
h=Habitat('Les champs')    
lapin = Herbivore("Lapin", h)
print(lapin)

![image](https://github.com/siwar142001/Dev2/assets/72788299/0128b197-60db-4db6-ba06-85db912cda91)


![image](https://github.com/siwar142001/Dev2/assets/72788299/ba876168-7c3e-45b7-bbe9-22c897625249)



# 2. Classe

class Classe :
    def __init(self,nb):
        self.nb=nb  #nombre de personne 

class Dossier :
    def __init__(self,nom,prenom,age,adresse,etat_civil,n_tel):
        self.nom=nom 
        self.prenom=prenom
        self.age=age
        self.adresse=adresse
        self.etat_civil=etat_civil
        self.n_tel=n_tel
    def __str__(self):
        ch="coordonnées de la personne:{}{}il a {}son addresse est : {} son état civil {} son numero de telephone{}".format(self.nom,self.prenom,self.age,self.adresse,self.etat_civil,self.n_tel)   
        return ch
    
class Personne :
    def __init__(self,dossier):
        self.dossier=dossier
    def __str__(self):
        return Dossier. __str__(self)

     
class Professeur(Personne):
    def __init__(self)  :
        super().__init__()
        
class Eleve(Personne):
    def __init__(self,dossier,matricule) :
        super().__init__(dossier)
        self.matricule=matricule 
        
    def __str__(self):
        ch=Personne.__str__(self.dossier)+str(self.matricule)
        return ch
        
dossier1=Dossier("Salmi","Siwar",22,"Kraainem","celib",4234567)
print(dossier1)
#dossier2=Dossier("Monsieur","Le prof",40,"Wavre","Marié",2563658)
e1=Eleve(dossier1,"HE201969")
print(e1)

![image](https://github.com/siwar142001/Dev2/assets/72788299/354dd2ba-33ec-4014-a39d-11707b3b4c8e)

![image](https://github.com/siwar142001/Dev2/assets/72788299/093fc81a-28f4-4a90-bc31-c384a7b6164f)



# 3. Email
class Email :
    def __init__(self,adresse_emailEx,adresse_emailDestin, fichier_joint,titre="",text=""):
        self.adresse_emailEx = adresse_emailEx
        self.adresse_emailDestin=adresse_emailDestin
        self.fichier_joint = fichier_joint
        self.titre = titre
        self.text = text
    def __str__(self):
        return f"ce mail de {self.titre} contient {self.text} avec l'adresse mail {self.adresse_emailEx} contient le fichier joint{self.fichier_joint}"
        
class Fichier:
    def __init__(self,nom,extension):
        self.nom = nom
        self.extension =extension
    def __str__(self):
        return  f"{self.nom}.{self.extension}"
        
class AdresseMail:
    def __init__(self, chaine):
        self.chaine = chaine
    def __str__(self):
        return f"{self.chaine}"
    
class Destination(AdresseMail):
    def __init__(self, chaine):
        super().__init__(chaine)
    def __str__(self):
        return  AdresseMail.__str__(self)
        
class  Expéditeur(AdresseMail): 
    def __init__(self,chaine):
        super().__init__(chaine)
    def __str__(self):
        return  AdresseMail.__str__(self)

        
D=Destination("premierTest@example.com")
E=Expéditeur("DeuxièmeTest@example.com")
F=Fichier("file","txt")
EM=Email(D,E,F)
print(EM)


![image](https://github.com/siwar142001/Dev2/assets/72788299/65af80dd-c5b2-4c95-9aad-055055fa6d8d)

![image](https://github.com/siwar142001/Dev2/assets/72788299/6f91b0cd-fcf5-463f-8a02-b5c3c3b91b95)



