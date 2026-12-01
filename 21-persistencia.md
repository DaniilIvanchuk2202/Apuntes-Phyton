---
title: Persistència en fitxers i BD
description: Llegir i desar fitxers, accés a BD
weight: 21
icon: lucide/database
---

# Persistència (fitxers, BD)

Quan volem desar informació de manera que la puguem obtenir la següent vegada que s'executa el programa, d'això en diem **persistir** informació. I bàsicament hi ha dues maneres: a través de fitxers o a través de bases de dades (BD) (tot i que realment, al final una BD utilitza fitxers, només que el que et mostra és una abstracció).

## Persistència en fitxers

![documents](images/documents.svg){ align=right }

Aquí hi ha una versió simplificada del que s'explica en més detall a <https://realpython.com/read-write-files-python/>. També hi ha un [tutorial oficial aquí](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files).

Hi ha dos tipus de fitxers: 

- **fitxers de text**. Es poden obrir amb un editor de text o de codi, i tenen extensions com ara txt, conf, ini, xml... els propis fitxers py també ho són!
- **fitxers binaris**. La informació està codificada no amb caràcters de text sinó byte a byte, com ara un fitxer zip, o una imatge, mp3...). Es tracten diferent.

Cal tenir present que finalment, tant uns com altres desen la informació byte a byte. Els fitxers de text poden estar codificats de diferents maneres, sent la més habitual UTF-8, com ja et sona. Això vol dir que un caràcter pot ocupar més d'un byte. Si és una lletra de l'alfabet llatí i sense accent, o una número o algun signe de puntuació simple, segurament només ocupi un byte, però si té accent, o són caràcters no llatins, estranys, emojis... poden ocupar-ne diversos.

Tant amb un tipus com amb l'altre, normalment la seqüència serà sempre:

1. Obrir el fitxer (indicant si és per a lectura, escriptura, escriptura afegir al final, si és binari…)
2. Fer el que haguem de fer: llegir, escriure...
3. Tancar el fitxer. Atenció que no ens hem d'oblidar aquest pas!

### Fitxers de text

![text](images/Text-x-generic.svg){ align=right }

Fixa't amb aquest exemple, que obre un fitxer només per a llegir-lo. N'indico els passos anteriors:

```py
reader = open("text.txt", "r", encoding="utf-8") # 1 obre en mode lectura un fitxer de text, indicant que està codificat amb UTF-8

contingut = reader.read() # 2 (llegeix TOT el contingut i el posa a una string)

reader.close() # 3

print(contingut) # Aquí ja hem tancat el fitxer, però com tenim el contingut en una variable, podem continuar operant-hi
```

L'exemple anterior té un problema greu: és relativament habitual que sorgeixin errors en accedir a fitxers (perquè no existeixen, no tenim permisos...), i en que hi hagi també errors en llegir-ne o escriure'n el contingut (s'acabi el fitxer i no ho gestionem, o s'omple el disc...). 

Per tenir això present i fer el programa robust, utilitzarem [excepcions](07-excepcions.md) per gestionar els errors sense que es tanqui el programa.

Una versió simple d'això és:

```py
with open("text.txt", "r", encoding="utf-8") as reader: # 1
    contingut = reader.read() #2
# 3 (en sortir del bloc with, es tanquen els recursos oberts)
```

Aquest exemple és equivalent a un `try … finally`, però continuaria tenint problemes si el fitxer no existeix.

Una manera més complexa però més fina seria:

```py
nom_fitxer = "patata.txt"

reader = None  # declaro la variable, veure a sota per què
contingut = None  # declaro la variable, veure a sota per què

try:
    reader = open(nom_fitxer, "r", encoding="utf-8")
    contingut = reader.read()  # aquí es llegeix tot de cop, però podria ser un bucle línia a línia per processar-ho amb detall
except FileNotFoundError:
    print(f"Error: no puc obrir el fitxer {nom_fitxer}")
except OSError:  # errors genèrics de lectura/escriptura
    print(f"Error genèric d'E/S mentre llegia {nom_fitxer}")
finally:
    if reader:  # per això l'he declarat al principi!
        reader.close()

if contingut is not None:  # per això l'he declarat al principi!
    print(contingut)
else:
    print("No hi ha contingut a mostrar perquè no he pogut llegir res")
```

!!! warning

    Cridar `f.write()` sense utilitzar `with`, or cridar `f.close()` pot provocar que els argument s de `f.write()` s'escriguin completament al disc, fins i tot si el programa surt sense errors. Així que una aplicació seriosa ha de vigilar bé aquestes coses!


#### Modes d'obertura i altres arguments d'`open()`

Utilitzem la funció [`open()`](https://docs.python.org/3/library/functions.html#open) per obrir un fitxer. Els arguments són:

```py
open(file, mode='r', buffering=-1, encoding=None, errors=None, newline=None, closefd=True, opener=None)
```

Coses a tenir en compte:

- `open()` retorna un [objecte fitxer](https://docs.python.org/3/glossary.html#term-file-object). Aquest objecte té mètodes que ens permeten llegir el contingut, escriure'n... Pot ser un objecte de tipus [text](https://docs.python.org/3/glossary.html#term-text-file) (pot llegir i escriure `str`s) o [binari](https://docs.python.org/3/glossary.html#term-binary-file).
- el `mode` indica com l'obrim. És una `str`, que pot incorporar els següents caràcters per indicar-lo:
    - `r`: obrir per a lectura (per defecte)
    - `w`: obrir per escriptura, ⚠️ **esborrant-ne el contigut primer si existia**
    - `x`: obrir exclusivament per crear-lo, fallant si el fitxer ja existia
    - `a`: obrir per escrire, afeint el contingut al final, si el fitxer ja existita (_append_)
    - `b`: a afegir després del mode, indica que és per a mode binari
    - `t`: a afegir després del mode, indica que és per a mode text (per defecte, així que normalment no l'indiquem)
    - `+`: a posar després de `r` o `w`, indica que s'obre tant per llegir com per escriure. ⚠️ `w+` trunca el fitxer, `r+` no.
    
    Així que si volem obrir un fitxer binari per a lectura, posaríem el mode `'rb'`, i si el mateix però podent escriure-hi a més a més, `'r+b'`.
- Els salts de línia poden ser diferents segons el SO que hagi generat el fitxer. En Windows, típicament és `'\r\n'`, mentre que en Linux, simplement `'\n'`. A la documentació oficial de [`open()`](https://docs.python.org/3/library/functions.html#open) s'explica amb detall això. Sàpigues que si no l'especifiquem (o sigui, és `None`), Python utilitza el valor per defecte del sistema operatiu on s'està executant el programa (per tant, atenció si el fitxer que llegeixes pot haver estat generat en un SO diferent!).

#### Mètodes dels objectes de fitxer

Si hem assignat a `f` el retorn de `open()`, tenim els següents mètodes:

- `f.read()`: llegeix tot el contingut del fitxer i retorna una `str` amb aquest. Si indiquem un argument enter, indiquem quants bytes volem llegir. Això normalment només ho farem per fitxers binaris
- `f.readLine()`: retorna la següent línia de text disponible **incloent el `'\n'` del final**. Si el fitxer s'ha acabat, retorna una string buida (és la forma de detectar que s'ha acabat). Mira aquest exemple d'un fitxer amb dues línies:

    ```pycon
    >>> f.readline()
    'This is the first line of the file.\n'
    >>> f.readline()
    'Second line of the file\n'
    >>> f.readline()
    ''
    ```
    - Enlloc d'això, normalment farem un bucle. `f` és ja iterable, així que és tan fàcil com això:

        ```py
        for linia in f:
            print(linia, end='') # perquè la linia inclou el salt de línia!
        ```
- `f.write(string)`: escriu una cadena de text. Retorna el número de caràcters escrits.
- `f.writeLines(seq)`: escriu totes les línies de la seqüència `seq`.

### Fitxers binaris

![imatge](images/Image-x-generic.svg){ align=right }

Aquí val la pena entendre el tipus de dades [`bytes`](https://docs.python.org/3/library/stdtypes.html#bytes-objects), que no estava explicat als tipus. Un `bytes` s'assembla a una `str`, amb la diferència:

- Es precedeix de `b`, així: `b'sequencia de bytes\n\xf0\xf1\xf2'
- Només poden escriure's o bé amb els caràcters ASCII (valors entre 0 i 127), o bé amb seqüències d'escapada (les que comencen per `\`). Excepte caràcters específicament reconeguts, com salt de línia (`\n`), normalment apareixeran `\x` seguit d'un número hexadecimal per indicar el valor del byte (que pot anar entre `0` i `ff`).
- Són immutables, com les `str` (en canvi, hi ha [`bytearray`](https://docs.python.org/3/library/stdtypes.html#bytearray-objects) que sí és mutable).

Mètodes només útils o recomanables en fitxers binaris:

- `f.read(num_bytes)`: retorna un `bytes` amb el contingut, sense interpretar.
- `f.write(contingut)`: `contingut` hauria de ser un 
- `f.tell()`: retorna un enter indicant la posició del cursor de lectura/escriptura. Podem moure el cursor amb:
- `f.seek(offset, whence = 0)`: situa el cursor afegint `offset` bytes al punt de referència indicat per `whence`: `0` significa des del principi del fitxer (per defecte si s'omet), `1` la posició actual, i `2` des del final del fitxer (aleshores `offset`ha de ser negatiu!)

Un exemple, si obrim un fitxer PNG ![gos Jack Russell de https://realpython.com/read-write-files-python/](images/jack_russell.92348cb14537.png){ align=right }

```pycon
>>> with open('jack_russell.png', 'rb') as byte_reader:
>>>     print(byte_reader.read(1))
>>>     print(byte_reader.read(3))
>>>     print(byte_reader.read(2))
>>>     print(byte_reader.read(1))
>>>     print(byte_reader.read(1))
b'\x89'
b'PNG'
b'\r\n'
b'\x1a'
b'\n'
```

Això és perquè els fitxers PNG comencen sempre amb la mateixa seqüència de bytes (els 8 _magic bytes_ de la capçalera)

Per veure el contingut d'un fitxer binari, necessites un editor hexadecimal, que se'n diu: un programa que permet veure (i editar) el contingut d'un fitxer byte a byte (com Okteta, qhexedit2 o GHex). Aquí per exemple mostrant el contingut del PNG del gos:

![okteta amb el gos](images/okteta.png)


### Gestió de fitxers

Hi ha dues formes de treballar amb fitxers: la moderna (OOP) amb [`pathlib`](https://docs.python.org/3/library/pathlib.html) i la més tradicional amb el paquet `os.path`

[Aquest article](https://www.datacamp.com/tutorial/comprehensive-tutorial-on-using-pathlib-in-python-for-file-system-manipulation) n'explica la diferència. Pots veure aquest codi que serveix per obtenir un llistat de fotxers png. Primer amb la forma tradicional (`os`):

```py
import os
dir_path = "/home/user/documents"
files = [
os.path.join(dir_path, f)
for f in os.listdir(dir_path)
if os.path.isfile(os.path.join(dir_path, f)) and f.endswith(".png")
]
```

Després, amb `libpath`:

```py
from pathlib import Path

# Create a path object
dir_path = Path(dir_path)

# Find all text files inside a directory
files = list(dir_path.glob("*.png"))
```

De moment no desenvolupo això aquí, així que...

![En construcció](../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)

### No reinventis la roda

Sovint hem de tractar amb fitxers de tipus relativament habitual, com poden ser JSON, CSV, ZIP, XML... per a això Python ja té mòduls que ens faciliten la vida, i no hem de programar des de zero com llegir-los o escriure'ls.


## Persistència en Bases de Dades

![base de dades](images/office-database.svg) ![mariadb](images/MariaDB_colour_logo.svg)

Utilitzarem MariaDB com a base de dades. Aquí n'explico el funcionament, [segons està documentat aquí](https://mariadb-corporation.github.io/mariadb-connector-python/usage.html) i [a la documentació oficial](https://mariadb.com/docs/connectors/connectors-quickstart-guides/connector-python-guide) (els dos enllaços són "oficials")

La primera cosa que cal tenir present és que cal haver instal·lat el mòdul de mariadb de Python, ja que no pertany al paquet estàndard.

En Ubuntu, sembla que s'instal·la el connector de MySQL:

```sh
sudo apt install python3-mysql.connector
```

En Arch i derivades, a nivell de sistema és amb un paquet AUR: `aur/python-mariadb-connector`. Per exemple, si tens el `yay`:

```sh
yay -S python-mariadb-connector
```

El que es recomana és instal·lar-lo amb pip (gestor de paquets o llibrerires de Python), peò pot ser que no es pugui fer a nivell de sistema, sinó que calgui [generar un entorn virtual amb venv](23-venv.md).

```sh
pip install mariadb
```

De la documentació oficial, copio un exemple que mostra i explica tot. 

!!! note

    Hauràs de canviar les dades de `db_config` per adaptar-les al teu cas

Aquest exemple et mostra com:

- establir una connexió. Per a això, té en compte que s'està accedint a un docker de mariadb executant-se a la mateixa màquina. Per a aquest motiu, el `host` és `127.0.0.1` (enlloc del típic `localhost`) i desactivem l'ús de SSL amb `ssl: False`.
- crear una taula (això normalment no ho fa el programa de Python, sinó que ho fem prèviament, quan dissenyem la BD)
- inserir registres (`INSERT`)
- consultes (`SELECT`; com fer-les i com accedir als resultats per fer-ne el que sigui)
- modificar registres (`UPDATE`)
- esborrar registres (`DELETE`)
- i tot això fent ús de _commits_ i _rollbacks_, i també de _prepared statements_ per evitar [atacs d'injecció SQL](https://www.w3schools.com/sql/sql_injection.asp) (veure també [la pàgina a OWASP sobre això](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)).

```py
import mariadb
import sys

# 1. Database Connection Parameters
db_config = {
    'host': '127.0.0.1',
    'port': 3306,
    'user': 'your_username',
    'password': 'your_password',
    'database': 'your_database_name',
    'ssl': False
}

def run_db_operations():
    conn = None
    cursor = None
    try:
        # 2. Establish a Connection
        print("Connecting to MariaDB...")
        conn = mariadb.connect(**db_config) # desempaqueta el diccionari
        print("Connection successful!")

        # 3. Create a Cursor Object
        cursor = conn.cursor()

        # --- Example: Create a Table (if it doesn't exist) ---
        try:
            cursor.execute("""
                CREATE TABLE IF NOT EXISTS users (
                    id INT AUTO_INCREMENT PRIMARY KEY,
                    name VARCHAR(255) NOT NULL,
                    email VARCHAR(255) UNIQUE
                )
            """)
            conn.commit() # Commit the transaction for DDL
            print("Table 'users' created or already exists.")
        except mariadb.Error as e:
            print(f"Error creating table: {e}")
            conn.rollback() # Rollback in case of DDL error

        # --- Example: Insert Data (Parameterized Query) ---
        print("\nInserting data...")
        insert_query = "INSERT INTO users (name, email) VALUES (?, ?)"
        try:
            cursor.execute(insert_query, ("Alice Wonderland", "alice@example.com"))
            cursor.execute(insert_query, ("Bob Builder", "bob@example.com"))
            conn.commit() # Commit the transaction for DML
            print(f"Inserted {cursor.rowcount} rows.")
            print(f"Last inserted ID: {cursor.lastrowid}")
        except mariadb.IntegrityError as e:
            print(f"Error inserting data (might be duplicate email): {e}")
            conn.rollback()
        except mariadb.Error as e:
            print(f"Error inserting data: {e}")
            conn.rollback()

        # --- Example: Select Data ---
        print("\nSelecting data...")
        select_query = "SELECT id, name, email FROM users WHERE name LIKE ?"
        cursor.execute(select_query, ("%Alice%",)) # Note the comma for single parameter tuple
        
        print("Fetched data:")
        for row in cursor:
            print(f"ID: {row[0]}, Name: {row[1]}, Email: {row[2]}")

        # --- Example: Update Data ---
        print("\nUpdating data...")
        update_query = "UPDATE users SET name = ? WHERE email = ?"
        cursor.execute(update_query, ("Alicia Wonderland", "alice@example.com"))
        conn.commit()
        print(f"Rows updated: {cursor.rowcount}")

        # --- Example: Delete Data ---
        print("\nDeleting data...")
        delete_query = "DELETE FROM users WHERE name = ?"
        cursor.execute(delete_query, ("Bob Builder",))
        conn.commit()
        print(f"Rows deleted: {cursor.rowcount}")

    except mariadb.Error as e:
        print(f"An error occurred: {e}")
        sys.exit(1)
    finally:
        # 4. Close Cursor and Connection
        if cursor:
            cursor.close()
            print("Cursor closed.")
        if conn:
            conn.close()
            print("Connection closed.")

if __name__ == "__main__":
    run_db_operations()
```

L'exemple no mostra la possibilitat de fer `executemany()`, si volem fer per exemple molts inserts de cop. En [aquest lloc, mencionat al principi, s'explica](https://mariadb-corporation.github.io/mariadb-connector-python/usage.html).

Si vols veure tots els arguments que podem passar al mariadb.connect(), pots consultar-ho [a la documentació oficial](https://mariadb-corporation.github.io/mariadb-connector-python/module.html)


![En construcció](../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)
