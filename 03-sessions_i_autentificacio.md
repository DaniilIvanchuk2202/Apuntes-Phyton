---
title: Sessions i autenticació
description: Gestió de sessions (persistència entre peticions)
weight: 3
icon: lucide/key-round
---

# Sessions i autenticació

![galeta](img/petit-biscuit.svg){ align=right style="max-width: 200px" }

Cada cop que es fa una petició, s'executa el mètode, perdent-se les variables. Però sovint volem poder guardar informació entre peticions (persistència d'informació entre peticions), de manera que, per exemple, si es comprova que un usuari s'ha autenticat, puguem servir-li cert contingut exclusiu.

![En construcció](../../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)

Parlar de cookies!

Possibles fonts:

- <https://hexshift.medium.com/implementing-basic-session-management-in-a-lightweight-python-web-framework-77727ec30f43> (pocs detalls, més l'esquema general)
- <https://pwp.stevecassidy.net/bottle/sessions/> Session management, inclou fragments de codi i accés a BD
- <https://docs.python.org/3/library/http.cookies.html>


Via Duck.ai:

To implement session management in Python's `http.server`, you can use cookies to track user sessions. When a user first connects, generate a unique session ID, store it in a cookie, and send it back to the client; then, on subsequent requests, check for this cookie to maintain the session state.

Overview of Session Management in Python's HTTP Server

Session management allows a web application to maintain user state across multiple requests. In Python's http.server, you can implement session management using cookies to track user sessions.

Steps to Implement Session Management

1. Set Up the HTTP Server

You need to create a basic HTTP server using the http.server module. Here’s a simple setup:

```py
from http.server import BaseHTTPRequestHandler, HTTPServer
import http.cookies
import uuid

class SimpleHTTPRequestHandler(BaseHTTPRequestHandler):
    sessions = {}

    def do_GET(self):
        cookie = http.cookies.SimpleCookie(self.headers.get('Cookie'))
        session_id = cookie.get('session_id')

        if session_id and session_id.value in self.sessions:
            user_data = self.sessions[session_id.value]
        else:
            session_id = str(uuid.uuid4())
            self.sessions[session_id] = {'user': 'new_user'}
            self.send_header('Set-Cookie', f'session_id={session_id}; Path=/')

        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(f'Hello, {self.sessions[session_id.value]["user"]}!'.encode())

def run(server_class=HTTPServer, handler_class=SimpleHTTPRequestHandler, port=8000):
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    httpd.serve_forever()
```

![En construcció](../../src/images/en-construccio-guai-flux1-krea-dev_fp8_scaled.safetensors-202511021456-seed630068225786111-steps20-cfg1-euler-simple_00001_.jpg)


