---
title: Objectes i classes (OOP)
description: Programació Orientada a Objectes (POO o OOP Object Oriented Programming)
weight: 22
icon: material/ufo-outline
---

# Objectes i classes (OOP)

![classe i objectes](images/classes-objectes-adwaita-white_outline.png)

En Programació Orientada a Objectes (OOP de les sigles en anglès), tenim que una **classe** és com el model o plantilla a partir del qual es fan les **instàncies**, o objectes.

Normalment, cada objecte tindrà unes **propietats** (variables d'instància) i sovint també uns **mètodes** o funcions (que a vegades es diu que són el seu comportament, però no sempre és aquesta la funció).

A més, algunes classes poden tenir variables i funcions **estàtiques**. Aquestes pertanyen a la classe i no a cadascun dels objectes d'aquella classe. Típicament són funcions i variables útils per treballar amb objectes d'aquella classe.

Sovint, les classes contenen un mètode **constructor**, que s'executa quan creem una instància de la classe (que admet arguments, normalment).

Dins la classe, observa que les funcions agafen sempre com a primer argument una variable (que per convenció anomenem `self`) que és una referència a l'objecte, de forma que podem accedir a les seves propietats i funcions.

Un bon exemple de classe relativament bàsica, i que il·lustra els conceptes anteriors:

```py
class Person:
    species = "Human" # propietat estàtica (de classe)

    def __init__(self, name, age=18): # El constructor
        self.name = name # propietat d'instància
        self.age = age
    
    def sayHi(self):
        print(self.getGreet())

    def getGreet(self):
        return (f"Hi, I'm a {self.species} {self.name} and I'm {self.age} years old.")
  

p1 = Person("Pepita", 36) # p1 ara és una instància de Person

print(p1.name)
print(p1.age)
print(p1.species)
p1.age += 1 # modifiquem una propietat de la instància de Person p1
p1.sayHi()
Person.species="Klingon" # modifiquem la propietat estàtica, que afecta a totes les instàncies
p1.sayHi()

p2 = Person("Kirk") # Això és una nova instància de Person
p2.sayHi() # sayHi() s¡executa sobre p2, no p1!
```

L'execució genera això:

``` { .text .terminal }
Pepita
36
Human
Hi, I'm a Human Pepita and I'm 37 years old.
Hi, I'm a Klingon Pepita and I'm 37 years old.
Hi, I'm a Klingon Kirk and I'm 18 years old.
```


Incloure el que diu respecte la comparació d'objectes [aquí](https://docs.python.org/3/library/stdtypes.html#comparisons)

![En construcció](../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)
