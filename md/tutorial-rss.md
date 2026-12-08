# Tutorial: servicio RSS con GitHub Pages

!!! abstract "Objetivo"
    Añadir a un sitio publicado en GitHub Pages un canal **RSS 2.0** (`rss.xml`) y un canal **Atom 1.0** (`atom.xml`), escritos a mano, con autodescubrimiento. Es lo mismo que pide la práctica P12, pero publicado en Internet.

!!! info "Cómo está montado este sitio"
    Los apuntes se escriben en Markdown en la carpeta `md/`. **MkDocs** (con el tema Material) los convierte en HTML dentro de `docs/`, y GitHub Pages publica la carpeta `docs/` de la rama `main` como ficheros estáticos. Los canales son ficheros XML que MkDocs **copia tal cual**: no los genera ni los modifica.

```
GithubPages/
├── mkdocs.yml          ← configuración (site_url, nav, tema)
├── overrides/
│   └── main.html       ← añade el autodescubrimiento al <head>
├── md/                 ← FUENTES
│   ├── index.md
│   ├── s12.md
│   ├── tutorial-rss.md
│   ├── rss.xml         ← canal RSS 2.0 (escrito a mano)
│   └── atom.xml        ← canal Atom 1.0 (escrito a mano)
└── docs/               ← SITIO GENERADO (lo que publica GitHub Pages)
    ├── .nojekyll
    ├── rss.xml         ← copiado por MkDocs
    ├── atom.xml
    └── …
```

---

## Paso 1 · La dirección del sitio

El repositorio `GithubPages` del usuario `JGGiannakakis` se publica en:

```
https://jggiannakakis.github.io/GithubPages/
```

GitHub pone el nombre de usuario en minúsculas. Todas las URL del canal deben partir de esta dirección, porque **tienen que ser absolutas**.

En `mkdocs.yml` se declara con `site_url`:

```yaml
site_url: https://jggiannakakis.github.io/GithubPages/
```

Con `site_url`, MkDocs genera bien las URL canónicas y el `sitemap.xml`. Además, `mkdocs serve` sirve el sitio en la misma ruta (`http://127.0.0.1:8000/GithubPages/`).

## Paso 2 · Escribe el canal RSS (`md/rss.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>Apuntes Jorge Grau Giannakakis</title>
    <link>https://jggiannakakis.github.io/GithubPages/</link>
    <description>Novedades de los apuntes y prácticas</description>
    <language>es-es</language>
    <lastBuildDate>Tue, 08 Dec 2026 12:00:00 +0100</lastBuildDate>
    <atom:link href="https://jggiannakakis.github.io/GithubPages/rss.xml"
               rel="self" type="application/rss+xml"/>

    <item>
      <title>Tutorial: servicio RSS con GitHub Pages</title>
      <link>https://jggiannakakis.github.io/GithubPages/tutorial-rss/</link>
      <description>Paso a paso para publicar un canal RSS y Atom en GitHub Pages.</description>
      <pubDate>Tue, 08 Dec 2026 12:00:00 +0100</pubDate>
      <guid>https://jggiannakakis.github.io/GithubPages/tutorial-rss/</guid>
    </item>
    <!-- … un <item> por novedad, la más reciente primero … -->
  </channel>
</rss>
```

Por defecto, MkDocs publica cada página en una carpeta: `md/s12.md` acaba en `…/s12/`. Por eso el `link` de cada noticia termina en `/`.

Recuerda lo visto en la [S12](s12.md):

- Fechas en **RFC 822**, con el día y el mes en inglés y la zona horaria (`+0100` en invierno, `+0200` en verano). Puedes obtenerla con `date -R`.
- Cada `guid` es **único y no se cambia nunca**.
- Un `&` en un texto se escribe `&amp;`.

## Paso 3 · Escribe el canal Atom (`md/atom.xml`)

Lleva el mismo contenido, con `<feed>`/`<entry>`, los elementos obligatorios `id`, `title`, `updated` y `author`, y fechas **RFC 3339** (`date --rfc-3339=seconds`, cambiando el espacio por una `T`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom" xml:lang="es">
  <id>https://jggiannakakis.github.io/GithubPages/atom.xml</id>
  <title>Apuntes Jorge Grau Giannakakis</title>
  <updated>2026-12-08T12:00:00+01:00</updated>
  <author><name>Jorge Grau Giannakakis</name></author>
  <link href="https://jggiannakakis.github.io/GithubPages/" rel="alternate"/>
  <link href="https://jggiannakakis.github.io/GithubPages/atom.xml" rel="self"/>

  <entry>
    <id>https://jggiannakakis.github.io/GithubPages/tutorial-rss/</id>
    <title>Tutorial: servicio RSS con GitHub Pages</title>
    <updated>2026-12-08T12:00:00+01:00</updated>
    <link href="https://jggiannakakis.github.io/GithubPages/tutorial-rss/"/>
    <summary>Paso a paso para publicar un canal RSS y Atom en GitHub Pages.</summary>
  </entry>
</feed>
```

## Paso 4 · Autodescubrimiento

El tema Material permite añadir etiquetas al `<head>` de **todas** las páginas con una plantilla propia. Primero se indica la carpeta en `mkdocs.yml`:

```yaml
theme:
  name: material
  custom_dir: overrides
```

Después se crea `overrides/main.html`:

```html
{% extends "base.html" %}

{% block extrahead %}
  <link rel="alternate" type="application/rss+xml"
        title="Apuntes Jorge Grau Giannakakis (RSS)"
        href="{{ config.site_url }}rss.xml">
  <link rel="alternate" type="application/atom+xml"
        title="Apuntes Jorge Grau Giannakakis (Atom)"
        href="{{ config.site_url }}atom.xml">
{% endblock %}
```

Así basta con dar al agregador la dirección de la web para que encuentre el canal.

## Paso 5 · Añade las páginas al menú

En el `nav` de `mkdocs.yml`:

```yaml
nav:
  - Inicio: index.md
  # …
  - 4. Sindicación (LMSGI):
      - S12 · RSS y Atom: s12.md
      - Tutorial servicio RSS: tutorial-rss.md
```

Los ficheros `rss.xml` y `atom.xml` no van en el `nav`: MkDocs los copia igualmente porque no son Markdown.

## Paso 6 · Valida los canales

```bash
xmllint --noout md/rss.xml md/atom.xml
```

Si no aparece nada, los dos están bien formados. Después usa el [W3C Feed Validation Service](https://validator.w3.org/feed/) con *Validate by Direct Input*.

## Paso 7 · Previsualiza y genera el sitio

En Windows (PowerShell), desde la carpeta del proyecto:

```powershell
mkdocsenv\Scripts\activate
mkdocs serve      # vista previa en http://127.0.0.1:8000/GithubPages/
mkdocs build      # genera docs/
```

Comprueba que aparecen `docs/rss.xml` y `docs/atom.xml`.

!!! tip "Sin Jekyll: `docs/.nojekyll`"
    GitHub Pages pasa por defecto los ficheros por Jekyll antes de publicarlos. El fichero vacío `docs/.nojekyll` lo desactiva y hace que se publique exactamente lo que genera MkDocs. `mkdocs build` no borra los ficheros que empiezan por punto, así que basta con crearlo una vez.

## Paso 8 · Sube los cambios

```bash
git add .
git commit -m "S12: canal RSS y Atom"
git push
```

## Paso 9 · Configura GitHub Pages (solo la primera vez)

1. En el repositorio: **Settings → Pages**.
2. **Source:** *Deploy from a branch*.
3. **Branch:** `main`, carpeta **`/docs`**. Pulsa **Save**.
4. En la pestaña **Actions**, espera a que el despliegue salga en verde.

## Paso 10 · Comprueba el canal publicado

1. Abre <https://jggiannakakis.github.io/GithubPages/rss.xml> y <https://jggiannakakis.github.io/GithubPages/atom.xml>.
2. En el validador del W3C, usa **Validate by URI** con esas direcciones.
3. Suscríbete desde un agregador (Thunderbird, Feedly, Inoreader…) dándole solo `https://jggiannakakis.github.io/GithubPages/`, para comprobar el autodescubrimiento.

## Paso 11 · Publica una novedad

1. Escribe la página nueva en `md/` y añádela al `nav`.
2. Añade un `<item>` **al principio** de `md/rss.xml` (con `date -R`) y actualiza `lastBuildDate`.
3. Añade la `<entry>` equivalente al principio de `md/atom.xml` (con `date --rfc-3339=seconds`) y actualiza el `<updated>` del `<feed>`.
4. Valida con `xmllint`, ejecuta `mkdocs build`, y haz *commit* y *push*.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `rss.xml` da 404 | No se ejecutó `mkdocs build` antes del *push* | Genera `docs/` y vuelve a subirlo |
| La web publicada no cambia | Pages apunta a otra carpeta o el despliegue está en curso | **Settings → Pages**: `main` y `/docs`; revisa **Actions** |
| El agregador no encuentra el canal | Falta `custom_dir` o `overrides/main.html` | Revisa el paso 4 y mira el código fuente de la página |
| Los enlaces de las noticias dan 404 | Falta la `/` final o la ruta no coincide con la página | `md/s12.md` se publica en `…/s12/` |
| Noticias repetidas | Se ha cambiado un `guid` / `id` antiguo | No modifiques nunca los identificadores |
| Fecha inválida | Fecha en español o sin zona horaria | `date -R` y `date --rfc-3339=seconds` |
