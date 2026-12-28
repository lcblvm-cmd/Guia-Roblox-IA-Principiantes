# Haciendo un juego de Roblox con IA sin saber programar

Guía para principiantes, escrita por un principiante. No sé programar y estoy haciendo mi primer juego de Roblox (naves espaciales por equipos) con Claude como guía. Aquí junto lo que me ha servido y lo que aprendí a no creerle a internet. También hay una parte para hacer **videos cortos con IA**.

No vendo nada, no hay curso ni link en la bio. Es solo conocimiento, para quien le sirva.

> **Puedes copiar y pegar esta guía a la IA que uses, sin problema.** En GitHub, el botón de las dos hojitas (arriba a la derecha del archivo) copia todo el texto de una vez.

## Cómo hice esta guía
Cada vez que veía un video de IA o de Roblox en redes, lo ponía en otro celular para que Claude lo escuchara. Me decía qué servía, qué era anuncio y qué era promesa falsa, y yo iba guardando solo lo útil. Esto es lo que quedó.

Lo que cambia seguido (reglas de Roblox, límites gratis) se revisó, casi todo en páginas oficiales, en **diciembre de 2026**, y los links están al final. Lo demás son consejos, no datos.

## Qué hay aquí
- **Hacer el juego:** secciones 1 a 6
- **Publicarlo:** sección 7
- **Hacer videos con IA:** sección 8
- **Cuidarte:** secciones 9 y 10
- **Jugadores y regla final:** secciones 11 y 12

## 1. Cómo trabajo con la IA en Roblox Studio
- Conecto Claude a Roblox Studio con el **MCP oficial** de Roblox. Antes copiaba y pegaba código; así es mucho más rápido.
  - Ya viene **dentro de Studio**, no hay que bajar nada aparte. Se prende en el Asistente: menú **…** > **Manage MCP Servers** > **Enable Studio as MCP server**.
  - Ojo: la IA conectada puede leer y cambiar **cualquier juego que puedas abrir en Studio**, no solo el que tienes abierto. Conecta solo la que sea de confianza.
- La IA no es mi diseñador, es mi constructor. Yo le doy **referencias** (imágenes), **reglas** (colores, tamaños) y una dirección. Lo bonito lo decido yo.
- Primero la **silueta con bloques**, los detalles después.
- Pido **3 versiones lado a lado como máximo**, y que cambien en una sola cosa.
- Hice mi propia **skill** (un manual con mis reglas) para que construya a mi gusto. Si se equivoca seguido en lo mismo, no la regaño: **corrijo el manual**.
- Antes de que toque una nave, **hago una copia**.
- Un cambio a la vez, y lo pruebo jugando antes de pedir otro. Que la IA diga "listo" no quiere decir que funcione.
- **Roblox Build** es otra cosa: hace un juego desde una frase, en el celular. En diciembre de 2026 estaba en Estados Unidos y unos pocos países más, y México no aparecía en la lista. Roblox dice que en 2027 llega a todos.

## 2. Cómo pedirle cosas a la IA
- Pide en 3 líneas: **la meta**, **cómo se ve "bien hecho"** y **cuándo debe parar y preguntarte**.
- Pide la verdad. Las IAs tienden a darte la razón.
- Si algo sale mediocre, pide que lo **rehaga desde cero** en vez de parcharlo.
- Si algo sale lento o raro, pregunta **"¿qué pasa por dentro cuando...?"**. Así aprendes qué pedir la próxima vez.
- Chats muy largos se revuelven: mejor uno nuevo, con lo importante guardado en notas.
- Antes de que haga algo grande, pide que te haga preguntas y te enseñe su plan.
- Al corregir, di **qué esperabas** y **qué salió**.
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

## 6. Que no se pierda el avance del jugador
- Roblox no guarda solo las monedas ni el nivel: hay que programarlo. Pregúntale a tu IA si tu juego **ya guarda**, y compruébalo saliendo y volviendo a entrar.
- **ProfileStore** es un módulo gratis hecho para eso. Evita que dos servidores usen los datos del mismo jugador a la vez.
- Si los datos no cargan, el juego no debe tratar a esa persona como nueva: podría borrar lo que ya tenía.
- Haz las pruebas con datos de prueba, no con los de jugadores reales.

## 7. Antes de publicar
1. **Invita a probar.** Studio deja invitar hasta 10 amigos de edad parecida a la tuya antes de publicar (**File > Invite early testers**).
2. **Pruébalo en un celular de verdad.** Que los botones no se tapen entre ellos.
3. **Contesta el cuestionario de contenido** y haz la revisión de edad. Para abrirlo a **todas las edades** piden más: verificación en 2 pasos y tener Roblox Plus o Premium 2 meses seguidos, o pagar 1,000 Robux reembolsables por juego.
4. **Pon de 2 a 5 miniaturas.** Así Roblox puede enseñarle a cada quien la que más le sirve. Deben entenderse en chico y no engañar.
5. **Si pones video en la página del juego:** solo juego real, sin voz ni música con letra. Son 3 subidas al mes, y las rechazadas también cuentan.

No pagues anuncios hasta que la gente entre, se quede y regrese.

## 8. Videos cortos con IA
Sirven para enseñar tu juego o para una cuenta de historias o datos curiosos. La IA hace **pedazos cortos**, no el video completo: tú los juntas.

**Pasos:**
1. **Guion primero.** Gancho, problema, 3 pasos o un giro, y cierre. Si el guion aburre, la animación no lo salva.
2. **Una imagen fija de tu personaje.** Hazla en ChatGPT o Gemini y úsala siempre, para que no cambie de cara en cada video.
3. **La voz.** Graba la tuya, o usa una de IA como ElevenLabs.
4. **Clips desde esa imagen.** Google Flow o Dreamina. Pide varias tomas cortas en vez de una larga.
5. **Junta todo** en un editor como CapCut: clips, voz, música y subtítulos.

**Al pedir cada clip, di 4 cosas:** qué se mueve, cómo es la luz, qué hace la cámara y qué se oye.

Ejemplo para copiar:

> Usa esta imagen como personaje, sin cambiarle la cara ni los colores. Está en una cocina, voltea a la cámara y se sorprende. Luz cálida de lado. La cámara se acerca despacio. Solo se oye una olla hirviendo. Sin texto en pantalla.

**Para que lo vean completo:**
- Empieza con algo que ya se está moviendo y una pregunta. Nada de "hola, hoy les quiero hablar de...".
- Lo que se ve tiene que coincidir con lo que se dice.
- No pongas texto donde lo tapan los botones de la app.
- Repite colores, música y frase de cierre para que te reconozcan.
- Copia la **forma** de un video que te gustó, nunca el video.
- Revisa los datos: la IA los inventa, y también se equivoca en los subtítulos.

**Lo gratis tiene límites** (diciembre de 2026, cambian seguido):
- **Google Flow:** 50 créditos al día sin pagar. En horas de mucha gente puede no dejarte hacer video.
- **Dreamina:** créditos diarios. Repetir una toma también puede gastar.
- **ElevenLabs:** el plan gratis **no permite ganar dinero** con esa voz, y para publicarla pide poner "elevenlabs.io" en el título.
- Antes de ganar dinero con un video, lee las reglas de cada herramienta que usaste.

**Para no meterte en problemas:**
- No uses personajes ajenos (Disney, anime, Minecraft). Inventa el tuyo.
- Roblox no deja usar su **logo** en general. Para promocionar tu juego puedes escribir "Now on Roblox" o usar su insignia oficial.
- No copies la cara ni la voz de una persona real sin su permiso.
- Si el video o la voz **parecen reales**, márcalo como hecho con IA. Instagram y YouTube lo piden.

## 9. Cuida tus cuentas
- Activa la **verificación en 2 pasos**: correo primero (es la llave de todo), luego Roblox, Steam y Discord.
- Si un amigo te pide "vota por mí" con un link que pide tu contraseña, es estafa: su cuenta ya la robaron.
- Una contraseña distinta para cada cuenta.
- Para tapar algo en una captura usa un **rectángulo sólido**, no borroso: la IA a veces adivina lo que hay abajo.
- Nada de "modos sin filtros" ni jailbreaks: te pueden bloquear la cuenta.

## 10. Cómo detectar a un gurú
- "Comenta X y te mando la guía" = quiere seguidores o venderte algo.
- "Lo borro en 12 horas" o "cerramos el 31" = te quiere meter prisa.
- "Me banean cada vez que hablo de esto" = gancho para que veas el video completo.
- "Inscríbete gratis" casi siempre es una prueba que luego se cobra.
- Pide resultados reales. Si alguien tuviera de verdad una forma fácil de hacer mucho dinero, la usaría él, no te la vendería.
- Muchos ganan más vendiendo el curso que con lo que enseñan.

## 11. Lo que aprendí sobre los jugadores
- Tu juego se tiene que poder decir en 2 palabras. El mío: "naves en equipo".
- En los primeros 10 segundos el jugador ya debe estar haciendo lo divertido, no leyendo un tutorial.
- Compras dentro del juego: solo de estilo, nunca "paga para ganar".
- Un juego sin actualizaciones se muere.
- Un primer juego chico enseña más rápido que uno enorme.

## 12. La regla más importante
**Prueba barata primero.** Antes de meterle meses o dinero a algo, haz una prueba chica. Si no funciona, cambia rápido.

## Dónde se comprobó
Revisado en diciembre de 2026:
- Roblox: [conectar una IA a Studio](https://create.roblox.com/docs/studio/mcp), [publicar](https://create.roblox.com/docs/production/publishing/publishing-experiences-and-places), [miniaturas y video](https://create.roblox.com/docs/production/publishing/thumbnails), [nombre y logo](https://en.help.roblox.com/hc/articles/115001708126)
- Roblox Build: [nota de TechCrunch](https://techcrunch.com/2026/12/08/roblox-brings-its-ai-game-creation-tool-build-to-the-us/) (no es página oficial)
- Guardado: [ProfileStore](https://madstudioroblox.github.io/ProfileStore/api)
- Videos: [créditos de Google Flow](https://support.google.com/flow/answer/16526234), [créditos de Dreamina](https://dreamina.capcut.com/es-es/ai-video/free-image-to-video-generator-credits-faq) (página de octubre), [reglas de ElevenLabs](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform)
- Marcar videos con IA: [Instagram](https://help.instagram.com/761121959519495), [YouTube](https://blog.youtube/news-and-events/improving-ai-labels-viewers-creators/)

## Próximas guías
Poco a poco iré subiendo otras, cuando estén listas:
- Cómo vender comida a tus vecinos (soy de gastronomía y vendo comida casera).
- Hidroponía (la estoy investigando).
- Cómo pedirle a una IA que te haga una página web.

Gracias por leer. Si algo está mal o te sirvió, me da gusto saberlo.

Autor: [lcblvm-cmd](https://github.com/lcblvm-cmd)

**Licencia:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Puedes copiarla, cambiarla y compartirla gratis, sin pedir permiso. Solo deja el nombre del autor, el link a esta guía y a la licencia, y di si le cambiaste algo.

Los programas, plugins y marcas que menciono son de sus dueños y tienen sus propias reglas.
