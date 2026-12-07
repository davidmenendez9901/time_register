# Time Register

Este repositorio **ya no contiene la app**. Solo mantiene las URLs antiguas de GitHub Pages y las redirige al sitio canónico.

- App Flutter: https://github.com/davidmenendez9901/time_register_app
- Web canónica: https://timeregister.davidmenendez.dev/
- Stubs públicos: https://davidmenendez9901.github.io/time_register/

Las rutas de la tabla son relativas a esa base (`/time_register/` en un *project site* de Pages).

Clonar este repo y ejecutar `flutter pub get` **no funciona**: no hay `pubspec.yaml` ni `lib/`. Ese flujo vive en `time_register_app`.

## Mapa

| Archivo | URLs en Pages | Destino |
|---|---|---|
| `index.html` | `/`, `/index.html`, `/index` (HTTP 200) | https://timeregister.davidmenendez.dev/ |
| `privacy.html` | `/privacy.html`, `/privacy` (HTTP 200) | https://timeregister.davidmenendez.dev/privacidad/ |
| `404.html` | `/404.html`, `/404` (HTTP 200) y cualquier otra ruta **dentro** de `/time_register/` (HTTP 404, mismo cuerpo) | https://timeregister.davidmenendez.dev/ |
| `README.md` | `/README.md` (HTTP 200, `text/markdown`) | el Markdown crudo; **no** hay pretty URL `/README` |
| `.nojekyll` | `/.nojekyll` (HTTP 200, cuerpo vacío, `application/octet-stream`) | desactiva Jekyll; el sitio se sirve tal cual |

`index.html` y `404.html` son **el mismo contenido**. Si cambias la home, edita los dos.

Con `.nojekyll`, **cada fichero en la raíz es una URL pública**. El `README.md` de `main` se sirve en `https://davidmenendez9901.github.io/time_register/README.md` (SHA en vivo = git). `/README` (sin `.md`), `/readme.md` y `/README.MD` caen al 404 personalizado.

No hay `robots.txt`, `favicon.ico` ni `sitemap.xml` aquí: esas rutas (y las anidadas tipo `/foo/bar`) responden 404 con el cuerpo de `404.html` y saltan a la home del sitio nuevo. El `robots.txt` canónico vive en https://timeregister.davidmenendez.dev/robots.txt (`Allow: /`, sitemap en el mismo host, y `Disallow` de `/admin/`, `/django-admin/` y `/configuracion-de-cookies/`).

### Pretty URLs, barra final y mayúsculas

Pages sirve `nombre.html` también en `/nombre` (sin extensión y **sin barra**). `/privacy`, `/index` y `/404` no son archivos extra. Una barra extra en el medio (`//privacy.html`) se normaliza y sigue sirviendo el fichero.

Eso **no** aplica a `.md` ni a `.htm`: `/README` y `/privacy.htm` / `/privacy.HTML` son 404. Solo se recorta la extensión `.html` en minúsculas.

Con barra **no** hay alias: HTTP 404 y cuerpo de `404.html` → home del sitio nuevo. Aplica a directorios (`/privacy/`, `/index/`, `/404/`) **y** a la extensión (`/privacy.html/`, `/index.html/`). Una barra codificada (`/privacy.html%2F`) tampoco es alias: 404.

Las rutas son **case-sensitive**. `/Privacy`, `/PRIVACY`, `/INDEX` o `/Index.html` no coinciden con los ficheros y caen al 404. Codificar la mayúscula (`%50rivacy.html` = `Privacy.html`) tampoco evita el 404.

El *project path* también distingue mayúsculas: `…/Time_register/` o `…/TIME_REGISTER/` **no** entran en este sitio. GitHub responde su 404 por defecto (otro HTML, ~9 KB, con `Content-Security-Policy`), igual que `https://davidmenendez9901.github.io/` (no hay *user site*). Un 404 con CSP es señal de que **no** estás en `/time_register/`.

No hay stub en español: `/privacidad` y `/privacidad/` aquí también caen al 404 personalizado.

Query strings (`?utm=…`) y fragmentos (`#seccion`) no cambian el archivo servido. El salto del cliente **no** los reenvía: `location.replace` y el meta refresh usan la URL de destino tal cual está en el HTML. `location.replace` sustituye la entrada del historial para que Atrás no vuelva al stub.

## Cómo redirige

En HTTPS, **el contenido no hace `301`/`302`**: Pages sirve el HTML y el **cliente** salta. Sí hay dos 301 de servidor en este host:

1. HTTP → HTTPS: `http://davidmenendez9901.github.io/time_register/` → `https://…/time_register/`
2. *Project site* sin barra: `https://davidmenendez9901.github.io/time_register` → `https://davidmenendez9901.github.io/time_register/`

Cada HTML usa cuatro capas que deben apuntar al mismo destino:

1. `<link rel="canonical">` — URL canónica para buscadores.
2. `<meta http-equiv="refresh" content="0; url=…">` — salto sin JavaScript.
3. `location.replace(…)` — salto inmediato en el navegador (sin dejar el stub en el historial).
4. Enlaces visibles (ES y EN) — si el refresh y JS fallan.

`curl -sI` solo muestra 200/404 (o esos 301 de servidor). El destino de contenido está en el cuerpo (`curl -s`).

## Métodos HTTP, caché y ETag

Pages sirve **GET y HEAD**. OPTIONS, POST, PUT, DELETE, PATCH y TRACE responden **405** en el borde (Varnish, cuerpo `405 Not Allowed`, sin cabecera `Allow`). CONNECT responde **400**. No hay API detrás de estos HTML.

Usa `curl -sI` para inspeccionar cabeceras (HEAD). `curl -X HEAD` suele fallar con *curl 18* (`transfer closed with N bytes remaining to read`) porque envía HEAD pero espera el `Content-Length` del GET.

Las respuestas **200** llevan `Cache-Control: max-age=600` (~10 min), `Last-Modified` del último build, `ETag`, `content-type: text/html; charset=utf-8`, `Access-Control-Allow-Origin: *`, `Vary: Accept-Encoding` y HSTS `max-age=31556952`. No hay CSP ni `X-Frame-Options` en estos stubs. Un `If-None-Match` o un `If-Modified-Since` con esa fecha devuelve **304** (cuerpo vacío).

Las **404** personalizadas **no** anuncian `max-age` ni `Last-Modified`, pero sí el ETag del cuerpo de `404.html` (el mismo que la home) y el HSTS. Un `If-None-Match` o `If-Modified-Since` sobre un 404 **sigue siendo 404**, no 304. La CDN (Fastly) igual puede servir HIT.

Con `Accept-Encoding: gzip` las 200 salen gzip (`content-encoding: gzip`) y el ETag pasa a **débil** (`W/"6ad0635e-3c8"`). Sin esa cabecera (o con `br`) el cuerpo va sin comprimir y el ETag es **fuerte** (`"6ad0635e-3c8"`). El navegador pide gzip; `curl` por defecto no. Las dos formas de ETag siguen dando 304 en las 200. Brotli no se aplica.

Las 200 anuncian `accept-ranges: bytes`. Un **GET** con `Range` puede devolver **206** (`content-range`). `curl -sI -H 'Range: …'` es HEAD y a menudo muestra 200: no lo uses para comprobar Range.

## Publicación

GitHub Pages (Settings → Pages; verificado en la API del repo):

- Branch `main`, carpeta `/`
- Builder clásico (`build_type: legacy`): no hay workflow en `.github/`. GitHub ejecuta el workflow interno `pages-build-deployment` (no está en este repo).
- `404.html` personalizado (`custom_404: true`)
- HTTPS forzado (`https_enforced`, más HSTS `max-age=31556952`)
- Sin `CNAME`: el dominio canónico es el sitio nuevo, no `github.io`

Tras un push, espera esos ~10 min de caché o fuerza recarga.

El último build publicado sigue siendo `bbf2365` (15 oct 2026). Un cambio de README no se ve en las URLs públicas hasta que se mergea a `main`. Mergear el README **sí** cambia `/README.md` en Pages; **no** cambia el HTML de los stubs. La API pública de Pages sin token responde 404; usa `gh`.

```bash
gh api repos/davidmenendez9901/time_register/pages --jq '{status,build_type,cname,https_enforced,source}'
gh api repos/davidmenendez9901/time_register/pages/builds/latest --jq '{status,commit,updated_at}'
```

## Cambiar un destino

1. Actualiza las cuatro capas del HTML.
2. Si el destino es la home, replica el cambio en `index.html` y `404.html`.
3. En el sitio nuevo la política es `/privacidad/` (`/privacidad` sin barra hace 301 a esa URL). No apuntes stubs a `/privacy` ni `/privacy/` de ese host: `/privacy` redirige a `/privacy/`, que responde 404. Tampoco existen allí `/privacy.html` ni `/privacidad.html`.
4. Comprueba en el **navegador** y en minúsculas. Un servidor local no replica las pretty URLs de Pages (`/privacy` sin `.html`), el 404 personalizado, el 404 por defecto fuera de `/time_register/`, ni el 301 del *project site* sin barra.

```bash
# Vista local (solo archivos con extensión):
python3 -m http.server 8000
# http://127.0.0.1:8000/privacy.html  → el stub
# http://127.0.0.1:8000/privacy       → 404 local, no el de Pages
# http://127.0.0.1:8000/README.md     → el Markdown, igual que en Pages

BASE=https://davidmenendez9901.github.io/time_register
curl -sI "$BASE"                  # 301 a $BASE/
curl -sI "$BASE/"                 # 200, salto a la home
curl -sI "$BASE/privacy"          # 200, mismo cuerpo que privacy.html
curl -sI "$BASE/privacy/"         # 404, cuerpo de 404.html
curl -sI "$BASE/privacy.html/"    # 404: barra después de .html tampoco es alias
curl -sI "$BASE/privacy.html%2F"  # 404: barra codificada tampoco
curl -sI "$BASE/privacy.htm"      # 404: .htm no es alias de .html
curl -sI "$BASE/index/"           # 404, igual
curl -sI "$BASE/404"              # 200: pretty URL de 404.html
curl -sI "$BASE/404.html"         # 200: el fichero existe
curl -sI "$BASE/Privacy"          # 404: case-sensitive
curl -sI "$BASE/%50rivacy.html"   # 404: %50 es P mayúscula
curl -sI "$BASE/privacidad"       # 404: no hay stub en español
curl -sI "$BASE/robots.txt"       # 404: no hay robots aquí
curl -sI "$BASE/README.md"        # 200, text/markdown (el README de main)
curl -sI "$BASE/README"           # 404: no hay pretty URL para .md
curl -sI "https://davidmenendez9901.github.io/"           # 404 por defecto de GitHub (CSP)
curl -sI "https://davidmenendez9901.github.io/Time_register/"  # igual: path del repo en minúsculas
curl -sI -X OPTIONS "$BASE/"      # 405 Varnish
curl -sI -X PATCH "$BASE/"        # 405 Varnish
curl -sI -H 'If-None-Match: "ETAG-de-un-200"' "$BASE/"   # 304
curl -sI -H 'If-Modified-Since: Thu, 15 Oct 2026 05:23:42 GMT' "$BASE/"  # 304
curl -sI -H 'If-None-Match: "ETAG-de-un-200"' "$BASE/x"  # sigue 404
curl -sI -H 'Accept-Encoding: gzip' "$BASE/"  # ETag débil W/"…", cuerpo gzip
curl -sI "http://davidmenendez9901.github.io/time_register/"  # 301 a HTTPS
curl -s  "$BASE/privacy.html" | grep -E 'canonical|refresh|location.replace|href='
curl -sS "$BASE/" | sha256sum     # debe coincidir con sha256sum index.html
```

## Qué no hacer

- No republicar aquí la landing ni la política. El texto canónico está en el sitio nuevo.
- No conviertas estas páginas en un `301` de servidor: Pages no lo ofrece para archivos sueltos. Los únicos 301 de este host son HTTP→HTTPS y la barra del *project site*.
- No borres `.nojekyll`. Sin él, Jekyll puede ignorar o transformar ficheros.
- No trates `/privacy/` ni `/privacy.html/` (barra en *este* sitio) como alias de la política.
- No asumas que `/Privacy`, `/INDEX`, `%50rivacy.html` o `/privacy.htm` redirigen a la política o a la home *como alias*: son 404.
- No esperes un `robots.txt` en `github.io`: esa URL cae al 404 personalizado. El de crawlers está en el sitio nuevo.
- No uses `curl -X HEAD` para diagnosticar: usa `curl -sI`. No uses `-sI` para comprobar `Range` (es HEAD).
- No compares el ETag de `curl` (fuerte, sin gzip) con el de un navegador (débil, `W/"…"`) como si fueran URLs distintas.
- No asumas que un `If-None-Match` o `If-Modified-Since` sobre una ruta desconocida da 304: el 404 personalizado no valida así.
- No confundas el 404 personalizado de `/time_register/…` con el 404 por defecto de GitHub (user site o path del repo mal escrito): ese último trae CSP y otro HTML.
- No restaures ni documentes la app Flutter aquí: ese código está en `time_register_app`.
