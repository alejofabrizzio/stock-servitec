# Conectar servitecmg.com.ar a la web

Mientras el dominio no apunte a Vercel, las direcciones del sitio
(canonical, Open Graph, sitemap y robots) apuntan a
`https://stock-servitec-web.vercel.app`, para que Google pueda indexar.

**Cuando el dominio ya resuelva a Vercel**, hacer el reemplazo inverso en
los 19 archivos: `https://stock-servitec-web.vercel.app` ->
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
