---
title: Entorn virtual (venv)
description: Concepte i creació d'entorns virtuals amb `venv`
weight: 23
icon: lucide/trees
---


# Entorn virtual (_venv_)

![Alex Gray - Gaia](images/Gaia-1989-Alex-Grey-watermarked.jpg){ title="Gaia, per Alex Gray (alexgrey.com)" }

Sovint els programes necessiten certes versions de biblioteques, potser diferents de les que estan instal·lades al sistema, o simplement no les tenim instal·lades al sistema, i no podem instal·lar-ne.

Una de les formes de gestionar és a través dels entorns virtuals (*venv*, de *virtual environment*). Quan en creem un, podem instal·lar biblioteques i versions específiques d'aquestes. Els entorns virtuals normalment es desen com un directori `venv` que penja del directori on està l'aplicació, i els creem amb [el mòdul de Python `venv`](https://docs.python.org/3/library/venv.html).

## Treball amb _venvs_

- Contenen l'intèrpret de Python (per poder tenir versions específiques d'aquest)
- Contenen biblioteques i altres aplicacions necessàries, per defecte aïllats d'altres _venvs_ i dels instal·lats al sistema operatiu
- Típicament estaran a un directori anomenat `venv` o `.venv` dins el directori del projecte. També pot ser que el vulguem posar a un directori que en contingui molts, com ara `~/virtualenvs`
- Els excloem del programari de control de versions (per exemple, posem el `venv` al `.gitignore` d'un repositori GIT), de manera que alleugereix la mida del programa. És fàcil recrear el *venv* a través del fitxer `requirements.txt`.
- Els _venv_ els considerarem descartables (_desechables_), perquè hauria de ser fàcil recrear-los
- I no es consideren movibles o copiables

Aquí tens una guia oficial sobre com fer-ho bé: [Python Packaging User Guide](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#create-and-use-virtual-environments).

## Creació

Típicament començarem així:

```sh
python -m venv venv
```

El segon `venv` és l'argument que li passem al mòdul `venv` (`-m venv`), i és el nom del directori on crearem l'entorn virtual. Normalment el posarem al mateix directori on tenim l'aplicació Python.

També podem dir-li que l'entorn miri d'aprofitar els paquets que ja hi ha al sistema:

```sh
python -m venv --system-site-packages venv
```

En executar l'ordre, veuràs que efectivament es crea el directori `venv`, i ja es pobla amb força coses (l'exemple és en Linux):

```
venv
├── bin
│   ├── activate
│   ├── activate.csh
│   ├── activate.fish
│   ├── Activate.ps1
│   ├── pip
│   ├── pip3
│   ├── pip3.14
│   ├── python -> /usr/bin/python
│   ├── python3 -> python
│   ├── python3.14 -> python
│   └── 𝜋thon -> python
├── include
├── lib
│   └── python3.14
│       └── site-packages
│           ├── pip
│           │   ├── __init__.py
│           │   ├── _internal
│           │   │   ├── build_env.py
│           │   │   ├── cache.py
…           …   …   …
│           └── pip-25.3.dist-info
│               ├── entry_points.txt
│               ├── INSTALLER
│               ├── licenses
│               │   ├── AUTHORS.txt
│               │   ├── LICENSE.txt
│               │   └── src
│               │       └── pip
…               …
│               ├── METADATA
│               ├── RECORD
│               ├── REQUESTED
│               └── WHEEL
├── lib64 -> lib
└── pyvenv.cfg
```

Això inclou fitxers executables, com el `python` i el gestor de paquets `pip`. 

## Activació i desactivació

Activar un _venv_ el que fa és posar a la variable d'entorn `PATH` els directoris del _venv_, de manera que es busquin les biblioteques allà enlloc de al sistema. Pot ser que algun executable (com el `pip`) també es posi al _venv_, i que l'executable del Python aparegui com a enllaç simbòlic a l'executable del sistema.

- En GNU/Linux: `source venv/bin/activate` si l'hem creat al directori `venv`
- En Windows `venv\Scripts\activate.bat` o `venv\Scripts\activate.ps1` si tenim PowerShell.

Per comprovar si està el _venv_ actiu, des del terminal pots executar `export | grep VIRTUAL_ENV`:

```sh
(venv)$ export | grep VIRTUAL_ENV
declare -x VIRTUAL_ENV="/home/chronos/Baixades/Temporal/luanti-cRud/venv"
declare -x VIRTUAL_ENV_PROMPT="venv"
```

Si retorna les dues línies amb `declare`, és que sí està actiu. Depenent de com tinguis configurat el BASH, pot ser que també aparegui al prompt el que es veu en aquest exemple, un `(venv)` al principi.

L'activació del _venv_ només afecta a aquella finestra de terminal, i quan la tanquis, es perd. Per tant, **cal activar-lo sempre abans d'executar l'aplicació**.

Així que hi ha dues maneres de desactivar un _venv_: tancant la finestra on el tenies, i també executar l'ordre `deactivate`. Exemple:

```sh
(venv)$ deactivate
$ 
```

Fixa't que després d'executar `deactivate`, ja no apareix `(venv)` al prompt.

## Instal·lar mòduls

Un cop hem activat l'entorn, podem instal·lar mòduls fàcilment. El primer cop, però, pot ser recomanable actualitzar el `pip` (2a línia). I en aquest exemple, s'instal·la el paquet de `mariadb`.

```sh
source venv/bin/activate
pip install --upgrade pip
pip install mariadb
```

Des descarregarà les dependències que necessiti.

!!! warning

    Atenció: perquè funcioni correctament la instal·lació del paquet pip `mariadb`, cal que el sistema tingui instal·lats els paquets `python3-dev` i `libmariadb-dev` (en Debian i derivades). Si no, el procés d'instal·lació i compilació fallarà.

Un cop instal·lat, ja pots utilitzar-lo:

```
$ python
Python 3.14.3 (main, Feb 13 2026, 15:31:44) [GCC 15.2.1 20260209] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import mariadb
>>> 
```

(veiem que funciona perquè no dóna error en fer el `import mariadb`).

### requirements.txt

Normalment un projecte complex té força mòduls per instal·lar, i a més pot ser que requereixi certes versions  d'aquests (mínima, màxima, exactament igual...). Per a això podem crear un fitxer que normalment es dirà `requirements.txt` (és una convenció, podria ser un altre nom però no es recomana), que conté una descricpió dels paquets a instal·lar. I els instal·lem amb l'ordre `pip install -r requirements.txt` (quan tinguem el *venv* activat). Un exemple:

```python title="requirements.txt"
comfyui-frontend-package==1.52.7
comfyui-workflow-templates==0.11.62
comfyui-embedded-docs==0.5.11
torch
torchsde
torchvision
torchaudio
numpy>=1.25.0
einops
transformers>=4.50.3
tokenizers>=0.13.3
sentencepiece
safetensors>=0.4.2
aiohttp>=3.11.8
yarl>=1.18.0
pyyaml
Pillow
scipy
tqdm
psutil
alembic
SQLAlchemy>=2.0.0
filelock
av>=17.0.0
comfy-kitchen==0.2.34
comfy-aimdo==0.5.3
requests
simpleeval>=1.0.0
blake3

#non essential dependencies:
kornia>=0.7.1
spandrel
pydantic~=2.0
pydantic-settings~=2.0
PyOpenGL>=3.1.8
comfy-angle
```

## Desactivar un venv

Un si volem desactivar un entorn, simplement executem

```sh
deactivate
```

Per exemple, si ara intentem importar mariadb amb l'entorn desactivat (o no activat prèviament):

```
$ python
Python 3.14.3 (main, Feb 13 2026, 15:31:44) [GCC 15.2.1 20260209] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import mariadb
Traceback (most recent call last):
  File "<python-input-0>", line 1, in <module>
    import mariadb
ModuleNotFoundError: No module named 'mariadb'
>>> 
```

![En construcció](../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)

