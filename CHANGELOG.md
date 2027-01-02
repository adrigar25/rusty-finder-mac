# Novedades de Rusty Finder

La versión más nueva, arriba. Rusty Finder es una versión modificada de [rustyfiles](https://github.com/gelenmedya/rustyfiles) (MIT); sus novedades propias están en su repositorio.

## 1.3.6-beta.45

- **Puntero del otro equipo**: el nombre queda centrado en la etiqueta, el punto ya no sale cortado y, con «Flecha de color», un punto azul lo distingue mientras el puntero de verdad lo acompaña.

## 1.3.6-beta.44

- **Dos punteros**: la etiqueta va más pegada a la flecha. En la configuración del dispositivo, «Cómo se distingue el puntero del otro equipo»: etiqueta, punto, flecha de color o nada. Y los programas reaccionan a la segunda flecha: si tu ratón lleva más de medio segundo quieto, el puntero de verdad acompaña al del otro equipo (resaltados, manita); al mover el tuyo, vuelve a donde estaba.

## 1.3.6-beta.43

- **Segunda flecha**: sin el punto azul; solo la flecha y la píldora con el nombre del equipo («Otro equipo» si no lo dice).

## 1.3.6-beta.42

- **Dos punteros**: el ratón del Mac ya sale hacia el otro equipo aunque la flecha de ese equipo esté aparcada aquí (antes se quedaba); la flecha vuelve a su casa primero. La etiqueta de la segunda flecha es ahora idéntica a la de Windows: píldora azul con el nombre del equipo, punto azul bajo la flecha.

## 1.3.6-beta.41

- **Clic derecho en un equipo** de la barra lateral: «Configuración de X…» abre directamente su página de ajustes.

## 1.3.6-beta.40

- **Ferry, todo por dispositivo**: el portapapeles y el ratón y teclado compartidos se encienden en la página de cada dispositivo; los interruptores generales desaparecen, como en el Explorer. Cada tarjeta de dispositivo lleva el botón «Configuración…», además de abrirse al pulsarla.

## 1.3.6-beta.39

- **Configuración › Ferry, como en Windows**: una sola lista «Dispositivos», con los vinculados y los de cerca, en tarjetas que se pulsan enteras para abrir su página; «Buscar de nuevo» y «Dejarme ver 10 minutos» son botones junto al título. La prueba de velocidad y el emparejar pasan a la página de cada dispositivo.

## 1.3.6-beta.38

- **Canal para pasar ventanas** (preparación): Rusty Finder sirve el canal local por el que vuestros programas en Rust, como SpotiRust, pasarán una ventana al otro equipo al arrastrarla por el borde. En la página de cada dispositivo, un interruptor por programa, apagado de serie. El tramo entre equipos llega con la siguiente versión de la conexión compartida; hasta entonces el programa recibe «esta versión todavía no puede pasar ventanas».

## 1.3.6-beta.37

- **Dos punteros**: la segunda flecha lleva una etiqueta azul con el nombre del equipo dueño del ratón.

## 1.3.6-beta.36

- **Configuración por dispositivo**: Configuración › Ferry deja lo del equipo y la lista «Dispositivos vinculados»; cada uno tiene su página con lo que se comparte entre los dos (portapapeles, ratón y teclado, un solo puntero, pantallas, Ctrl/⌘) y lo que puede hacer en este Mac (ver archivos; suspender, reiniciar y apagar), y «Olvidar». Ver archivos y apagar pasan a ser por dispositivo: lo que estaba encendido para todos queda para los vinculados de ahora.

## 1.3.6-beta.35

- **Página del repositorio** (GitHub › Abrir, o «Página del repositorio» en la barra de rama): la rama y su desplegable, bajar y subir con lo pendiente, los archivos cambiados con casillas, la caja del commit con «Guardar commit» y «Guardar y subir», las pull requests abiertas con botón de nueva, y los últimos commits. «Abrir los archivos» lleva a la carpeta.

## 1.3.6-beta.34

- **Dos punteros de verdad**: sin «Un solo puntero», el ratón del otro equipo es una segunda flecha con un punto azul que se mueve sola y no toca el puntero del Mac. Al hacer clic o usar la rueda, el puntero del Mac salta a ella y vuelve al soltar. No hay efecto de pasar por encima bajo esa flecha.

## 1.3.6-beta.33

- **Un solo puntero para los dos** solo se ofrece y se usa con equipos cuya versión lo entiende; con una antigua, el ratón cruza como siempre.

## 1.3.6-beta.32

- **Ratón compartido**: la pantalla bloqueada se comprueba en el momento en que llega el ratón del otro equipo, no con un aviso guardado que podía quedarse antiguo, y el registro dice por qué se rechaza una entrada.

## 1.3.6-beta.31

- **Ratón compartido**: el ratón del otro equipo no pasa al Mac si tiene la pantalla dormida o bloqueada, así que ya no lo despierta.

## 1.3.6-beta.30

- **Ratón compartido**: al volver al Mac, el puntero entra unos puntos dentro de la pantalla en vez de quedarse pegado al borde, de donde el menor movimiento lo devolvía al PC.
- **Suspender desde el otro equipo** es inmediato; reiniciar y apagar avisan 5 segundos, como en Windows.

## 1.3.6-beta.29

- **Un solo puntero para los dos** (Configuración › Ferry, en cada equipo, apagado de serie): los dos ratones y los dos teclados funcionan donde esté el puntero. Se enciende en uno y cambia en los dos. El otro equipo necesita también una versión que lo traiga.
- El ratón del otro equipo sigue moviéndose aquí con un menú o un aviso de Rusty Finder abierto.

## 1.3.6-beta.28

- **Ratón compartido**: el puntero se mueve más seguido cuando la wifi va a saltos. Los clics y las teclas siguen llegando al momento.

## 1.3.6-beta.27

- **Ratón compartido**: el puntero del Mac se esconde al pasar al otro equipo, y ya no se queda a la vista en el borde ni en medio de la pantalla.
- Menos tirones: macOS ya no frena la app cuando hay otra delante, ni para el ratón un momento al volver.

## 1.3.6-beta.26

- **Ratón y teclado compartidos**: la app pide sola el permiso de Accesibilidad si falta, el botón «Permitir…» abre la pantalla exacta de Ajustes del Sistema, y empieza a funcionar en cuanto lo das, sin reiniciar.

## 1.3.6-beta.25

- **Ratón y teclado compartidos** (Configuración › Ferry, apagado de serie): lleva el puntero más allá del borde y sigue en tu otro equipo, y el teclado con él. En los dos sentidos, y también desde fuera de casa. El otro equipo tiene que tener también una versión que lo traiga.
- Un plano con las pantallas de los dos equipos, para arrastrarlas a donde las tienes. Lo que muevas en uno cambia en el otro.
- Ctrl+Alt+Esc trae siempre de vuelta el puntero.
- El Ctrl de un PC hace de ⌘ en el Mac, y se puede quitar.
- Necesita el permiso de Accesibilidad de macOS.

## 1.3.6-beta.24

- **Ferry se vuelve a conectar solo al cambiar de red.** Al salir de casa, un equipo podía seguir como «No conectado» hasta cerrar y abrir la app, aunque contestara.
- **Reconectar**: un botón en la página de Ferry y en la del equipo que falta, y en sus menús. Empieza las conexiones de nuevo, sin cortar lo que se esté enviando o copiando.
- Mientras lo intenta, el punto se pone amarillo y pone «Conectando…».
- Enviar y emparejar prueban todas las direcciones del equipo casi a la vez, no una tras otra.

## 1.3.6-beta.23

Zoom, grupos y vista previa, como en el Finder.

- **Zoom** (⌘+, ⌘−, pellizcar, o ⌘ y la rueda): la lista tiene dos tamaños; los iconos, 21, de 16 a 512 puntos; y la galería, siete para su tira de miniaturas. En columnas no hay zoom. Ya no cambia de vista al llegar al final.
- **Agrupar por** tiene las mismas opciones que el Finder y en el mismo orden: nada, nombre, clase, aplicación, última apertura, inclusión, modificación, creación, tamaño y etiquetas. Funciona en todas las vistas, también en columnas.
- **La vista previa de la derecha** se ensancha arrastrando su borde en todas las vistas. En columnas y en galería no se podía.
- **La galería** se abre con el primer archivo ya elegido.
- **Las columnas** se ensanchan arrastrando su borde. Con ⌥ cambian todas, y con doble clic se ajustan al nombre más largo.

## 1.3.6-beta.22

- El cursor se queda normal, sin la mano, encima de las flechas: las de las carpetas que se despliegan en la lista, los grupos, las secciones de la barra lateral y los menús desplegables.

## 1.3.6-beta.21

- «Enviar con Ferry» y «Compartir» enseñan el punto de conexión de cada equipo. En «Enviar con Ferry» salen también tus equipos emparejados sin conexión, con el punto gris y sin poder elegirlos.

## 1.3.6-beta.20

- «Enviar con AirDrop…», en el menú del clic derecho, tiene el logo de AirDrop. Antes salía un hueco.

## 1.3.6-beta.19

La puerta de casa, a la vista.

- Con «Usar desde fuera de casa» encendido, ves cómo está el equipo que comparte la red de tu casa en Tailscale: conectado, encendido con Tailscale cerrado, o sin conexión y cuándo se vio por última vez.
- Sale en la página de cada equipo que se pueda encender, en la lista de equipos de Ferry y en Configuración › Ferry.
- Si se desconecta mientras estás en casa, te avisa con una notificación, para que puedas arreglarlo antes de salir.
- Al hacer clic derecho en un archivo, «Enviar con AirDrop…» tiene su propia opción, fuera de «Enviar con Ferry».
- El menú «Compartir» incluye tus equipos de Ferry cercanos o conectados, para enviarles archivos con un clic.
- Si pones Rusty Finder para que se abra al iniciar sesión, ahora se abre sin ventana y con Ferry activo. La ventana sale al pulsar su icono en el Dock.
- Que está encendido con Tailscale cerrado solo se sabe estando en casa, y con equipos Android TV.

## 1.3.6-beta.18

Abrir Claude en otro equipo.

- La página de cada equipo y su menú tienen «Abrir Claude», que lo abre en ese equipo.
- Los botones de la página de un equipo tienen icono y título debajo. En Configuración › Ferry puedes hacer que el título salga solo al pasar el ratón.
- «Abrir Claude» solo sale si el otro equipo está conectado, tiene Claude instalado y permite que lo apagues desde aquí. En el PC hace falta Rusty Explorer 1.0.5.
- Para abrir Claude en este Mac desde otro equipo se usa el mismo permiso que para apagarlo: Configuración › Ferry. Está desactivado de fábrica.

## 1.3.6-beta.17 · 31 de diciembre de 2026

Portapapeles compartido fuera de Rusty Finder.

- Los archivos y carpetas que copias en otro equipo se preparan para pegarlos en el escritorio, el Finder de Apple y las demás apps hasta 1 GB (antes 200 MB). Fuera de casa, hasta 50 MB (antes 20 MB).
- Si tardan en llegar, un aviso enseña el progreso y se puede cancelar.
- Si no caben, lo dice. En ese caso se siguen pudiendo pegar en Rusty Finder.
- Al copiar carpetas de otro equipo, la barra enseña lo que lleva del total, en vez de estar siempre al 100 %.
- Si lo que copias de otro equipo no cabe en el Mac, se para y te dice cuánto ocupa y cuánto queda libre.
- La barra de ruta de abajo enseña el equipo, el disco y las carpetas, sin direcciones internas.
- El portapapeles sigue funcionando a su ritmo con Rusty Finder en segundo plano o sin ventanas.

## 1.3.6-beta.16 · 31 de diciembre de 2026

- Un equipo que entra en este Mac desde fuera de casa se queda como «Conectado» mientras está dentro, sin aparecer y desaparecer a ratos.

## 1.3.6-beta.15 · 31 de diciembre de 2026

Volver a emparejar y estado de los equipos al día.

- Si olvidas un equipo, sigue en la lista mientras esté cerca y puedes volver a emparejarlo, aunque él todavía te tenga como de confianza. El código sale en los dos.
- Si el otro equipo te olvida, lo dice y ofrece emparejar. Si no acepta el emparejamiento, también lo dice.
- «Conectado» se ve a la vez en los dos equipos, y desaparece en cuanto el otro cierra la app o deja de contestar.

## 1.3.6-beta.14 · 31 de diciembre de 2026

Una página para Ferry y otra para cada equipo.

- Al pulsar «Ferry» en la barra lateral se ven tus dispositivos y los que hay cerca, con su estado. La flecha del lado sigue plegando la sección.
- Al pulsar un equipo se abre su página: si está conectado y a qué velocidad, enviarle archivos o carpetas, lo que has recibido de él y sus archivos. Los discos de un PC salen en grande, uno al lado de otro. Si no se pueden ver, dice por qué.
- Si el otro equipo ya no tiene este Mac emparejado, lo dice y sale el botón de emparejar.
- En la barra lateral, un equipo conectado lleva un punto verde junto a su nombre, y los tres puntos quedan alineados.
- El estado de los equipos se comprueba cada 4 segundos mientras miras estas páginas.

## 1.3.6-beta.13 · 31 de diciembre de 2026

Tus repositorios de GitHub, en la barra lateral.

- GitHub en la barra lateral: tus repositorios con buscador, si son privados o públicos y cuándo cambiaron por última vez.
- Si el repositorio ya está en el Mac, se abre su carpeta. Si no, se descarga con un botón y se ve cuánto lleva. También se abre en la web.
- Ajustes › GitHub: conectar, cambiar y quitar cuentas, la carpeta donde se descargan y si sale en la barra lateral.
- Usa GitHub CLI, el programa oficial de GitHub, que guarda la sesión. Rusty Finder no ve tu contraseña, y cambiar de cuenta aquí no cambia la de la Terminal.

## 1.3.6-beta.12 · 31 de diciembre de 2026

Vista previa y arrastre de los archivos de tu PC, y el puntero de mano en todo lo que se pulsa.

- Espacio sobre un archivo de tu PC enseña al momento cuánto lleva cargado. Si no se puede ver, dice por qué. Espacio o Esc lo cancelan.
- Los archivos y carpetas de tu PC se pueden soltar en la barra lateral y en las pestañas, también desde las columnas de los lados.
- Al desplegar una carpeta en la lista, las filas salen con la animación del propio macOS.
- Con «Usar desde fuera de casa», tu PC también podrá abrir este Mac cuando esté en otra red. En el PC hace falta la próxima versión de Rusty Explorer.
- Portapapeles compartido: «Pegar» del clic derecho ya funciona con lo copiado en el PC. Los archivos y carpetas también se pegan en el escritorio, Mail y otras apps, hasta 200 MB en casa y 20 MB fuera. Lo más grande, solo en Rusty Finder.
- Portapapeles compartido: lo que copia un gestor de contraseñas no se envía.
- Al pasar por un disco de la barra lateral sale el botón de uso del disco.
- Fuera de casa no se bajan solas las imágenes de más de 2 MB para la miniatura, y así no gastan tus datos.
- El botón Encender de tus equipos es ahora un icono de encendido.
- El puntero cambia a la mano sobre todo lo que se puede pulsar: pestañas, botones, barra lateral, ruta, cabeceras de columnas, marcadores, menús e interruptores. Los archivos solo la muestran si tienes puesto abrir con un clic.
- Portapapeles compartido: los archivos que copias solo los puede pedir el equipo con el que lo compartes, no los demás de confianza.

## 1.3.6-beta.11 · 31 de diciembre de 2026

Ferry desde fuera de casa.

- Ajustes › Ferry › Usar desde fuera de casa: abre tu ordenador en Ferry desde cualquier red, por tu red de Tailscale, y ve, copia y previsualiza sus archivos como en casa.
- Emparejar dispositivos es más seguro: el código ya no se puede falsear desde en medio, y solo te pueden pedir emparejarse mientras te ven todos. Para emparejar uno nuevo, los dos necesitan esta versión; los que ya tienes siguen igual.

## 1.3.6-beta.10 · 31 de diciembre de 2026

Encender tu PC desde fuera de casa.

- Ajustes › Ferry › Encender desde fuera de casa: el botón Encender también va por tu red de Tailscale, sin abrir la app de Tailscale. La primera vez inicias sesión en el navegador.
- En la vista de columnas, los archivos de las columnas de los lados también se pueden arrastrar al escritorio o a otra app.

## 1.3.6-beta.9 · 31 de diciembre de 2026

Portapapeles compartido con tu PC, y la vista previa de sus archivos a la primera.

- Al pulsar espacio sobre un archivo de tu PC, la vista previa se abre ya con el archivo, no vacía.
- El archivo que seleccionas de tu PC se va bajando enseguida, así el espacio va al instante.
- Sin nada seleccionado, el espacio no abre la vista previa.
- Ajustes › Ferry › Portapapeles compartido: lo que copias en el Mac lo pegas en tu PC y al revés. Texto e imágenes al momento; los archivos se copian al pegarlos en Rusty Finder. Eliges con qué equipos.

## 1.3.6-beta.8 · 31 de diciembre de 2026

Archivos de tu PC con vista previa, y abrir carpetas con un clic.

- Los discos de tu PC salen con un icono de disco sin la manzana, y la letra una sola vez: «Disco (C:)».
- Con la barra espaciadora ves un archivo de tu PC, como uno de este Mac.
- Las fotos de tu PC muestran su miniatura; van saliendo poco a poco.
- Ajustes › Archivos › Abrir con un clic: nunca, solo carpetas y discos, o todo.

## 1.3.6-beta.7 · 31 de diciembre de 2026

Los discos de tu PC se ven como discos.

- Al abrir tu PC con Ferry, cada unidad sale con icono de disco y su nombre, como en Windows: «Windows (C:)».

## 1.3.6-beta.6 · 30 de diciembre de 2026

Ferry: ver los archivos de tus equipos y encenderlos o apagarlos.

- Desde la barra lateral abres los archivos de tu PC como una carpeta más y copias lo que quieras.
- Al pasar el ratón por un equipo: Encender, Dormir, Reiniciar y Apagar, con confirmación.
- Ajustes › Ferry: dos interruptores, apagados de serie, para dejar ver tus archivos y apagar este Mac desde tus equipos de confianza.
- Si te piden apagar este Mac, tienes 10 segundos para cancelarlo.
- Las novedades de cada versión se leen dentro de la app, y salen solas una vez después de actualizar.
- Buscar actualizaciones ya no choca con el límite de consultas de GitHub.

## 1.3.6-beta.5 · 30 de diciembre de 2026

Las carpetas se despliegan y se pliegan como en el Finder.

- Al plegar una carpeta, las filas suben a su sitio en vez de bajar.
- Si GitHub pide esperar al buscar actualizaciones, ya no sale como error.

## 1.3.6-beta.4 · 30 de diciembre de 2026

Animaciones como macOS o instantáneas.

- Ajustes › Apariencia › Animaciones: «Como macOS» o «Instantáneas».
- Al desplegar una carpeta en la lista, la flecha gira y las filas salen deslizándose.
- Vista rápida se abre con zoom desde el icono del archivo.
- Al duplicar, la copia se llama «archivo copia», como en el Finder.

## 1.3.6-beta.3 · 30 de diciembre de 2026

Ajustes mucho más simples, como el Finder.

- Ajustes pasa de 32 páginas a 7 secciones; lo quitado se comporta como el Finder.
- La ventana se abre ya con sus archivos, sin parpadeo.
- La versión descargada también se instala al cerrar la app.

## 1.3.6-beta.2 · 30 de diciembre de 2026

Primera versión de Rusty Finder que se actualiza desde este repositorio.

- Busca versiones nuevas, las descarga, comprueba que llegan enteras y se cambia al reiniciar.
- Sin enlaces al proyecto original: ni estrellas, ni donaciones, ni sus actualizaciones.
