# Cómo escribir en d4c7.raw

## Publicar una entrada

1. Desde el repositorio, abre plantilla.md en modo Code o Raw y copia el contenido completo.
2. En la raíz elige Add file → Create new file. Escribe como nombre `_posts/AAAA-MM-DD-titulo-corto.md` con la fecha real del artículo. Usa minúsculas y guiones. Los borradores deben quedarse fuera del repositorio público.
3. Pega la plantilla. Cambia título, categoría, descripción y contenido. Para una portada opcional sube la imagen a assets y añade `cover: "/assets/mi-imagen.webp"` y `cover_alt: "Descripción"` entre los delimitadores de la cabecera.
4. Guarda con Commit changes en main. Jekyll genera la página, la añade al archivo y actualiza el RSS. Si usas una fecha futura, necesitas una compilación después de esa fecha para que aparezca.

## Estructura

- index.html contiene la portada y el bucle de artículos, con la entrada inaugural bilingüe al final.
- bitcoin/index.html conserva el diseño propio del primer artículo. Los enlaces #es y #en abren el idioma elegido.
- _layouts/post.html es la plantilla de lectura para las siguientes entradas en Markdown.
- assets/blog.css define la apariencia general. Las fuentes y las ilustraciones son locales.
- feed.xml genera el RSS. La zona horaria es Europe/Madrid.

La portada usa Liquid y requiere Jekyll para compilarse. Para probarla localmente con Jekyll y kramdown instalados ejecuta `jekyll serve` desde la raíz.
