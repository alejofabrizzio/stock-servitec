# Conectar servitecmg.com.ar a la web

Mientras el dominio no apunte a Vercel, las direcciones del sitio
(canonical, Open Graph, sitemap y robots) apuntan a
`https://servitecmg.vercel.app`, para que Google pueda indexar.

**Cuando el dominio ya resuelva a Vercel**, hacer el reemplazo inverso en
los 19 archivos: `https://servitecmg.vercel.app` ->
`https://servitecmg.com.ar`. Vercel redirige solo la direccion vieja a la
nueva, asi que no se pierde lo indexado.

## Lo que hay que cargar en el DNS

Cambiar SOLO estos dos:

| Tipo  | Nombre | Valor                                   |
|-------|--------|-----------------------------------------|
| A     | @      | 216.198.79.1                            |
| CNAME | www    | 7a3abd53192eb013.vercel-dns-017.com.    |

## Lo que NO se toca (es el correo, se cae si se borra)

Relevado el 29/11/2026 con `dig`:

| Tipo | Nombre | Valor                          |
|------|--------|--------------------------------|
| A    | mail   | 200.58.112.30                  |
| A    | mx1    | 200.58.122.206                 |
| A    | ftp    | 200.58.112.30                  |
| MX   | @      | 0 mail.servitecmg.com.ar       |
| MX   | @      | 20 mx1.servitecmg.com.ar       |
| TXT  | @      | v=spf1 include:comp.hostmar.com -all |

Hoy el dominio tiene `A @ -> 200.58.112.30` (el hosting de correo de
Donweb) y `www` como CNAME a la raiz. Esos dos son los que se reemplazan.

## Las dos vias

1. **Que Donweb los cargue.** Es lo pedido al soporte y no respondieron.
   La cuenta de Alejo no muestra el panel de DNS: la ruta Cloud & IaaS ->
   Dominios & DNS pide contratar un Cloud Server pago.

2. **Mover el DNS a Vercel desde NIC.ar.** Entrar a nic.ar con clave
   fiscal, en el dominio cambiar los delegados de `ns3.hostmar.com` y
   `ns4.hostmar.com` por los de Vercel (`ns1.vercel-dns.com` y
   `ns2.vercel-dns.com`), y despues recrear en Vercel toda la tabla de
   arriba, el correo incluido. Tarda unas horas en propagar.

## Zona DNS completa de servitecmg.com.ar (relevada el 29/11/2026)

Si se mueve el DNS a Vercel hay que recrear TODO esto, o se cae el correo.

| Tipo  | Nombre            | Valor |
|-------|-------------------|-------|
| A     | @                 | **216.198.79.1** (nuevo: la web) |
| CNAME | www               | **7a3abd53192eb013.vercel-dns-017.com.** (nuevo: la web) |
| A     | mail              | 200.58.112.30 |
| A     | mx1               | 200.58.122.206 |
| A     | ftp               | 200.58.112.30 |
| CNAME | autodiscover      | servitecmg.com.ar. |
| CNAME | autoconfig        | servitecmg.com.ar. |
| MX    | @ (prio 0)        | mail.servitecmg.com.ar |
| MX    | @ (prio 20)       | mx1.servitecmg.com.ar |
| TXT   | @                 | v=spf1 include:comp.hostmar.com -all |
| TXT   | _dmarc            | v=DMARC1; p=none |
| TXT   | mail._domainkey   | v=DKIM1; g=*; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCktaGkaK1DbMW1KVkb4XR2WOhQS5B+k7EHU1dOVT80Erhl77VqHMTW1EfMoin1FOSicLFt/q08GxqbPW76nClEkUoYetveRM7/uTKlfseDR2nkXwleqVmrhWJ71DuBU3KlojOFJLq6onraE6+mhBqbdMqX6yZ4WFkvmfIvIzGpxQIDAQAB |

Hoy la zona la sirven `ns3.hostmar.com` y `ns4.hostmar.com` (Donweb).

## Por que no se puede editar desde la cuenta de Alejo

Verificado el 29/11/2026 entrando al panel: la cuenta de Donweb de
fabrizzioalejoo@gmail.com **no tiene ningun servicio contratado**. El
dashboard ofrece comprar hosting; Dominios ofrece comprar el dominio;
Web Hosting ofrece planes. El correo y la zona DNS estan bajo otra
cuenta, la de quien contrato el correo.

Por eso quedan dos caminos: conseguir el acceso a esa cuenta, o mover la
delegacion desde NIC.ar (ahi el dominio si esta a nombre de la SRL).

## Estado al 29/11/2026, 18:25

**Hecho:** la zona entera ya esta cargada en Vercel (cuenta alejo23,
dominio servitecmg.com.ar). Verificado en el panel: mail, mx1, ftp,
autodiscover, autoconfig, los dos MX, el SPF, el DMARC y el DKIM. La web
(@ y *) la resuelve Vercel sola con sus ALIAS.

**Falta:** cambiar la delegacion en NIC.ar, de
`ns3.hostmar.com` / `ns4.hostmar.com` a
`ns1.vercel-dns.com` / `ns2.vercel-dns.com`.
Ese paso pide clave fiscal, asi que lo hace Alejo.

Como la zona ya esta completa del otro lado, el correo no deberia cortarse:
al propagar, los MX siguen apuntando a los mismos servidores de hostmar.

## Cambio de plan, 29/11/2026 18:40

Alejo no tiene a mano la clave fiscal de la SRL, asi que NIC.ar queda
frenado. Para no depender de eso, la web pasa a **servitecmg.vercel.app**,
que es gratis, sale al aire al instante y se puede dictar por telefono.
Todas las direcciones del sitio apuntan ahi.

La zona del correo ya cargada en Vercel **se deja como esta**: no molesta
y queda lista para el dia que se consiga el acceso.

Segun lo que paso Alejo, hoy 29/11 la delegacion habria cambiado de
`ns3/ns4.hostmar.com` a `ns1/ns2.donweb.com`. A las 18:40 todavia no se
ve propagado (sigue dando hostmar desde 8.8.8.8). Si eso se confirma, el
DNS pasa a administrarse desde el panel nuevo de Donweb y conviene
reintentar por ahi antes que por NIC.ar.

### Para cuando el dominio se destrabe

1. En el DNS: `A @ -> 216.198.79.1` y `CNAME www -> 7a3abd53192eb013.vercel-dns-017.com.`
   (o delegar a ns1/ns2.vercel-dns.com, que ya tiene la zona cargada).
2. En el repo: reemplazar `https://servitecmg.vercel.app` por
   `https://servitecmg.com.ar` en los 20 archivos.
3. Verificar que `ventas@servitecmg.com.ar` siga recibiendo.

## El dia que el dominio funcione: que hacer con los links ya repartidos

El link `servitecmg.vercel.app` va a quedar cargado en varios lados
(Instagram, Facebook, la ficha de Google, los videos). **Ninguno se
actualiza solo.** Para que nada quede roto:

1. En Vercel, en el dominio `servitecmg.vercel.app`, poner **Redirect to
   servitecmg.com.ar** (opcion "Redirect to Another Domain"). Con eso el
   link viejo sigue andando siempre y manda al dominio nuevo, aunque no se
   toque nada mas.
2. Recien despues, y con calma, cambiar el texto del link en Instagram,
   Facebook y la ficha de Google, para que se luzca el dominio propio.
3. Regrabar los dos videos con `servitecmg.com.ar` en pantalla.

El orden importa: primero la redireccion, despues los cambios. Asi en
ningun momento hay un link muerto.
