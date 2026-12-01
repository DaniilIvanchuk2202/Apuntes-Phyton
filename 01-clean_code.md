---
title: Clean Code i Naming Conventions
description: Escriure codi net i convencions de noms en Python
weight: 1
icon: lucide/list-checks
---

# Clean Code i Naming Conventions

## Què és el Clean Code?

El **Clean Code** (codi net) és una filosofia de programació que prioritza l'escriptura de codi que sigui fàcil de llegir, entendre i mantenir. El concepte va ser popularitzat per Robert C. Martin (Uncle Bob) al seu llibre "Clean Code: A Handbook of Agile Software Craftsmanship".

!!! info "Per què és important?"

    - Passem molt més temps **llegint** codi que **escrivint-lo**
    - El codi l'escrius un cop, però es llegeix moltes vegades (per tu i pels altres)
    - Un codi clar redueix errors i facilita el manteniment
    - Facilita el treball en equip

---

## Naming Conventions a Python

Les **naming conventions** (convencions de noms) són regles sobre com anomenar les coses al nostre codi. A Python, seguim principalment el [PEP 8](https://peps.python.org/pep-0008/), la guia d'estil oficial.

### Variables i funcions: `snake_case`

Les variables i funcions s'escriuen en minúscules, amb les paraules separades per guions baixos (`_`):

```python
# Correcte
nom_usuari = "Maria"
edat_alumne = 18
total_productes = 42

def calcular_area_rectangle(base, altura):
    return base * altura

def obtenir_nom_complet(nom, cognom):
    return f"{nom} {cognom}"
```

```python
# Incorrecte
NomUsuari = "Maria"      # Sembla una classe
edatAlumne = 18          # Això és camelCase (Java/JavaScript)
totalproductes = 42      # Difícil de llegir
TOTAL_PRODUCTES = 42     # Sembla una constant

def CalcularAreaRectangle(base, altura):  # Sembla una classe
    return base * altura
```

### Constants: `SCREAMING_SNAKE_CASE`

Les constants (valors que no canvien) s'escriuen tot en majúscules:

```python
# Correcte
PI = 3.14159
MAX_CONNEXIONS = 100
URL_BASE = "https://api.exemple.com"
COLORS_DISPONIBLES = ["vermell", "verd", "blau"]
```

!!! note "Nota"

    Python no té constants "reals" com altres llenguatges. Escriure-les en majúscules és una convenció per indicar que **no s'haurien de modificar**.

### Classes: `PascalCase`

Els noms de classes comencen cada paraula amb majúscula, sense separadors:

```python
# Correcte
class Estudiant:
    pass

class CompteBancari:
    pass

class GestorDeConnexions:
    pass
```

```python
# Incorrecte
class estudiant:          # Hauria de ser Estudiant
    pass

class compte_bancari:     # Hauria de ser CompteBancari
    pass

class gestordeconnexions: # Difícil de llegir
    pass
```

### Mètodes privats i variables internes: `_prefix`

Un guió baix al principi indica que és "privat" (ús intern):

```python
class Persona:
    def __init__(self, nom, edat):
        self.nom = nom           # Atribut públic
        self._edat = edat        # Atribut "privat" (convenció)
        self.__secret = "xxx"    # Name mangling (més restrictiu)

    def _metode_intern(self):    # Mètode "privat"
        pass
```

### Resum de convencions

| Element | Convenció | Exemple |
|---------|-----------|---------|
| Variables | `snake_case` | `nom_usuari`, `total_vendes` |
| Funcions | `snake_case` | `calcular_total()`, `obtenir_dades()` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_INTENTS`, `PI` |
| Classes | `PascalCase` | `Estudiant`, `CompteBancari` |
| Mòduls | `snake_case` | `el_meu_modul.py` |
| Paquets | `snake_case` (sense guions) | `elmeupaquet` |
| Privats | `_prefix` | `_variable_interna` |

---

## Principis de Clean Code

### 1. Noms descriptius i amb significat

El nom d'una variable o funció ha d'explicar **què és** o **què fa**:

```python
# Malament - Què és "d"? Què és "x"?
d = 86400
x = d * 7

# Bé - S'entén immediatament
segons_per_dia = 86400
segons_per_setmana = segons_per_dia * 7
```

```python
# Malament
def fer(l):
    t = 0
    for i in l:
        t += i
    return t

# Bé
def calcular_suma(llista_numeros):
    total = 0
    for numero in llista_numeros:
        total += numero
    return total
```

!!! tip "Consell"

    Si necessites afegir un comentari per explicar què és una variable, probablement el nom de la variable no és prou clar.

### 2. Funcions petites que fan una sola cosa

Cada funció hauria de fer **una sola cosa** i fer-la bé:

```python
# Malament - Fa massa coses
def processar_comanda(comanda):
    # Valida la comanda
    if not comanda.productes:
        raise ValueError("Comanda buida")
    if not comanda.client:
        raise ValueError("Client no especificat")

    # Calcula el preu
    total = 0
    for producte in comanda.productes:
        total += producte.preu * producte.quantitat

    # Aplica descompte
    if comanda.codi_descompte:
        total *= 0.9

    # Envia email
    enviar_email(comanda.client.email, f"Total: {total}")

    # Guarda a la base de dades
    db.guardar(comanda)

    return total
```

```python
# Bé - Cada funció fa una cosa
def validar_comanda(comanda):
    if not comanda.productes:
        raise ValueError("Comanda buida")
    if not comanda.client:
        raise ValueError("Client no especificat")

def calcular_total(productes):
    return sum(p.preu * p.quantitat for p in productes)

def aplicar_descompte(total, codi_descompte):
    if codi_descompte:
        return total * 0.9
    return total

def processar_comanda(comanda):
    validar_comanda(comanda)
    total = calcular_total(comanda.productes)
    total = aplicar_descompte(total, comanda.codi_descompte)
    enviar_email(comanda.client.email, f"Total: {total}")
    db.guardar(comanda)
    return total
```

### 3. Evita els "números màgics"

Els números sense context són difícils d'entendre:

```python
# Malament - Què significa 3.6?
velocitat_kmh = velocitat_ms * 3.6

# Bé - Ara s'entén
FACTOR_CONVERSIO_MS_A_KMH = 3.6
velocitat_kmh = velocitat_ms * FACTOR_CONVERSIO_MS_A_KMH
```

```python
# Malament
if edat >= 18:
    permetre_acces()

# Bé
EDAT_MINIMA_ADULT = 18
if edat >= EDAT_MINIMA_ADULT:
    permetre_acces()
```

### 4. No et repeteixis (DRY - Don't Repeat Yourself)

Si copies i enganxes codi, probablement hauries de crear una funció:

```python
# Malament - Codi repetit
alumne1_nota_final = (alumne1_examen * 0.6) + (alumne1_practiques * 0.4)
alumne2_nota_final = (alumne2_examen * 0.6) + (alumne2_practiques * 0.4)
alumne3_nota_final = (alumne3_examen * 0.6) + (alumne3_practiques * 0.4)

# Bé - Una funció reutilitzable
def calcular_nota_final(nota_examen, nota_practiques):
    PES_EXAMEN = 0.6
    PES_PRACTIQUES = 0.4
    return (nota_examen * PES_EXAMEN) + (nota_practiques * PES_PRACTIQUES)

alumne1_nota_final = calcular_nota_final(alumne1_examen, alumne1_practiques)
alumne2_nota_final = calcular_nota_final(alumne2_examen, alumne2_practiques)
alumne3_nota_final = calcular_nota_final(alumne3_examen, alumne3_practiques)
```

### 5. Comentaris: quan i com

Els comentaris haurien d'explicar el **per què**, no el **què**:

```python
# Malament - El codi ja diu que incrementem i
i += 1  # Incrementem i

# Bé - Explica el perquè
i += 1  # Compensem l'índex base-0 per mostrar a l'usuari (base-1)
```

```python
# Malament - Comentari innecessari
# Aquesta funció calcula l'àrea d'un cercle
def calcular_area_cercle(radi):
    return 3.14159 * radi ** 2

# Bé - El nom de la funció ja ho explica, no cal comentari
def calcular_area_cercle(radi):
    return PI * radi ** 2
```

!!! warning "Comentaris obsolets"

    Un comentari que no s'actualitza quan canvia el codi és pitjor que no tenir comentari. Si el codi i el comentari es contradiuen, un dels dos ment.

### 6. Evita la negació doble

Les condicions negatives són més difícils de llegir:

```python
# Malament - Negació doble
if not es_invalid:
    processar()

# Bé
if es_valid:
    processar()
```

```python
# Malament
if not usuari_no_autenticat:
    mostrar_contingut()

# Bé
if usuari_autenticat:
    mostrar_contingut()
```

### 7. Gestió d'errors clara

No amaguis els errors:

```python
# Malament - Silencia tots els errors
try:
    resultat = fer_operacio()
except:
    pass

# Bé - Gestiona errors específics
try:
    resultat = fer_operacio()
except ValueError as e:
    print(f"Error de valor: {e}")
    resultat = valor_per_defecte
except ConnectionError as e:
    print(f"Error de connexió: {e}")
    raise  # Re-llança l'error si no el podem gestionar
```

---

## Bones pràctiques addicionals

### Importacions ordenades

Segueix l'ordre establert per PEP 8:

```python
# 1. Biblioteca estàndard
import os
import sys
from datetime import datetime

# 2. Biblioteques de tercers
import requests
from flask import Flask

# 3. Imports locals (del teu projecte)
from el_meu_modul import la_meva_funcio
from utils import helpers
```

### Longitud de línia

Mantén les línies a un màxim de **79-120 caràcters**:

```python
# Malament - Línia massa llarga
resultat = funcio_amb_nom_molt_llarg(argument1, argument2, argument3, argument4, argument5)

# Bé - Partida en múltiples línies
resultat = funcio_amb_nom_molt_llarg(
    argument1,
    argument2,
    argument3,
    argument4,
    argument5
)
```

### Espais i format

```python
# Malament
x=1
y = x+2
llista=[1,2,3]
diccionari={'a':1,'b':2}

# Bé
x = 1
y = x + 2
llista = [1, 2, 3]
diccionari = {'a': 1, 'b': 2}
```

---

## Eines útils

### Linters i formatadors

Aquestes eines t'ajuden a seguir les convencions automàticament:

| Eina | Descripció |
|------|------------|
| **pylint** | Analitza el codi i detecta errors i males pràctiques |
| **flake8** | Verifica l'estil segons PEP 8 |
| **black** | Formatador automàtic de codi |
| **isort** | Ordena les importacions automàticament |

Exemple d'instal·lació:

```bash
pip install pylint flake8 black isort
```

Exemple d'ús:

```bash
# Analitzar el codi
pylint el_meu_script.py
flake8 el_meu_script.py

# Formatar automàticament
black el_meu_script.py
isort el_meu_script.py
```

!!! tip "Integració amb l'IDE"

    La majoria d'IDEs (VS Code, PyCharm, etc.) poden executar aquestes eines automàticament quan deses un fitxer.

---

## Exercicis pràctics

### Exercici 1: Corregeix els noms

Reescriu aquest codi seguint les convencions de Python:

```python
def Calc(X, Y):
    R = X + Y
    return R

class producte:
    def __init__(self, N, P):
        self.N = N
        self.P = P

maxvalue = 100
```

??? success "Solució"

    ```python
    def calcular_suma(valor_a, valor_b):
        resultat = valor_a + valor_b
        return resultat

    class Producte:
        def __init__(self, nom, preu):
            self.nom = nom
            self.preu = preu

    MAX_VALUE = 100
    ```

### Exercici 2: Refactoritza

Simplifica aquest codi aplicant els principis de clean code:

```python
def f(l):
    # aquesta funcio calcula la mitjana
    s = 0
    c = 0
    for i in l:
        s = s + i
        c = c + 1
    if c == 0:
        return 0
    else:
        m = s / c
        return m
```

??? success "Solució"

    ```python
    def calcular_mitjana(llista_numeros):
        if not llista_numeros:
            return 0
        return sum(llista_numeros) / len(llista_numeros)
    ```

---

## Recursos addicionals

- [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [The Zen of Python (PEP 20)](https://peps.python.org/pep-0020/) - Executa `import this` a Python
- [Clean Code (llibre)](https://www.casadellibro.com/libro-clean-code--a-handbook-of-agile-software-craftsmanship/9780132350884/1954618) de Robert C. Martin
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
