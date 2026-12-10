# Decisiones: página de NEXUS

Qué se decidió y por qué, para no repetir discusiones ni deshacer algo sin saber su razón.

## 1. Página estática pre-renderizada, sin base de datos
- **Qué:** React + Vite compila a HTML ya armado (`scripts/prerender.mjs`) y se publica en Firebase Hosting.
- **Por qué:** carga muy rápido, Google la lee sin ejecutar JavaScript y no hay datos que proteger en un servidor.

## 2. CSP estricta y todo autoalojado
- **Qué:** `firebase.json` solo permite código, estilos, fuentes e imágenes del propio sitio.
- **Por qué:** es una empresa de ciberseguridad; la página debe dar ejemplo (Mozilla Observatory A+). Por eso las fuentes vienen de `npm` (`@fontsource`) y no de Google Fonts.

## 3. Contacto solo por WhatsApp, sin formulario ni cookies
- **Por qué:** es como los clientes de Ibagué prefieren escribir, y así la página no recoge datos personales (ver `src/Privacidad.tsx`, Ley 1581 de 2012). Si algún día se agrega analítica o cookies, hay que poner banner de consentimiento y actualizar el aviso.

## 4. Textos concretos, sin cifras ni testimonios inventados (2026-10-09)
- **Qué:** se cambiaron frases genéricas ("seguras, rápidas y fáciles", "altos estándares de seguridad") por lo que la app hace de verdad.
- **Por qué:** una promesa vaga no convence y una cifra inventada daña la reputación. Regla: solo se publican números o testimonios reales y con permiso.

## 5. "Espacio propio en la nube", no "servidor propio" (2026-10-09)
- **Por qué:** cada cliente tiene su propio proyecto de Firebase, no un servidor dedicado. Para una marca de seguridad, la precisión importa.

## 6. Colores revisados con el calculador de contraste (2026-10-09)
- **Qué:** `--color-linea` (#1d3a5f, 1.67:1) queda solo para líneas decorativas; los bordes de botones usan `--color-contorno` (#4a6e9a, 3.66:1). Los enlaces dentro de párrafos van siempre subrayados.
- **Por qué:** WCAG 2.2 AA pide 3:1 en bordes de controles y que un enlace no se distinga solo por el color (personas daltónicas).

## 7. Mapa mundial interactivo hecho con código propio (2026-10-09)
- **Qué:** puntos de tierra calculados al compilar (`scripts/mapa-puntos.mjs`, con world-atlas y d3-geo solo como herramientas de desarrollo) y dibujados en `<canvas>` (`src/MapaRed.tsx`). Ibagué es el nodo central y salen conexiones; al tocar el mapa se manda una conexión a ese punto.
- **Por qué:** un mapa de otro sitio (Google Maps, Mapbox) rompería la CSP y bajaría la seguridad y la velocidad. Así el navegador solo descarga unos 7 KB, y solo cuando el mapa está por aparecer. Se detiene cuando sale de la pantalla y queda quieto con "reducir movimiento".
- **Texto honesto:** el mapa no dice que NEXUS tenga clientes en otros países. Dice lo cierto: la app vive en la nube de Google y se abre desde cualquier lugar.

## 8. Carrusel de la app de Johana con pausa (2026-10-09)
- **Por qué:** WCAG 2.2.2 pide poder pausar lo que se mueve solo. Se pausa con el botón, al tocar un punto, con el mouse encima o con el teclado dentro.
- **Privacidad:** en la captura de la galería se ocultó la fila donde se veía la cara de una clienta. Las capturas nunca muestran caras, nombres ni celulares de clientas.

## 9. "Ver la app en vivo" lleva a los servicios, no a agendar (2026-10-09)
- **Por qué:** decisión de Danny. Si llevara a agendar, curiosos podrían crear citas falsas en el negocio real de Johana.

## 10. Escudo 3D con CSS, sin librerías 3D (2026-10-10)
- **Qué:** `src/Escudo3D.tsx` + estilos `.escena-3d`/`.pieza-3d`/`.orbita` en `index.css`. CSS 3D (`perspective`, `preserve-3d`) y un bucle corto que pasa la inclinación como variables CSS.
- **Por qué:** three.js o Spline pesan cientos de KB y bajarían Lighthouse de 90. Así cuesta unos 2 KB.
- **Variables por JavaScript:** la CSP (`style-src 'self'`) prohíbe `style=""` en el HTML, pero permite `style.setProperty` desde JS.
- **Solo aquí:** decisión de Danny. En NEXUS Agenda las páginas de los negocios deben cargar rápido en celulares sencillos.
- **Accesibilidad:** con "reducir movimiento" queda quieto; deja de animar cuando no está en pantalla.

## 11. Mapa: mundo completo en el celular (2026-10-10)
- **Antes:** en pantallas angostas se acercaba a América (ajuste "cubrir").
- **Ahora:** por debajo de 640 px usa ajuste "contener" y la caja es más ancha (`aspect-ratio: 2.2`). Pedido de Danny: la sección dice "abierta al mundo".

## 12. NEXUS Agenda como producto disponible, no como portada (2026-10-14)
- **Qué:** la sección de Agenda pasa de "Próximamente" a "Disponible", con un botón dorado que lleva a crear la agenda.
- **Por qué:** decisión de Danny. Lo principal de la portada siguen siendo las **apps a la medida**; Agenda queda como sección destacada después del caso de Johana.
- **Agenda es un producto propio de NEXUS**, no una versión de la app de Johana (aclaración de Danny, 2026-10-14). El texto no debe decir que se hizo "para Johana".
- **Cloud Security** se nombra como "Próximo servicio" dentro de Seguridad, para no mezclar lo que se vende hoy con lo que viene.

## 13. Botones 3D solo con CSS (2026-10-14)
- **Qué:** clase `.boton-3d` en `index.css` (con `.boton-verde` y `.boton-oro`): degradado de luz, borde interno y sombra de color. Solo en los botones principales (WhatsApp y Agenda), para que resalten sobre los enlaces normales.
- **Por qué:** pedido de Danny ("toque 3D"). Se hace con sombras y `translate`, sin imágenes ni librerías, así que no le quita velocidad a la página. Con "reducir movimiento" no se anima.
- **Dibujos de "Cómo trabajamos":** íconos SVG dentro del código (0 KB extra) en vez de fotos, por la misma razón.


## 14. Ancho máximo de 92rem y ajustes para pantallas grandes (2026-10-14)
- **Qué:** encabezado, contenido y pie con `max-w-[92rem]` (antes `max-w-6xl` = 72rem) y margen `xl:px-12`. Desde `2xl` (1536 px) crecen el título, el escudo (38rem, con su órbita en `index.css`) y las capturas, y se abren columnas.
- **Por qué:** en un monitor de 1920 px la página ocupaba solo el 60 % del ancho y se veía angosta. No se hizo con zoom ni agrandando todas las letras: se amplió el contenedor y se repartió el contenido. Los párrafos conservan su ancho máximo (`max-w-[..rem]`) porque las líneas muy largas se leen mal.
- **Ojo:** si se agrega una sección nueva, usar el mismo `max-w-[92rem]` para que quede alineada.

## 15. La marca pasa de NEXUS a NODRA (2026-10-14)
- **Qué:** todo texto visible dice NODRA; NEXUS Agenda se llama NODRA Agenda. El escudo con la N de nodos, los colores y el lema se quedan.
- **Por qué:** en la SIC, la Fuerza Aérea Colombiana pidió "NEXUS" (SD2025/0096428) en las clases 9 y 42 con "software" y "desarrollo de software". En Colombia la marca es de quien la registra primero. "NODRA" no tiene resultados en la SIC (clases 9 y 42) ni empresas de software con ese nombre en internet. NEXUSX se descartó por parecerse demasiado; NODIA porque ya la usan empresas de software (una con oficina en Cali).
- **Lo que NO cambia todavía:** las direcciones `nexus-tech-co.web.app` y `nexus-agenda-co.web.app`, el id del proyecto de Firebase (`nexus-tech-co`) y el nombre de la carpeta. Las direcciones se mudan una sola vez cuando se compre `nodra.co`; el id de Firebase no se puede cambiar.
- **Registro de la marca:** Danny decidió registrarla en la SIC cuando la empresa dé ganancias (clases 9 y 42: unos 2.021.000 COP, o 1.455.000 con tarifa MiPyme, en 2026).

## 16. La garantía dice qué cubre (2026-10-17)
- **Qué:** la página ya no dice solo "6 meses de garantía": aclara que cubre las fallas en las funciones acordadas en la propuesta, y que lo nuevo se cotiza aparte.
- **Por qué:** una garantía sin límites invita a pedir funciones nuevas gratis y genera discusiones. La Ley 1480 obliga a cumplir lo prometido, así que la garantía se amarra a la lista de funciones de cada cotización. El detalle completo (qué cubre, qué no, tiempos y diferencia con la mensualidad) está en `Empresa NEXUS/Cotizaciones/GARANTIA-ESTANDAR.md`.

## 17. Menos texto, más cosas para ver y tocar (2026-10-21)
- **Qué:** pedido de Danny ("tiene demasiado texto y a la gente no le gusta"). La página pasó de ~760 a ~510 palabras visibles en celular y de 10,6 a 9,3 pantallas de alto.
  1. **Qué hacemos:** cada servicio tiene un ejemplo que se puede tocar (`src/Demos.tsx`): tienda con carrito, horarios para apartar y un asistente que responde. Hechos con HTML y CSS, sin imágenes ni librerías (0 KB extra). Dicen "Ejemplo" arriba porque los productos, horarios y respuesta son inventados (regla de textos honestos).
  2. **Johana:** un solo celular grande que se desliza con el dedo (`src/CelularJohana.tsx`, scroll-snap del navegador) con botones Inicio / Agendar / Galería / Panel. Reemplaza el carrusel automático de dos celulares pequeños (decisión 8): ya no se mueve solo, así que no necesita botón de pausa.
  3. **Cómo trabajamos:** 4 nodos unidos por una línea que se encienden al bajar (`src/Pasos.tsx`). El texto siempre se ve; solo cambia la luz del nodo.
  4. **Preguntas frecuentes:** se abren al tocarlas (`<details>`). Google las sigue leyendo porque están en el HTML y en la ficha FAQPage.
  5. Escudo del inicio más pequeño en celular (13,5rem) para que el título se vea en la primera pantalla.
- **Velocidad:** Lighthouse en el PC de Danny dio lo mismo antes y después (83 en vivo antes, 81 en local sin compresión); el cambio no agrega descargas.

## 18. Dominio propio: nodrasoft.com (2026-10-21)
- **Qué:** la dirección de la empresa es `nodrasoft.com` (página) y será `agenda.nodrasoft.com` (NODRA Agenda). La marca sigue siendo solo "NODRA".
- **Por qué este nombre:** `nodra.co` estaba registrado desde 2024 y también `nodra.com`, `.app`, `.net`, `.dev`, `.tech`, `.org` y `getnodra.com`. Un `.com` es lo que más confianza da fuera de Colombia, y "soft" dice que hacemos software. Se descartó `.lat` (1,80 USD el primer año pero 40,98 al renovar).
- **Por qué Namecheap:** precio de renovación claro (14,98 USD/año), privacidad WHOIS gratis y sin obligar a comprar hosting. El alojamiento y el HTTPS los sigue dando Firebase gratis.
- **Por qué antes de Play Store:** la app Android (TWA) queda amarrada al dominio; si se publicaba con `.web.app` habría que rehacerla al cambiar.
- **A nombre de Danny como persona:** NODRA aún no está registrada como empresa; se cambia el titular cuando lo esté.

## 19. La dirección oficial para Google es nodrasoft.com (2026-10-22)
- **Qué:** la etiqueta canónica, el sitemap y la ficha para Google apuntan a `nodrasoft.com`. `nexus-tech-co.web.app` no se apaga ni se redirige.
- **Por qué:** la etiqueta canónica le dice a Google cuál de las dos direcciones mostrar; así Google pasa sola la página a la nueva sin perder lo ganado y sin romper enlaces viejos ya compartidos.

## 20. H1 con ciudad y redes en la ficha para Google (2026-10-24)
- **Qué:** el H1 cambió de "Apps para tu negocio, hechas a la medida." a "Apps a la medida para negocios en Ibagué.";
  la ficha Schema tiene `sameAs` (Facebook y TikTok @nexus.tech.co) y `areaServed` Ibagué + Tolima.
- **Por qué:** Google mira el H1 para saber qué es la página; debe decir qué, a quién y dónde (videos de @gu.ferrey y
  @oscarcontreras.seo). La búsqueda "apps en Ibagué" tiene poca competencia; "apps" a secas la ganan agencias grandes.
  `sameAs` confirma que la página y las redes son la misma empresa.
- **Decisión de enfoque:** el SEO de software a la medida se concentra en Ibagué y el Tolima por ahora.
- **Pendiente:** agregar Instagram a `sameAs` cuando NODRA tenga cuenta propia.

## 21. Ficha para Google en un @graph y arreglos de la auditoría SEO (2026-10-24)
- **Qué:** `datosEstructurados()` devuelve un `@graph` con WebSite, WebPage, ProfessionalService, Person (fundador) y
  FAQPage unidos por `@id`. Se quitó la precarga manual del escudo y se ajustaron metas de `/privacidad`.
- **Por qué:** lo pidió la auditoría `claude-seo-ai` (24-oct). El nodo WebSite le dice a Google el nombre del sitio
  (útil tras el cambio NEXUS → NODRA). La precarga manual bajaba siempre la imagen de 560 px aunque la pantalla
  pidiera la de 960 px (dos descargas compitiendo).
- **Qué no se puso a propósito:** precios en las ofertas, coordenadas y dirección exacta (NODRA no tiene local
  público); `sameAs` del fundador hasta tener un perfil profesional confirmado.

## 22. Sección "Quién está detrás de NODRA" en la portada (2026-10-24)
- **Qué:** una sección corta con el nombre, la formación real y la forma de trabajar de Danny, en vez de una página
  `/nosotros` aparte.
- **Por qué:** la auditoría SEO encontró que el nombre del fundador solo estaba escondido en la ficha para Google.
  Google y las IA confían más cuando se ve quién responde. En la portada se ve de inmediato y no hay que crear ruta nueva.
- **Reglas:** solo datos verdaderos; "estudio Ingeniería", nunca "ingeniero", hasta tener el título; la Policía no se
  menciona en público (decisión de Danny).

## 23. Página "App de citas en Ibagué" (2026-10-24)
- **Qué:** una página por servicio, empezando por la app de citas, en `/app-de-citas-ibague`.
- **Por qué:** con una sola página, la portada compite por todas las búsquedas a la vez (auditoría SEO, punto M10).
  "App de citas Ibagué" es una búsqueda larga y local, con poca competencia (videos de SEO de @gu.ferrey y
  @oscarcontreras.seo). Lleva a NODRA Agenda, el producto que ya está listo para vender.
- **Reglas:** precios iguales a `nexus-agenda/src/lib/planes.ts` (si cambian allá, cambiar `planesCitas`); solo se
  promete lo que Agenda hace hoy; poco texto a la vista (tabla, listas y preguntas plegadas, pedido de Danny).
- **Siguiente:** más páginas por sector (salones, consultorios, veterinarias) cada una con contenido propio, no copias.

## 24. Correo de contacto por reenvío, no buzón pagado (2026-10-24)
- **Qué:** `contacto@nodrasoft.com` es un reenvío gratis de Namecheap hacia avisos.nexusagenda@gmail.com.
- **Por qué:** la auditoría SEO marcó "solo WhatsApp de contacto"; un correo con el dominio da confianza y la ley de
  datos (Ley 1581) pide un canal claro para reclamos. El reenvío cuesta $0 y no hay otro buzón que revisar.
- **Límite:** solo recibe. Si algún día hace falta responder *como* contacto@, configurar en Gmail "Enviar como" con
  un SMTP o comprar el correo privado de Namecheap.

## 25. Términos en la página, iguales a los de las cotizaciones (2026-10-24)
- **Qué:** `/terminos` resume los términos que van en cada propuesta; la propuesta escrita manda si hay diferencias.
- **Por qué:** un cliente debe poder leer las reglas antes de escribir, y un solo juego de reglas evita contradicciones.
  La página no vende nada directamente, por eso no lleva casillas ni guarda aceptaciones: eso pasa en la propuesta.
- **Consecuencias:** si cambia la plantilla de cotizaciones (garantía, pago, propiedad, límite de responsabilidad),
  cambiar también `src/Terminos.tsx` y su fecha de vigencia.

## 26. Portada de empresa de software, no de un solo producto (2026-10-28)
- **Qué:** orden Qué hacemos → Nuestros productos → Un proyecto real → Quién está detrás; NODRA Agenda va dentro de
  "Nuestros productos" y el inicio muestra trabajo real junto al escudo.
- **Por qué:** la crítica de diseño propuso abrir con NODRA Agenda, pero Danny aclaró que NODRA es una empresa de
  software y Agenda es solo uno de sus productos. El mapa del mundo se queda porque a Danny le gusta.
- **Consecuencias:** cada producto nuevo de NODRA se agrega en "Nuestros productos" y cada cliente terminado (con su
  permiso) en "Un proyecto real" (cambiar el título a plural cuando haya dos). La foto de Danny es real y no debe
  mostrar el carnet ni el cordón de la Policía.

## 27. Contar visitas con Cloudflare Web Analytics, no con Google Analytics (2026-11-02)
- **Qué:** un script pequeño de Cloudflare (`beacon.min.js`) al final de las 5 páginas HTML. La cuenta es la de
  `avisos.nexusagenda@gmail.com` en dash.cloudflare.com → Observability → Analytics → Web analytics → nodrasoft.com.
  El DNS sigue en Namecheap: no hizo falta pasar el dominio a Cloudflare.
- **Por qué:** Danny quería saber cuántas personas entran. Search Console solo cuenta a quien llega desde Google y
  deja por fuera WhatsApp, Facebook, TikTok y el QR. Google Analytics usa cookies y obligaría a poner un aviso de
  consentimiento (regla 8.5). Cloudflare cuenta sin cookies ni huella del visitante, es gratis y pesa muy poco.
- **Consecuencias:** la CSP permite `static.cloudflareinsights.com` (script) y `cloudflareinsights.com` (envío del
  conteo). La política de privacidad lo nombra. Cuenta visitas, no personas: una misma persona en dos días son dos
  visitas. Los bloqueadores de anuncios a veces lo frenan, así que la cifra real puede ser un poco mayor.
  Para saber qué publicación trae gente, usar enlaces con etiqueta: `nodrasoft.com/?ref=tiktok`.

## 28. Precios publicados como rangos de referencia (2026-11-02)
- **Qué:** sección "Cuánto cuesta" con 3 rangos (página web, tienda/agenda a la medida, app a la medida) y lo que
  cambia el precio; el precio exacto va en la propuesta escrita.
- **Por qué:** "depende" espantaba a quien compara; la competencia de Ibagué publica "desde $389.000". Danny pidió
  rangos "desde-hasta" según lo que diga la skill de marketing. Se calcularon con el proyecto real de CORISOC
  ($2.600.000 con pagos en línea y panel) y los planes publicados de la competencia (ver `PRECIOS` en `negocio.ts`).
- **Consecuencias:** un precio anunciado obliga (Ley 1480): si cambian, cambiarlos el mismo día en `negocio.ts`
  (página, ficha y pregunta frecuente) y en `public/llms.txt`. Una cotización nunca puede quedar por debajo del
  rango anunciado sin explicar por qué (por ejemplo, un descuento con fecha).

## 29. La IA se anuncia como "En preparación" (2026-11-02)
- **Qué:** la tarjeta de IA dice "En preparación" y ofrece "Avísame cuando esté listo"; la IA salió del título, del
  H1, de la ficha para Google y de los servicios de `llms.txt`.
- **Por qué:** NODRA todavía no ha entregado un asistente con IA (Danny) y lo que se anuncia como servicio obliga.
- **Consecuencias:** cuando haya un primer asistente entregado, volver a ponerla como servicio, con su precio.

## 30. Un mensaje de WhatsApp distinto por botón (2026-11-02)
- **Qué:** `MENSAJES` en `Marco.tsx`; la tabla para anotar de dónde vino cada cliente está en `docs/MEDIR.md`.
- **Por qué:** medir qué parte de la página trae clientes sin cookies ni rastreadores (la página promete no usarlos).
- **Consecuencias:** si se cambia un texto, cambiar también la tabla de `docs/MEDIR.md`.

## 31. Una página por servicio, empezando por "páginas web en Ibagué" (2026-11-02)
- **Qué:** `/paginas-web-ibague` (componente `PaginasWeb.tsx`, datos y ficha en `negocio.ts`). Sigue el modelo de
  `/app-de-citas-ibague`: palabra clave en dirección, título, H1, primer párrafo y un H2; respuesta directa arriba;
  preguntas frecuentes plegadas; WhatsApp propio.
- **Por qué:** cada búsqueda importante necesita su propia página para competir en Google y en las respuestas de IA.
- **Consecuencias:** para agregar otra (por ejemplo `/tienda-virtual-ibague`): HTML con su título y canónica, entrada
  en `vite.config.ts`, `main.tsx`, `entry-server.tsx`, `scripts/prerender.mjs` (página y ficha), `sitemap.xml`,
  `llms.txt`, un enlace interno desde la portada y una fila en `docs/MEDIR.md`. Las respuestas de "Qué preguntar
  antes de contratar" son promesas: si cambian los términos o la garantía, cambiarlas aquí.

## 32. Títulos H2 de la portada con las palabras que busca la gente (2026-11-04)
- **Qué:** los H2 dicen el tema de su sección: "Desarrollo de software para negocios", "Precios de páginas web y apps",
  "Apps listas para usar en tu negocio" (antes "Nuestros productos"), "Caso real: la app de un estudio de uñas en
  Ibagué" (antes "Un proyecto real"), "Hecha en Ibagué, Tolima. Abierta al mundo.", "Cómo hacemos tu página web o app",
  "Apps seguras desde el primer día" y "Preguntas frecuentes sobre páginas web y apps". "Quién está detrás de NODRA" y
  el llamado final no cambian. El párrafo bajo el título de precios ya trae las cifras (salen de `PRECIOS`).
- **Por qué:** auditoría SEO + GEO del 4-nov (comparada con adsnetsoluciones.com): 8 de 10 H2 servían para cualquier
  empresa de cualquier ciudad. Google usa los H2 para entender cada parte y las IA para sacar el pedazo que citan.
- **Reglas al escribir un H2 nuevo:** cortos (en celular el H2 mide 24 px); "Ibagué" en máximo 1-2 H2 de la portada
  (ya está en el título y el H1); no repetir los H2 de `/paginas-web-ibague` ni de `/app-de-citas-ibague`, para que
  la portada no compita con ellas; sin la palabra "agencia" (NODRA se presenta como alternativa a las agencias).
- **Consecuencias:** reemplaza los nombres de sección de la decisión 26: los productos nuevos van en "Apps listas para
  usar en tu negocio"; con un segundo cliente terminado, el H2 del caso pasa a plural ("Casos reales: …").

## 33. Menú de servicios en el pie de todas las páginas (2026-11-04)
- **Qué:** `<nav aria-label="Servicios">` en `Pie()` (`Marco.tsx`) con "Diseño de páginas web en Ibagué" →
  `/paginas-web-ibague` y "App de citas para negocios" → `/app-de-citas-ibague`.
- **Por qué:** auditoría SEO del 4-nov: las páginas de servicio recibían 1 enlace interno (solo desde la portada) y
  las legales 5. Google usa los enlaces internos para saber qué páginas importan más; ahora las que venden llegan a 6.
  Además las dos páginas de servicio quedan enlazadas entre sí.
- **Consecuencias:** cada página de servicio nueva (decisión 31) se agrega también a este menú, con un texto que diga
  de qué trata (nunca "ver más"). Si llegan a ser más de 4, pasar a una lista en columna.

## 34. Frase resumen bajo el H1; en celular solo esa frase (2026-11-04)
- **Qué:** el párrafo bajo el H1 empieza con "NODRA es una empresa de desarrollo de software en Ibagué, Tolima:
  páginas web desde $1.000.000, tiendas en línea, citas y apps a la medida, con 6 meses de garantía." El precio sale
  de `PRECIOS`. La frase de antes ("Tus clientes te encuentran en Google…") solo se ve desde 640 px (`hidden sm:inline`).
- **Por qué:** la auditoría SEO (M11.summary.missing_tldr) mostró que el 1.er párrafo no decía quién es NODRA, qué hace
  ni dónde; Google y las IA citan frases que se entienden solas. Medido a 360x740: con las dos frases el botón de
  WhatsApp bajaba de 724 a 864 px y salía de la 1.ª pantalla; con solo el resumen vuelve a 724 px.
- **Consecuencias:** si cambia el precio mínimo, la frase se actualiza sola. Si se alarga el resumen, volver a medir
  el botón a 360x740 antes de publicar. La 2.ª frase sigue en el HTML del celular (oculta), así que Google la lee igual.

## 35. Página /tienda-virtual-ibague con contenido propio (2026-11-04)
- **Qué:** `TiendaVirtual.tsx` + `tienda-virtual-ibague.html`, datos y ficha (Service + FAQ + migas) en `negocio.ts`,
  precio de `PRECIOS[1]`, enlace en el pie, en la tarjeta "Tiendas en línea" de la portada, sitemap y llms.txt.
  Mensaje de WhatsApp propio (`MENSAJES.tienda` → `web-tienda` en MEDIR.md).
- **Por qué:** investigación SEO + GEO del 4-nov (§10.2): faltaban páginas por servicio y la regla es "una página nueva
  solo con contenido propio". Lo propio: pedidos por WhatsApp vs. pagos en línea, "¿me basta con WhatsApp?" (respuesta
  honesta: a veces sí) y lo que pide la ley para vender en línea en Colombia. Se usa "tienda virtual" porque así lo
  escribe la gente en Colombia; en la portada sigue "Tiendas en línea".
- **Honestidad:** NODRA aún no ha publicado una tienda virtual, así que la página NO tiene sección "Un trabajo real"; el
  ejemplo tocable dice "Ejemplo". La guía legal dice que es general y que se consulte al contador o abogado. Cuando
  haya una tienda real entregada, agregar el caso (con permiso del cliente) y quitar esta nota.
- **Consecuencias:** si cambia el precio de la tienda o la agenda a la medida, cambia solo (`PRECIOS[1]`). El menú del
  pie ya tiene 3 servicios; con más de 4, pasar a columna (decisión 33).
- **Público y regla de oro (Danny, 4-nov):** se escribe para dueños de 30 a 70 años, con palabras de todos los días y
  POCO TEXTO: cada idea en una frase corta o en un ejemplo que se ve; lo largo, plegado. Aplica a toda página nueva.

## 36. Letras precargadas en todas las páginas y fotos de ejemplo hechas con IA (2026-11-04)
- **Qué:** `scripts/prerender.mjs` agrega a cada página un `<link rel="preload" as="font">` para las 2 letras
  (Unbounded e Instrument Sans, latín). Si no encuentra exactamente 2, la compilación se detiene con un error claro.
- **Por qué:** el navegador descubría las letras tarde; al llegar, el título cambiaba de tamaño y empujaba lo de abajo.
  En /tienda-virtual-ibague eso era un salto de 0,13 (Lighthouse 83). Con la precarga: salto 0. No suma peso.
- **Fotos con IA:** sirven para que se entienda sin leer (regla de oro de Danny), pero son personas inventadas: van con
  "Imagen de ejemplo", sin logos de marcas ni texto dentro, y nunca como clientes o testimonios. Cada foto en .webp de
  menos de 90 KB, con ancho y alto; solo la primera carga de una vez (`fetchPriority=high`), las demás al bajar.
- **Consecuencias:** si se cambia de letra, actualizar la expresión de `letras` en el prerender. Para fotos nuevas:
  ffmpeg a .webp calidad ~70, versiones 480/720/960 para la de arriba, y medir Lighthouse antes de publicar.

## 37. Guía "¿Cuánto cuesta una página web en Ibagué?" con precios del mercado (2026-11-12)
- **Qué:** página `/cuanto-cuesta-una-pagina-web-ibague` (`GuiaPrecios.tsx`, datos y ficha Article + FAQ + migas en
  `negocio.ts`): escalera de precios del mercado (gratis, básica, intermedia, avanzada), lo que se paga aparte, por qué
  cambia el precio, cuál sirve a cada negocio, y al final cuánto cobra NODRA. Enlazada desde el pie de todas las
  páginas ("Guía:") y desde la sección de precio de `/paginas-web-ibague`. Sitemap con `lastmod`, llms.txt y mensaje de
  WhatsApp propio (`MENSAJES.guia` → `web-guia`).
- **Por qué:** revisión en Google del 12-nov: con "páginas web Ibagué" NODRA no sale; arriba van Maps, agencias que
  publican precios y un artículo de ranking, y el resumen con IA solo cita esos. Una guía que responde la pregunta para
  todo el mercado (no solo para NODRA) es lo que Google y las IA citan (investigación SEO + GEO del 4-nov, §10.2).
- **De dónde salen los precios (honestidad, regla 8.6):** lo que publican en sus propias páginas 5 agencias y
  diseñadores que ofrecen páginas web en Ibagué: Piemse ($389.000 / $489.000 / $789.000), Vista Diseño ($460.000 /
  $960.000 / $1.600.000), Lorena Ayala ($390.000 / $790.000 / $1.490.000), Landing Pro Ads ($450.000-$900.000) y
  Tevez Marketing (landing desde $650.000, sitio desde $1.500.000), revisados entre el 27-oct y el 12-nov-2026; la
  opción gratis es el plan de la Alcaldía de Ibagué con Kolau (kolau.es/ibague). Detalle en
  `Empresa NEXUS/4 Estudios/2026-11-02-estudio-web-NODRA.md`.
- **Sin nombrar agencias en la página:** se comparan precios sin señalar ni rebajar a nadie (Ley 1480), igual que en
  "Qué preguntar antes de contratar". Kolau sí se nombra porque es un programa gratis de la Alcaldía, útil para el lector.
- **No compite con `/paginas-web-ibague`:** esa vende el servicio de NODRA; la guía compara el mercado y la enlaza.
- **Consecuencias:** volver a revisar los precios del mercado cada 3-6 meses; al hacerlo, cambiar `preciosMercado`,
  `GUIA_ACTUALIZADA` y `GUIA_ACTUALIZADA_VISIBLE` (fecha visible + `dateModified`), el `lastmod` del sitemap y la línea
  de llms.txt, el mismo día. Las barras usan clases fijas (`w-[41%]`…) porque la CSP no deja estilos en línea.

## 38. Botón fijo de WhatsApp en celular, fechas en cada página y enlaces entre páginas (2026-11-12)
- **Botón fijo (`BotonFijoWhatsApp` en `Marco.tsx`, sale dentro de `Pie`):** solo en celular (`md:hidden`), redondo de
  56 px, abajo a la derecha. Aparece al bajar 600 px: a 360x740 se montaba sobre el botón grande de la primera pantalla.
  Mientras está escondido usa `invisible` (el teclado y los lectores de pantalla lo saltan). La escucha del scroll es
  pasiva y solo repinta al cruzar la raya. Mensaje propio `MENSAJES.fijo` → canal `web-fijo`. El pie deja `pb-24` en
  celular para que el botón no tape el final.
- **Fechas (`ACTUALIZADA` en `negocio.ts` + `Actualizada` en `Marco.tsx`):** una fecha por página, que sale en 3
  lugares: visible al final ("Página actualizada el…"), `dateModified` de la ficha y `<lastmod>` de
  `public/sitemap.xml`. **Regla:** cambiarla SOLO cuando cambie el contenido de esa página y en los 3 lugares el mismo
  día; poner fechas nuevas sin cambios es engañar a Google (y a las personas). Privacidad y Términos usan su fecha de
  vigencia; la guía tiene la suya (`GUIA_ACTUALIZADA`).
- **Enlaces entre páginas:** cada página de servicio enlaza al menos a una hermana desde el texto (no solo desde el
  pie), con un texto que dice de qué trata la otra página.
- **Pie:** letra de 16 px en celular y enlaces de más de 24 px de alto (público de 30 a 70 años, WCAG 2.2). En celular
  cada enlace va en su renglón y los puntos separadores se esconden.
- **Lo que se dejó igual a propósito:** celulares de la vitrina solo en computador (decisión 34: en celular el botón de
  WhatsApp debe quedar en la primera pantalla); el mapa se queda (Danny, 28-oct).
- **Consecuencias:** al agregar una página nueva, darle su fecha en `ACTUALIZADA`, su `<lastmod>` y un enlace desde el
  texto de una página hermana.

## 39. "NodraSoft" y "nodrasoft.com" como otros nombres de NODRA (2026-11-12)
- **Qué:** `alternateName: OTROS_NOMBRES` en los nodos `WebSite` y `ProfessionalService` de la ficha de la portada, y
  la misma aclaración en la primera línea de `public/llms.txt`.
- **Por qué:** la búsqueda "nodrasoft" sola no mostraba la página (sí con "Ibagué"). El nombre visible es NODRA y
  "nodrasoft" solo estaba en la dirección; con otras empresas llamadas Nodra, Google no unía las dos cosas.
  `alternateName` en `WebSite` es lo que Google usa para el nombre del sitio en los resultados.
- **Regla:** solo nombres que NODRA usa de verdad. No se cambió la fecha de "Página actualizada" porque el contenido
  visible no cambió (decisión 38).

## 40. Menú de navegación en el encabezado (2026-11-12)
- **Qué:** `Encabezado` en `Marco.tsx` con `MENU_SERVICIOS` y `MENU_SECCIONES`. Computador (desde 1024 px): enlaces a
  la vista y "Servicios" como desplegable. Celular/tableta: botón "Menú" con la lista completa. Componente
  `Desplegable` = `<details>` del navegador + un poco de JavaScript solo para cerrarlo (al elegir un enlace, al tocar
  fuera, con Escape).
- **Por qué así:** `<details>` abre sin JavaScript y con teclado, y no choca con la CSP. Sin el cierre automático, al
  tocar "Precios" en la portada el menú quedaba abierto arriba.
- **Enlaces con `/#seccion`:** funcionan desde cualquier página; en la portada solo bajan, sin recargar.
- **"Trabajo real" y no "Trabajos":** hoy hay un solo caso publicado (Johana); cambiarlo cuando haya más (regla 8.6).
- **Celular angosto:** a 360 px el texto "Escríbenos" no cabía junto a "Menú": arriba queda solo el ícono de WhatsApp
  (el botón grande y el fijo siguen abajo); por debajo de 360 px "Menú" queda solo con su ícono y "NODRA" un poco más
  pequeño. Medido a 320, 360 y 1366 px.
- **Consecuencias:** una página de servicio nueva se agrega a `MENU_SERVICIOS` (y al pie). Una sección nueva de la
  portada que deba estar en el menú necesita su `id` y `scroll-mt-8`.

## 41. Portada más corta en celular (2026-11-12)
- **Qué:** (1) Servicios: en celular, 4 botones en cuadrícula 2x2 ("Páginas web", "Tiendas", "Citas", "Asistente IA")
  y solo el ejemplo elegido a la vista (`ListaServicios` en `App.tsx`; los otros llevan `max-md:hidden`); desde 768 px,
  los 4 como antes. (2) "Seguridad" dejó de ser sección aparte: va dentro de "Cómo hacemos" con un H3. (3) La lista de
  4 puntos del caso de Johana solo se ve en computador.
- **Por qué:** pedido de Danny (portada muy larga). Estudio con `taste` (Piemse, Cangrejo, AgendaPro) y opinión de
  Fable: acortar sin quitar lo que vende. 13,7 → 11,8 pantallas en celular.
- **Botones y no pestañas que se deslizan:** público de 30 a 70 años: los 4 nombres siempre a la vista, 48 px, con ✓ en
  el elegido (no depende solo del color) y `aria-pressed` para lectores de pantalla.
- **Google:** los 4 textos y enlaces siguen en el HTML pre-armado; solo se esconden con una clase en celular.
- **Lo que NO se hizo, a propósito (opinión de Fable):** ✓ en la primera pantalla (choca con la decisión 34), cifra de
  negocios de la Agenda (aún pequeña), texto en el botón fijo (medir `web-fijo` primero), tocar Precios o el mapa.

## 42. Grupo A de la auditoría SEO + GEO (2026-12-10)
Auditoría completa (4 revisores): Search SEO 85,4 (B) · IA 71,3 (C). La técnica está casi perfecta; lo que faltaba era
cómo están escritas las respuestas y las señales de quién es NODRA.
- **Respuesta en una frase bajo cada "¿Cuánto cuesta…?"** (/paginas-web-ibague y /tienda-virtual-ibague) y bajo
  "¿Pedidos por WhatsApp o pagos en línea?". Por qué: las IA citan pasajes que se entienden solos; una cifra suelta no
  se cita. La cifra grande se queda como apoyo visual. Los precios salen de `PRECIOS` (un solo lugar).
- **`fichaNegocio()`**: el nodo ProfessionalService va en el @graph de TODAS las páginas con ficha, mismo @id. Google no
  garantiza unir un @id entre páginas distintas. Se le agregó `priceRange` (cambiarlo si cambian los precios).
- **Fundador:** `url`, `alumniOf` (SENA, Politécnico Grancolombiano) y `knowsAbout`, igual al texto visible. Nunca
  "Ingeniero" hasta tener el título. La firma de la guía enlaza a `/#quienes-somos`.
- **Planes de Agenda con "al mes" para las máquinas** (`UnitPriceSpecification`, `unitCode: MON`).
- **Fuentes oficiales enlazadas:** Ley 1480 y Ley 1581 (Gestor Normativo de Función Pública), dato IDC (página de
  ProColombia / Invest in Colombia) y Kolau (nota de MinTIC). Todos los enlaces se comprobaron el 2026-12-10.
- **Kolau:** decía "plan de la Alcaldía de Ibagué con Kolau"; la única fuente oficial encontrada es de MinTIC con la
  OEA, así que ahora dice "del Ministerio TIC". Si Danny tiene una fuente de la Alcaldía, se puede volver a nombrar.
- **/privacidad y /terminos** tienen ficha mínima (WebPage + migas + negocio) con su fecha de vigencia.
- **Fechas:** solo cambian páginas web y tienda (2026-12-10), porque cambió su texto. La guía sigue en 12-nov: sus
  precios no se volvieron a revisar (eso toca en enero de 2027). Los avisos de "fecha distinta al Last-Modified" son
  del deploy de Firebase: no se cambian fechas para que coincidan.
- **Perfil de Google unido (mismo día):** `hasMap` y `sameAs` con `https://maps.google.com/?cid=3779534070812389258`,
  sacado del enlace de reseñas de NODRA (g.page/r/CYovQms2mnM0EAI → ficha 0x34739a366b422f8a).
- **Quedó pendiente (necesita a Danny):** TikTok
  @nexus.tech.co, CORISOC como 2.º trabajo real (permiso del pastor), NIT/RUT en términos (abogado o contador).
