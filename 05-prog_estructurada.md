---
title: Programació estructurada (bucles i condicionals)
description: Bucles i condicionals (i no funcions, a part)
weight: 5
icon: lucide/split
---

# Programació estructurada

## Estructures condicionals

### if … else …

![bifurcació](images/condicional-pexels-holmboe-20061882-800x600.jpg)

Sovint als programes necessitem executar instruccions només si es compleixen certes condicions. Això es fa amb les estructures condicionals. La bàsica és el _if … else …_, present a la majoria de llenguatges de programació. En Python, la sintaxi és aquesta (fixa't en la indentació!):

```python
if condició:
    # instruccions si condició és certa
else:
    # instruccions si condició és falsa
```

`condició` és una expressió a ser avaluada com a booleana, o sigui, que ha de valer (o convartir-se a) `True` o `False`. Per exemple, podríem tenir `if a > 1000:`, on l'expressió `a > 1000` retorna `True` si la variable `a` conté un número major que 1000.

Per tant, en les condicions sovint utilitzarem els [operadors de comparació](03-variables_tipus_operadors.md#comparacio), o la _keyword_ `in` per llistes o strings.

```py
age = 20
if age >= 18:
  print("You are an adult")
  print("You can vote")
  print("You have full legal rights") 
```

La part del `else:` és opcional. Permet indicar instruccions que executem si la `condició` retorna `False`.

També podem incloure més condicions (que signifiquen "si cap de les anteriors és certa, i si ...") amb blocs `elif` (que seria la contracció de _else if_) (tants com necessitem)

```py
if condition1:
    # Code to execute if condition1 is true
elif condition2:
    # Code to execute if condition2 is true
elif condition3:
    # Code to execute if condition3 is true
# …
else:
    # Code to execute if neither condition1 nor condition2 is true
```

Si una variable conté un valor booleà, la podem utilitzar tal qual com a condició:

```py
is_logged_in = True
if is_logged_in:
  print("Welcome back!") 
```

(per això, les variables que tenen valors booleans normalment tenen noms com `isAlgunaCosa` o `hasAlgunaCosa`).

Python pot convertir variables o expressions que no són intrínsecament booleanes a `True` o `False`. Concretament:

- el número 0, una cadena buida (`""`), `None`, o una col·lecció buida, són equivalents a `False`.
- Qualsevol altra cosa és considerada `True` (això no és així en tots els llenguatge de programació)

### Múltiples casos amb `match`

Enlloc de fer seqüències grans de `if … elif … elif`…, podem utilitzar l'estructura `match`:

```py
match expressió:
  case x:
    # code block si expressió val x
  case y:
    # code block si expressió val y
  case z:
    # code block si expressió val z
  case _: # "qualsevol altre cas". Posar-lo sempre al final
    # code block si expressió no val cap de les anteriors
```

Va mirant **per ordre** cas per cas, i quan en troba un que coincideix, l'executa.

El valor `_` significa "qualsevol valor", i per això s'ha de posar al final (ja que si no, a la resta de `case` no s'hi arribaria mai).

Podem indicar diversos valors possibles per a un cas amb el caràcter `pipe` (`|`):

```py
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5:
    print("Today is a weekday")
  case 6 | 7:
    print("I love weekends!")
```

I fins i tot, podem afegir ordres if com a condició extra:

```py
month = 5
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5 if month == 4:
    print("A weekday in April")
  case 1 | 2 | 3 | 4 | 5 if month == 5:
    print("A weekday in May")
  case _:
    print("No match")
```

### Operador ternari per a assignar

És habitual que vulguem assignar un valor o altre a una variable segons si tal condició és certa o no. Està clar que això ho podem fer amb un if ... else. Python ofereix una sintaxi més sintètica quan es tracta d'això.

La sintaxi és `a if condition else b`, i el podríem utilitzar així:

```py
edat = int(input("Introdueix la teva edat: "))
majoria = "major" if edat >= 18 else "menor"
print(f'Ets {majoria} d\'edat')
```

### Veritabilitat (_truthiness_)

Quan col·loquem una expressió a un `if`, el resultat d'aquesta es converteix a `bool` si no ho és explícitament (més o menys el mateix passa amb els operadors `or`, `and`, `not`, tot i que no al 100%: 3 and 4 no retorna `True` sinó `4`!).

Al convertir un valor a `bool`, veurem que n'hi ha que es converteixen a `True` (_truthy_, que es traduiria com "veritabilosos") i n'hi ha que es converteixen a `false` (_falsy_, "falsosos"). 

| Tipus       | _Truthy_ (es considera `True`) ✅ | _Falsy_ (es considera `False`) ❌ |
|-------------|-------------------------------|-------------------------------|
| **bool**    | `True`                        | `False`                       |
| **NoneType**| —                             | `None`   (`None` sempre és `False`)  |
| **int**     | Qualsevol enter ≠ 0 (ex: `1`, `-5`, `100`) | `0`              |
| **float**   | Qualsevol float ≠ 0.0 (ex: `0.1`, `-3.14`) | `0.0`            |
| **complex** | Qualsevol complex ≠ 0j (ex: `1j`, `3+4j`) | `0j`              |
| **str**     | Qualsevol cadena no buida (ex: `" "`, `"Hola"`, `"0"`) | `""` (cadena buida) |
| **list**    | Llista amb elements (ex: `[1, 2]`, `[False]`) | `[]` (llista buida) |
| **tuple**   | Tupla amb elements (ex: `(1,)`, `(False,)`) | `()` (tupla buida) |
| **dict**    | Diccionari amb claus (ex: `{"a": 1}`, `{0: "zero"}`) | `{}` (diccionari buit) |
| **set**     | Conjunt amb elements (ex: `{1, 2}`, `{False}`) | `set()` (conjunt buit) |
| **range**   | Qualsevol range no buit (ex: `range(1)`, `range(5)`) | `range(0)` |
| **objectes personalitzats** | Per defecte són truthy, excepte si es defineix `__bool__()` o `__len__()` | Depèn de la implementació |

Pots veure més detalls sobre la _truthiness_ en [aquest article](https://www.sparkcodehub.com/python/control/truthiness-explained).

## Estructures iteratives

![loops](images/loop-bucle-gdj-animals-5985903_1280.png)

Són estructures de programació que ens permeten repetir un tros de codi diverses vegades (pot ser un número fix predeterminat, pot ser fins que s'arribi a certa condició).

### for variable in seqüència

Segurament la construcció més habitual de bucles és 

```py
for variable in seqüència:
    # instruccions a fer
    # variable va agafant els diferents valors de la seqüència
```

Exemples:

Recórrer una llista:

```py
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x)
#apple
#banana
#cherry
```

Una string també és una llista a recórrer (aleshores, es recorre cada caràcter):

```py
for x in "banana":
  print(x)
#b
#a
#n
#a
#n
#a
```

Si volem simplement tenir un comptador, utilitzem la funció `range()`  ([veure l'apartat de seqüències](04-sequencies.md))

```py
for x in range(4):
  print(x) 
#0
#1
#2
#3
```

Com es diu a l'[apartat de `range()`](04-sequencies.md#rangs-range), els rangs es poden crear també com a `range(inici, fi)` (sabent que va des d'`inici` inclòs fins a `fi` **exclòs**), o `range(inici, fi, salt)`.

### while _condició_

Aquest és un bucle que utilitzem sovint quan no sabem quantes vegades hem d'iterar.

```py
from random import random # importem la funció random() que retorna un número aleatori 0.0 <= num < 1.0
recompte = 0
while (num := random()) < 0.9 : # := assigna i retorna el valor assignat
    recompte += 1
    print(f"porto {recompte} números, i ha sortit el {num}")
print("finalment ha sortit un número aleatori >=0.9!")

#porto 1 números, i ha sortit el 0.028426484078604153
#porto 2 números, i ha sortit el 0.78775600219355155
#porto 3 números, i ha sortit el 0.4977447314154704
#finalment ha sortit un número aleatori >=0.9!
```

També podem utilitzar un while com un _for in range_:

```py
i = 0
while i < 6:
  print(i)
  i += 1
```

!!! warning

    Quan fem un bucle `while`, ens hem d'assegurar que la condició va variant a cada iteració (en aquest últim cas, `i` augmenta en 1, en l'anterior `num` era assignat un valor aleatori a cada iteració), o podria quedar-se el programa en un bucle infinit. Aleshores hauríem d'aturar-ne l'execució amb Ctrl-C


### Canvis al flux amb `break` i `continue`

!!! warning

    En general és una mala pràctica utilitzar això, perquè fan que el codi sigui molt menys clar, a menys que es tracti de quelcom molt evident i simple. Ho menciono només per si t'ho trobes en algun lloc, que sàpigues de què va.

- `break` és una instrucció per sortir de loop
- `continue` per saltar a la següent iteració
- A més, també hi ha `else`, que s'executa quan la condició deixa de complir-se (o sigui, al final del bucle), però no si s'atura amb `break`.
