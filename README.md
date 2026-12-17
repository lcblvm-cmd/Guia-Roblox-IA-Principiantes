# Haciendo un juego de Roblox con IA sin saber programar

Guía para principiantes, escrita por un principiante. No sé programar y estoy haciendo mi primer juego de Roblox (naves espaciales por equipos) con Claude como guía. Aquí junto lo que me ha servido y lo que aprendí a no creerle a internet.

No vendo nada, no hay curso ni link en la bio. Es solo conocimiento, para quien le sirva.

> **Puedes copiar y pegar esta guía a la IA que uses, sin problema.** En GitHub, el botón de las dos hojitas (arriba a la derecha del archivo) copia todo el texto de una vez.

## Cómo hice esta guía
Cada vez que veía un video de IA o de Roblox en redes, lo ponía en otro celular para que Claude lo escuchara. Me decía qué servía, qué era anuncio y qué era promesa falsa, y yo iba guardando solo lo útil. Esto es lo que quedó.

## 1. Cómo trabajo con la IA en Roblox Studio
- Conecto Claude a Roblox Studio con el **MCP oficial** de Roblox. Antes copiaba y pegaba código; así es mucho más rápido.
- La IA no es mi diseñador, es mi constructor. Yo le doy **referencias** (imágenes), **reglas** (colores, tamaños) y una dirección. Lo bonito lo decido yo.
- Primero la **silueta con bloques**, los detalles después.
- Pido **3 versiones lado a lado como máximo**, y que cambien en una sola cosa.
- Hice mi propia **skill** (un manual con mis reglas) para que construya a mi gusto. Si se equivoca seguido en lo mismo, no la regaño: **corrijo el manual**.
- Antes de que toque una nave, **hago una copia**.

## 2. Cómo pedirle cosas a la IA
- Pide en 3 líneas: **la meta**, **cómo se ve "bien hecho"** y **cuándo debe parar y preguntarte**.
- Pide la verdad. Las IAs tienden a darte la razón.
- Si algo sale mediocre, pide que lo **rehaga desde cero** en vez de parcharlo.
- Si algo sale lento o raro, pregunta **"¿qué pasa por dentro cuando...?"**. Así aprendes qué pedir la próxima vez.
- Chats muy largos se revuelven: mejor uno nuevo, con lo importante guardado en notas.
- Más plugins y más agentes no es mejor. **Una skill bien hecha vale más que 300 plugins.**

## 3. Plugins de Studio que sí uso (gratis)
- **GapFill** y **ResizeAlign** (de Stravant): rellenar huecos y alinear piezas.
- **Model Reflect** (de Stravant): hacer el espejo de un lado de la nave.
- **Archimedes 3** (de Scriptos): arcos y curvas.
- **F3X / Building Tools** (de GigsD4X): mover, estirar y girar más cómodo.

Son solo herramientas para construir en Studio, no agregan scripts a tu juego.

**Cómo instalarlos:**
1. En Roblox Studio abre la **Caja de herramientas** (Toolbox).
2. Cambia a la pestaña de **Plugins** y busca el nombre.
3. Antes de instalar, **revisa el creador** (que sea el de arriba) y que tenga muchas descargas.
4. Dale **Instalar**. Aparece en la pestaña **Plugins** de arriba.

Hay copias falsas con scripts escondidos: si el creador no coincide, no lo instales.

## 4. Que el juego no se trabe
- La mayoría de los jugadores juegan en **celular**. Prueba pensando en ellos.
- Muchas piezas pequeñas dan lag: usa **piezas grandes y pocas**.
- Muchos efectos juntos (niebla, glow, partículas) dan lag en celular. Mejor un botón de gráficos bajo, medio y alto.
- Junta los mensajes del servidor: mejor pocos RemoteEvents con varias cosas que muchos con una sola.

## 5. Seguridad dentro de Roblox
- **El servidor nunca le cree al jugador.** Si un RemoteEvent dice "hice 1,000 de daño" o "compré esto", el servidor lo revisa.
- Todo lo que está en LocalScripts o ReplicatedStorage lo pueden ver y copiar los jugadores. Lo importante va en el servidor.
- Los modelos de la Toolbox pueden traer scripts escondidos: revísalos.
- Usa el **chat oficial de Roblox** (ya filtra mensajes) y no mandes a los jugadores a otros chats.

## 6. Cuida tus cuentas
- Activa la **verificación en 2 pasos**: correo primero (es la llave de todo), luego Roblox, Steam y Discord.
- Si un amigo te pide "vota por mí" con un link que pide tu contraseña, es estafa: su cuenta ya la robaron.
- Una contraseña distinta para cada cuenta.
- Para tapar algo en una captura usa un **rectángulo sólido**, no borroso: la IA a veces adivina lo que hay abajo.
- Nada de "modos sin filtros" ni jailbreaks: te pueden bloquear la cuenta.

## 7. Cómo detectar a un gurú
- "Comenta X y te mando la guía" = quiere seguidores o venderte algo.
- "Lo borro en 12 horas" o "cerramos el 31" = te quiere meter prisa.
- "Me banean cada vez que hablo de esto" = gancho para que veas el video completo.
- "Inscríbete gratis" casi siempre es una prueba que luego se cobra.
- Pide resultados reales. Si alguien tuviera de verdad una forma fácil de hacer mucho dinero, la usaría él, no te la vendería.
- Muchos ganan más vendiendo el curso que con lo que enseñan.

## 8. Lo que aprendí sobre los jugadores
- Tu juego se tiene que poder decir en 2 palabras. El mío: "naves en equipo".
- En los primeros 10 segundos el jugador ya debe estar haciendo lo divertido, no leyendo un tutorial.
- Compras dentro del juego: solo de estilo, nunca "paga para ganar".
- Un juego sin actualizaciones se muere.
- Un primer juego chico enseña más rápido que uno enorme.

## 9. La regla más importante
**Prueba barata primero.** Antes de meterle meses o dinero a algo, haz una prueba chica. Si no funciona, cambia rápido.

## Próximas guías
Poco a poco iré subiendo otras, cuando estén listas:
- Cómo vender comida a tus vecinos (soy de gastronomía y vendo comida casera).
- Hidroponía (la estoy investigando).
- Cómo pedirle a una IA que te haga una página web.

Gracias por leer. Si algo está mal o te sirvió, me da gusto saberlo.

Autor: [lcblvm-cmd](https://github.com/lcblvm-cmd)

**Licencia:** CC0 (dominio público). Puedes copiarla, cambiarla y compartirla sin pedir permiso.