# El dominio de la web

La web institucional vive en **https://servitecmg.online**, registrado en
Donweb el 02/12/2026 (vence el 02/12/2027, $12.900/año, servicio #6697722).
Todas las direcciones del sitio -canonical, Open Graph, sitemap y robots-
apuntan ahí.

`servitecmg.vercel.app` sigue funcionando y Vercel lo mantiene como alias,
así que lo que Google ya tenía indexado no se pierde.

## Cómo está configurado

En **Vercel** (proyecto `servitecmg`, Settings -> Domains):

| Dominio                 | Qué hace                                      |
|-------------------------|-----------------------------------------------|
| `servitecmg.online`     | Production (la web)                           |
| `www.servitecmg.online` | Redirección permanente (308) al dominio corto |
| `servitecmg.vercel.app` | Production (alias viejo, se mantiene)         |

En la **zona DNS de Donweb** (Mis Dominios -> servitecmg.online ->
Nameservers y Zona DNS):

| Tipo  | Nombre                  | Contenido           |
|-------|-------------------------|---------------------|
| A     | servitecmg.online       | 216.198.79.1        |
| CNAME | www.servitecmg.online   | servitecmg.online   |

Los nameservers quedaron en `ns1.donweb.com` / `ns2.donweb.com`.

## El correo NO está en este dominio

`ventas@servitecmg.com.ar` sigue en el dominio viejo, con su propio MX en
Donweb. El sitio lo usa tal cual en los `mailto:` y en los datos
estructurados: **no reemplazar esas direcciones** al tocar las del dominio.

## servitecmg.com.ar (el dominio viejo, sin resolver)

Sigue siendo de Servitec MG SRL (NIC Argentina, CUIT 30-71017365-2, vence el
02/07/2027) pero **no se puede apuntar a Vercel**: la zona DNS está en un
área de clientes de Donweb atada al correo `smgsoldadura@hotmail.com`, al que
Alejo no entra, y Donweb no aplica cambios salvo que el pedido salga de esa
cuenta (ticket #161075304).

Las dos vías para recuperarlo, el día que haga falta:

1. **Entrar a ese Hotmail.** En Donweb, la opción "Solo con email" manda un
   enlace de acceso sin contraseña, así que alcanza con abrir ese buzón.
2. **NIC.ar.** Con CUIT/CUIL y clave fiscal AFIP nivel 2 o más se cambia la
   delegación a los nameservers de Vercel, sin depender de Donweb. Al entrar
   hay que seleccionar a Servitec MG SRL como persona jurídica representada.

Si alguna vez se llega a esa zona, lo único que hay que cambiar es
`A @ -> 216.198.79.1` y `CNAME www -> 7a3abd53192eb013.vercel-dns-017.com.`,
sin tocar MX, `mail`, `mx1`, el TXT del SPF ni el DKIM: de eso depende el
correo de la empresa.

## Google

El dominio está dado de alta en Search Console como propiedad de dominio
(`sc-domain:servitecmg.online`, cuenta fabrizzioalejoo@gmail.com), verificado
con un registro TXT en la zona:

| Tipo | Nombre            | Contenido                                 |
|------|-------------------|-------------------------------------------|
| TXT  | servitecmg.online | google-site-verification=xuXROp1ERQT16... |

**Ese TXT no se borra**: si se va, Google pierde la verificación. El sitemap
`https://servitecmg.online/sitemap.xml` ya quedó enviado.

## Por qué `servitecmg.online/admin/` daba 404 (13/12/2026)

**No estaba roto: son dos proyectos de Vercel distintos sobre el mismo repo.**

| Proyecto | Qué carpeta sirve | Dominio |
|---|---|---|
| **`servitecmg`** | **`web/`** (esta carpeta) | **servitecmg.online** |
| **`stock-servitec`** | la **raíz** del repo | stock-servitec.vercel.app |

El admin —el generador de flyers y el panel de prospección— vive en `admin/`
de la **raíz**, o sea en el proyecto `stock-servitec`. Desde `servitecmg.online`
nunca se vio, porque ahí la raíz es `web/` y `web/admin/` no existía.

**Se arregló con un atajo**, no mudando el admin: `web/admin/prospeccion/` y
`web/admin/marketing/` son dos páginas que redirigen a `stock-servitec.vercel.app`.
Llevan `noindex` para que no entren en Google.

**Si se agrega una sección nueva al admin**, hay que crear su atajo acá también,
o entrar directo por `stock-servitec.vercel.app/admin/<seccion>/`.
