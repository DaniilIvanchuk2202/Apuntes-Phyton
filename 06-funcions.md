---
title: Programació estructurada (funcions)
description: Funcions
weight: 6
icon: material/function-variant
---

# Funcions

![funcions](images/funcio-small-quadrat.jpg){ align=right }

Una funció és un codi que de bones a primeres no s'executa, sinó que només s'executa quan es crida. Té diverses _funcions_ (o sigui, serveix per a diverses coses):

- **Reutilització**: Poder invocar aquest codi des de diferents llocs del programa, de manera que no l'hem de repetir. Seria l'equivalent a prémer el botó vermell del calaix.
- **Donem nom** al que fa aquest fragment de codi, cosa que, encara que només la cridem un cop, pot fer que **el programa s'entengui més** (llegibilitat).
- **Organització**: divideix problemes complexos en peces petites (de forma general a això en podem dir també **modularitat**)

A més a més, un aspecte clau de les funcions és que:

- La funció pot rebre **arguments**, amb els quals treballa (i que, per tant, poden fer que la funció actuï de forma diferent cada cop que la crides). Els arguments serien com les peces de plàstic que es posen dins el calaix.
- la funció pot **retornar** un valor. Seria com el que surt imprès per sota.

Un exemple típic: en diversos llocs del programa haig de fer una conversió de graus Fahrenheit a Celsius.

Així estaria fet sense funció. Fixa't com repetim codi:

```py
temp1 = 77
celsius1 = (temp1 - 32) * 5 / 9
print(celsius1)

temp2 = 95
celsius2 = (temp2 - 32) * 5 / 9
print(celsius2)

temp3 = 50
celsius3 = (temp3 - 32) * 5 / 9
print(celsius3)
```

Fixa't com queda si definim una funció a la qual li passem com a argument la temperatura en Fahrenheit, i retorna el valor en Celsius:

```py
def fahrenheit_to_celsius(fahrenheit):
  return (fahrenheit - 32) * 5 / 9

print(fahrenheit_to_celsius(77))
print(fahrenheit_to_celsius(95))
print(fahrenheit_to_celsius(50))
```

Per tant, de forma general, les funcions es defineixen així:

```py
def nom_funcio(arg1, arg2, ...):
    # anar fent coses
    return valor # no és obligatori que una funció retorni un valor
```

Com veus, una funció pot tenir diversos arguments. I quan li passem valors, aquests poden venir d'expressions. Exemple:

```py
def suma(a, b):
    return a + b

i=3
j=5
print(suma(1, 2)) # 3 (o sigui: primer es crida suma, i el resultat es passa a print)
print(suma(1, i)) # 4
print(suma(i, j*3)) # 18
```

Per descomptat, una funció pot cridar altres funcions!:

```py
def suma(a, b):
    return a + b

def multiplica(a, b):
    result=0
    for i in range(a):
        result = suma(result, b) # multiplica crida a suma
    return result

n=3
m=2
resultat=multiplica(n, m)
print(f"{n}*{m}={resultat}") #3*2=6
```

Aquí tens més informació oficial sobre la definició de funcions: <https://docs.python.org/3/tutorial/controlflow.html#defining-functions>

## Retorn de múltiples valors

No es poden retornar múltiples valors tal qual a Python. Però la sintaxi de Python per a tuples quasi pot fer semblar que sí. Fixa't:

```py
def divEntera(num, div):
    quocient = num // div
    residu = num % div
    return quocient, residu 
        # crea una tupla; també podríem fer una llista amb [quocient, residu]
        # no cal posar els parèntesis per definir una tupla, com a (quocient, residu)

numerador = int(input("Introdueix el numerador: "))
denominador = int(input("Introdueix el denominador: "))

quo, res = divEntera(numerador, denominador) # d'això se'n tiu "tuple unpacking"

print(f"{numerador} dividit per {denominador} dóna {quo} i residu {res}")
```

Les tuples [s'expliquen aquí, dins de seqüències](04-sequencies.md#tuples-tuple).

## Arguments amb nom, i arguments amb valor per defecte

Python ≥ 3.8 accepta arguments amb nom (anteriorment, només arguments posicionals).

Si t'hi fixes, en la funció `suma` de l'exemple anterior:

```py
def suma(a, b):
    return a + b

print(suma(2, 3)) #5
```

El que passa és el següent: crido la funció `suma`, amb dos arguments (`2` i `3`), que s'assignen correlativament a les variables indicades a la declaració de la funció (`a`, que passa a valdre `2`, i `b`, que passa a valdre `3` en aquesta crida i execució de la funció).

Algunes funcions poden tenir un valor per defecte assignat a un argument. Normalment els arguments amb valors per defecte es posen al final de la llista d'arguments. A més, quan cridem la funció, podem posar nom als arguments. Això pot servir per augmentar la legibilitat del codi, i també per referirn-nos només a certs arguments dels opcionals.

Exemple de tot plegat:

```py
def create_user(username, email, password, is_admin=False):
    pass # o el que sigui que hagi de fer la funció

# Using positional arguments can be confusing
create_user("jpepita", "pepita@example.com", "secret123", False)

# Using named arguments is much clearer
create_user(username="pepita", email="pepita@example.com", password="secret123", is_admin=False)
```

Quan una funció té ***diversos*** arguments opcionals (o sigui, amb valor per defecte), anomenar-los en la crida agafa especial sentit:

```py
def log(message, level="INFO", file=None):
    if file:
        with open(file, 'a') as f:
            f.write(f"[{level}] {message}\n")
    else:
        print(f"[{level}] {message}")


log("System started")
log("Error occurred", level="ERROR")
log("Debugging info", level="DEBUG", file="debug.log")
```

!!! note
    
    Fixa't, a més, que en una crida pots barrejar arguments posicionats amb arguments anomenats

Aquí tens més informació sobre arguments amb valors per defecte i crides amb arguments anomenats ([_keyword arguments_](https://docs.python.org/3/glossary.html#term-keyword-argument)): <https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions>

## Indicar els tipus de variables amb anotacions (_type hinting_)

Ajuda molt i redueix la possibilitat d'errors, especificar els tipus de variables a les funcions. D'això en fan cas els IDE i els _static type checkers_ (o sigui, Python no en fa cas de per sí). Ho podem indicar tant pels arguments com pel valor retornat, amb aquesta sintaxi:

```py
def sum_two_numbers(a: int, b: int) -> int:
   return a + b
```

Aquí tens més informació sobre el [_type hinting_ amb anotacions](https://docs.python.org/3/glossary.html#term-function-annotation)

## Documentació amb docstrings

Hi ha formes estàndard de documentar el codi, que implica que es pot generar documentació automàticament (amb [pydoc](https://docs.python.org/3/library/pydoc.html)), o ser aprofitada pels IDE per mostrar ajuda sobre tipus, funcions...

Normalment es fa amb un comentari multilínia just al principi de l'objecte que volem documentar:

```python
def suma(a, b):
    """
    suma arguments a + b
    """
    return a+b
```

La string immediatament al principi el que fa és assignar-se a la propietat `__doc__` de l'objecte, i és la que s'utilitza per documentar funcions o classes.

Això: 

```python
def say_hello(name):
    print(f"Hello {name}, is it me you're looking for?")

say_hello.__doc__ = "A simple function that says hello... Richie style"
```

És equivalent a això:

```python
def say_hello(name):
    """A simple function that says hello... Richie style"""
    print(f"Hello {name}, is it me you're looking for?")
```

Aquí hi ha molta més explicació: [Documenting Your Python Code Base Using Docstrings](https://realpython.com/documenting-python-code/#documenting-your-python-code-base-using-docstrings)

## Funcions anònimes (lambda)

Són funcions normalment petites i anònimes, típicament per ser definides en arguments d'altres funcions que esperen una funció a l'argument (com l'argument `key` de `list.sort()`, o ). [A l'apartat de seqüències](04-sequencies.md#ordenar-una-llista) pots veure millor a què es refereix això.

De forma genèrica es defineixen així: `lambda arguments : expressió`, on arguments és una tupla d'arguments, i expressió és el que es retorna a partir dels arguments.

Exemple:

```py
x = lambda a, b, c : a + b + c
print(x(5, 6, 2)) # 13
```

Exemple amb [`map()`](https://docs.python.org/3/library/functions.html#map):

```py
l = [1, 2, 3]
l2 = list(map(lambda i : i*2, l)) # [2, 4, 6]
```

## Desempquetar tuples i diccionaris com a arguments

No ho explico, però sàpigues que, [com bé s'indica aquí](https://stackoverflow.com/questions/2921847/what-do-double-star-asterisk-and-star-asterisk-mean-in-a-function-call):

```py
def add(a, b):
    return a + b

values=(1, 2) # una tupla
s = add(*values) # desempaqueta la tupla

values = {'a': 1, 'b': 2} # un diccionari
s = add(**values) # equivalent to add(a=1, b=2)
```

Fins i tot, poden barrejar-se:

```py
def sum(a, b, c, d):
    return a + b + c + d

values1 = (1, 2)
values2 = {'c': 10, 'd': 15}

s = add(*values1, **values2) # equivalent to s = sum(1, 2, c=10, d=15).
```

Finalment, també es poden utilitzar per declarar funcions que puguin acceptar múltiples paràmetres. No ho desenvolupo, està explicat [al mateix post de stackoverflow](https://stackoverflow.com/questions/2921847/what-do-double-star-asterisk-and-star-asterisk-mean-in-a-function-call).
