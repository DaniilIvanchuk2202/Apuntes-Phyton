---
title: Programació modular
description: Crear mòduls, importar-ne
weight: 20
icon: lucide/package
---

# Programació modular

Una aplicació sovint no té tot el codi en un sol fitxer, sinó que es divideix en el que en diem mòduls, que són altres fitxers de Python. A més, Python inclou també tota una sèrie de mòduls estàndard, que pots veure a la [web de la Python Standard Library](https://docs.python.org/3/library/index.html).

Si vols veure la informació detallada de com treballen els mòduls, i què passa realment, pots trobar més informació a la documentació oficial: <https://docs.python.org/3/tutorial/modules.html>. Aquí igualment explico algunes coses, de forma simplificada:

Un exempl típic: necessitem importar el mòdul `math` per poder calcular arrels quadrades:

```py
import math
print(math.sqrt(4)) # 2.0
```

Fixa't que accedim a la funció `sqrt` posant-hi el nom del mòdul al qual pertany al davant.

Si hem d'utilitzar `sqrt` sovint, podem fer això:

```py
from math import sqrt
print(sqrt(4)) # 2.0
```

Tècnicament, això el que fa és posar `sqrt` al [namespace](https://docs.python.org/3/glossary.html#term-namespace) actual.

També és possible fer això:

```py
import math
sqrt=math.sqrt
print(sqrt(4)) # 2.0
```

Hi ha una cosa que podem fer, però que en general no es recomana:

```py
from math import *
```

Això el que fa és portar totes les funcions i variables al namespace actual. Això no és recomanable perquè no saps tot el que importes, i pot ser que sobreescrigui algun nom teu. Típicament només ho fem si estem en una consola de Python, però no en un programa.

Quan fem un `import`, Python intenta importar el mòdul, buscant-los en aquest ordre:

- Un mòdul intern (_built-in_)
- el directori on està el script que fa l'`import` (**on posarem els nostres mòduls**. Si el fitxer es diu `elmeumodul.py`, farem `import elmeumodul`)
- els directoris de la variable d'entorn PYTHONPATH
- un directori per defecte de la instal·lació (típicament a un directori `site-packages` de la instal·lació)

Per tant, podem crear els nostres mòduls! Això és útil quan tenim funcions que volem reutilitzar entre programes diferents.

Habitualment els mòduls el que tindran són variables (com `math.pi`) i funcions (com `math.sin(…)`). Poden tenir codi executable (que s'executa un cop en fer la importació), però no és molt habitual. En canvi, el que sí solem posar és un codi que fa comprovacions (_tests_) i proves de funcionament del mòdul. Per evitar que aquestes comprovacions s'executin quan importem el mòdul, es posen sempre dins el següent `if`:

```py
if __name__ == '__main__':
    # comprovacions
```

Això és perquè la variable `__name__` és una variable global que Python defineix. El valor que agafa és `__main__` si estem executant el script de forma normal (`python nom_modul.py`) o el nom del mòdul si el que estem fent és importar-lo.

![__name__](images/__main__.png)



![En construcció](../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)



