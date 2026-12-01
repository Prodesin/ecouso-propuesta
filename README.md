# ecouso — propuesta web 2026

Propuesta estática (HTML + CSS, JS mínimo para el menú móvil). **No es el sitio en producción.** Se abre en local con cualquier HTML (rutas relativas).

## Páginas
- `index.html` portada · `arquitectura-eficiente.html` · `certificado-energetico.html` · `passivhaus.html` · `sostenibilidad-verde.html` · `blog.html` · `contacto.html`
- `blog/`: los 7 artículos del Word (el del certificado energético usa el slug `certificado-energetico-galicia`).
- `proyectos.html`: Paderne y Villalba; **fuera del menú** (oculta, `noindex`), enlazada desde la foto de Paderne en la portada.
- `privacidad.html`, `cookies.html`, `aviso-legal.html`, `accesibilidad.html`: marcadores; faltan los textos legales definitivos.

## Estructura
`css/style.css`, `js/menu.js`, `fonts/` (Titillium Web autoalojada, WOFF desde los TTF del cliente), `img/` (WebP, todas < 300 KB; solo fotos de obra propia, logos y sellos).

## Decisiones y puntos a confirmar
- Datos de contacto, horario y nº COAG: provisionales (del diseño anterior), marcados en comentarios HTML.
- Las cuatro cifras Passivhaus se maquetan en HTML/CSS con «kWh» (los PNG del cliente dicen «kw»).
- No se usan fotos compradas, Pixabay ni `nueva bauhaus.jpg`.
- «ecouso» en minúsculas salvo inicio de frase; erratas del Word corregidas.
- Artículo Nueva Bauhaus: se quitó la mención a «mayores subvenciones públicas de la UE» (el cliente no quiere textos de Subvenciones).
- Artículo «7 razones»: se omite la invitación al vídeo, porque no hay URL.
- La tabla de bancos del final del Word se ha colocado en el artículo de hipotecas verdes (hipótesis); conviene verificar su contenido.
- Sin formulario de contacto (no hay backend): teléfono y correo.
