---
title: Sintaxi bàsica
description: Indentació, comentaris, print i input
weight: 2
icon: material/alphabetical
---

# Sintaxi bàsica

![sintaxi Python](images/BeagleScreens--Quill-python_syntax.svg){ .apartat align=right .ampliable }

## Indentació obligatòria

Una particularitat de python és que els blocs es defineixen amb la **indentació**. En altres llenguatges de programació la indentació és opcional, però **en Python és obligatòria**:

```python
if 5 > 2:
    print("Five is greater than two!")
```

!!! info "En altres llenguatges..."

    En molts altres llenguatges els blocs típicament s'indiquen amb claus `{…}` (com és el cas de C, Java, Javascript, PHP, CSS...)
    
    En aquests, la indentació és opcional sintàcticament, però és tan convenient per tal que els humans entenguem el codi, que es considera una pèssima pràctica no indentar-lo. Per aquest motiu, els creadors de Python van decidir fer la indentació obligatòria.

La indentació d'un bloc ha de ser tota igual, i es pot definir amb un número arbitrari d'espais o tabuladors. Típicament farem 4 espais, però és totalment a criteri teu (o de la guia d'estil de l'equip amb qui treballis!).

Cada bloc pot tenir una indentació diferent:

```python
if 5 > 2:
 print("Five is greater than two!") 
if 5 > 2:
        print("Five is greater than two!")  
```

!!! failure "Indentació incorrecta"
    
    ```python
    if 5 > 2:
     print("Five is greater than two!")
        print("Five is greater than two!")
    ```

    perquè té dues instruccions dins el mateix bloc amb indentacions diferents

Naturalment poden haver blocs dins de blocs: com més interior, més indentació.

```python
MIN = 1
MAX = 10
print(f"Taula de multiplicar de {MIN} a {MAX + 1}")
for i in range (MIN, MAX + 1):
    print(f"--Taula del {i}--")
    for j in range (MIN, MAX + 1):
        print(f"{i} * {j} = {i*j}")
```

## :material-comment-multiple: Comentaris

Tot llenguatge de programació permet introduir comentaris, que normalment tenen la finalitat d'explicar codi o decisions que no són òbvies. També poden utilitzar-se per desactivar parts del codi (per exemple, mentre busquem errors).

En Python només hi ha comentaris d'una línia. Es fan amb `#`, que pot anar a qualsevol lloc de la línia. A continuació del `#`, s'ignora tot el que hi hagi.

```python
#This is a comment
print("Hello, World!")
print("Hello, World!") #This is another comment
# print("Cheers, Mate!") # no s'executa ni el print.
```

Si vols comentar moltes línies, es fa posant `#` davant de cadascuna. La majoria d'IDE permeten seleccionar diverses línies i comentar-les totes de cop.

Alternativament, podem utilitzar un _truc_: definir una string multilínia sense assignar-la a cap variable. Quan es fa això, Python ignora aquesta string, el que fa que efectivament es comporti com un comentari.

```python
# This is a comment
# written in
# more than just one line

"""
This is a comment
written in
more than just one line
"""
```

!!! note
    
    Fixa't que a nivell de sintaxi i el seu acoloriment, no apareixen iguals



## Sortida per pantalla bàsica (`print(…)`)

![hello world](images/consola-flux1-krea-dev_fp8_scaled.safetensors-202512301128-seed886907022263478-steps20-cfg1-euler-simple_00001_.png){align=right width=300}

Com ja hauràs vist, les sortides per pantalla les fem amb l'ordre [`print(…)`](https://docs.python.org/3/library/functions.html#print).

```python
>>> print("Hello World!")
Hello World!
>>> print(3, 2, 'hola', 10*3)
3 2 hola 30
```

Fixa't que les cadenes de text es poden posar indistintament entre cometes simples `'` o dobles `"`. Això s'amplia a l'apartat de [cadenes o strings](03-variables_tipus_operadors.md#cadenes-strings-i-formatat).

Si anem posant diversos arguments sense nom, el que fa per defecte és treure cada argument (o expressió resolta) per ordre, separat per espais. i amb un salt de línia al final de tot. Això podem canviar-ho. La definició completa és:

```python
print(*objects, sep=' ', end='\n', file=None, flush=False)
```

L'argument `sep` és per indicar com separar els arguments a mostrar, i `end` és per indicar com acabar. Per tant, si no volem que canviï de línia al final d'un print, podem per exemple indicar que no tregui res al final:

```python
for i in range (0, 10):
    print(i, end="")
#treu per pantalla:
#0123456789
```

## Entrada de l'usuari amb `input(…)`

Si vols que un programa accepti entrada de valors per l'usuari, pots fer-ho amb l'ordre `input()` o `input(prompt)`. Si s'especifica `prompt`, és com si s'hagués fet un print abans amb el prompt. El que fa és esperar que l'usuari teclegi quelcom i premi l'enter. La funció retorna el que ha escrit **com a string** (excepte l'enter del final). Per tant, si volem recollir números, els haurem de transformar. Exemple:

```python
edat = int(input("Introdueix la teva edat: "))
if edat >= 18:
    print("Ets major d'edat")
else:
    print("Ets menor d'edat")
```