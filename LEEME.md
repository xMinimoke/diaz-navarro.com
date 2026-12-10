# Web de diaz-navarro.com

## Qué hay aquí
- `index.html`: la web completa (inglés/español con el botón ES/EN).
- `CNAME`: le dice a GitHub Pages que use tu dominio.
- `media/`: aquí van tus GIFs del juego.

## Antes de publicar, cambia esto en index.html
1. El correo `hola@diaz-navarro.com` por el alias de Tuta que quieras usar.
2. `TU-USUARIO` en los enlaces de GitHub y LinkedIn.
3. Pon tu CV en PDF junto a index.html con el nombre `cv-rodrigo-diaz-navarro.pdf`.
4. Cuando tengas el GIF del juego de terror, guárdalo como `media/horror-chase.gif`
   y sustituye el texto "GIF: stalker chase" por la línea `<img ...>` que está comentada justo encima.
5. Revisa los textos de los proyectos y la sección "Progress".

## Publicarla gratis con GitHub Pages
1. Crea un repositorio público en GitHub (p. ej. `diaz-navarro.com`) y sube estos archivos.
2. En el repo: Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. En Custom domain escribe `diaz-navarro.com` y guarda.
4. En el panel DNS de tu registrador de dominio AÑADE (no borres nada):
   - 4 registros **A** para `@`:
     185.199.108.153 · 185.199.109.153 · 185.199.110.153 · 185.199.111.153
   - 1 registro **CNAME** para `www` → `xminimoke.github.io`
5. Espera a que propague (de minutos a unas horas) y marca "Enforce HTTPS" en Settings → Pages.

## MUY IMPORTANTE: no rompas el correo de Tuta
No toques los registros **MX**, ni los **TXT** (SPF, verificación de Tuta), ni los **CNAME** de DKIM
(`s1._domainkey`, `s2._domainkey`) ni `_dmarc`. La web solo necesita los A de `@` y el CNAME de `www`.
Si ya existe un registro A o CNAME en `@` o `www` (por ejemplo una página de aparcamiento del registrador),
ese sí lo puedes borrar o reemplazar.
