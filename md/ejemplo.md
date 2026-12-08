# S12 · Sindicación de contenidos: RSS y Atom

!!! info "Sesión 12 · UD4 Sindicación"
    Lenguajes de marcas y sistemas de gestión de información (LMSGI) · 1.º · RA3, CE a) – g)

!!! abstract "En esta sesión"
    Repaso de XML (S11) · qué es la sindicación y para qué sirve · estructura de un canal RSS 2.0 y Atom 1.0 · formatos de fecha · validar, publicar y suscribirse · errores típicos · práctica P12.

---

## Esto es un ejemplo!

!!! note "RSS y Atom son XML"
    Todo lo visto en la S11 (bien formado, entidades, CDATA, espacios de nombres) se aplica aquí.

| Necesito… | Código |
|---|---|
| Declarar el documento | `<?xml version="1.0" encoding="UTF-8"?>` |
| Un elemento vacío llamado `oferta` | `<oferta/>` |
| Escribir `&` dentro del texto | `&amp;` |
| Texto con `<` y `&` sin escaparlos | `<![CDATA[ … ]]>` |
| Declarar el prefijo `prov` para un vocabulario | `xmlns:prov="https://…"` |
| Comprobar en la terminal que está bien formado | `xmllint --noout fichero.xml` |

## 1. ¿Qué es la sindicación?

La sindicación permite **recibir en un solo sitio las novedades de muchas webs**.

```
 Web de TecnoSur ──┐
 Blog de un medio ─┼──▶ canal (fichero XML) ──▶ AGREGADOR ──▶ la persona lee
 Avisos de INCIBE ─┘    con las novedades       (lector RSS)    todo junto
```

- Cada web publica un **canal** (*feed*): un fichero XML con sus últimas publicaciones.
- Un **agregador** revisa esos canales periódicamente y enseña lo que haya de nuevo.
- La persona se **suscribe** al canal y ya no necesita entrar en cada web.

### Ventajas

- **Usuario:** lo tiene todo reunido, sin algoritmos ni anuncios, y no tiene que dar su correo.
- **Quien publica:** llega a sus lectores sin depender de las redes sociales, con un formato estándar.
- **Máquinas:** el XML se procesa con facilidad, así que otros programas pueden reutilizar el contenido.

### Ámbitos de aplicación

| Ámbito | Ejemplos |
|---|---|
| Noticias y blogs | Periódicos, blogs técnicos; en WordPress cualquier blog ofrece su canal en `/feed` |
| Pódcast | Se distribuyen todos mediante un canal RSS que enlaza los audios |
| Administración pública | Boletines oficiales (BOE, DOGV), avisos, convocatorias |
| Seguridad informática | Avisos de INCIBE-CERT, vulnerabilidades (CVE), boletines de fabricantes |
| Software | Nuevas versiones (las *releases* de GitHub se ofrecen en Atom), estado de servicios |
| Comercio | Novedades y ofertas de una tienda, como TecnoSur |

!!! tip "Buena práctica de administración de sistemas"
    Suscribirse a los avisos de seguridad y a las nuevas versiones del software que se mantiene.

### Las dos tecnologías: RSS y Atom

| | RSS 2.0 | Atom 1.0 |
|---|---|---|
| Nombre | *Really Simple Syndication* | *Atom Syndication Format* |
| Estándar | Especificación de la comunidad (2003) | RFC 4287 del IETF (2005) |
| Raíz | `<rss version="2.0">` → `<channel>` | `<feed xmlns="http://www.w3.org/2005/Atom">` |
| Cada noticia | `<item>` | `<entry>` |
| Fecha | RFC 822: `Wed, 21 Oct 2026 10:00:00 +0200` | RFC 3339: `2026-10-21T10:00:00+02:00` |
| Contenido | `description` (texto o HTML escapado) | `summary` y `content` con tipo declarado |
| Uso | El más extendido (pódcast, blogs) | Más riguroso (GitHub, Blogger) |

## 2. Estructura de un canal

### Canal RSS 2.0

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>TecnoSur Components · Novedades</title>
    <link>https://tecnosur.example/</link>
    <description>Nuevos productos y ofertas de TecnoSur Components</description>
    <language>es-es</language>
    <lastBuildDate>Wed, 21 Oct 2026 10:00:00 +0200</lastBuildDate>
    <atom:link href="https://tecnosur.example/rss.xml" rel="self" type="application/rss+xml"/>

    <item>
      <title>Nuevo portátil TecnoBook Pro</title>
      <link>https://tecnosur.example/productos.html#portatiles</link>
      <description>16 pulgadas, 32 GB de RAM y SSD de 1 TB por 1.299 €.</description>
      <pubDate>Wed, 21 Oct 2026 09:30:00 +0200</pubDate>
      <guid>https://tecnosur.example/novedades/tecnobook-pro</guid>
    </item>
    <!-- … más <item> … -->
  </channel>
</rss>
```

Fíjate en que `atom:link` usa el prefijo `atom`, así que hay que **declarar su espacio de nombres** en `<rss>`, tal como se vio en la S11.

### Elementos de RSS 2.0

| Elemento | Dónde | ¿Obligatorio? | Contiene |
|---|---|---|---|
| `title` | `channel` e `item` | Sí (en `item`, basta `title` o `description`) | Título del canal o de la noticia |
| `link` | `channel` e `item` | Sí en `channel` | URL **absoluta** de la web o de la noticia |
| `description` | `channel` e `item` | Sí en `channel` | Resumen |
| `language` | `channel` | No | Idioma, p. ej. `es-es` |
| `pubDate` | `item` | No | Fecha de publicación (RFC 822) |
| `guid` | `item` | Recomendado | Identificador único de la noticia |
| `enclosure` | `item` | No | Fichero adjunto (el audio de un pódcast) |
| `atom:link rel="self"` | `channel` | Recomendado | URL del propio canal |

!!! warning "URL siempre absolutas (`https://…`)"
    El agregador no sabe desde qué dirección se leyó el fichero, así que no puede resolver una ruta relativa como `productos.html`.

### Canal Atom 1.0

```xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom" xml:lang="es">
  <id>https://tecnosur.example/atom.xml</id>
  <title>TecnoSur Components · Novedades</title>
  <updated>2026-10-21T10:00:00+02:00</updated>
  <author><name>TecnoSur Components</name></author>
  <link href="https://tecnosur.example/" rel="alternate"/>
  <link href="https://tecnosur.example/atom.xml" rel="self"/>

  <entry>
    <id>https://tecnosur.example/novedades/tecnobook-pro</id>
    <title>Nuevo portátil TecnoBook Pro</title>
    <updated>2026-10-21T09:30:00+02:00</updated>
    <link href="https://tecnosur.example/productos.html#portatiles"/>
    <summary>16 pulgadas, 32 GB de RAM y SSD de 1 TB por 1.299 €.</summary>
  </entry>
</feed>
```

**Obligatorios en Atom**, tanto en `feed` como en cada `entry`: `id`, `title` y `updated`. Además debe haber `author`, en el canal o en cada entrada.

### Fechas: el error más frecuente

| Formato | Ejemplo | Se usa en |
|---|---|---|
| RFC 822 | `Wed, 21 Oct 2026 09:30:00 +0200` | RSS (`pubDate`, `lastBuildDate`) |
| RFC 3339 | `2026-10-21T09:30:00+02:00` | Atom (`updated`, `published`) |

- En RSS, el día de la semana y el mes se escriben **en inglés y abreviados**: `Mon`, `Tue`, `Wed`… · `Jan`, `Feb`, `Oct`…
- La **zona horaria es obligatoria**: `+0200` en horario de verano peninsular y `+0100` en invierno.

Para sacar la fecha actual en la terminal:

```bash
date -R                    # RFC 822 (RSS)
date --rfc-3339=seconds    # RFC 3339 (Atom): cambia el espacio por una T
```

## 3. Validar, publicar y suscribirse

### Validar el canal

1. **¿Está bien formado?** → `xmllint --noout rss.xml`
2. **¿Cumple RSS o Atom?** → [W3C Feed Validation Service](https://validator.w3.org/feed/)
   - *Validate by URI*: si el canal ya está publicado en Internet.
   - *Validate by Direct Input*: pegando el código.

| Mensaje del validador | Causa |
|---|---|
| `pubDate must be an RFC-822 date-time` | Fecha mal escrita o en español |
| `link must be a full and valid URL` | URL relativa (`productos.html`) |
| `Missing atom:link with rel="self"` | Recomendación: añadir `atom:link` |
| `guid values must not be duplicated` | Dos noticias con el mismo `guid` |

### Publicar el canal en el servidor web

Los canales son ficheros más del sitio:

```
tecnosur/
├── index.html
├── rss.xml    ← canal RSS
└── atom.xml   ← canal Atom
```

**Autodescubrimiento:** se avisa al navegador y al agregador desde el `<head>` de la página:

```html
<head>
  …
  <link rel="alternate" type="application/rss+xml"
        title="Novedades de TecnoSur (RSS)" href="rss.xml">
  <link rel="alternate" type="application/atom+xml"
        title="Novedades de TecnoSur (Atom)" href="atom.xml">
</head>
```

Así basta con dar al agregador la dirección de la web y él encuentra el canal. Apache y nginx ya sirven los `.xml` con un tipo XML correcto sin configurar nada (GitHub Pages también: este sitio lo demuestra).

### Agregadores y directorios

| Tipo | Ejemplos |
|---|---|
| Escritorio | Thunderbird (cuenta de *Noticias y blogs*), NetNewsWire, QuiteRSS |
| Web / móvil | Feedly, Inoreader, NewsBlur |
| Autoalojado | FreshRSS, Tiny Tiny RSS: los instala el administrador en su propio servidor |
| Directorios | Buscadores y listas de canales por temas; hoy, sobre todo, directorios de pódcast |

FreshRSS en Docker (ampliación de la práctica):

```bash
docker run -d --name freshrss -p 8080:80 freshrss/freshrss
# → abrir http://localhost:8080 y seguir el asistente
```

Las suscripciones se exportan e importan en **OPML**, que es otro formato XML.

### Errores típicos

| Síntoma | Causa habitual |
|---|---|
| El agregador dice que no es un canal válido | El XML no está bien formado (`&` sin escapar…) |
| Noticias sin fecha o con fecha rara | `pubDate` no está en RFC 822 |
| Los enlaces de las noticias no funcionan | URL relativas en lugar de absolutas |
| Al actualizar, salen noticias repetidas | Se ha cambiado el `guid` / `id` de noticias antiguas |
| El agregador no encuentra el canal desde la web | Falta `<link rel="alternate">` en el `<head>` |
| Las tildes salen mal | El fichero no está guardado en UTF-8 |

## 4. Resumen: la plantilla mínima

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>…</title> <link>https://…</link> <description>…</description>
    <language>es-es</language>
    <atom:link href="https://…/rss.xml" rel="self" type="application/rss+xml"/>
    <item>
      <title>…</title> <link>https://…</link> <description>…</description>
      <pubDate>Wed, 21 Oct 2026 09:30:00 +0200</pubDate>
      <guid>https://…/identificador-unico</guid>
    </item>
  </channel>
</rss>
```

```html
<link rel="alternate" type="application/rss+xml" title="Novedades" href="rss.xml">
```

Validar: `xmllint --noout rss.xml` → [validator.w3.org/feed](https://validator.w3.org/feed/)

## 5. Práctica P12 · El canal de novedades de TecnoSur

Evalúa el RA3, CE a) – g). Se parte de la solución de la P10 (propia o la del profesor) y se usa `https://tecnosur.example/` como dirección del sitio.

```
p12-apellido-nombre/
├── rss.xml      ← NUEVO: canal RSS 2.0 con las novedades de la tienda
├── atom.xml     ← NUEVO: el mismo contenido en Atom 1.0
├── index.html   ← autodescubrimiento
├── …
└── img/ docs/ video/ audio/
```

Pista: para el agregador, abre el sitio con Live Server y usa `http://127.0.0.1:5500/rss.xml`.

**Nivel básico (hasta 5)**
- `rss.xml` bien formado con `channel`, `title`, `link`, `description` y `language`.
- Al menos 5 `item` con `title`, `link` y `description`.
- URL absolutas en todos los `link`.
- Canal válido en el W3C Feed Validation Service.

**Nivel estándar (hasta 8)**
- `pubDate` en RFC 822 y `guid` único en cada `item`.
- `atom:link rel="self"` con su espacio de nombres.
- Autodescubrimiento con `<link rel="alternate">` en el `<head>` de `index.html`.
- Suscripción en Thunderbird u otro agregador (captura).

**Ampliación (hasta 10)**
- `atom.xml` con el mismo contenido, válido y también autodescubrible.
- FreshRSS en Docker con los canales de TecnoSur e INCIBE-CERT, y exportación OPML.
- Un `item` de pódcast con `enclosure` que apunte a `audio/sintonia.mp3`.

**Entrega:** carpeta comprimida `p12-apellido-nombre.zip` en Aules, con capturas del validador y del agregador con el canal suscrito.

---

!!! example "Este sitio lo aplica"
    Estos apuntes tienen su propio canal [RSS](https://jggiannakakis.github.io/GithubPages/rss.xml) y [Atom](https://jggiannakakis.github.io/GithubPages/atom.xml) con autodescubrimiento. Cómo se ha montado: [Tutorial: servicio RSS con GitHub Pages](tutorial-rss.md).
