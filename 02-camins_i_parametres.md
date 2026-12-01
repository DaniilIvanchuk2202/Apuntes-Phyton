---
title: Camins i paràmetres
description: Com aprofitar el path i les variables que vinguin (GET o POST)
weight: 2
icon: lucide/file-plus
---

# Camins i paràmetres

Com aprofitar el path i les variables que vinguin d'un formulari via GET o POST.

## dades via GET

per GET, s'extreuen de `self.path`. Un exemple:

```py
from http.server import BaseHTTPRequestHandler, HTTPServer
import urllib.parse

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed_path = urllib.parse.urlparse(self.path) # parsed_path.path té el camí
        query_params = urllib.parse.parse_qs(parsed_path.query)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(bytes(str(query_params), "utf8"))

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)
httpd.serve_forever()
```

Imagina't que la URL de la petició és aquesta. Fixa't que té tota mena de parts:

```txt
http://docs.python.org:80/3/library/urllib.parse.html?highlight=params&var2=val2#url-parsing
```

`parsed_path` valdrà el següent:

```pycon
>>> parsed_path
ParseResult(scheme='http', netloc='docs.python.org:80', path='/3/library/urllib.parse.html', params='', query='highlight=params&var2=val2', fragment='url-parsing')
```

Accedim a cada element fàcilment (per exemple, si vull extreure la string del camí, l'obtinc amb `parsed_path.path`).

El següent pas és interpretar correctament la string que conté les variables i valors (_query_) que ens arriben amb GET. 

Aquest processat es desa a `query_params`. Fixa't com queda amb el mateix exemple que abans:

```pycon
>>> query_params
{'highlight': ['params'], 'var2': ['val2']}
```

O sigui: [`urllib.parse.parse_qs()`](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.parse_qs) retorna un diccionari on cada clau és una variable, i on cada valor és una array que conté els diferents valors que s'hagin enviat per a la variable (típicament només un, però [és possible passar més d'un valor a una variable](https://stackoverflow.com/questions/24059773/correct-way-to-pass-multiple-values-for-same-parameter-name-in-get-request#24728298); es faria posant la mateixa variable diverses vegades, com `https://example.com/processa?q=valor1&q=valor2`)


## dades via POST

Per a POST, cal llegir les dades del cos de la petició. Això es fa amb `self.rfile`. Un exemple:

```py
class MyHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers['Content-Length'])
        post_data = self.rfile.read(content_length)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(bytes("Received POST data: " + post_data.decode('utf-8'), "utf8"))

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)
httpd.serve_forever()
```

En aquest codi d'exemple, `post_data` rep una seqüència de `bytes`.

Pel següent formulari:

![formulari](img/formulari_emplenat.png)

Si ho enviem per POST, rep això:

Per exemple si `post_data` val `b'nom=fgsdfg&cognom=hsdhdfghs&email=fgsfdhgd%40example.com&edad=menys25&data-naixement=2026-02-11&bio=Aquesta+%C3%A9s+la+meva+bio%0D%0AQue+pot+ocupar+m%C3%A9s+d%27una+l%C3%ADnia%0D%0A&perfil=python&i1=programacion&i3=negocios'`

...per convertir això a un diccionari anàleg al de GET, ho fem així:

```pycon
>>> query_post=urllib.parse.parse_qs(post_data.decode('utf-8'))
>>> query_post
{'nom': ['fgsdfg'], 'cognom': ['hsdhdfghs'], 'email': ['fgsfdhgd@example.com'], 'edad': ['menys25'], 'data-naixement': ['2026-02-11'], 'bio': ["Aquesta és la meva bio\r\nQue pot ocupar més d'una línia\r\n"], 'perfil': ['python'], 'i1': ['programacion'], 'i3': ['negocios']}
```

!!! note

    Observa que els salts de línia es fan amb `'\r\n'`, fins i tot encara que el navegador que envia el formulari corri sota Linux

## Unint GET i POST per no haver de decidir

És possible crear el codi de manera que agafi tant el que rep per POST com per GET per generar la pàgina web restant. La solució és que `do_POST()` cridi a `do_GET()`, passant-li les dades POST que ha rebut (el que vol dir redefinir també `do_GET()` afegint-li aquest nou argument). Fixa't com, a més, generem el codi HTML en una funció a part. A part: aquest exemple crida una funció que definim [al següent apartat (per poder servir fitxers)](#servir-fitxers)

```py
import http.server
import socketserver
import urllib.parse
import os.path


PORT = 8000


class MyRequestHandler(http.server.SimpleHTTPRequestHandler):
    VALID_EXTS_TO_SERVE = ("html", "css", "js", "png", "jpg", "jpeg", "svg", "webp", "gif", "ico", "zip")

    def do_GET(self, post_data = None): 
        # primer mirem si el camí apunta a un fitxer que podem servir 
        # per seguretat, només permetrem uns concrets: (html, css, png, jpg, svg, webp, gif, zip)

        # extraiem del self.path el camí:
        parsed_path = urllib.parse.urlparse(self.path) # parsed_path.path té el camí

        cami = parsed_path.path[1:255] # eliminem el / del principi, perquè sigui relatiu a on està el script, i retallem el path per si de cas
        
        
        if self.is_file_to_send(cami): # servim el fitxer si és un de vàlid
            return http.server.SimpleHTTPRequestHandler.do_GET(self)
        else: # i si no, generem la web:
        
            # resposta per generar un fitxer dinàmic.
            self.send_response(200)
            self.send_header("Content-type", "text/html")
            self.end_headers()

            

            # Generem el contingut dinàmic, tenint present el camí (que inclou query GET) i les dades POST:
            content = self.genera_HTML(parsed_path, post_data) 
            
            self.wfile.write(content.encode("utf-8"))
    def do_POST(self): # només agafarem les dades de POST, i cridarem a doGET()
        print("he rebut via POST")
        content_length = int(self.headers['Content-Length'])
        post_data = self.rfile.read(content_length) 
        self.do_GET(post_data=post_data)

    def genera_HTML(self, parsed_path, post_data) -> str :
        # aquestes primeres instruccions no les toquem:
        cami = parsed_path.path[1:255] # eliminem el / del principi, perquè sigui relatiu a on està el script, i retallem el path per si de cas
        query_get = urllib.parse.parse_qs(parsed_path.query) # aquí convertim les dades que han arribat per GET a un diccionari ja tractable fàcilment
        query_post = {} # definim un diccionari buit
        if post_data is not None:
            post_data_text=post_data.decode('utf-8')
            query_post = urllib.parse.parse_qs(post_data_text) # aquí convertim les dades que han arribat per GET a un diccionari ja tractable fàcilment
            print(f"M'ha arribat això per POST: >>{post_data}<<")

        '''
        a partir, d'aquí, tenim tres variables per decidir com creem la pàgina:
        - cami: és la part del camí (o sigui: si la URL és `http://pepita.com/patata/ceba.html?var=val`, cami valdria  `patata/ceba.html`). La podem utilitzar per si volem decidir generar una pàgina o una altra (com ara el que fa el Moodle: és un tipus de pàgina diferent la que mostra el teu llistat de cursos, de la que mostra el contingut d'un curs)
        - query_get: té un diccionari amb les variables i valors rebuts per GET. Si no ha rebut res, és un diccionari en blanc {}
        - query_post: té un diccionari amb les variables i valors rebuts per POST. Si no ha rebut res, és un diccionari en blanc {}
        '''

        # A la variable `content` és on hi generarem el codi HTML de la pàgina.

        # ATENCIÓ: si posem referències relatives, ho seran respecte el camí. Per això estils, imatges... millor en camins absoluts (a menys que haguem creat els fitxers en una estructura coherent)

        content = f'''
        <!DOCTYPE html>
        <html>
        <!-- i la resta de pàgina web , afegint contingut amb bucles també, consultes a BD, el que calgui -->
        </html>
        '''
        return content
    

    def is_file_to_send(self, rel_path: str) -> bool :
        '''
        Determina si el camí que se li passa apunta a un fitxer existent vàlid
        '''
        # ATENCIÓ: aquí poso return None, però cal utilitzar el codi de l'apartat següent! Ho faig per no embolicar aquest exemple
        return None   
    


with socketserver.TCPServer(("", PORT), MyRequestHandler) as httpd:
    print(f"Serving at port {PORT}")
    httpd.serve_forever()
```

## Servir fitxers

Si volem implementar un servidor seriós, cal poder servir fitxers, a part de poder generar dinàmicament fitxers HTML. Si no, no podrem servir fitxers CSS, JS, imatges... o sigui, elements fonamentals per a qualsevol pàgina web.

Segurament hi hagi diverses formes de gestionar això, però aquí en mostro una. Bàsicament, quan el servidor rep una petició:

1. Mira si el camí fa referència a una extensió de fitxer vàlida
2. Mira si el camí apunta a un fitxer **que pengi del directori on està el script** (això és important per evitar atacs de [_path traversal_](https://owasp.org/www-community/attacks/Path_Traversal))
3. Si tot OK, retorna aquest fitxer. Si no, procedeix a generar un HTML dinàmicament.

Un exemple de codi per implementar-ho:

```py
import http.server
import socketserver
import urllib.parse
import os.path


PORT = 8000


class MyRequestHandler(http.server.SimpleHTTPRequestHandler):
    VALID_EXTS_TO_SERVE = ("html", "css", "js", "png", "jpg", "jpeg", "svg", "webp", "gif", "ico", "zip")

    def do_GET(self, post_data = None): 
        # primer mirem si el camí apunta a un fitxer que podem servir 
        # per seguretat, només permetrem uns concrets: (html, css, png, jpg, svg, webp, gif, zip)

        # extraiem del self.path el camí:
        parsed_path = urllib.parse.urlparse(self.path) # parsed_path.path té el camí

        cami = parsed_path.path[1:255] # eliminem el / del principi, perquè sigui relatiu a on està el script, i retallem el path per si de cas
        
        
        if self.is_file_to_send(cami): # servim el fitxer si és un de vàlid
            return http.server.SimpleHTTPRequestHandler.do_GET(self)
        else: # i si no, generem la web:
        
            # resposta per generar un fitxer dinàmic.
            self.send_response(200)
            self.send_header("Content-type", "text/html")
            self.end_headers()

            

            # Generem el contingut dinàmic, tenint present el camí (que inclou query GET) i les dades POST:
            content = self.genera_HTML(parsed_path, post_data) 
            
            self.wfile.write(content.encode("utf-8"))

    def is_file_to_send(self, rel_path: str) -> bool :
        '''
        Determina si el camí que se li passa apunta a un fitxer existent vàlid
        '''
        print(f"Validació del recurs {rel_path}...")
        ext = os.path.splitext(rel_path)[1][1:] # agafem l'extensió del pressumpte fitxer, sense incloure el .
        print(f"L'extensió demanada és {ext}")
        if not ext.lower() in self.VALID_EXTS_TO_SERVE: return False

        # comprovar que el camí no puja més amunt del directori on està el script (per seguretat!!!)

        cami_absolut = os.path.abspath(rel_path) # camí absolut del recurs demanat
        cami_absolut_arrel = os.path.abspath('.') # camí absolut del directori on està el script

        print(f"El camí absolut del recurs demanat és {cami_absolut}")
        print(f"El camí absolut d'on està el script és {cami_absolut_arrel}")

        cami_comu = os.path.commonpath((cami_absolut, cami_absolut_arrel))

        print(f"El camí comú entre els dos és {cami_absolut_arrel}")

        if not cami_comu == cami_absolut_arrel: return False # això és per evitar que es pugui explorar el sistema d'arxius, passant ../../ etc 

        print(f"Existeix el fitxer? {os.path.isfile(rel_path)}")

        return os.path.isfile(rel_path)  # comprovar que és un fitxer amb os.path.isfile()
    
    def genera_HTML(self, parsed_path, post_data) -> str :
        # aquí hi va el codi que genera la web!
        content = f"""
        <!DOCTYPE html>
        <html><!-- etc --></html>
        """  
        return content

with socketserver.TCPServer(("", PORT), MyRequestHandler) as httpd:
    print(f"Serving at port {PORT}")
    httpd.serve_forever()
```

!!! note

    Aquests exemples no desenvolupen completament la funció `genera_HTML()`, encarregada de fer tot el codi HTML. 

