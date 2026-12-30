# Changelog

Todos los cambios notables a este proyecto se documentan en este archivo. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el versionado sigue [SemVer](https://semver.org/lang/es/).

## [Unreleased]

### Added

#### Comidas

- **La lista de compras pide lo que se vende.** Las comidas van por porción y la lista sumaba eso tal cual: "6,5 huevos", "0,75 brócoli". Ahora `aComprar` redondea para arriba al paso de compra del catálogo (`EntradaCatalogo.compra`: huevos de a 6, carne de a 250 g) o, sin paso, lo contable al entero; gramos, tazas y cucharadas quedan como están. El orden es despensa primero y redondeo después, y un `quantityOverride` manual gana sin redondear. El paso se carga en el formulario de clasificar del editor y queda en el catálogo propio; el base sólo trae el del huevo.
- **La lista agrupa por catálogo.** "Huevo" y "huevos" eran dos renglones y redondear cada uno compraba de más. Agrupa por la entrada del catálogo reconocida sólo por nombre, singular o plural —no por sinónimos: aceite de girasol no es aceite de oliva— y lo demás sigue por nombre crudo. Lo que es por semana (tildes, overrides) pasa a esa clave sin migración: un tilde de la semana en curso con un nombre que ahora agrupa distinto se pierde una vez. Lo permanente —etiquetas, despensa— no cambia de clave.
- **Tildar congela lo comprado y manda la sobra a la despensa.** Sin congelar, la sobra que entra a la despensa la restaba la misma lista y el renglón se recalculaba solo. Ahora tildar guarda `{ compra, sobra }` en `compras`, suma la sobra a la despensa y lo avisa ("Brócoli: +… a la despensa"); destildar la resta y "Limpiar" deshace las de la semana. `compras` se sincroniza y va en el backup.
- **El renglón dice cuánto se usa.** "usás …" bajo el nombre cuando lo comprado difiere de lo que falta, y el aviso de la despensa en un `aria-live`. "Copiar" sale con lo redondeado.
- **Chequeos de la guía sobre la semana.** `guia/chequeos.ts`, funciones puras para el futuro armador de semanas. El plan marca el día con carbos en almuerzo y cena (`un-carbo-por-dia`) y cuenta "Pescado 1 de 2 · Blanca 2 de 2 · Roja 1 de 3" (`frecuencia-carnes`), con la roja en `--warning` cuando pasa de 3. La unidad es la comida, no el plato; cuentan los platos fuera de compras, "Comida afuera" no suma, y una regla oculta en `/guia` no se chequea. Si la semana incumple una regla, el tip del plan la muestra primero y "Otro" sigue con el resto.
- **El catálogo distingue carne roja, blanca y pescado.** `EntradaCatalogo.carne` en el base (el cerdo como roja, como dice la OMS) y un `<select>` de tipo en el formulario de clasificar para lo que el base no tiene, como vacío u osobuco. `menor` marca lo que va en poca cantidad —maicena, pan rallado— para que no haga de una milanesa un plato con carbos, también en el chip del editor. Una corrección propia de una carne del base hereda el tipo si no lo trae.
- **La lista de compras sabe de qué día es cada cosa.** Dos vistas: Por góndola (la de siempre, con los días pendientes de cada renglón) y Por día (cada día con sus platos e ingredientes). Se tilda por ingrediente y por día —la cebolla de lunes a miércoles comprada, la del viernes pendiente— sin destildar comidas en el plan. Lo que se tilda junto es una compra; destildar cualquier día la deshace entera. La despensa se reparte del día más cercano al más lejano, y una compra sigue usando la parte de despensa que tomó aunque pase su día. Las claves pasan a `ingrediente@fecha` / `@manual` sin cambiar la forma de `checkedItems` ni `compras`: un tilde de antes cuenta como todos los días. "Copiar" e "Imprimir" salen según la vista, con el día de cada cosa.
- **Botón "Comida afuera"** para marcar un bloque del plan con un clic. Es un placeholder genérico con id fijo, sin ingredientes y fuera de compras: no suma a la lista ni a las plantas.
- **El plan abre en hoy.** En el celu arranca scrolleado al día de hoy, al abrir y cuando cambia el día; volver del selector no salta. Y la semana se recalcula al volver la PWA del fondo si cambió el día: abierta desde el viernes, el lunes seguía mostrando la semana pasada.
- **Revisar recetario con Flash.** Un botón en `/meals` le manda a Gemini (Firebase AI Logic, `gemini-flash-lite-latest`) las recetas sin revisar, en tandas de 40, y marca las que quedan cortas para ser una comida. "Para completar →" abre la receta con hasta 3 ingredientes concretos, con cantidad por porción y el porqué; "Sumar" los agrega y "No, gracias" los descarta. Una receta revisada no se vuelve a mandar salvo que cambien su nombre, tags o ingredientes, o el prompt (`VERSION_PEDIDO`). Sólo con sesión iniciada, porque la cuota del plan Spark es una para todo el proyecto, y con un aviso fijo de que en el free tier Google puede usar los pedidos para entrenar. El SDK sale de `@angular/fire/ai`, sin dependencias nuevas.
- **App Check con reCAPTCHA Enterprise**, con el enforce activo para AI Logic (`firebaseml.googleapis.com`); Firestore y Auth siguen sin enforce. El debug token de desarrollo vive en `app-check-debug.local.ts`, fuera del repo, y `angular.json` lo pone con `fileReplacements` en la config `development`: en una máquina sin ese archivo el build de desarrollo falla hasta copiar `app-check-debug.ts`.
- **Completar semana.** Un botón en el plan llena los desayunos, almuerzos y cenas vacíos de hoy en adelante, sólo de los tipos visibles, sin tocar lo puesto a mano ni los placeholders. Puntúa por plantas nuevas hacia 30, lo que sobra en la despensa, los chequeos de la guía, la estación (por fecha y hemisferio) y no repetir lo de las dos semanas anteriores, y elige al azar entre los tres mejores. Almuerzo y cena no repiten en la semana, el desayuno rota con tope de 3 y una comida no aparece en dos tipos. Debajo de cada plato va el porqué ("suma 4 plantas nuevas", "pescado: van 1 de 2"), en `Dish.motivo`, que se borra al tocar el slot. Deshacer vale mientras el plan no cambie y no se salga del dashboard. Fuera de estación es castigo, no exclusión: si es el único candidato se pone igual.
- **"No como" y país en Ajustes.** "No como" es un filtro duro por ingrediente o categoría ("pescado", "lácteos"): saca lo que contiene el término y su plural, así que "salchichas" no saca lo que tiene sal ni "cebolla morada" la cebolla común. Se sincroniza, va en el backup y también se le pasa a Flash al revisar recetas. El país sale del timezone por defecto y se puede elegir a mano.
- **Completar con Flash.** Botón aparte del algorítmico: Flash elige para cada slot vacío una comida entre los candidatos que ya calculó el armador, con un motivo corto. El algoritmo sigue mandando: la elección se acepta salvo que rompa un chequeo que el mejor candidato no rompe o que esté repetida, y lo rechazado cae a la elección algorítmica, que no toma lo que Flash reservó para slots posteriores. Si `gemini-flash-lite-latest` está saturado, sin cuota, tarda más de 60 s o da un 5xx, prueba con `gemini-flash-latest`; también al revisar recetas.
- **Recetas nuevas de Flash.** Si después de completar quedan slots sin candidatos, Flash propone hasta 3 recetas para esos huecos, con ingredientes y cantidades; "Sugerime algo nuevo" pide más a demanda. Cada una se usa (entra al recetario y a su slot), se guarda para después (tag "para probar") o se descarta.

#### Perfil Personal

- **Deployment y La Ciudad de Las Luces en Google Play**, con el perfil de autor en la fila de tiendas. Play no tiene página de autor: el link es la búsqueda por nombre, que hoy todavía no los devuelve.
- **Post de tModManager**: lo que cambió de la v0.23.4 a la v0.24.0. Lleva la fecha de la release.
- **WaniKani Censored Eigo**: post en el blog y tarjeta en Proyectos con link a addons.mozilla.org.
- **Íconos propios de La Cueva y de Comidas**, de la misma familia que tWriter y tModManager. Reemplazan la foto como favicon e íconos de la PWA de perfil-personal y el logo de Angular en comidas; el avatar y el `og:image` siguen con la foto. Fuente en `icon.svg` de cada app.

### Changed

#### Perfil Personal

- **Las tarjetas del landing muestran el ícono de la app** en vez del genérico de lucide, como ya hacía Utilidades → Apps. tWriter, tModManager y Comidas suman su logo, y el mod manager pasa a llamarse tModManager y aparece una sola vez, como App.
- **Las apps deprecadas van aparte.** `Apk.deprecado` las manda a una grilla "Deprecadas" al fondo de Utilidades → Apps y las saca del landing; antes Kanji no Ryoushi era la primera tarjeta.

### Fixed

#### Comidas

- **La despensa se restaba dos veces.** Tildar un renglón cubierto volvía a restar la despensa que la lista ya había restado, y tildaba renglones que no estaban cubiertos.
- **Unidades distintas del mismo ingrediente ya no se suman.** Desde que la unidad vive en `Ingredient.unit`, "100" g más "1" unidad daba 101. Ahora suma cada unidad aparte ("100 g + 3 unidad") y ese renglón no se redondea. Y si la despensa tiene el ingrediente en otra unidad, tildar y destildar no la toca: sumarle la sobra la dejaba como texto que después no se podía restar.
- **Restar de la despensa toca una sola entrada** aunque haya dos del mismo ingrediente, "Huevo" y "huevos" de antes de agrupar por catálogo.
- **El contador de plantas cuenta los platos fuera de compras.** Destildar "Sumar a compras" sólo saca el plato de la lista: son sobras o se comió afuera, y se come igual.
- **Los placeholders en modo familiar se ven como tales**, en cursiva y sin el check de compras, como en modo individual.
- **Chips de ítems y sugerencias de ingredientes legibles en claro.** Los chips usaban `--accent-strong` sin color de texto y pasan a `--accent` con `--fg-on-accent`; las sugerencias usaban `--color-bg`, que no existe en el tema, y caían siempre en el fondo oscuro de respaldo.

### Removed

#### Comidas

- **Capacitor.** Comidas en Android es la PWA instalada desde Chrome: se actualiza con cada deploy y el login de Google funciona tal cual, cosa que en el WebView de Capacitor pedía login nativo. Se van `@capacitor/*` —`@capacitor/assets` incluido, que no usaba nadie y traía un `@capacitor/cli` 5—, `capacitor.config.ts`, los scripts `cap:*`, `build:comidas:android` y `open:android`, el `StatusBar` nativo de `main.ts`, las ramas `isAndroid` que escondían el login y la sincronización, y la sección de Capacitor de los `.gitignore`.

## [1.8.0] - 2026-10-08

Comidas aprende algo de nutrición —un catálogo de ingredientes con porciones, las plantas distintas de la semana y una guía de reglas cortas que asoma en el plan—, el listado aguanta cien comidas, y la sincronización entre dispositivos deja de perder escrituras. En perfil-personal, un libro nuevo, muestras gratis en EPUB y un service worker que trae el deploy nuevo en la primera recarga.

### Added

#### Comidas

- **Catálogo de ingredientes.** Uno base en el código (`catalogo/catalogo-datos.ts`, ~130 entradas con la porción por persona de las GAPA, marcadas `estimada` donde las guías no dan gramos) y uno propio por usuario (`catalogoPropio`, sincronizado y en el backup) que lo corrige sin tocarlo. En el editor, los ingredientes pasan a ser "para 1 persona": autocompletado con el grupo, precarga de la porción si la fila está vacía, referencia por fila con aviso arriba de 1,5×, un chip para clasificar lo que no reconoce y un resumen del plato (verdura, proteína, feculento, aceite). El autocompletado sugiere el texto que coincidió, nombre o sinónimo, y no siempre el canónico: varios sinónimos son otro producto ("aceite de girasol" clasifica como aceite) y reescribirlos cambiaba lo que pide la lista de compras.
- **Plantas por semana.** "N de 30 plantas" bajo la semana del plan, la meta de *Plant Powered Plus*. Al tocarlo muestra las contadas, las sin clasificar y hasta tres comidas propias que sumarían plantas nuevas. Se calcula sobre el plan con la misma clasificación del catálogo, así que un sinónimo o un plural cuentan como la misma planta.
- **Guía.** Pestaña `/guia` con 18 reglas cortas, cada una con su fuente: planes de nutricionista (inferidas, como "un solo plato con carbos por día": así son 20 de los 21 días de los planes), GAPA, *Plant Powered Plus* (sólo lo medible) y sugeridas. Cada usuario oculta las que no le sirven —sin borrarlas— y agrega las suyas, que van primero. Todo en la clave `guia`, sincronizada y en la sección Ajustes del backup; lo que llega de afuera pasa por `normalizarGuia`, porque una forma rara no puede romper la pantalla.
- **Un tip de la guía en el plan.** Una línea bajo el contador de plantas con una regla, un "Otro" y un link a `/guia`. `tipDelDia` elige la misma regla todo el día —contado en fecha local: en UTC, a las 21 de Argentina ya cambiaría— entre las que se ven en `/guia`, nunca las ocultas. El "Otro" no se guarda, así que al recargar vuelve el del día. Con todas ocultas la línea no aparece.
- **Buscar y filtrar el listado de comidas.** Pedido después de cargar las 121 comidas de la nutri, para el listado y para el selector del día: buscador por nombre e ingredientes sin distinguir acentos (`limon` encuentra "Limón"), contador ("12 de 121") y los tags en un `<select>` —como chips empujaban el listado fuera de la pantalla del celular—. En el listado se suma el filtro de **Compartidas**, que reemplaza a un apartado propio de recetas públicas: misma información, cero rutas nuevas. Los filtros se componen en `filtrarComidas` y "Todas" los limpia a todos.
- **Recetas con imágenes, por link.** `Meal.foto` y `Paso.foto` son URLs `https://` que se pegan a mano: no hay hosting, y por eso esto desbloquea la fase 4 del recetario sin esperar al alta de R2 —el día que haya subida real, lo único que cambia es de dónde sale la URL—. La decisión que manda es que **el hero de la ficha es una banda y la foto la rellena**: no son dos layouts, porque hoy ninguna receta tiene foto y muchas no la van a tener nunca, así que el estado sin imagen no es el caso degradado sino el normal. La tarjeta del listado a propósito **no** repite esa regla —en la ficha hay una banda, en la grilla habría treinta y cuatro bandas vacías empujando los ingredientes abajo del pliegue—, así que ahí la portada aparece sólo si hay foto. En modo cocina la foto va arriba y el texto abajo, para que los botones no se muevan haya foto o no: se les pega sin mirar. Sólo `https` porque la app se sirve por https y el navegador bloquea una imagen `http` por contenido mixto, o sea que no se vería nunca.
- **El `og:image` de una receta compartida es su foto.** El Worker de `/r/*` ya cableaba ese tag a una constante; ahora lee `foto` del documento público y cae al ícono si no hay o si no es `https` —un `og:image` en http sobre una página https es contenido mixto y varios crawlers lo descartan, así que el fallback deja un preview feo en vez de ninguno—. `aRecetaPublica` es lista blanca a propósito, así que los dos campos nuevos se agregaron a mano: un campo de `Meal` no se publica solo.
- **El modo cocina no deja que se apague la pantalla.** Pide `navigator.wakeLock` al entrar, lo suelta al salir y en `ngOnDestroy`, y lo **re-pide** en `visibilitychange`: el navegador lo suelta por su cuenta cuando la pestaña se esconde, así que sin eso mirar el teléfono un segundo devolvía la pantalla apagándose. No está en Firefox de escritorio ni en el WebView de Android; falla callado, es comodidad y no función.

#### Perfil Personal

- **La Ciudad de Las Luces**, primer libro de la saga *Buenos Aires 2077*, con su ficha en `/libros/la-ciudad-de-las-luces`, post de lanzamiento y link a Amazon.
- **Muestra gratis en EPUB** para cada libro: botón en `/libros/<slug>` y link de descarga en el post. Los archivos viven en `public/muestras/` —nada externo que se rompa sin avisar— y van reempaquetados con la tapa en JPG: el PNG era 5 de los 6 MB. `Libro.muestra` es opcional; sin él no hay botón.
- **Deployment en Kobo**, y la fila de tiendas del navigator suma Apple Books y Kobo. Kobo no tiene página de autor, así que el link es la búsqueda filtrada por el facet de autor, sin el filtro de idioma: si mañana sube algo en español, aparece solo.
- **Las tarjetas de Apps toman la última release de GitHub.** Versión y link de descarga salen de la API al cargar; lo escrito en `variables.ts` queda de respaldo si la API falla o corta por rate limit. Para un APK exige que la release traiga un `.apk`: Dokusho publica también el diccionario como release.

### Fixed

#### Perfil Personal y Comidas

- **El deploy nuevo aparece en la primera recarga.** Era la estrategia default del service worker (`performance`): cada navegación se respondía con el shell cacheado y recién después, en idle, se chequeaba `ngsw.json`, así que tras un deploy la primera recarga mostraba la versión vieja y sólo la segunda la nueva —de ahí "sólo funciona Ctrl+Shift+R"—. Con `navigationRequestStrategy: "freshness"` la navegación va a la red primero y el shell cacheado queda para cuando no hay red.
- **perfil-personal avisa que hay versión nueva**, como comidas: pide `checkForUpdate()` al estabilizar y cada vez que la pestaña vuelve a estar visible, y muestra un `lib-dialogo` con *Recargar* / *Más tarde*. Una pestaña quieta antes no se enteraba nunca.

#### Comidas

- **Las comidas cargadas en otro dispositivo ya no se pisan al refrescarse la sesión.** `saveToFirestore` leía `currentUser()` adentro de los efectos de persistencia, así que después de la primera edición cada efecto dependía de la sesión, y `user()` emite un objeto nuevo en cada refresco del token. El primero llega al volver la PWA del fondo, antes de que la escucha en vivo se ponga al día: el efecto volvía a subir el `meals` viejo de este dispositivo encima de lo que había cargado el otro. Ahora la lectura es `untracked`, igual que en `uidOrThrow` de `RecetaPublicaService`, que corre desde el mismo efecto. Y `currentUser` arranca en `undefined` hasta que auth resuelve: lo que se cargaba en ese rato se descartaba como "sin sesión" y el primer snapshot lo pisaba; ahora queda pendiente y se reenvía, y si resuelve sin sesión se descarta.
- **Una escritura que caía durante una sincronización se perdía, y se perdía dos veces.** El efecto de persistencia hacía `if (!isSyncing) guardar()` y punto: lo que se escribía mientras corría el `getDoc` de `syncFromFirestore` no llegaba nunca a Firestore —no había pendiente ni reintento— y, al terminar la bajada, `meals.set(remoto)` pisaba la edición en memoria, que el efecto escribía después en localStorage. La edición desaparecía de los dos lados sin un solo error en consola. Y la ventana no era rara: `AuthService` usa `user(auth)`, que emite en cada refresco del ID token —cerca de una vez por hora— con un objeto nuevo, así que el effect volvía a sincronizar sobre una sesión que no había cambiado de usuario. Ahora una `ColaDeGuardado` anota la escritura en vez de descartarla y **excluye esa clave de la bajada** —dentro de la ventana gana lo local—, el effect sólo sincroniza si cambió el uid, `uploadAllToFirestore` pasa a `{ merge: true }` —se dispara solo por comparación de relojes y sin merge reemplazaba el documento entero, o sea que un desfasaje borraba `schedules`, `pantry` y `tags` que ese dispositivo no conocía— y el timestamp se confirma después del `await` y nunca retrocede, porque antes una escritura fallida dejaba el reloj local adelantado para siempre.
- **El `alias` no tenía guarda en la bajada.** Se seteaba siempre, a diferencia de los otros once campos, así que renombrarse y que entrara una sincronización lo revertía.
- **Importar un backup ya no aplica a medias.** `importData` aplicaba mientras parseaba: un archivo que reventaba en la mitad dejaba unas claves reemplazadas y otras no, los efectos ya las habían escrito y subido, y el cartel decía "El archivo no tiene un formato válido" sobre media importación ya propagada. Ahora son dos fases —transformar todo, después setear— y el cartel dice que no se cambió nada. De paso, un JSON válido que no es un backup se rechaza en vez de avisar "¡Datos importados con éxito!" sin haber hecho nada.
- **El backup ya no viaja sin `alias` ni `checkedItems`.** La lista de campos estaba escrita cuatro veces —`estadoActual`, `aplicarRemoto`, `exportData`, `importData`— y derivó: restaurar dejaba sin nombre de cocinero y sin los tildes de la lista de compras, en silencio. `exportData` sale ahora de `estadoActual()`, así que no puede volver a quedarse atrás. Formato a 1.4; un backup viejo sin `alias` no pisa el actual.
- **Descompartir desde el listado.** Existía sólo en `/meals/:id`: el botón de la tarjeta abría el diálogo del link y ahí no había salida. Se arregló en el diálogo, que es lo que abren los dos llamadores, y no con un botón por pantalla.
- **El editor no revienta al abrir una receta con pasos guardados antes de que existieran las fotos.** Esos pasos no traen la clave `foto`, así que el `FormGroup` salía sin ese control y el `formControlName` del template tiraba `NG01050`.
- **Un import ya no deja recetas compartidas huérfanas.** Cuatro caminos pisan `meals` entero —la bajada de `syncFromFirestore` y los merges de `importMeals`, `applyImportedMeals` e `importData`— y podían llevarse el `publicId` sin despublicar la receta. Como `publicId` es el único puntero al documento de `recetasPublicas` y `allow list: if false` hace que no se pueda ni enumerar, el link quedaba vivo para siempre y sólo se limpiaba desde la consola de Firebase: el usuario borraba la receta y creía haber revocado un link que seguía funcionando. El guard va en el `effect` de `meals`, que es por donde pasan los cuatro, así que ninguno de los cuatro se tocó. Una bajada de Firestore no revoca nada a propósito —es el estado de otro dispositivo, y si el remoto viene viejo y gana una carrera, revocar mataría un link recién creado—, pero igual sincroniza el set para no leer después como huérfano lo que despublicó el otro dispositivo. Si el borrado falla, el `publicId` vuelve al set y se reintenta en el próximo cambio de `meals`.
- **Las cantidades aceptan fracciones y coma decimal.** Los inputs eran `type="number"` y el navegador rechazaba `1/2` antes de llegar al formulario; y `parseQuantity` leía `1,5` como `1`, con la coma pasada a la unidad. El texto se guarda como se escribió.
- **Revocar un link huérfano sobrevive a cerrar la pestaña.** Los `publicId` por revocar vivían en memoria, y Firestore corre sin cache persistente: un borrado fallido o colgado sin red se perdía. Ahora van a `localStorage` y se reintentan en cada cambio de `meals` y al recuperar la sesión; un `permission-denied` quiere decir que el documento ya no existe y se olvida.
- **Reemplazar una comida al importar ya no pierde pasos, foto ni link.** Se armaba de cero, y al perder el `publicId` la barrida de huérfanos revocaba el link público. Ahora conserva el de la existente, y una comida nueva no hereda el de otra.
- **Elegir una sugerencia con el mouse en el editor escribía en otra fila**: usaba el `$index` del `@for` de sugerencias, no el de la fila.

### Changed

#### Comidas

- **Un solo importador, con vista previa.** Había cuatro caminos de importar con cuatro comportamientos, y el botón del panel "Comidas" agregaba sin preguntar: un JSON sin ids sumaba copias en cada import. Ahora Ajustes tiene un único panel de copia de seguridad, y la vista previa detecta qué se le dio. Un backup se elige por secciones —comidas, calendario, compras, despensa, ajustes— y avisa si el calendario queda apuntando a comidas que no están. Una lista de comidas se revisa por fila, buscando la existente por id y después por nombre, con la opción de reemplazar la lista entera para limpiar duplicados.
- **El diálogo del link es el dueño de todo el flujo de compartir**: copiar, abrir, dejar de compartir, y compartir con la hoja del sistema vía `navigator.share` donde exista —en Firefox de escritorio y en el WebView de Android no está, y ahí el diálogo queda como estaba—. El alias se edita en ese mismo diálogo, que es donde se ve lo que hace: firma la receta y es el primer segmento del link. `lib-dialogo` ya proyectaba con `<ng-content>`, así que el input lo dibuja el template del `App` con un `campo?` opcional del `DialogService` y la librería no cambió. Renombrarse no mata los links repartidos: el id de ocho es la llave.
- **El estado de "compartida" lo lleva el botón de la tarjeta, no un badge aparte.** Eran seis elementos en un pie que no envuelve —el sexto se recortaba— y dos de ellos el mismo icono para dos cosas distintas. Además el badge no era clickeable, así que el estado ahora vive donde se puede actuar sobre él.
- **Las llamadas a Firestore corren dentro del contexto de inyección.** Salen de effects y de promesas resueltas, no del constructor, y AngularFire avisaba en cada carga que eso puede desestabilizar el change detection. Un `enContexto()` por servicio envuelve la llamada entera de forma síncrona, que es lo que importa: lo que tiene que nacer adentro es la promesa, no su resolución.
- **`despublicarHuerfanos` y `sincronizarPublicadas` no corren sin sesión.** Al arrancar, el effect de `meals` va antes de que auth resuelva, y disparaban una escritura condenada por cada receta compartida.
- El Worker de los `og:` de `/r/*` expone su lógica pura (`ID_VALIDO`, `normalizar`, `describir`) y la testea en `src/app/worker-og.spec.ts`, sin agregar un runner de Workers: `HTMLRewriter` y el binding `ASSETS` sólo se referencian adentro del `fetch`. La normalización de la forma REST de Firestore salió de `leerReceta` a su propia función, que es donde un cambio de ese contrato externo daría "0 ingredientes" en silencio en vez de fallar. El rewrite en sí se sigue verificando a mano con `wrangler dev`.

#### Componentes

- **`mismoBuild()` se comparte entre las dos apps.** Con `freshness`, la primera recarga tras un deploy ya corre el build nuevo pero el service worker tiene al cliente en el viejo, y avisa una "versión nueva" que ya está en pantalla. La comparación de los bundles cargados contra el `hashTable` nuevo sale de comidas a `componentes`, y las dos apps la usan para activar en silencio.

#### Perfil Personal

- Versiones de respaldo de las tarjetas de Apps al día: Pulpero 1.2.0, Dokusho beta.6, tWriter 0.20.0.

### Removed

#### Componentes

- **`lib-boton` pierde el input `icono`.** Era un `string` que aceptaba tanto una URL de imagen como un nombre de `lib-icon`, sin nada que distinguiera una cosa de la otra —ya había mordido una vez, en el diálogo de compartir, donde un nombre de icono se renderizaba como `<img>` roto—. No lo usaba nadie: el único binding era el de `lib-dialogo`, y ningún caller llenaba `DialogoAccion.icono`. Se va el input, el campo del type y los dos bloques del template. Si algún día hace falta un icono en un botón, entra tipado como `IconName` y renderizado con `lib-icon`.


## [1.7.0] - 2026-09-08

Compartir una receta por link: un documento público por receta, una ficha que se abre sin cuenta, y un Worker que le pone `og:` a cada link antes de que lo lea el crawler.

### Added

#### Comidas

- **Compartir una receta por link.** Publicar copia la receta a `recetasPublicas/{id}` con un id generado al azar: la llave es el id del documento, así que entra quien tiene el link y no hay forma de enumerar el resto. El link queda `/r/<nick>/<slug>/<id>` —el nick y el nombre son decorativos, el id es el que manda— y son dos rutas y no una con comodín, que difieren en cantidad de segmentos y no se pisan. Despublicar borra el documento; editar una receta publicada sincroniza la copia.
- **Se comparte desde la ficha y desde el listado.** `CompartirService` es el dueño del flujo entero —armar el link, confirmar, mostrar el diálogo, copiar al portapapeles, los mensajes de error— y las dos pantallas lo llaman. `meal-card` suma el indicador de *compartida por link* y un botón opcional `showCompartir` (default `false`, así el dashboard y el selector quedan como estaban) que `meal-list` prende.
- **Alias del autor** en Ajustes, para firmar las recetas compartidas. Se propaga a las que ya estaban publicadas.
- **Ficha pública sin cuenta** en `/r/...`: `receta-publica-view` lee el documento público y reusa `receta-detalle`, que pasa a recibir un input de sólo lectura. Sin nav, sin *Editar*, sin *Escribirlos*: hasta ahora ofrecía las dos cosas sin condición, o sea le proponía a un desconocido editar una receta ajena.
- **`og:` por receta, con un Worker en `/r/*`** (`projects/comidas/worker/index.js`). Comidas deja de ser sólo assets estáticos: `wrangler.jsonc` gana `main` y `run_worker_first: ["/r/*"]`, porque sin eso el handler de assets contesta esos paths con el `index.html` antes de que el script llegue a correr. El Worker pide el shell por el binding `ASSETS`, lee la receta y reescribe título, descripción, imagen y url. `index.html` trae ahora un juego de `og:` por defecto como piso para cualquier otro link de la app.
- **Regla de Firestore para `recetasPublicas`**: `get: if true` y `list: if false` —`read` incluye `list`, y con eso cualquiera pedía la colección entera y enumeraba las recetas compartidas de todos—, create/update/delete sólo del `ownerUid`, y `ownerUid` inmutable en el update: la propiedad no se transfiere.
- Tests de la publicación (`receta-publica.spec.ts`, `compartir.service.spec.ts`) y de la duplicación de comidas (`meal.service.spec.ts`), incluido uno de forma exhaustiva que falla si `Meal` gana un campo y la proyección de copia no se actualiza.
- `docs/hosting-imagenes.md`, con la investigación de Cloudflare R2 que desbloquea la fase 4 del recetario (fotos por paso).

### Fixed

#### Comidas

- **La ficha pública no confía en lo que escribe el usuario.** Las reglas validan `ownerUid` —quién escribe— pero no qué escribe, así que todo campo de un documento público es texto libre de cualquier usuario autenticado. La ruta se rearma con `rutaPublica`, que pasa todo por `slug()`, en vez de leer el campo `ruta`: sin eso se podía publicar una receta cuyo link mostrara `/settings` en la barra de direcciones. El `og:url` sale de la URL que pidió el crawler, la única que el Worker sabe cierta, y los pasos se proyectan uno por uno igual que los ingredientes.
- **Toda receta previsualizaba como la app.** El Worker pedía `/index.html` y, con `auto-trailing-slash`, el binding contesta ese path con un 307 a `/` que se propagaba sin reescribir nada. Pide `/`, y de paso borra el `ETag` del shell, que quedaba pegado a cuerpos distintos.
- **`duplicateMeal` perdía los pasos y el `includeInShoppingList`.** La copia se armaba con una lista explícita de campos que quedó vieja cuando `Meal` creció: duplicar descartaba en silencio lo que se había escrito. La proyección sale a `copiaParaDuplicar`, que excluye `publicId` a propósito.
- **`deleteMeal` espera a despublicar y no borra la comida si falla.** `publicId` es el único puntero al documento público y con `allow list: if false` un huérfano sólo se limpia desde la consola de Firebase. Ahora el usuario se entera por diálogo.
- Una descripción de sólo espacios pisaba el fallback de la receta pública. `aRecetaPublica` la trimea y la descarta si queda vacía, igual que ya hacía con el alias, y el Worker trata como ausente la que ya esté guardada sucia.
- El alias commitea en `(change)` y no en `(input)`: cada tecla disparaba un `setDoc` de `users/{uid}` más uno por receta publicada.
- `generarIdPublico` tiene tope de bytes y cuenta iteraciones, así que un array vacío no lo deja en un loop infinito.
- Sin parpadeo del nav al entrar por `/r/...`, y el layout del campo de alias en Ajustes.
- Las acciones del diálogo de compartir se quedan sin icono: `lib-boton` renderiza `icono` como un `<img [src]>`, así que un nombre de la grilla daba una imagen rota al lado del texto.

#### Componentes

- `lib-boton.icono` queda marcado con un `ponytail:`: el tipo es `string` y acepta tanto una URL como un nombre de `lib-icon`, sin nada que los distinga. Arreglarlo rompe la superficie pública de la librería, así que por ahora es deuda anotada en `TODO.md`, junto a los cuatro caminos que reemplazan `meals` entero y pueden dejar un `publicId` huérfano.

## [1.6.0] - 2026-09-07

El catálogo de la librería en `/componentes`, con una ficha por widget, y el service worker del blog que nunca había servido una navegación.

### Added

#### Perfil Personal

- **Catálogo de componentes** en `/componentes`, con una ficha prerenderizada por widget (`/componentes/<slug>`): la demo viva, la tabla de inputs y outputs, y el snippet con botón de copiar. Va en su ruta y no como post porque el markdown de `ngx-markdown` no instancia componentes de Angular, así que un post sólo podría mostrar capturas. Entra al nav entre *Libros* y *Comidas*, y al final del landing. Las once demos son un `@switch` en el template de `catalogo-view`, no un componente por widget; los datos están escritos a mano en `catalogo/widgets.ts`, con el `ponytail:` que nombra el techo. El snippet va en un `<pre>` con los tokens del tema y sin Prism: su tema es oscuro fijo y quedaba ilegible en modo claro.
- La ficha de `lib-generador-qr` es la única que no instancia el widget: linkea a `/utilidades`, que ya es su demo viva. `qr-code-styling` es CommonJS, y con dos rutas lazy usándolo el bundler lo subía al bundle inicial: 25 kB para todo el que entra al sitio.
- `pnpm check:sw`, que verifica el manifest del service worker de cada app buildeada: que el `index` del manifest esté en el `hashTable` —o sea, que algún `assetGroup` lo cachee— y que cada archivo del `hashTable` esté en el build con el hash que dice el manifest. Un solo hash que no coincida hace fallar la instalación entera, y hasta ahora nada lo miraba.

#### Componentes

- **`ICON_NAMES`**, la lista de nombres de `lib-icon` como const, con `IconName` derivado de ella: el catálogo necesita recorrer los nombres en runtime y una segunda lista escrita a mano se desincronizaría con la primera.
- El tipo `Red` de `lib-redes` se exporta. Estaba declarado sin `export`, así que afuera no se podía tipar la lista que el componente recibe.

### Fixed

#### Componentes

- **`lib-panel` se pintaba de blanco en modo oscuro**, con el texto casi blanco encima. Sin `colorFondo` el componente devolvía un `'#fff'` hardcodeado, y ese `style` inline le ganaba al `var(--bg-surface)` de su propio `.scss`. Por eso comidas venía pasándole `[colorFondo]="'var(--bg-surface)'"` a mano en cada panel: era el workaround, no la forma de usarlo. Ahora sin color propio no se escribe el estilo inline y manda el token. Los llamadores que sí pasan un color quedan igual.

#### Perfil Personal

- **El service worker no resolvía ninguna navegación**, así que la app no andaba offline y parecía que el SW no existía; comidas no tenía el problema. Con `outputMode: "static"` el builder reescribe el `index` del manifest a `/index.csr.html` —el shell de CSR— aunque el `ngsw-config.json` diga `/index.html`, porque el `/index.html` del build es la home prerenderizada y no sirve de shell. Ese archivo no estaba en los `files` del grupo `app`, así que el índice quedaba fuera del cache: el worker se registraba y en devtools se veía activo, pero no tenía con qué responder una navegación. `comidas` lo listaba desde el principio, de ahí la diferencia entre las dos apps.

## [1.5.0] - 2026-09-07

Las dos apps pasan a tener modo claro, con los tokens de tema en un solo lugar, y se cierran las tres primeras entregas del recetario.

### Added

#### Comidas

- **Modo claro.** El toggle es la última tab del nav y cicla sistema / claro / oscuro; el `title` dice en cuál está. Arranca siguiendo al sistema y sólo guarda la elección si la tocás.
- **Multiplicador de porciones en la ficha de receta.** ×1, ×2 y ×3 reescalan los ingredientes al mostrarlos; no se guarda nada, las cantidades siguen almacenadas por porción igual que para la lista de compras.
- **Modo cocina.** Un paso por pantalla con texto grande y botones anchos, pensado para el teléfono apoyado y las manos ocupadas. El último paso sale del modo en vez de dejar una pantalla sin salida.
- **Copiar la receta como markdown.** Deja título, ingredientes y pasos en el portapapeles, listos para pegar como post del blog: el `#` del título es el que `post-view` usa como encabezado.

#### Perfil Personal

- **Modo claro.** El toggle va en la fila de logos del navigator, arriba a la derecha. Mismos tres estados.
- **Meta tags en todas las rutas.** Hasta ahora sólo las fichas de libro publicaban `og:`, así que pegar el link de `/utilidades`, del blog o del home en un chat no mostraba nada. Un servicio `Seo` (`src/app/seo.ts`) concentra la escritura de los tags y cada componente ruteado lo llama con su título, descripción y ruta; `index.html` trae un juego por defecto como piso para lo que no pase por ahí. `libro-view` deja de tener su propia copia del código.
- Cada post de `POSTS` trae su `descripcion`, sacada del comienzo del `.md`. El campo es opcional y el cuerpo del markdown no sirve para esto: lo baja el browser por HTTP y el prerender no lo tiene.
- `.nvmrc` (24.20.0), `engines` en `package.json` con el rango que declara el Angular CLI, y `engine-strict=true` en `.npmrc`. Con un Node fuera de rango el install ahora corta con un mensaje claro, en vez de dejar que reviente `ng build` mucho después.
- `TODO.md`, con el trabajo pendiente y las deudas técnicas marcadas con `ponytail:` en el código. Sale del README, que pasa a describir el repo.

#### Componentes

- **`_tema.scss`** (`projects/componentes/src/styles/`), con los tokens de color, tipografía y layout que hasta ahora estaban copiados byte a byte en los dos `styles.scss`: cambiar una paleta había que hacerlo dos veces. Los apps lo consumen con `@use 'tema';` vía el `stylePreprocessorOptions.includePaths` de `angular.json`, apuntado al *source* de la librería y no a `dist/componentes` — son custom properties, no pasan por `public-api.ts`, y leerlas de `dist` obligaría a un `ng build componentes` en cada retoque de un color.
- **`TemaService`**, dueño del `data-tema` del `<html>` y de la clave `tema` de `localStorage`. Expone `icono()` y `etiqueta()` para que cada app dibuje su propio botón: un componente de la librería no puede heredar el layout del nav que lo contiene, porque sus estilos están encapsulados, y abajo de 600px las tabs de comidas pasan a icono-sobre-texto. Lo compartido es el servicio.
- Iconos `sun`, `moon` y `monitor` en `lib-icon`.

### Changed

#### Perfil Personal, Comidas y Componentes

- **Unos 90 colores escritos a mano en los componentes pasan a tokens.** Los 34 `rgba(255, 255, 255, …)` eran el problema de fondo: un tinte blanco sobre papel no se ve. Hay dos familias de superficie, porque comidas venía usando las dos direcciones para el mismo trabajo: `--bg-sunken-*` es siempre más oscuro que la superficie y `--bg-tint-*` es un realce que sigue al tema. Están separadas para que el tema oscuro conserve los valores que ya tenía.
- **El texto sobre un relleno `--accent` pasa de `white` a `--fg-on-accent`**, o sea de blanco a casi negro en *Copiar*, *Imprimir*, *Exportar* y *+Comida*. Es lo que ya hacía el `.btn-primary` global, y de paso el contraste sube de 3,1:1 a 5,9:1 — estaba abajo del mínimo.
- Lo que vive dentro de un `@media print` queda en blanco y negro: el papel no tiene tema.

#### Comidas

- **El `theme-color` lo escribe `TemaService`**, leyendo el `--bg-surface` ya resuelto por el CSS. No alcanza con dos `<meta>` y `media`: el transform del `index.html` colapsa los duplicados por `name` y descarta el atributo, así que del build salía uno solo y siempre oscuro.
- El panel *Apariencia* de `/settings` se fue: el toggle vive en el nav, que se ve desde cualquier pantalla.

#### Perfil Personal

- **`/utilidades` se prerenderiza.** Era `RenderMode.Client` porque `generador-qr` construye un `QRCodeStyling` dentro de un `effect` y eso toca `window`, que en Node no existe. Con el guard de `isPlatformBrowser` sobrevive al prerender, así que la ruta pasa a tener HTML propio: sin eso el crawler recibía el home y el preview era el del sitio, no el suyo.
- `check:libros` verifica además que cada página prerenderizada publique su propio `og:url`. Chequear que los tags existan no alcanzaba: los heredarían de `index.html`, así que una ruta que se olvida de publicar sus meta pasaría igual.

### Fixed

#### Perfil Personal y Comidas

- **Botones ilegibles en claro.** `background: var(--accent-strong)` con `color: var(--fg-primary)` andaba en oscuro de casualidad —ahí `--fg-primary` es casi blanco— y en claro dejaba texto casi negro sobre violeta oscuro. Estaba en seis lugares: *Descargar QR*, *Descargar APK* / *Ver en GitHub*, *Leer en Amazon* de los posts, el `lib-boton` de la librería, el generador de QR de la librería y *Restar carrito* de la despensa. Va un token nuevo `--fg-on-accent-strong` en vez de reusar `--fg-on-accent`: sobre `--accent-strong`, que es de tono medio en los dos temas, el texto tiene que ser claro, así que el tema oscuro de esos botones queda igual que antes.

#### Comidas

- El botón de recargar cantidades de la lista de compras heredaba el color de "texto sobre relleno accent" pero se pisaba el fondo con `transparent`: el icono no se veía en ningún tema.
- **El párrafo de "no hay comidas guardadas" se partía en pedazos repartidos entre columnas.** Vive dentro de `.grid`, que es multicolumna; le faltaba `column-span: all`. No tiene que ver con el tema, pero en claro salta a la vista.
- En ×1 la ficha mostraba `0.5` donde la receta decía `1/2`. Multiplicar por uno ahora devuelve lo escrito sin normalizar: reescribirle el texto a quien cargó la receta no es tarea del visor.
- **Las cantidades fraccionarias se multiplicaban mal en la lista de compras.** `multiplyQuantity` leía la cantidad con `parseFloat`, y `parseFloat('1/2')` devuelve `1`: media taza por dos daba `2` en vez de `1`. Ahora la fracción se divide a mano, y se entienden también los números mixtos de receta (`1 1/2`).
- La misma función se comía el texto de la unidad: `'2 tazas'` por tres devolvía `'6'`. Ahora conserva lo que viene después del número.
- Un factor menor o igual a 1 devolvía la cantidad sin tocar, así que no había forma de expresar media receta. Se sacó ese atajo.
- **Al cargar desde Firestore, las fracciones se destruían y se volvían a guardar aplastadas.** `normalizeMealQuantities` corre en cada carga y usaba su propia regex `^(\d+(\.\d+)?)`, que de `'1/2'` se queda con `'1'`; `parseNumericQuantity` era peor y partía `'1/2 taza'` en cantidad `1` y unidad `'/2 taza'`. Era la causa de fondo: sin esto, arreglar la multiplicación no servía de nada porque la fracción nunca llegaba a guardarse. Las tres regex se unifican en un solo `parseQuantity`.
- `'1/0'` devolvía `'Infinity'`. Ahora se trata como cantidad inválida y se deja sin tocar.
- `multiplyQuantity` pasa de método privado a función exportada de `meal.service.ts`, para que la ficha de receta pueda reusarla sin duplicar el parseo. Es la primera de las cuatro entregas del recetario.

#### Perfil Personal

- Los chips de *Intereses* del sidebar salían sin color. `INTERESES` ya traía `color` y `textColor` para los trece en `variables.ts`, y el template los descartaba.

## [1.4.1] - 2026-09-01

### Changed

#### Perfil Personal
- **Tapa nueva de *La Caballera Esmeralda*, y ahora servida desde el repo.** Antes `imagen` apuntaba a la URL de la portada en Amazon: esa imagen la controla Amazon, así que si cambia el listado el `og:image` se rompe sin que nos enteremos. La portada pasa a `public/img/portadas/`, convertida a JPEG de 752×1200 y 357 kB — el PNG original de 5,4 MB no sirve como `og:image` porque WhatsApp descarta las imágenes pesadas al armar el preview y no muestra nada.
- El post del blog *Primer libro en Amazon* usa la misma portada nueva. Servía un PNG de 5,0 MB propio (`posts/img/la-caballera-esmeralda.png`), que se elimina: ahora las dos superficies apuntan al mismo JPEG de 357 kB. De paso deja de usar una ruta relativa (`../posts/img/...`) que sólo funcionaba por cómo resuelve el browser desde `/blog/:id`.
- `og:image` y `twitter:image` se arman ahora con `SITIO_URL` adelante. Los crawlers no resuelven rutas relativas al dominio, así que una ruta desde la raíz sola habría dejado el preview sin portada.
- `pnpm check:libros` valida además que `og:image` sea absoluta y que, si la portada la servimos nosotros, el archivo exista en el build. Es un error que de otro modo solo se descubre cuando alguien comparte el link.
- La sinopsis de *La Caballera Esmeralda* pasa a ser el blurb real del libro, en reemplazo del texto provisorio que se había reciclado del post viejo. El primer párrafo es además el que alimenta `og:description`, o sea el texto que se ve al compartir el link en WhatsApp o Twitter.

## [1.4.0] - 2026-09-01

Cada libro pasa a tener su propia página y su propio link, pensado para imprimirlo dentro del EPUB. Para que ese link muestre portada y descripción al compartirlo, `perfil-personal` ahora se prerenderiza en el build.

### Added

#### Perfil Personal
- **Vista individual de libro en `/libros/<slug>`.** La tarjeta de `/libros` deja de abrir Amazon en una pestaña nueva y pasa a navegar a la ficha del libro, que muestra portada, título, saga, sinopsis y un botón por tienda. El link es estable y está pensado para ir impreso dentro del EPUB, así que el `slug` de un libro publicado no se cambia nunca: rompería las copias ya vendidas.
- El tipo `Libro` en `variables.ts` incorpora `slug`, `sinopsis` (markdown) y `tiendas: { nombre, url }[]`, y pierde `enlace`. Hoy la única tienda es Amazon; agregar otra es un elemento más en el array. Agregar un libro entero sigue siendo un objeto más: de ahí salen solos la tarjeta, la ruta y el HTML prerenderizado.
- Meta tags Open Graph y Twitter Card por libro (`og:title`, `og:description`, `og:image` con la portada, `og:url`, `og:type=book`, `twitter:card=summary_large_image`), más el `<title>` del documento.
- `pnpm check:libros` (`scripts/check-libros.mjs`): tras un build de producción verifica que cada `/libros/<slug>` haya quedado con sus `og:` completos. Sin esto no hay forma de enterarse de que un link salió sin portada hasta que alguien lo comparte.

### Changed

#### Perfil Personal
- **Prerender (SSG) del sitio.** `outputMode: "static"` en `angular.json` más `src/main.server.ts`, `app.config.server.ts` y `app.routes.server.ts`. El build genera un HTML por ruta: 17 hoy. Hacía falta porque los crawlers de WhatsApp y Twitter no ejecutan JavaScript — sin un HTML servido con los `og:` adentro, un link pegado en un chat sale pelado. Cloudflare sirve el asset estático si existe y sólo cae al fallback SPA cuando no lo encuentra, así que los archivos prerenderizados ganan y no hubo que tocar `wrangler.jsonc` ni el pipeline de deploy.
- `blog/:id` también se prerenderiza. El cuerpo del post queda vacío en el HTML porque `ngx-markdown` baja el `.md` por HTTP recién en el browser, pero el título y el layout salen servidos. Sin esto, abrir un post directo servía el fallback SPA — el home prerenderizado — y se veía la lista del blog un instante antes de que Angular la reemplazara.
- `utilidades` queda como `RenderMode.Client`: `generador-qr` instancia `QRCodeStyling` dentro de un `effect` y eso toca `window`, que en Node no existe. Guardarlo con `isPlatformBrowser` la dejaría prerenderizar también.
- La tarjeta de `/libros` es ahora un `<a routerLink>` de verdad en vez de un `window.open()`, así que el link se puede copiar, abrir en pestaña nueva y recorrer con el teclado. El componente `lib-libro` de la librería no cambió.
- La sección de deploy de `CLAUDE.md` describía un `netlify.toml` que ya no existe en el repo y un copy step de comidas que no ocurre. Reescrita con lo real: un Worker de Cloudflare por app, un `wrangler.jsonc` cada uno.

### Fixed

#### Perfil Personal
- **El sitio quedaba clavado en un build viejo.** `perfil-personal` registraba un service worker con `provideServiceWorker(...)` pero no tenía nada que chequeara ni activara versiones nuevas — comidas sí lo tiene, en su `UpdateService`. El service worker de Angular baja el build nuevo en segundo plano y sigue sirviendo el viejo hasta que se cierran *todas* las pestañas del sitio, así que se podía quedar meses en una versión vieja: el footer mostraba `v1.2.0` con el repo en `1.3.0`, y el modal del Changelog abría vacío porque el JS cacheado era anterior. En una ventana de incógnito, sin service worker, el mismo deploy andaba perfecto.
- Comidas **no** tenía este problema y no se tocó: su `ngsw-custom.js` ya hace `skipWaiting()` + `clients.claim()`, así que el worker nuevo toma control en la carga siguiente. Las dos apps quedan resueltas de forma distinta a propósito y no hay que unificarlas: `skipWaiting()` es seguro en comidas porque no tiene rutas lazy, pero en perfil-personal dejaría a la página ya cargada pidiendo chunks con hashes que el deploy nuevo borró. Queda documentado en `CLAUDE.md`.
- Ahora `App` escucha `SwUpdate.versionUpdates` y, cuando hay una versión lista, la activa y recarga **en el próximo cambio de ruta** en vez de al instante: recargar en el momento le cortaría la lectura a alguien a la mitad de un post, mientras que esperar a la próxima navegación hace el salto invisible. No se reutilizó el `UpdateService` de comidas porque está acoplado a su `DialogService` y su diálogo de confirmación tiene sentido en una app con estado sin guardar, no en un blog.

### Dependencies

- `@angular/ssr` 22.1.5 y `@angular/platform-server` 22.1.3, ambas pinneadas exactas. Se descartaron las `latest` (22.1.6 y 22.1.4) por tener menos de 7 días publicadas; además 22.1.3 es la que matchea el peer exacto `@angular/core@22.1.3`. Sólo se usan en build: no van al bundle del browser.

## [1.3.0] - 2026-09-01

Puesta al día del stack: salto a Angular 22 con TypeScript 6, adopción de OnPush como estrategia de detección de cambios, y limpieza del andamiaje de tests que nunca corrió.

### Changed

#### Compartido (lib `componentes`)
- `VERSION` actualizada a `1.3.0`.
- Angular 21.2.12 → 22.1.3 en todo el monorepo (core, common, compiler, forms, platform-browser, router, service-worker, compiler-cli); CLI y build 21.2.10 → 22.1.5.
- TypeScript 5.9.3 → 6.0.3, requerido por `@angular/compiler-cli` 22. Se elimina `compilerOptions.baseUrl` del tsconfig raíz (deprecado y error en TS 6) y las importaciones de perfil-personal que dependían de él pasan a ser relativas.
- ng-packagr 22.1.1, angular-eslint 22.1.0, ngx-markdown 22.0.0, firebase 12.18.0, `@capacitor/*` 8.5.0, eslint 10.9.1, typescript-eslint 8.68.0, prettier 3.9.6, vitest 4.1.11. `marked` pasa a dependencia explícita en 18.0.11 (ngx-markdown 22 pide `^17 || ^18`).
- `peerDependencies` de la librería actualizadas a `@angular/{common,core} ^22.0.0`.
- **OnPush como estrategia de detección de cambios.** Angular 22 la volvió el default; la migración automática había dejado `ChangeDetectionStrategy.Eager` en los 31 componentes para conservar el comportamiento de v21 y ahora se sacan todos. Un componente OnPush sólo se revisa cuando algo lo marca: un evento de su propio template, un signal que lee, un input nuevo, un `@HostListener` propio, el `async` pipe o un `markForCheck()` explícito. Lo que no lo marca es una mutación hecha después de un `await` o dentro de un callback, que es el único patrón que hubo que corregir.
- `provideHttpClient(withXhr())` en ambas apps: Angular 22 usa `fetch` por defecto y se conserva XHR.

#### Comidas
- Se elimina el andamiaje de karma/jasmine: `perfil-personal` y `componentes` tenían target de test sin un solo archivo `.spec.ts` ni `tsconfig.spec.json`, o sea que nunca fue ejecutable. Se quitan las 7 dependencias asociadas y `pnpm test` pasa a apuntar a `ng test comidas`, el único proyecto con specs (Vitest).
- Budget de bundle inicial de comidas: `maximumError` 1MB → 1.2MB. El bundle pasó de 982 kB a 1.01 MB con Angular 22 + firebase 12.18.

### Fixed

#### Comidas
- El badge de estado de sincronización en Configuración ("Sincronizado", "Sincronizando...", "Error de sincronización" y los demás estados) tenía el ícono desalineado y pegado al texto: el `<span>` era `display: inline-block`, así que el SVG se apoyaba en la línea base en vez de centrarse, y no había separación. La regla global `button/a/label:has(lib-icon)` de `styles.scss` no lo alcanzaba por ser un `<span>`. Ahora es `inline-flex` centrado con `gap`, y un poco más de padding.
- Mismo defecto en el chip de cantidad en despensa de la lista de compras (`.pantry-qty-chip`), corregido igual.
- El modal de importación no se podía cerrar con el teclado: el backdrop sólo tenía `(click)`. Adopta el mismo patrón que `lib-dialogo` (`role`/`tabindex` + `keydown.enter`/`keydown.space`).
- Los dos generadores de QR escribían el estado de carga y el mensaje de error después de un `await fetch(...)` o dentro de los callbacks de `FileReader`, o sea fuera del ciclo de detección que disparó el evento. Bajo OnPush eso dejaba de repintarse: se agrega `markForCheck()` en esas rutas.

#### Compartido
- `pnpm lint` queda en 0 errores. Venía fallando con 6 errores de accesibilidad (`click-events-have-key-events`, `interactive-supports-focus`) y desorden de atributos en templates.

## [1.2.0] - 2026-06-01

Mejoras y correcciones en Comidas tras el deploy a Cloudflare Pages: importador de comidas reforzado, Service Worker que ya no rompe Firestore, y pulido de layout (tarjetas uniformes + footer fijo).

### Added

#### Comidas (`comidas.tatoh.ar`)
- Importador con pegado de JSON: nuevo modal "Pegar JSON" en Configuración (paneles Comidas y Gestión de Datos) que parsea el JSON en vivo y muestra una preview antes de confirmar.
  - Detección de duplicados por nombre normalizado (sin acentos, case-insensitive).
  - Acción por fila para repetidos: reemplazar / importar como nuevo / omitir.
  - Edición inline de nombre, descripción, tags e ingredientes antes de importar.
  - Aviso con el conteo real de comidas importadas.
  - Modo backup: preview de conteos antes de restaurar.

### Changed

#### Compartido (lib `componentes`)
- `VERSION` actualizada a `1.2.0`.

#### Comidas
- Tarjetas de comidas uniformes en el grid: todas las filas con la misma altura (`grid-auto-rows: 1fr` + cadena `height:100%` hasta el panel).
- Footer (versión + changelog) fijo al fondo de la ventana, fuera del flujo, para que no genere scroll muerto cuando el contenido entra justo. Se quita la versión duplicada hardcodeada en Configuración.

### Fixed

#### Comidas
- El importador de comidas descartaba en silencio las comidas sin `id` (las que vienen de JSON pegado o generado por IA): se deduplicaba por `id` y todas colapsaban en la clave `undefined`, importando una sola entrada inválida mientras el aviso decía "todo bien". Ahora se asigna un `id` a las comidas que no lo traen antes del merge.
- El Service Worker interceptaba el `fetch` de los canales Listen y Write de Firestore y rompía el long-polling ("A ServiceWorker intercepted the request and encountered an unexpected error"). Se fuerza long-polling (XHR) y se agrega un SW custom que hace bypass de `firestore.googleapis.com` / `firebaseio.com` con `stopImmediatePropagation()` antes de importar `ngsw-worker.js`.
- Warning de preload de fuentes ("preloaded but not used"): se unifica el `<link>` de fuentes a un solo preload promovido a stylesheet en `onload`.

## [1.1.0] - 2026-05-18

Rediseño visual completo a estética editorial dark sobria. Reemplaza glassmorphism violeta + emojis decorativos por un sistema con serif para titulares (EB Garamond), sans para UI/cuerpo (Inter) y mono para code (JetBrains Mono), sobre paleta grafito + off-white con acento violeta apagado `#8b8bd6`.

### Added

#### Compartido (lib `componentes`)
- Componente `lib-icon` con 31 SVG inline de Lucide y tipo `IconName` (sin dependencia npm extra). API: `<lib-icon name="..." [size] [strokeWidth] [label]>` con `currentColor`.
- Sistema de tokens semánticos en `:root` de cada app: superficies (`--bg-base`, `--bg-surface`, `--bg-surface-raised`, `--bg-overlay`), foreground (`--fg-primary/secondary/muted`), borders (`--border-subtle/default/strong`), acento (`--accent`, `--accent-hover`, `--accent-muted`, `--accent-strong`), feedback (`--danger/success/warning`), tipografía (`--font-serif/sans/mono`, escala `--fs-*`, `--lh-*`, `--tracking-*`), layout (`--measure`, `--radius-*`), focus ring.
- Regla global `:has(lib-icon)` para `inline-flex` centrado en botones/links/labels que contienen un icono.

#### Perfil / Blog (`tatoh.ar`)
- Carga de fuentes EB Garamond + Inter + JetBrains Mono (Google Fonts, subset latin/latin-ext, carga asíncrona con `media="print" onload`).
- Blog landing como lista vertical editorial con separadores 1px y h1 serif `clamp(2.25rem, 4vw + 0.5rem, 3.25rem)`.
- PostCard rediseñado: meta arriba en mono uppercase, h2 serif (1.75rem peso 500), tags como texto separado por `·`, badge "Nuevo" como pill discreta.
- PostView con medida tipográfica `var(--measure)` (68ch) y back-link discreto.
- Sidebar: lista plana de posts recientes, section-titles uppercase mono, tags uniformes outlined, bio serif italic.
- Navigator con subrayado animado `::after` en hover/active. Botón Amazon cuadrado 32×32.

#### Comidas (`comidas.tatoh.ar`)
- Migration banner del dashboard con tonos warning sobrios.

### Changed

#### Compartido
- `lib-tag` reescrito a pill outlined por defecto (border `--border-default` + texto `--fg-muted`). Defaults legacy `colorFondo='blue'` y `colorTexto='#fff'` removidos.
- `Dialogo`, `Footer`, `Libro`, `GeneradorQr`, `SkillBar`, `Boton`, `Avatar`, `Panel`, `Redes` refactorizados con `var(--token, fallback)`. Fallbacks inline para uso standalone.
- Footer changelog dialog ahora usa serif para títulos y headings markdown.
- Animaciones lúdicas removidas: `bounce` infinite en lista-apks, `scale(1.1)` en redes, `translateX(5px)` en sidebar, `translateY(-4px)` + glow en post-card, `scale(1.05)` en book-cover, `scale(1.02)` + `brightness(1.1)` en APK button. Transiciones reducidas a 200ms en `color/border-color/background-color`.

#### Perfil
- Estilos markdown (líneas 59–399 de `styles.scss`) migrados al sistema editorial: serif body, mono code, tablas planas, `.book-showcase` editorial, blockquote, hr. Clases custom (`.img-*`, `.language-estructura/traduccion`, `data-label`) preservadas — los 13 posts no se tocan.
- Theme de Prism cambiado de `okaidia` a `tomorrow` (más sobrio sobre grafito).
- App layout: sidebar 280px fija, sin `.bg-30`, sin `backdrop-filter`, sin `border-radius` grandes.
- Sort/filter chips del blog aplanados con subrayado en active.
- `variables.ts`: `Apk.icono` tipado a `IconName` (no más string con emoji).

#### Comidas
- Todos los `var(--color-N)` y `var(--gris-copado)` migrados a tokens semánticos (8 SCSS de components + `dialog.service.ts` + HTML strings).
- `theme-color` meta del index.html actualizado a `#1c1d23`.
- Day-panel y meal-card pasan de violeta saturado a `bg-surface`. Día "hoy" diferenciado con `bg-surface-raised` + borde `--accent` (sin scale + glow blanco).
- Filter chips invertidos: unselected sutil (border `--border-default` + fg-muted), selected con `--accent-muted` fill.
- Card controls (copy/edit/delete) de `opacity:0.7` invisible a `color: var(--fg-secondary)` con hover; delete a `--danger`.
- Forms globales con inputs grafito (`--bg-surface-raised` + `--fg-primary`) en lugar del patrón invertido light.
- Headings serif globales (`h1-h4`).
- Botones `.btn-secondary/.btn-primary/.btn-danger` de pantry reescritos con paleta semántica.

### Removed

- Emojis decorativos reemplazados por `<lib-icon>` en navigators, blog buttons (sort/filter/clear), APK cards, dashboard banner, settings status badges, shopping-list (refresh, package), pantry (header, vaciar, restar), meal-card (copy/edit/delete).
- Glassmorphism: `backdrop-filter: blur()` removido de app layout, navigator, blog header, apk-card, utilidades tabs, generador-qr, dialogo.
- Fondo de imagen del perfil: `background: url('fondos/fondo.webp')` + carpeta `projects/perfil-personal/public/fondos/` (9 archivos sin referencias).
- Aliases legacy `--color-1..5`, `--gris-copado`, clase `.bg-30` y `@keyframes bounce` huérfano.

## [1.0.0] - 2026-05-11

Primer release público. La Cueva de Tatoh (`tatoh.ar`) y Comidas (`comidas.tatoh.ar`) corren en Cloudflare Workers con dominios separados.

### Added

#### Perfil / Blog (`tatoh.ar`)
- Estructura inicial Angular standalone con sidebar, navigator y body.
- Avatar, Panel colapsable, SkillBar, Tag, Redes (íconos SVG) y Boton como componentes reutilizables en la librería compartida `componentes`.
- Sección Blog con tarjetas de posts, vista detallada con `ngx-markdown` y resaltado de código vía Prism.js.
- Sección Utilidades con Generador de QR configurable (tamaño, márgenes, imagen embebida).
- Sección Libros con showcase responsive y componente `Libro` reutilizable.
- Posts de aprendizaje de japonés ("Aprendiendo Japonés con un Gordo Barbudo" lecciones 1-10) con explicaciones gramaticales y partículas.
- Filtrado y ordenamiento de posts del blog.
- Componente NotFound con navegación.
- Link a Amazon con SVG en el navigator.

#### Comidas (`comidas.tatoh.ar`)
- App de planificación de menú semanal y lista de compras (`d5af8cb`).
- Dashboard semanal con persistencia, copia de plan y soporte de múltiples platos por slot (modelo `Dish[]`).
- Editor de comidas con tags y toggles de visibilidad.
- Lista de compras con agrupación por tags, ingreso manual, exclusión por toggles y vista de impresión.
- Autocompletado de ingredientes.
- Suma automática de cantidades iguales en el carrito.
- Despensa (pantry) con resta inteligente desde la lista de compras y compatibilidad de unidades.
- Etiquetas (labels) por plato en el dashboard.
- Selector de comidas mejorado con UI optimizada.
- Slots de día clickables con highlight de "hoy" y bloqueo de días pasados.
- Historial de planes semanales con scope por semana.
- Login con Google y sincronización con Firestore.
- Importación / exportación de comidas en JSON.
- Generador de prompt para LLMs a partir del plan semanal.
- Configuración Capacitor para empaquetado Android.
- Confirmación de logout y diálogo de confirmación reutilizable.
- Botón de impresión para meal-list y shopping-list.

#### Compartido
- Componente `Dialogo` reutilizable con backdrop, header, body con `<ng-content />`, footer de acciones y configuración de cierre por click afuera. Tema oscuro para integrarse con la estética general.
- Componente `Footer` (lib `componentes`) con versión y botón "Changelog" que abre `CHANGELOG.md` renderizado en modal nativo `<dialog>` (top layer del browser, ignora stacking contexts del padre).
- Lock de scroll global vía clase `modal-open` mientras el modal está abierto.
- `SkillBar` rediseñado como chip pill compacto con relleno de progreso detrás del texto: varias skills por línea, menos scroll.
- PWA: service worker habilitado con auto-update en ambas apps.
- Workspace pnpm con tres proyectos (`componentes`, `perfil-personal`, `comidas`).

### Fixed

- Manejo robusto de valores nulos en cantidades, unidades y multiplicaciones (comidas).
- Sanitización de datos antes de subir a Firestore.
- Manejo de fechas y eliminación de grupos en pantry.
- `crypto.randomUUID` reemplazado por implementación compatible con WebView Android.
- Configuración `ngsw-config` para excluir requests a Firestore / Auth del service worker.
- Overflow de inputs en mobile en el meal editor.
- Contraste y detalles visuales en listas de comidas y compras.
- Layout y alineación del shopping-list en mobile (chips circulares con primera letra).
- Select nativo de tags reemplazado por chips clickables (UX mobile).
- Print section del shopping-list corregida.
- Redirect raíz del blog corregido.
- Image binding seguro en componente `Libro` (non-null assertion).
- Selector hover-state en chips de tags en mobile.

### Changed

- Modelo de slot single-meal migrado a `Dish[]` (refactor mayor en comidas).
- Tipografía y accesibilidad mejoradas en componentes de comidas.
- Imports streamlineados y componentes migrados a `readonly inputs` para inmutabilidad.
- Layout responsivo del navigator y QR generator.
- Acciones de meal card movidas al footer del componente.

### Infra

- Migración inicial a Angular 21 (desde 20.x).
- Actualización masiva de dependencias: Angular 21.2.12, Firebase 12.13, ESLint 10.3, Vitest 4.1, jsdom 29, ng-packagr 21.2.3, capacitor 8.3.3 y más.
- Lockfile pnpm regenerado tras upgrade.
- Deploy a Cloudflare Workers con `wrangler.jsonc` por app y assets binding.
- Subdominio dedicado `comidas.tatoh.ar` para la PWA (build con `base-href=/`).
- `_headers` para cachear correctamente service worker (`ngsw-worker.js`, `ngsw.json`) y servir `manifest.webmanifest` con MIME correcto.
- `single-page-application` fallback nativo de Workers Assets (sin Worker custom).
- Configuración de `packageManager` (`pnpm@10.33.2`) en `package.json`.
- Limpieza: removido `netlify.toml` y `GEMINI.md` obsoletos.
- Imágenes pesadas no usadas removidas (`fondo-2.png`, `fondo-4.png`).
