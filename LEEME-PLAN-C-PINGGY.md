# Server-C — Plan C sin tarjeta: túnel TCP con Pinggy

Actualizado el 2026-12-13. El plan B era bore, pero ese día `bore.pub`
no resolvía en DNS y su IP directa no respondió en el puerto 7835. La
prueba confirmó que no era la red de Luis: otros dominios sí resolvían.
La ruta que funcionó fue Pinggy.

Pinggy presta una dirección pública temporal a tu Server-C usando SSH.
En el plan gratuito no pide cuenta ni tarjeta, el túnel TCP dura 60
minutos y la dirección cambia cada vez que lo abres. Solo úsalo con tu
propio Server-C o con un objetivo que tengas autorización para probar.

## 1. Levantar Server-C en local

Server-C debe escuchar en `127.0.0.1:4444`, que es donde Pinggy lo va a
buscar. En una terminal:

```bash
cd ~/Server-C
git pull
gcc -Wall -Wextra -pthread -DIP_SERVIDOR='"127.0.0.1"' -o servidor servidor.c
SERVER_C_CLAVE="tu-clave-fuerte" ./servidor
```

Usa una clave fuerte inventada por ti. Nada de `lab123`: mientras el
túnel esté abierto, cualquiera que conozca la dirección temporal puede
tocar el puerto. Déjalo corriendo en esa terminal.

## 2. Abrir el túnel Pinggy

En otra terminal:

```bash
ssh -p 443 -o ServerAliveInterval=30 -R0:127.0.0.1:4444 tcp@free.pinggy.io
```

Si SSH pregunta si confías en la clave del servidor, escribe `yes`.
Pinggy imprime una dirección temporal parecida a:

```text
tcp://algo.run.pinggy-free.link:36321
```

Déjala corriendo. Anota el host y el puerto; cambian en cada arranque.

## 3. Entrar desde fuera con nc

En una tercera terminal, cambiando host y puerto por los tuyos:

```bash
nc -v algo.run.pinggy-free.link 36321
```

Deberías ver el banner `D4rkLab v6`. Dentro puedes escribir:

```text
AYUDA
LOGIN lab tu-clave-fuerte
QUIEN
HORA
SALIR
```

El usuario es `lab`. La clave es la que pusiste en `SERVER_C_CLAVE` al
levantar el servidor; no la compartas ni la pongas en fotos.

Si tras `SALIR` el servidor responde `Adios` pero `nc` no vuelve al
prompt, haz Ctrl+C en la terminal cliente. Server-C ya cerró su lado;
el que se quedó esperando teclado es `nc`.

## 4. Escanear el puerto público

Para comprobar el puerto sin que nmap se quede en las sondas de
servicio:

```bash
nmap -Pn -p 36321 algo.run.pinggy-free.link
```

Cambia el puerto y el host por los de tu túnel. Ojo con
`nmap -Pn -sV`: el 2026-12-13 se quedó en `0.00%` más de 33 segundos,
porque manda muchas sondas a un servicio desconocido y Server-C espera
comandos. Para esta práctica, `nc` directo y nmap sin `-sV`.

## 5. Cerrar todo al terminar

Mientras Pinggy siga corriendo, tu Server-C sigue accesible desde
internet. Al terminar:

1. Ctrl+C en la terminal de Pinggy.
2. Ctrl+C en la terminal de Server-C.
3. Verifica que el puerto local ya no escucha:

```bash
ss -ltn | grep ':4444' || echo "4444 cerrado"
```

Si sale `4444 cerrado`, la práctica quedó cerrada.

## Notas

- El tráfico de Server-C es texto plano; la clave viaja como texto por
  el túnel. Usa una clave temporal fuerte y cierra todo al terminar.
- En `conexiones.log` la conexión puede salir como `127.0.0.1`, porque
  Pinggy entrega el tráfico localmente a tu Server-C.
- Si Pinggy no responde algún día, playit.gg queda como alternativa,
  pero pide cuenta.
