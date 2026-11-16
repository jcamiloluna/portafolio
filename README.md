# Mi portafolio

Este es mi portafolio personal. Lo hice para presentarme, contar un poco sobre mi experiencia y compartir algunos de mis proyectos. Para los estilos usé Tailwind CSS, instalado en el proyecto, y la imagen que lo acompaña.

## Qué aparece en la página

- Una bienvenida con mi nombre, una descripción corta y mi frase: "Mi magia es no rendirme nunca".
- Una parte sobre mí y lo que me interesa aprender.
- Mi experiencia en Sumimedical e IX Colombia.
- Algunos proyectos con los enlaces que tengo disponibles.
- Mis datos de contacto y redes sociales.

## Etiquetas que usé

- `<!DOCTYPE html>`: le indica al navegador que esta página usa HTML.
- `<html lang="es">`: contiene toda la página. Con `lang="es"` indico que el idioma es español.
- `<head>`: guarda datos sobre la página, como el título, el idioma y el enlace al archivo de estilos.
- `<meta>`: ayuda a que la página se vea bien en el celular y da una descripción corta de mi portafolio.
- `<title>`: muestra el nombre de la página en la pestaña del navegador.
- `<body>`: contiene todo lo que se ve en la página.
- `<header>`: es la parte de arriba, donde está mi nombre y el menú.
- `<nav>`: junta los enlaces para moverse por las partes del portafolio.
- `<main>`: contiene el contenido principal.
- `<section>`: separa la página en partes, como "Sobre mí", "Experiencia" y "Proyectos".
- `<article>`: representa cada experiencia o proyecto por separado.
- `<aside>`: usé esta etiqueta para el recuadro de contacto.
- `<h1>`, `<h2>` y `<h3>`: son los títulos. El número ayuda a mostrar cuáles son los más importantes.
- `<p>`: sirve para escribir textos y descripciones.
- `<a>`: crea enlaces, por ejemplo, para abrir un proyecto, llamar o enviar un correo.
- `<img>`: muestra la imagen `src/img/imagen.jpg`. El texto `alt` explica qué aparece en ella.
- `<footer>`: es el pie de página, donde puse una firma sencilla.
- `<link rel="stylesheet">`: conecta la página con `css/styles.css`, el archivo de estilos creado por Tailwind.

## Clases de Tailwind

En las etiquetas puse palabras como `bg-white`, `text-slate-800`, `p-6` y `rounded-2xl`. Son clases de Tailwind que ayudan a cambiar el fondo, el color del texto, el espacio y la forma de las esquinas.

También usé clases que empiezan con `sm:` y `md:`. Estas hacen que algunos estilos cambien cuando la pantalla es más grande, para que la página se acomode al celular, la tableta y la computadora.

Tailwind está instalado dentro del proyecto. Las clases que uso en `index.html` se compilan y se guardan en `css/styles.css`. Así, al abrir el portafolio, los estilos no se descargan desde una CDN.

## Cómo abrirlo

La primera vez, instala las herramientas y crea el archivo de estilos:

1. Instala Node.js si todavía no lo tienes.
2. En la carpeta del proyecto, ejecuta `npm install`.
3. Ejecuta `npm run build:css`.
4. Abre `index.html` en el navegador.

Después de crear `css/styles.css`, la página y sus estilos se pueden abrir sin conexión a internet. La conexión solo hace falta para instalar las herramientas o volver a compilarlas.

Si cambias las clases de Tailwind en el HTML y quieres que los cambios aparezcan en los estilos, ejecuta otra vez `npm run build:css`. Mientras trabajas, puedes usar `npm run watch:css` para que Tailwind actualice el archivo cuando guardes cambios.
