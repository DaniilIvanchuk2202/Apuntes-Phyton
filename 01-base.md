---
title: Servidor bàsic
description: Creació d'un servidor web bàsic amb Python
weight: 1
icon: lucide/file-text
---

# Servidor bàsic

Crear pàgines web dinàmiques amb Python sense utilitzar cap _framework_ (que és el que normalment es fa, per no reinventar la roda!) és possible tot utilitzant un mòdul ja existent, i programant la generació de codi HTML.

## Crear el servidor

1. Importar els mòduls requerits (`http.server` i `socketserver`) per crear un servidor bàsic.
2. Definir el gestor de peticions (_Request Handler_): crear una classe que gestiona les peticions entrants i genera el contingut dinàmic

Exemple:

```py
import http.server
import socketserver

PORT = 8000

class MyRequestHandler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        
        # Generate dynamic content
        content = f"""
        <html>
        <head><title>Dynamic Page</title></head>
        <body>
        <h1>Welcome to My Dynamic Page</h1>
        <p>Current Path: {self.path}</p>
        </body>
        </html>
        """
        self.wfile.write(content.encode('utf-8'))

with socketserver.TCPServer(("", PORT), MyRequestHandler) as httpd:
    print(f"Serving at port {PORT}")
    httpd.serve_forever()
```

## Córrer el servidor

Amb aquest programa, és molt fàcil:

- Deses el codi a un fitxer, com ara `server.py`
- Executes el codi amb `python server.py`
- Des del navegador a la mateixa màquina anar a l'adreça http://localhost:8000 per veure la pàgina.

## Punts clau

- Aquest muntatge utilitza les biblioteques pròpies de Python, de manera que és lleuger i fàcil d'entendre
- pots modificat el mètode `do_GET` per generar contingut diferent basat en el camí de la petició o dels paràmetres

!!! warning

    Aquest muntatge només serveix per a projectes petits o per aprendre. Per a aplicacions grans, millor [utilitzar un framework](https://www.geeksforgeeks.org/blogs/best-python-frameworks/), com [Django](https://www.djangoproject.com/) o [Flask](https://flask.palletsprojects.com/en/stable/).

