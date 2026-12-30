# WaniKani Censored Eigo - Tapar el inglés para leer el japonés

![Oraciones de ejemplo de WaniKani con la traducción tapada](../posts/img/wanikani-censored-eigo.png)

## Preámbulo

WaniKani muestra cada palabra con oraciones de ejemplo, y abajo de cada una, la traducción al inglés. El problema soy yo: mi cerebro lee el inglés antes que el japonés. Después miro la oración, siento que la entendí y sigo de largo. Pero no la entendí. Había leído el subtítulo.

La solución es bastante simple: que el inglés no esté ahí hasta que yo lo pida. Así que hice una extensión de Firefox que lo tapa. Se llama **WaniKani Censored Eigo**; _eigo_ (英語) es "inglés".

## Qué hace

Donde iba la traducción hay una barra gris.

- **Un clic en la barra** destapa esa oración y ninguna otra. Otro clic la vuelve a tapar. Primero leo el japonés, después chequeo.
- **El botón de la barra de Firefox**, o `Alt+Shift+T`, muestra u oculta todas. Queda guardado.

Tapa las oraciones de ejemplo y las combinaciones de palabras. Los significados de cada palabra o kanji y las mnemotecnias quedan como están: eso es lo que uno va a estudiar.

## Cómo está hecha

Un poco de CSS, dos archivos chicos de JavaScript y ninguna dependencia. Dos detalles:

**Tapa primero y pregunta después.** El CSS que esconde el inglés entra antes de que se dibuje la página, y recién ahí la extensión se fija si yo había elegido ver las traducciones. Al revés, el inglés aparecería un instante en cada carga, y con un instante me alcanza para leerlo.

**La sombra.** La primera versión ponía el texto transparente, y las pruebas daban todo tapado. En la captura se leía igual: WaniKani le pone una sombra blanca al texto de las combinaciones, y la sombra seguía ahí, dibujando cada letra sobre la barra gris. Se arregló con una línea.

No junta datos y sólo corre en la página de WaniKani.

## Instalarla

Está en [addons.mozilla.org](https://addons.mozilla.org/firefox/addon/wanikani-censored-eigo/). Pide Firefox 142 o superior.

## Repo

Está acá: [github.com/T4toh/wanikani-sin-traduccion](https://github.com/T4toh/wanikani-sin-traduccion).

---

Tags: #firefox #javascript #japones #wanikani
