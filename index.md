---
title: Servidor web
description: Creació d'un servidor web bàsic amb Python
weight: 24
---

# Servidor web

Aquí veurem com programar un servidor web bàsic amb Python. És més una prova de concepte que no pas un servidor web preparat per funcionar en un entorn de producció. 

!!! warning

    En entorns de producció, caldria activar mesures de seguretat. Internet és un espai lamentablement molt hostil

## Peticions a una web

Quan escrivim una URL a la barra del navegador, passen moltes coses fins que ens arriba la web completa.

La primera d'elles és la resolució del nom (DNS):

![resolució DNS](img/peticio_DNS.svg)

Amb aquesta fase, el navegador aconsegueix la IP del servidor web (`campus.institutpedralbes.cat`, en aquest cas). A continuació, fa la petició (_request_) pròpiament dita:

![web request](img/peticio_http.svg)
