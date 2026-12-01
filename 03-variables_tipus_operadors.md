---
title: Variables, tipus, operadors
description: Indentació, comentaris, print i input
weight: 3
icon: material/variable
---

# Variables, tipus, operadors i assignacions

Una variable emmagatzema un valor o objecte. Això ens permet operar-hi després o fer-ne quelcom.

Python és un llenguatge dinàmicament tipat, el que significa que les variables no tenen tipus predefinit o declarat: cada cop que s'hi assigna un valor poden canviar de tipus.

```python
x = 4       # x is of type int
x = "Sally" # x is now of type str
print(x) 
```

!!! bug 
    
    Si t'hi fixes, no cal declarar explícitament la variable abans d'utilitzar-la per primer cop. Això pot ser una font d'errors, perquè si escrivim malament el nom d'una variable en assignar-la, això no generarà cap error per sí mateix.

Alhora, Python és fortament tipat. Això vol dir que no fa o intenta fer conversions de tipus automàticament (com sí fa PHP, per exemple).

## Tipus de variables

Els principals són aquests (i exemples d'assignació):

- Text: `str` (string)
    - `x = "Hello World"`
- Número: `int` (enter), `float` (amb decimals), `complex` (número complex)
    - `x=20`, `x=20.5`, `x = 3 + 1j`
- Seqüències: 
    - `list` (seqüència mutable d'elements): `x = ["apple", "banana", "cherry"]`
    - `tuple` (seqüència inmutable d'elements): `x = "apple", "banana", "cherry"`
    - `range` (seqüència inmutable de números). `x = range(0, 10)` (seqüència de números del 0 al 9)
    - En altres llenguatges, aquestes seqüències sovint s'anomenen _arrays_
    - S'amplia a [l'apartat específic de seqüències](04-sequencies.md)
- Conjunts: `set` i `frozenset`: `x = {"apple", "banana", "cherry"}` i `x = frozenset({"apple", "banana", "cherry"})`
- Booleà: `bool`: `x = True` (només pot tenir valors `True` o  `False`)
- binari: `bytes`, `bytearray`, `memoryview`, que no explico en aquests apunts. `bytes` s'explica a [persistència de fitxers binaris](21-persistencia.md#fitxers-binaris)
- tipus None: `NoneType`. Podem igualar una variable a `None` perquè "no tingui cap valor" (diferent a "que no s'hagi definit"), com ara `x = None`. Per comprovar si una variable té `None`, es recomana utilitzar `is` (`if x is None:`), pel que [s'explica aquí](https://stackoverflow.com/questions/14247373/python-none-comparison-should-i-use-is-or).

Podem saber el tipus de dades d'una variable amb la funció `type(var)`.

### :material-butterfly-outline: Conversió entre tipus (_casting_)

Podem convertir a (o forçar, en el moment de declarar) el tipus d'una variable. Mira què es comporta quan executem això a la consola de Python:

```
>>> x=1
>>> type(x)
<class 'int'>

>>> fx=float(x)
>>> type(fx)
<class 'float'>

>>> y=1.0
>>> type(y)
<class 'float'>
>>> y=1.6
>>> iy=int(y)
>>> iy
1
```

Fixa't que en passar d'un float (`y=1.6`) a un int, **el valor es trunca**, no s'arrodoneix.

Ara mira com passem de string a número (amb error quan intentem passar una string que NO pot ser un enter en base 10):

```
>>> sz='1.6'
>>> type(sz)
<class 'str'>
>>> iz=int(sz)
Traceback (most recent call last):
  File "<python-input-8>", line 1, in <module>
    iz=int(sz)
ValueError: invalid literal for int() with base 10: '1.6'
>>> fz=float(sz)
>>> fz
1.6
>>> type(fz)
<class 'float'>
>>> sz
'1.6'
```

En Python és important explicitar conversions de string a número quan rebem strings (perquè ho llegim de l'input, o d'un fitxer, o d'on sigui):

```py
edat = int(input("Introdueix la teva edat: "))
```

## :material-square-circle: Àmbit de les variables (_scope_)

Hi ha dos àmbits de visibilitat de les variables:

- **global**: Les variables a Python en general són globals, és a a dir: un cop definides en un punt, tothom pot accedir-hi (funcions, altres blocs de codi....).
- **local**: en canvi, les que **declares dins d'una funció**, es perden en sortir de la funció. Són d'àmbit local:

    ```py
    def f():
        # local variable
        s = "I love Geeksforgeeks"
        print("Inside Function:", s)

    # Driver code
    f()
    print(s) # NameError: name 's' is not defined
    ```

Això és el més bàsic. Hi ha alguns casos més que es poden tenir en compte, i també l'ús de la paraula clau `global`, que no explico aquí. Pots veure-ho per exemple [en aquesta pàgina](https://www.geeksforgeeks.org/python/python-scope-of-variables/).

!!! bug

    En general és millor acostumar-se a que les funcions treballin només amb allò que se'ls passa com a arguments, i no abusar de les variables globals

## :material-plus-minus: Operadors

Si tens dubte de l'ordre (precedència) en que s'avaluen els operadors, utilitza parèntesis a les expressions. O sigui: el típic `3 * 2 + 1` o `3 * (2 + 1)`. [Aquí](https://www.geeksforgeeks.org/python/precedence-and-associativity-of-operators-in-python/) pots veure'n l'ordre. 

### :material-plus-minus: Aritmètics

| operador | nom |
|---|---|
| `+` | suma (entr dos nombres) o  concatenació (entre dues cadenes, seqüències d'igual tipus). Veure [seqüències](04-sequencies.md).
| `-` | resta |
| `*` | multiplicació (entre dos nombres) o  concatenació (nombre * seqüència). Veure [seqüències](04-sequencies.md). Ex: `'abc' * 3` dóna `'abcabcabc'` |
| `/` | divisió (retorna un float) |
| `//` | divisió entera (quocient) |
| `%` | mòdul (o residu, de la divisió entera) |
| `**` | exponent (_elevat a_) |

!!! info

    Sempre es retorna `float` si algun dels operands ho és (igualment per als operadors `//` i `%`)

###  :material-equal: Assignació

A part del `=`, tenim uns operadors molt habituals que són "fer l'operació i assignar", que es construeixen a partir dels aritmètics i els bit-a-bit, amb un `=` al davant.

Per exemple: `x += 1` és equivalent a `x = x + 1`

Operador morsa (_walrus operator_). Python 3.8 va introduir un operador que permet assignar i alhora retorna el valor assignat (Javascript fa això sempre directament, per exemple).

```python
numbers = [1, 2, 3, 4, 5]
if (count := len(numbers)) > 3: # assigna a count i alhora utilitza per a l'expressió
    print(f"List has {count} elements")
```

### :material-greater-than-or-equal: Comparació

![comparació](images/comparacio-gdj-wolf-in-sheeps-clothing-9918994-outline.png){ title="llop o ovella? font: openclipart.org" }

Els operadors de comparació retornen un booleà (`True` o `False`).

Poden concatenar-se. Per exemple, `x < y <= z` és equivalent a `x < y and y <= z`.

| operador | significat |
|---|---|
| `<` | menor que  |
| `<=` | menor o igual que  |
| `>` | major que  |
| `>=` | major o igual que  |
| `==` | igual a   |
| `!=` | no igual a  |
| `is` | identitat, o sigui: `x is y ` retorna `True` si les dues variables es refereixen al mateix objecte (el que implica que tenen el mateix [`id()`](https://docs.python.org/3/library/functions.html#id)) |
| `is not` | no identitat |

Si una comparació no té sentit (com `>` en nombres complexos), es genera una excepció `TypeError`.

Els operadors de comparació es poden encadenar. Així, pots escriure...

```py
if a < b < c:
    # bloc de codi
```

...enlloc del que és habitual en altres llenguatges (que també pots fer en Python, és clar):

```py
if a < b and b < c:
    # bloc de codi
```

A més, això és més eficient perquè:

- els operands (o sigui, el que és operat pels operadors) només s'avaluen un cop
- Es curtcircuita l'avaluació: d'esquerra a dreta, si en algun moment es pot obtenir el resultat definitiu, s'atura la comparació i es retorna el resultat
- I algunes altres propietats, [explicades aquí](https://www.geeksforgeeks.org/python/chaining-comparison-operators-python/)

A més dels anteriors, tot i que no és estrictament un operador (perquè té diversos usos), la _keyowrd_ `in` es pot comportar com a operador en strings i col·leccions. Per exemple. `"gg" in "eggs"` retorna `True`. 

```py
txt = "The best things in life are free!"
if "free" in txt:
  print("Yes, 'free' is present.") 
```

Amb aquest ús, però a la inversa, tenim `not in`.

### :material-set-center: Lògics

Entre, o amb, expressions booleanes (que són `True` o `False`). Tenim:

- `and`
- `or`
- `not`

Exemple:

```python
edat = 5
pes = 15.3
if (edat == 5 and pes < 3):
    print("Sembla que pesa poc!")
```

Són operadors _curt-circuit_, el que vol dir que no s'intenten avaluar 

## :lucide-case-sensitive: Cadenes (_strings_) i formatat

Les cadenes de text [tipus `str`](https://docs.python.org/3/library/stdtypes.html#str) es poden definir amb cometes simples o dobles indistintament. Això pot ser útil quan alguna cadena ha de contenir una cometa simple o doble:

```python
print("It's alright")
print("He is called 'Johnny'")
print('He is called "Johnny"') 
```

Per definir cadenes multilínia, tenim tres cometes dobles (`"""`) o simples (`'''`):

```pycon
a = """Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt
ut labore et dolore magna aliqua."""
print(a)
```

Dit això, dins d'una cadena pot ser que haguem d'incloure cometes simples i dobles, i que haguem d'_escapar_ els caràcters, amb [el caràcter d'escapada `\`](https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences). Es fa així:

```pycon
>>> print("Say \"Hello\" to everyone!")
Say "Hello" to everyone!
```

El `\` pot servir per indicar més coses, a part d'una cometa literal. Per exemple, podem incloure un salt de línia amb `\n`. I, com el `\` té un significat especial dins d'una string, si volem posar-lo tal qual, ho fem amb `\\` (per exemple: `print('C:\\Program Files')`).

!!! note
    
    Internament, una string és com una llista (`list`) de caràcters Unicode, però inmutable

Això significa que podem accedir als caràcters amb la sintaxi de les `list`:

``` pycon
>>> s="Hola, món!"
>>> print(s[1])
o
```

Nota que els índexs comencen a 0 pel primer caràcter!

!!! warning

    Atenció, perquè al contrari que les `list`, no podem modificar el contingut d'una string directament. Si necessitem canviar un caràcter, hem de construir una cadena nova. Per exemple, si volem canviar el quart caràcter (`s[3]`) per una `i`, podríem fer: `s = s[:3] + 'i' + s[4:]`, i ens quedaria `Holi, món!`.

    També podem convertir la cadena a una `list` real, que sí és mutable: 

    ```pycon
    >>> s = list("Hello zorld")
    >>> s
    ['H', 'e', 'l', 'l', 'o', ' ', 'z', 'o', 'r', 'l', 'd']
    >>> s[6] = 'W'
    >>> s
    ['H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd']
    >>> "".join(s)
    'Hello World'
    ```

    Més tècnicament: una `str` és una seqüència inmutable. Més sobre això a l'[apartat de seqüències](04-sequencies.md).

    Més informació sobre altres formes de fer-ho, i quines són més eficients, en aquest post de stackoverflow: [Changing a character in a string](https://stackoverflow.com/questions/1228299/changing-a-character-in-a-string).

Per saber la longitud d'una cadena, utilitzem la funció `len(…)`:

```pycon
>>> s
'Holi, món!'
>>> len(s)
10
```

### Cadenes amb variables intercal·lades 

Sovint necessitem incloure dins una cadena el valor d'una o més variables. Això ho podem fer amb les cadenes definides amb el prefix `f` al davant, d'això se'n diu [`f-string`](https://docs.python.org/3/reference/lexical_analysis.html#formatted-string-literals).

Per exemple:

```py
nom="Pepita"
frase=f"Hola, {nom}!"
print(frase) #Hola, Pepita!
```

Dins de les claus hi podem posar en realitat qualsevol expressió, no només cal que sigui una variable.

```pycon
>>> who = 'nobody'
>>> nationality = 'Spanish'
>>> f'{who.title()} expects the {nationality} Inquisition!'
'Nobody expects the Spanish Inquisition!'
```

_(nota: [str.title()](https://docs.python.org/3/library/stdtypes.html#str.title) retorna la string posant la primera lletra de cada paraula a majúscula, i la resta a minúscules)_

També pots fer quelcom com això:

```pycon
>>> a = ["a", "b", "c"]
>>> print(f"List a contains:\n{"\n".join(a)}")
List a contains:
a
b
c
```

(és a dir: la string conté un salt de línia després de _contains:_ i a continuació utilitza la string `"\n"` (salt de línia) per unir els elements de la llista `a` en una sola string (això és el que fa `str.join(…)`))._

string.format() i d'altres mètodes, segons <https://docs.python.org/3/library/stdtypes.html#text-and-binary-sequence-type-methods-summary>

Una string té molts paral·lelismes amb les [`list`](04-sequencies.md#llistes-list), com podràs veure.

### Seqüències de bytes i altres prefixos

[Hi ha altres prefixos](https://docs.python.org/3/reference/lexical_analysis.html#string-prefixes) (i <https://docs.python.org/3/reference/lexical_analysis.html#formatted-string-literals>)

### Donar format a números

A vegades voldrem arrodonir números, o posar-hi zeros al davant... Això es fa d'una manera peculiar, en Python, i força complexa, seguint el mètode [str.format(…)](https://docs.python.org/3/library/string.html#format-string-syntax). Exemple:

```py
print("{:02d}".format(3)) #03 (enter en base 10, padding de 0 per a 2 xifres )
print("{:2d}".format(3))  # 3 (enter en base 10, padding d'espai per a 2 xifres )
print("{:10.4f}".format(23.5)) #   23.5000 (float amb 10 xifres, de les quals 4 decimals, amb padding d'espais. El separador de decimals compta com a xifra)
```

També podem indicar directament el format als _placeholders_ d'una f-string:

```py
print(f"Són les {hora:02d}:{minuts:02d}:{segons:02d}")
```

### Funcions útils per manipular cadenes

Manipular cadenes és quelcom molt habitual en programació. Podem unir cadenes (operador `+`), repetir cadenes (operador `*`, com ara `'hola' * 3`, que construeix `'holaholahola`), retallar-ne parts, buscar ocurrències de text...

[Aquí tens una llista exhaustiva](https://docs.python.org/3/library/stdtypes.html#text-and-binary-sequence-type-methods-summary) dels mètodes cridables sobre cada cadena. 

Hi ha diverses categories de funcions:

- Formatat: tot i que les f-string són ja molt potents, existeix també el mètode [`str.format(…)`](https://docs.python.org/3/library/stdtypes.html#str.format), que no explicaré aquí.
- Cerca i reemplaçament:
    - `str.find(sub[, start[, end]])`: serveix per trobar la posició (índex) de la cadena `sub` dins de la `str`. Opcionalment podem indicar per on començar (`start`) i on acabar (`end`). Si no troba, retorna -1. Si només volem saber si una cadena està dins d'una altra, però no ens interessa la posició, tenim l'operador [`in`](https://docs.python.org/3/reference/expressions.html#in).
    Hi ha també `str.rfind(…)`, només que comença pel final (o sigui, l'índex més gran de la ocurrència, enlloc del primer).
    Hi ha també `str.index(…)` i `str.rindex(…)`, equivalents però que generen un ValueError quan no es troba.
    - `str.startswith(prefix[, start[, end]])` i `str.endswith(suffix[, start[, end]])`: retorna `True` si `str` comença amb `prefix` (o acaba amb `suffix`)
    - `str.count(sub[, start[, end]])`: compta les ocurrències sense encavalcament (_solapamiento_) de `sub` dins de `str`, començant per `start` i acabant per `end`, opcionalment.
    - `str.replace(old, new, /, count=-1)`: substitueix les ocurrències de `old` amb `new` dins de `str`. Si s'indica `count`, només les primeres `count` ocurrències es substitueixen.
- Partició i unió (les més importants):
    - `str.split(sep=None, maxsplit=-1)`: retorna una llista de paraules de la cadena, utilitzant `sep` com a separador o delimitador. `maxsplit`, opcional, indica el màxim d'elements. Si no s'indica separador, es col·lapsen els separadors (espais, salts de línia, etc). Si sí, no es col·lapsen. Així, `'1,,2'.split(',')` retorna la llista `['1', '', '2']`. Hi ha més coses a considerar, poots [veure'n la documentació oficial](https://docs.python.org/3/library/stdtypes.html#str.split).
    - `str.join(iterable, /)`. Retorna una string que és la concatenació de les strings del `iterable` (com una llista, tupla, etc.), i entre cada element hi posa el separador `str`. Exemples:
        - `', '.join(['spam', 'spam', 'spam'])` retorna `'spam, spam, spam'`
        - `'-'.join('Python')` retorna `'P-y-t-h-o-n'`
- Classificació: serveixen per veure si el contingut d'una string pertany a una categoria. per exemple `str.isnumeric()`, `str.isdecimal()`, `str.isdigit()`, `str.islower()`, `str.isupper()`, `str.islower()`...
- Manipulació de majusculació: `str.lower()`, `str.upper()`, `str.capitalize()`, `str.casefold()` (com str.lower() però més agressiu, útil en alguns idiomes), ...
- Farciment (_padding_) i _stripping_: 
    - `str.ljust(width, fillchar=' ', /)`, `str.rjust(width, fillchar=' ', /)`, `str.center(width, fillchar=' ', /)`: retorna la cadena `str` amb farciment a l'esquerra, a la dreta o als dos costats. Exemples:
        - `'Python'.center(10)` retorna `'  Python  '`
        - `'Python'.center(10, '-' )` retorna `'--Python--'`
        - `'Python'.ljust(10, '.')` retorna `'Python....'`
        - `'Monty Python'.ljust(10, '.')` retorna `Monty Python` (és a dir, es retorna la cadena sencera si l'amplada indicada és inferior, o sigui, no es retalla)
    - `str.strip(chars=None, /)`, `str.rstrip(chars=None, /)`, `str.lstrip(chars=None, /)`: retorna una còpia de la cadena, amb els caràcters inicials i finals eliminats (`strip`) o només els d'una banda (`rstrip` i `lstrip`), d'entre els presents a la cadena `chars`. Si no s'indica, s'agafa l'espai. Importants sempre que volem processar l'entrada d'un usuari, perquè els espais inicials i finals normalment són deguts a errors, o a copia-i-enganxa mal fets. Exemples:
        - `'   spacious   '.strip()` retorna `'spacious'`
        - `'www.example.com'.strip('cmowz.')` retorna `'example'`


## Seqüencies (conjunts o llistes): `list`, `set`, `dictionary`, `tuple` i `range` (i no _array_)

Aquestes s'expliquen [a l'apartat dedicat](04-sequencies.md), perquè són prou complexes.