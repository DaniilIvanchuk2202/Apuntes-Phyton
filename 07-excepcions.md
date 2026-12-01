---
title: Excepcions
description: Com gestionar errors durant l'execució dels programes
weight: 7
icon: lucide/bug
---

# Excepcions

![accident](images/10-of-the-strangest-and-funniest-car-crashes-5.jpg){ align=right }

Serveixen per capturar errors durant l'execució d'un programa (_runtime errors_), de manera que el programa no s'interrompi. [Aquí](https://www.codecademy.com/article/exception-and-error-handling-in-python) hi ha bones explicacions, en les que m'he basat per a aquest document.

## Tipus d'excepcions

Python porta unes quantes excepcions ja predefinides, d'entre les quals, les més típiques són:

- `ValueError`: quan una funció rep un argument del tipus correcte però amb un valor que no li permet treballar bé. 

    ```py
    int("abc")  # Raises ValueError 
    ```
- `TypeError`: Quan una operació o funció s'utilitzen sobre un objecte d'un tipus incompatible.

    ```py
    "Hello" + 5  # Raises TypeError 
    ```
- `KeyError`: quan s'intenta accedir a una clau d'un diccionari que no està definida.

    ```py
    my_dict = {"a": 1} 
    print(my_dict["b"])  # Raises KeyError 
    ```
- `IndexError`: Quan s'intenta accedir a un índex d'una llista o tupla fora del rang vàlid

    ```py
    my_list = [1, 2, 3] 
    print(my_list[5])  # Raises IndexError 
    ```
- `ZeroDivisionError`: està prou clar...

    ```py
    result = 10 / 0  # Raises ZeroDivisionError 
    ```
- `FileNotFoundError`: quan s'intenta obrir un fitxer que no existeix

    ```py
    open("nonexistent_file.txt", "r")  # Raises FileNotFoundError
    ```
- `OSError`: quan falla una operació d'Entrada/Sortida (_I/O_). `FileNotFoundError` és un subtipus d'aquest, així que caldria capturar-lo *abans*, si es vol. Antigament era coneguda com `IOError`; pot ser que trobis exemples amb aquesta. Actualment és `IOError` és un alias de `OSError`

    ```py
    with open("read_only_file.txt", "r") as file:
        file.write("data")  # Raises IOError
    ```
- `AttributeError`: quan s'intenta accedir a un atribut invàlid d'un objecte

    ```py
    my_list = [1, 2, 3] 
    my_list.append(4) 
    my_list.sort_items()  # Raises AttributeError 
    ```
- `RuntimeError`: és la més genèrica, per capturar errors no específics. Per exemple, es pot utilitzar per llençar manualment una excepció, amb un missatge personalitzat:

    ```py
    raise RuntimeError("This is a runtime error.")  # Raises RuntimeError 
    ```

## Ús amb try … except … else … finally

Com a mínim tindrem sempre un bloc `try` seguit d'un `except`. 

El bloc `try` té el codi que pot generar excepcions (és un bloc, o sigui, que pot contenir moltes instruccions). En el moment en que sorgeixi una excepció, Python interromprà l'execució del bloc, passant a buscar excepcions definides que capturin la que s'ha generat. 

El o els `except` (poden haver-ne varis) recullen el flux d'execució si l'excepció indicada coincideix amb la sorgida. Si es troba, s'executa el bloc `except` **i després el programa continua normalment**. Per tant, hem evitat que s'interrompi!

```py
try:
    value = int(input("Enter a number: "))
    result = 10 / value
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
```

!!! note

    L'ordre dels blocs except és important, perquè el primer cas que pugui capturar l'excepció és el que s'executarà. Per tant: **primer col·locarem les excepcions més específiques, i després les més generals**

A vegades, hi haurà un codi que voldrem que **només s'executi si ha anat bé**. Per a això tenim `else`.

A més, pot ser que, independentment de si ha anat bé o no, volem que s'executi també un altre bloc, l'anomenat `finally`. Aquest típicament és per tancar recursos com fitxers, connexions remotes, alliberar recursos... **I és molt important incloure'l si els hem obert!**

Exemple:

```py
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero!")
else:
    print("Division successful, result is:", result)
finally:
    print("Execution complete, cleanup operations can go here.")
```

Un exemple amb fitxers. **És important tancar-los sempre**!:

```py
try:
    file = open("example.txt", "r")
    data = file.read()
except IOError:
    print("Error reading file.")
finally:
    file.close()  # Always closes the file, even if an error occurred.
```

## Informació detallada 

Un exemple on obtenim informació detallada de l'excepció:

```py
import sys

def detailed_exception_handler():
    try:
        user_input = input("Enter a number: ")
        number = int(user_input)
        result = 100 / number
        print(f"100 / {number} = {result}")
    except ValueError as ve:
        print(f"ValueError occurred: {ve}")
        print(f"Input '{user_input}' cannot be converted to integer")
    except ZeroDivisionError as zde:
        print(f"ZeroDivisionError occurred: {zde}")
        print("Mathematical operation: Division by zero is undefined")
    except Exception as e:
        print(f"Unexpected error: {type(e).__name__}: {{e}}")
        sys.exit(1)
```

## Exemple de bucle de validació

```py
def get_valid_integer():
    while True:
        try:
            user_input = input("Enter an integer: ")
            number = int(user_input)
            return number
        except ValueError:
            print("Invalid input. Please enter a whole number (e.g., 42, -17, 0)")
        except KeyboardInterrupt:
            print("\nGoodbye!")
            return None

def safe_calculator():
    number = get_valid_integer()
    if number is not None:
        try:
            result = 10 / number
            print(f"10 / {number} = {result}")
        except ZeroDivisionError:
            print("Cannot perform division by zero")
```


## Bones pràctiques

- Millor capturar excepcions específiques que genèriques (`RuntimeError`). D'aquesta manera sabràs com gestionar l'error
- No utilitzar-les per a control de flux (per a això tenim `if`)
- Utilitzar el finally per tancar recursos. 
- Posar missatges específics ("entra un nombre enter") enlloc de genèrics ("Error")


## Blocs `with`

Un `try … finally` pot ser substituït per un `with`. Observa: aquest codi…

```py
file = open("example.txt", "r")
try:
    content = file.read()
    print(content)
finally:
    file.close()  # Ensures the file is closed
```

…és equivalent a aquest:

```py
with open("example.txt", "r") as file:
    content = file.read()
    print(content)  # File closes automatically
```

En acabar el bloc `with`, es tanca el recurs.

Un altre exemple per a una connexió a una BD:

```py
import sqlite3

with sqlite3.connect("example.db") as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT name FROM sqlite_master WHERE type='table' AND name='users'")
    res = cursor.fetchone()
    print("Table created successfully!" if res else "Table not found.")
```

És possible fer un with amb dos recursos. Per exemple, dos fitxers, un per a llegir-ne els continguts i l'altre per a escriure'ls:

```py
d_path = 'dog_breeds.txt'
d_r_path = 'dog_breeds_reversed.txt'
with open(d_path, 'r') as reader, open(d_r_path, 'w') as writer:
    dog_breeds = reader.readlines()
    writer.writelines(reversed(dog_breeds))
```

### I si volem capturar excepcions?

No podem, almenys directament. Així que si volem o necessitem fer-ho, podem seguir les recomanacions [d'aquesta pàgina](https://sqlpey.com/python/solved-efficiently-handling-exceptions-in-pythons-with-statement/)

1. Utililtzar un [`contextmanager`](https://docs.python.org/3/library/contextlib.html) personalitzat.
2. un `try … except` que englobi el `with`
3. Una variació de l'anterior, [com indica aquí](https://stackoverflow.com/questions/713794/catching-an-exception-while-using-a-python-with-statement)

    ```py
    try:
        f = open('foo.txt')
    except FileNotFoundError:
        print('error')
    else:
        with f:
            print f.readlines()
    ```

    Sortir del bloc `with` tanca el recurs encara que s'hagués obert abans.

Igualment, si necessitem un control precís de les excepcions, segurament sigui millor els `try … catch … finally`


