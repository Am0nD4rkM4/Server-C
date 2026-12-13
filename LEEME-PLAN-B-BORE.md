# Server-C — Plan B sin tarjeta: túnel TCP con bore (bore.pub)

> **Actualización 2026-12-13:** `bore.pub` estaba caído o inalcanzable
> ese día: no resolvía en DNS y su IP directa no respondió en el puerto
> 7835. La ruta que funcionó fue Pinggy; ver
> `LEEME-PLAN-C-PINGGY.md`. Esta guía queda como referencia por si
> bore.pub vuelve.

Si no tienes tarjeta para Oracle, el VPS queda bloqueado: Oracle exige
tarjeta de crédito o débito para verificar la identidad, y no acepta
tarjetas con PIN, virtuales, de un solo uso ni prepagadas. Esto está en
su propia página de preguntas frecuentes. Así que el plan B no es
"intentar Oracle sin tarjeta", es otro camino para lo mismo que querías:
que tu servidor se vea desde internet como un objetivo real, sin exponer
tu IP de casa.

## Por qué no ngrok

La guía del VPS decía "plan B (ngrok, sin tarjeta)". Eso estaba mal y
hay que corregirlo: en el plan gratis de ngrok, los túneles TCP piden
verificación con tarjeta. El túnel HTTP gratis sí funciona sin tarjeta,
pero Server-C no es HTTP, es TCP puro en el puerto 4444, así que ngrok
gratis no te sirve para esto. No lo intentes por ahí: te va a pedir la
tarjeta igual que Oracle.

## Qué es bore

`bore` es un programa chiquito, de código abierto, que hace una sola
cosa: agarrar un puerto de tu laptop y prestarle una dirección pública
para que cualquiera en internet pueda conectarse a él. No pide cuenta,
no pide correo, no pide tarjeta. Funciona así:

- Tú corres Server-C en tu laptop, en 127.0.0.1:4444, como siempre.
- Corres `bore` en otra terminal. Él abre una conexión hacia afuera,
  hacia el servidor público `bore.pub`, y te da una dirección como
  `bore.pub:41235`.
- Cuando alguien hace `nmap` o `nc` a `bore.pub:41235`, ese tráfico
  baja por el túnel hasta tu Server-C. Tu IP de casa nunca se ve: lo
  que se ve es la de `bore.pub`.

Es lo mismo que querías con el VPS —escanear algo que está en internet
y no en 127.0.0.1— pero sin crear ninguna cuenta y sin tarjeta. La
diferencia con el VPS: la dirección cambia cada vez que arrancas `bore`
(el puerto es aleatorio), y el túnel solo vive mientras `bore` está
corriendo. Para practicar un rato es perfecto; para dejar un servidor
fijo días enteros, el VPS sigue siendo mejor.

## 0. Qué necesitas

- Server-C v6 ya en tu Arch (`~/Server-C`, con `git pull` al día).
- Una clave fuerte para el servidor, que solo tú sepas. Si ya tienes
  una, usa esa; si no, invéntala larga, como `Torre-Verde-77-Cafe`.
- Nada más: ni cuenta, ni tarjeta, ni dominio.

## 1. Instalar bore en Arch

Ojo: `yay` **no** viene instalado en Arch por defecto, y D4rk-Arch
tampoco lo instala, así que `yay -S bore` a secas casi seguro te va
a decir `yay: command not found`. Tampoco asumas que tienes `cargo`:
Rust no está instalado en tu Arch, así que `cargo install bore-cli`
también fallaría primero. El camino que sí funciona con lo que ya
tienes (`git` y `base-devel` ya los instaló D4rk-Arch en el paso 2/6)
es instalar primero `yay-bin` desde el AUR y luego bore con él:

```bash
cd /tmp
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
```

Te pedirá tu contraseña de sudo y que confirmes; dale que sí. Es
el mismo patrón que ya usaste para xwinwrap (clonar, compilar,
instalar). Luego:

```bash
yay -S bore
```

Comprueba que quedó:

```bash
bore --help
```

Si ya tuvieras `yay` instalado, salta directo a `yay -S bore`. Y
solo si `which cargo` te devuelve algo, la alternativa
`cargo install bore-cli` también sirve; si no devuelve nada, no
vayas por ahí, usa el camino de `yay-bin` de arriba.

## 2. Correr Server-C para el túnel

El servidor tiene que escuchar en 127.0.0.1, no en la IP virtual
10.10.10.10, porque `bore` lo busca en tu propia máquina. En `~/Server-C`:

```bash
cd ~/Server-C
git pull
gcc -Wall -Wextra -pthread -DIP_SERVIDOR='"127.0.0.1"' -o servidor servidor.c
SERVER_C_CLAVE="tu-clave-fuerte-aqui" ./servidor
```

Debe decir `escuchando en 127.0.0.1:4444` y `Clave personalizada
activada`. Déjalo corriendo en esa terminal. No uses lab123 aquí:
este servidor sí se va a ver desde internet.

## 3. Abrir el túnel

En otra terminal, en la misma laptop:

```bash
bore local 4444 --to bore.pub
```

Te va a imprimir algo como:

```
listening at bore.pub:41235
```

Ese `41235` es tu puerto público, y cambia en cada arranque. Anótalo:
es la dirección que vas a atacar.

## 4. Escanearlo como si fuera un objetivo real

Desde tu misma laptop (el tráfico sale a internet hasta bore.pub y
vuelve, ya no es 127.0.0.1), o desde el celular con datos móviles:

```bash
nmap -p 41235 bore.pub
nmap -sV -p 41235 bore.pub
nc bore.pub 41235
```

Con `nc` entras con `LOGIN lab tu-clave-fuerte`, y en tu laptop mira
quién te visitó: `cat conexiones.log`. También puedes correr tu
escáner en Python o InfoForge contra `bore.pub:41235` (solo tu túnel,
que es tuyo).

## 5. Cuando termines de practicar

- **Cierra el túnel** con Ctrl+C en la terminal de `bore`.
- **Apaga el servidor** en su terminal con Ctrl+C, o `pkill servidor`.
- El puerto público deja de existir en ese momento: nadie más puede
  entrar. Si vuelves a correr `bore`, te dará otro puerto distinto.

## Avisos que valen oro

- **El puerto público lo puede tocar cualquiera** mientras el túnel
  está abierto, igual que el 4444 abierto de un VPS. Por eso la clave
  fuerte es obligatoria, y por eso se cierra todo al terminar.
- **No confíes en que el tráfico va cifrado de punta a punta**: bore
  cifra hacia su relay, pero el servidor es de un tercero y el
  protocolo de Server-C es texto plano. La clave viaja como texto,
  igual que en el VPS sin TLS. Por eso la clave es temporal y
  cambiable: si sospechas algo, entra y usa `CLAVE <nueva>` sin apagar
  nada, y al terminar cierras el túnel.
- **El puerto cambia cada vez.** Si cierras `bore` y lo vuelves a
  abrir, hay que mirar el puerto nuevo y escanear ese, no el viejo.
- **Si `bore.pub` no responde** algún día (es un servicio público y
  gratuito, puede caerse), la alternativa con cuenta gratis y sin
  tarjeta es playit.gg: cuenta gratis, 4 puertos, túneles TCP, te da
  una dirección como `algo.playit.gg`. Pide crear cuenta y reclamar el
  agente, así que es más pasos que bore, pero no pide tarjeta.
- El VPS de Oracle sigue siendo el plan A si consigues tarjeta: IP
  fija, no depende de un relay de terceros y el servidor vive aunque
  apagues tu laptop. Bore es el plan B para practicar hoy, sin tarjeta.

## Estado

- Guía preparada el 2026-11-20, verificada contra la documentación de
  bore (bore.pub sin cuenta, TCP puro, AUR `bore` en Arch) y contra la
  FAQ de Oracle (tarjeta obligatoria, sin PIN/virtuales/prepagadas).
- Corrección 2026-11-20 11:05 hora México: la sección 1 pedía
  `yay -S bore` y como alternativa `cargo install bore-cli`, pero
  en tu Arch no hay ni `yay` ni `cargo` (D4rk-Arch instala
  `git` y `base-devel`, no Rust ni yay). Ahora el primer paso es
  instalar `yay-bin` desde el AUR con `makepkg -si` y luego
  `yay -S bore`; el resto de la guía (`bore local 4444 --to bore.pub`,
  servidor en 127.0.0.1) se verificó contra la documentación de bore
  y no cambia.
- No probada de punta a punta aquí: el túnel necesita tu Arch y tu
  red. Si al correr `bore` te dice algo raro, mándame lo que salió y
  lo vemos.
