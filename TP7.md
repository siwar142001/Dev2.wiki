from math import *

class Fraction:
    """Class representing a fraction and operations on it

    Author : V. Van den Schrieck
    Date : October 2021
    This class allows fraction manipulations through several operations.
    """

    def __init__(self,num=0, den=1):
        """This builds a fraction based on some numerator and denominator.

        PRE : la valeur de num et den
        POST : affect self.num et self.den
        """
        self.num=num
        self.den=den
    

    @property
    def numerator(self):
        return self.num
    @property
    def denominator(self):
        return self.den

# ------------------ Textual representations ------------------

    def __str__(self) :
        """Return a textual representation of the reduced form of the fraction

        PRE : self ou objet
        POST : chaine de caracteres sous forme de num/den
        """
        ch="{}/{}".format(self.num,self.den)
        return ch

    def as_mixed_number(self) :
        """Return a textual representation of the reduced form of the fraction as a mixed number

        A mixed number is the sum of an integer and a proper fraction

        PRE : self.den != 0
        POST: Returns the mixed number as a string
        """
        try:
            a = self.num // self.den
            b = self.num % self.den
            ch= 'The mixed number is {} and {}/{}'.format(a, b, self.den)
        except  ZeroDivisionError :
            print ("La variable den est égale à 0.")
        return ch 
    
      

    
# ------------------ Operators overloading ------------------

    def __add__(self, other):
        """Overloading of the + operator for fractions

         PRE : other.den != 0   and   self.den != 0
         POST : objet de type float = la somme de self et other
         """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        try:
            num = a*d + c*b
            den= b * d
            n= num / den
        except ZeroDivisionError :
            print ("La variable denom est égale à 0.")
        
        return n         #Fraction(num,den)


    def __sub__(self, other):
        """Overloading of the - operator for fractions

        PRE : other.den != 0   and   self.den != 0
        POST : objet de type float = la somme de self et other
        """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        try:
            num = a*d - c*b
            den= b * d
            n = num / den
        except ZeroDivisionError :
            print ("La variable denom est égale à 0.")
        return n #Fraction(num,den)

    def __mul__(self, other):
        """Overloading of the * operator for fractions

        PRE : other.den != 0   and   self.den != 0
        POST : objet de type float 
        """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        try:
            num = a * c
            den = b * d
            n = num / den
        except ZeroDivisionError :
            print ("La variable denom est égale à 0.")
        return n         #Fraction(num,den)# ON PEUT EGALEMENT retourner une fraction

    def __truediv__(self, other):
        """Overloading of the / operator for fractions

        PRE : self and other must be a non-zero Fraction
        POST : Retourne le résultat de la division sous forme d'une nouvelle fraction
        """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        try:
            num = a * d
            den = b * c
            n = num / den                           
        except ZeroDivisionError :
            print ("une division sur 0 a été effectuée !")
        return n  


    def __pow__(self, other):
        """Overloading of the ** operator for fractions

        PRE : ?
        POST : Retourne le résultat de l'exponentiation sous forme d'une nouvelle fraction
        """
        a = self.num 
        b = self.den 
        
        try:
            n= other.num / other.den
            num = a ** n
            den = b ** n 
            result = num / den
        except ZeroDivisionError :
            print ("une division sur 0 a été effectuée !")
        return result  
    
    def __eq__(self, other) : 
        """Overloading of the == operator for fractions
        
        PRE : ?
        POST : Retourne True si les fractions sont égales, False sinon 
        
        """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        try:
            n1 = a / b
            n2 = c / d
            
        except ZeroDivisionError :
            print ("une division sur 0 a été effectuée !")
        return n1 == n2 # return true or False  
        
    def __float__(self) :
        """Returns the decimal value of the fraction

        PRE : self.den != 0
        POST : renvoie le resultat de la fraction en float 
        """
        a = self.num 
        b = self.den 
        try:
            n1 = a / b
        except ZeroDivisionError :
            print ("une division sur 0 a été effectuée !")
        return n1 # return true or False  
    
# TODO : [BONUS] You can overload other operators if you wish (ex : <, >, ...)



# ------------------ Properties checking  ------------------

    def is_zero(self):
        """Check if a fraction's value is 0

        PRE : ?
        POST : Retourne True si la valeur de la fraction est 0,
        """
        return self.__float__()==0


    def is_integer(self):
        """Check if a fraction is integer (ex : 8/4, 3, 2/2, ...)

        PRE : ?
        POST : Retourne True si la fraction représente un entier
        """
        return type(self.__float__())==int

    def is_proper(self):
        """Check if the absolute value of the fraction is < 1

        PRE : ?
        POST : Retourne True si la valeur absolue de la fraction est inférieure à 1
        """
        return abs(self.__float__())<1

    def is_unit(self):
        """Check if a fraction's numerator is 1 in its reduced form

        PRE : self.den != 0
        POST : Retourne True si le numérateur de la fraction, après réduction, est égal à 1,
        """
        num = self.num 
        den = self.den 
        c = gcd(num, den)
        num1 = num // c
        
        return num1==1 

    def is_adjacent_to(self, other) :
        """Check if two fractions differ by a unit fraction

        Two fractions are adjacents if the absolute value of the difference them is a unit fraction

        PRE : self.den et other.den  != 0 
        POST : si la valeur absolue de la soustraction de self par other est une fraction unitaire alors elle renvoie true 
        """
        a = self.num 
        b = self.den 
        c = other.num
        d = other.den
        
        num = a * d - c * b
            
        return abs(num) == 1

        #return  abs(self.__sub__(other)).is_unit()
    # la valeur absolue de la soustraction de self par other si la valeur est une fraction unitaire alors elle renvoie true 
    # si non False 

f1=Fraction(7,2)


f2=Fraction(3,15)


f3=Fraction(3,1)

print (f1,f2,f3)


print (f1+f2)


print(f1.as_mixed_number())   # renvoie la partie entiere + le reste de la div


print(f1-f2)


print(f1*f2)


print(f1/f2) 

print (f2**f3) 


print( f1 == f2) 


print ('float',f1.__float__())


print (f1.is_zero())


print (f1.is_integer())


print (f1.is_proper()) 

print (f1.is_unit())

print (f1.is_adjacent_to(f3)) 

