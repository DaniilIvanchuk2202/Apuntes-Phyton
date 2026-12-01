---
title: Seqüències o arrays
description: list, set, dictionary, tuple i range (i no array!)
weight: 4
icon: lucide/brackets
---

# Seqüencies (conjunts o llistes): `list`, `set`, `dictionary`, `tuple` i `range` (i no _array_)

![array](images/array-pexels-saidpexels-15855220-1200x616.jpg)

Quan volem desar molts elements en una sola variable, utilitzem alguna de les seqüències (tipus de variable) de Python que ho permeten, segons les nostres necessitats. 

A la majoria de llenguatges de programació, a la llista més bàsica d'elements se'n diu _array_. A Python, seria el tipus `list`, el més habitual.

```py
this_list = ["apple", "banana", "cherry", 23, True, ["patata", "ceba"]]
```

Les seqüències són **iterables**, el que, entre d'altres, implica que poden recórrer-se fàcilment amb [bucles](05-prog_estructurada.md#estructures-iteratives).

## Operacions comunes 

Operacions comunes (en les mutables i les inmutables):

Aquír resumeixo les operacions que es poden fer amb totes les seqüències. Als exemples, `s` és la seqüència:

- `x in s`: Retorna `True` si un element de `s` és igual a `x`. Per exemple, `"a" in "patata"` retorna True (i també, en el cas de `str`ings podem fer `"pa" in "patata"`), `4 in [1, 10, -6]` retorna `False`.
- `x not in s`: el contrari que l'anterior.
- `s` + `t`, sent `t` una altra seqüència **del mateix tipus**: concatenació.
- `s * n` o `n * s`, sent `n` un enter: repetir la llista `n` vegades (per exemple: `"abc" * 3` retorna `'abcabcabc'`, `[1, 2, 3] * 3` retorna `[1, 2, 3, 1, 2, 3, 1, 2, 3]`)
- `s[i]` sent `i` un enter: accés a l'element de la posició `i` (començant des de 0). `i` ha de ser un valor entre 0  i el número d'elements - 1 (veure `len()`), o també poden ser negatius, i aleshores comencen pel final (o sigui: `s[-1]` és com fer `s[len(s) - 1]`).
- `s[i:j]`: retorna una seqüència fragment (_slice_ en anglès) amb només els elements entre els índex `i` (inclòs) i `j` **exclòs**. O sigui:
    ```py
    thislist = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]
    print(thislist[2:5]) # ['cherry', 'orange', 'kiwi']
    ```
- `s[i:j:k]`: com l'anterior, però de `k` en `k` elements (no de 1 en 1, com a l'anterior, sinó de `k` en `k`)
- `len(s)`: retorna el número d'elements de `s`. 
- `min(s)`: retorna l'element menor de `s`. Atenció amb això: cal que els elements de la seqüència siguin comparables. `min("hola")` retorna `'a'`
- `max(s)`: retorna l'element major.

[Aquí](https://docs.python.org/3/library/stdtypes.html#common-sequence-operations) pots veure més detalls i notes sobre això.

## Llistes `list`

Tot i que l'apartat anterior resumeix bé el que podem fer, repeteixo aquí algunes coses, per a ampliar-ho.

Aquesta seria la més típica. En altres llenguatges s'anomena array. Un exemple, que il·lustra que cada element pot ser d'un tipus diferent (al contrari que a alguns altres llenguatges, com Java):

```py
thisList = ["apple", "banana", "cherry", 23, True, ["patata", "ceba"]]
```

Es defineix de forma immediata amb corxets (`[ ]`) i els elements separats per comes. Puc definir una llista buida per a ser omplerta amb `llista = []'`.

Cada element pot ser d'un tipus diferent. Fins i tot pot ser una col·lecció, com el `["patata, "ceba"]` anterior. De fet, aquesta seria la manera de definir una taula (o array bidimensional), com ara el que necessitaries per emmagatzemar un taulell d'escacs.

La llista és **ordenada**, el que significa que puc accedir als elements pel seu número d'índex. 

### Accés als elements

**El primer element té índex 0**. Hi accediria així: `thislist[0]`.

La longitud d'una llista s'obté amb `len()`. Així, si tinc la llista `thisList`, els índexs van des de 0 fins a `len(thisList) - 1`.

!!! bug

    És una font d'errors habitual equivocar-se amb els índexs dels elements. **Sempre van de 0 dins a longitud - 1**. Els típics errors són començar per l'1, o intentar accedir a l'índex igual a la longitud (o superior).

    ```pycon
    >>> llista=["patata", "ceba"]
    >>> print(llista[2])
    Traceback (most recent call last):
    File "<python-input-9>", line 1, in <module>
        print(llista[2])
              ~~~~~~^^^
    IndexError: list index out of range
    ```

Si utilitzo índexs negatius, comença pel final.

Puc obtenir fragments d'una llista, així: 

```py
thislist = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]
print(thislist[2:5]) # ['cherry', 'orange', 'kiwi']
``` 

!!! warning
    
    Fixa't que comença pel primer número i acaba amb l'anterior a l'últim número (semblaria que posant `thislist[2:5]` hauríem d'obtenir 4 valors: els d'índex 2, 3, 4 i 5. En canvi, obtenim els d'índexs 2, 3 i 4)

Si deixo algun dels extrems sense indicar, vol dir "des del principi" (com `thislist[:3]`) o "fins el final", com `thislist[3:]`.

Puc mirar si un valor està a una llista amb la paraula `in`:

```py
thislist = ["apple", "banana", "cherry"]
if "apple" in thislist:
  print("Yes, 'apple' is in the fruits list")
```

### Modificar la llista

La llista és **mutable**, el que vol dir que puc afegir-hi i treure'n elements. També admet elements duplicats (valors repetits, però no dos elements diferents amb el mateix índex!).

```py
thislist = ["apple", "banana", "cherry"]
thislist[1] = "patata"
print(thislist) # ['apple', 'patata', 'cherry']
```

Per **afegir elements al final**, utilitzem el mètode `append()`:

```py
thislist = ["apple", "banana", "cherry"]
thislist.append("orange")
print(thislist) # ['apple', 'banana', 'cherry', 'orange']
```

Nota la diferència entre la concatenació de llistes i afegir un element. Pel primer cas, necessitaríem definir una llista d'un element per després concatenar-la. En canvi, amb `append()`, l'afegim directament.

Puc **afegir elements a una posició determinada** amb insert(index, element):

```py
thislist = ["apple", "banana", "cherry"]
thislist.insert(1, "orange")
print(thislist) # ['apple', 'orange', 'banana', 'cherry']
```

Per ajuntar una llista amb una altra seqüència (no només llista, que això ja podria fer-ho amb el `+`), tenim `extend()`:

```py
thislist = ["apple", "banana", "cherry"]
thistuple = "kiwi", "orange" # o també ("kiwi", "orange"), però els parèntesis no calen per a definir una tupla
thislist.extend(thistuple)
print(thislist) # ['apple', 'banana', 'cherry', 'kiwi', 'orange']
```

Per **eliminar elements**, diverses formes:

- `remove(e)`: elimina **la primera ocurrència** de `e` a la llista. Exemple: `["apple", "banana", "cherry", "banana"].remove("banana")` retorna `["apple", "cherry", "banana"]`
- `pop(i)`: elimina l'element a la posició `i`. Si no indiquem índex, elimina l'últim element de la llista. Ex. `thislist.pop(1)` o  `thislist.pop()`.
- `del` és una _keyword_ que serveix per a eliminar un element. Exemple: `del thislist[0]`
- `clear()`: buida la llista (o sigui: la variable continuarà tenint una llista, només que sense elements; és diferent a que la variable sigui `None`). Exemple:

    ```pycon
    >>> thislist = ["apple", "banana", "cherry"]
    >>> thislist.clear()
    >>> type(thislist)
    <class 'list'>
    >>> thislist
    []
    ```

### Ordenar una llista

Python ens dóna ja un mètode immediat per ordenar una llista sense crear-ne una de nova: [`list.sort()`](https://docs.python.org/3/library/stdtypes.html#list.sort). 

Això de _no crear-ne una de nova_ és important per optimitzar memòria, sobretot si el contingut és gran.

Només utilitza el comparador `<` per ordenar. Això és rellevant quan la llista conté objectes comparables.

Podem passar-li arguments `key` i `reverse` (amb nom obligatòriament): `sort(*, key=None, reverse=False)`.

- `key`: especifica una funció utilitzada per extreure la clau de comparació de cada element. Per exemple, `key=str.lower` (per a cada element, aplicar-li la funció `str.lower()`, que en aquest cas només tindria sentit si els elements de la llista són strings). Si no n'especifiquem (el `None` per defecte), s'agafen els elements tal qual.
- `reverse`: si és `True`, l'ordre s'inverteix, és a dir, va de gran a petit.

!!! note

    Fixa't que modifica la seqüència, i que **no en retorna cap**. Per a obtenir una còpia ordenada, tenim el mètode [`sorted()`](https://docs.python.org/3/library/functions.html#sorted)

Amb [`sorted()`](https://docs.python.org/3/library/functions.html#sorted) podem ordenar altres seqüències, a part de llistes.

```pycon
>>> [2, 5, 0, -1].sort() # no retorna res perquè edita la llista sobre la que es crida
>>> sorted([2, 5, 0, -1]) # sí retorna la seqüència ordenada
[-1, 0, 2, 5]
>>> sorted("patata") # pot ordenar altres seqüències, no només llistes
['a', 'a', 'a', 'p', 't', 't']
```

L'ordenació és potencialment quelcom complex, i a la [documentació oficial](https://docs.python.org/3/howto/sorting.html) ho explica força. Per exemple, com ordenar segons diversos criteris (imagina: primer cognom, segon cognom, nom, edat...)

### _list comprehension_ i arrays 2D

_List comprehension_ és una forma de crear una nova llista a partir d'una original.

<code>new_list = \[<em>expression</em> for <em>item</em> in <em>iterable</em> if <em>condition</em>]</code>

On:

- `expression` és una expressió que genera el nou ítem, típicament fent quelcom amb `item`
- `item` és el nom de la variable que rebrà, a cada iteració, un ítem de la llista original (`iterable`)
- `iterable`: la llista original
- `condition`: condició a avaluar sobre `item` normalment. Si és `True`, s'avalua `expression` i se n'afegeix el resultat a la nova llista.

Exemples:

```py
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = [x for x in fruits if "a" in x] # una nova llista amb aquelles fruites que contenen una 'a' al seu nom
newlist = [x for x in fruits if x != "apple"] # aquelles que no són 'apple'
newlist = [x.upper() for x in fruits] # tots els elements, però en majúscules

newlist = [ 0 for i in range(10) ] # una llista inicialitzada amb deu 0

array2D = [[0 for c in range(cols)] for f in range(fils)] # una array 2D de mides fils × cols
```

Els dos últims exemples utilitzen l'iterable tipus `range` per inicialitzar llistes 1D i 2D amb valor `0`.

## Tuples (`tuple`)

Una tupla és una llista més simple que una `list`. Es declaren separant valors amb comes. No calen els parèntesis si no hi ha confusió possible (per exemple, sí pot haver confusió si vols posar una tupla com a argument d'una funció; **aleshores sí calen els parèntesis**)

Exemple:

```py
persona = "Pepita", 33, 1.68
print(persona) # ('Pepita', 33, 1.68)
```

Una tupla és

- **immutable** (no podem canviar-ne els valors, no podem afegir ni treure elements, un cop creada). 
- Sí poden haver **elements duplicats**.
- **ordenada**: accedim als elements amb la mateixa sintaxi que la llista (`persona[0]` retorna `'Pepita'`, en l'exemple anterior)
- Cada element pot ser de tipus diferent, com la llista.

Si volem crear una tupla d'un sol element, cal posar com a mínim una coma:

```py
this_tuple = ("apple", )
```

## Conjunts (`set`)

Un conjunt permet desar diversos valors en una variable. També és més limitat que una llista perquè:

- És **no ordenat**: no saps mai en quin ordre poden venir els elements
- **Cada element és inmutable** (no pot canviar), però el conjunt en sí **admet afegir-hi i treure'n elements**.
- **no admet duplicats**. Atenció perquè els valors `True` i `1` es consideren equivalents, i per tant podrien donar lloc a duplicats. El mateix passa amb `False` i `0`.
- Sí **admet valors de diferents tipus**, igual que `list`.

Exemple:

```pycon
>>> this_set = {"apple", "banana", "cherry", True, 1, 2}
>>> print(this_set)
{True, 2, 'apple', 'cherry', 'banana'}
```

## Diccionaris (`dict`)

Recorden a un JSON, en el sentit en que són un conjunt de clau → valor (una mica com un diccionari, on cada paraula (clau) té associat una definició (valor)). En PHP d'això se'n diu _array associativa_.

```py
this_dict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964,
  "colors": ["red", "white", "blue"]
} 
```

Podem accedir als valors amb la mateixa sintaxi que la llista, però utilitzant les claus enlloc dels números d'índex. Exemple: amb `this_dict["brand"]` obtenim `'Ford'`.

Els diccionaris són:

- **ordenats** (a partir de Python 3.7)
- **canviables**: poden modificar-se els valors

Per recórrer un diccionari, podem fer-ho així:

```py
d = {'x': 1, 'y': 2, 'z': 3}

for clau in d:
    print(clau, 'correspon a', d[clau])
```

És a dir: quan recorrem el diccionari, el que anem obtenint a la variable del `for` són les claus (no els valors). 

## Rangs (`range`)

Un rang genera una espècie de llista de nombres entre un valor inicial, un de final, seguint un valor de salt entre elements. Típicament s'utilitzen a bucles que volem que tinguin una variable que va augmentant de 1 en 1 (o de tant en tant).

El podem definir així:

- `range(n)`: nombres entre 0 i `n-1` (o `n` exclòs). Per exemple: `range(4)` conté els valors 0, 1, 2 i 3. Podem convertir un `range` a una `list` (amb `list(el_meu_rang)`). 
- `range(m, n)`: nombres entre `m` (inclòs) i `n` (exclòs). O sigui, `range(2, 3)` té només el `2`. Això té el següent sentit: si volem que el range tingui `x` elements, començant per `m`, el crearem amb `range(m, m+x)`.
- `range(m, n, s)`: com l'anterior, però amb un increment `s` entre valors (o sigui, per defecte l'increment és 1)

```py
>>> for i in range (2, 11, 3): print(i) # comença a 2, fins 11 (exclòs), de 3 en 3
2
5
8
```