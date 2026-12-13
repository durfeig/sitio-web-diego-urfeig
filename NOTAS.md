# Notas

## 2026-12-13

### Rutina del blog del 13/12 (sesión aebbb160)
- No publicó ni redactó. No hay «OK blog» por WhatsApp desde el 03/12 y el #28 sigue en borrador desde el 29/11. No corrió Apify ni probó Hostinger, porque no había nada que subir.

## 2026-12-12

### Los PRs #1 a #8 quedaron en uno solo, el #9 (sesión b88af1ce)
- Se unieron sin conflictos: eran dos líneas que tocan archivos distintos, el sitio y el blog (#1 y #3) y la documentación (#2 y #4 a #8). Son 46 archivos y 25 commits contra `main`, en la rama `claude/frosty-mcnulty-3c005a`. Sin mergear: lo aprueba Diego.
- La rama es igual a producción en `index.html`, `css/styles.css`, `js/main.js` y `js/scene.js`.
- Quedan afuera: los artículos del blog y las versiones nuevas de `sitemap.xml`, `llms.txt`, `llms-full.txt` y `episodios.json` (las rutinas los suben directo a Hostinger), la oficina 3D y los cambios sin commitear de `main`.
- Los PRs #1 a #8 siguen abiertos. Se pueden cerrar al aprobar el #9.

### Formularios probados de punta a punta (sesiones 602f867d, 0d108779 y f310a243)
- La primera prueba en producción falló en los dos: Formsubmit respondía «This form needs Activation» y el visitante veía «No se pudo enviar». Las consultas enviadas entre el 21/11 y el 12/12 probablemente se perdieron.
- Diego activó el formulario desde el mail de Formsubmit. Las pruebas siguientes dieron éxito y Diego confirmó que los mails llegaron a su Gmail personal.
- **Decisión:** seguir con Formsubmit, ya activado. **Descartado:** pasar a Web3Forms (dejó de hacer falta cuando apareció el mail de activación), un webhook propio en n8n (para cuando haya flujo real) y PHP desde Hostinger (el dominio no tiene correo y caería en spam).
- **Pendiente:** Formsubmit guarda un archivo de 30 días. Para consultarlo hace falta la clave de API que viene en el mail de activación. No se sabe si incluye los envíos previos a la activación.

### Cómo se cuentan las consultas (sesión 0d108779)
- Diego aceptó contar con la etiqueta «Consultas sitio» en su Gmail personal, por el asunto de los mails, y usar `generate_lead` en GA4 para saber el origen. **Descartado:** una planilla con cada envío y no medir.
- **Pendiente:** que Diego cree el filtro y reste los mails «PRUEBA» del 12/12.
- **Sin resolver:** quién arma y manda el diagnóstico gratuito que el sitio promete por mail.

### Tag Manager en borrador (sesiones f310a243 y 0d108779)
- GA4 no recibía `generate_lead`: solo `page_view`, `scroll` y `form_start`.
- Borrador de 7 cambios en `GTM-NV3FT6SL`: dos variables (`DLV - lead_type`, `DLV - lead_topic`), dos disparadores y dos etiquetas de GA4 hacia `G-K6DN2Y5TMN`. La de interacciones excluye `generate_lead`, así que no se cuenta doble.
- Probado en vista previa con los dos formularios y revisado por una segunda sesión. **No publicado:** lo decide Diego. En vivo sigue la versión 2 del 21/04.
- Dos sesiones editaron el contenedor a la vez. Diego dijo que siguiera una y la otra revisara después. Quedó un activador duplicado sin uso (`Evento - generate_lead`). En ese cruce el campo del ID llegó a mostrar otra propiedad de GA4, que no se guardó.
- Quedaron 2 `generate_lead` de prueba en GA4, los de la vista previa.
- Límite: la etiqueta de interacciones manda los eventos sin parámetros.

### SmartCode de Probeta en una rama, sin publicar (sesión f310a243)
- El conector de Probeta de Claude no conectó. El SmartCode salió del tag `respaldo-sitio-en-vivo-2026-11-21` y se apuntó a `c-probeta.diegourfeig.com`, donde vive ahora el collector.
- Commit `620b441` en `sesion/probeta-smartcode` (parte de `claude/keen-feynman-daa3da`): solo cambia `index.html`. Probado en local. La rama está solo en la Mac de Diego.
- **No se subió** porque Probeta tiene activas una encuesta NPS de prueba que le aparece a todos los visitantes a los 10 segundos, la campaña vieja `DU-1_Home_Prueba`, mapas de calor al 100 % y grabaciones al 20 %. Además, la métrica de formularios de Probeta apunta al dominio sin `www` y solo a contacto.
- Quedó sin respuesta de Diego: pausar la encuesta y la campaña y subir, subirlo tal cual, o no instalarlo todavía (no hay test planeado).

### Oficina 3D en pausa (sesión 0d108779)
- **Decisión:** la oficina 3D queda en pausa hasta tener consultas medidas desde los formularios; la rama `claude/ecstatic-antonelli-e78ee1` se conserva. **Descartado:** seguirla ahora (suma un frente sin usuarios) y borrarla (se puede retomar).

### Estadio y rutina del blog (sesiones 7bc090c9 y aec2b082)
- Diego confirmó desde la Mesa de mando que el sitio está en producción; en el tablero figura «en uso».
- La sesión 7bc090c9 dejó `prueba-formularios.md` sin commitear en el checkout principal. Quedó viejo después de la activación de Formsubmit.
- La corrida de la rutina del 12/12 falló por red (`ENOTFOUND`) y no hizo nada.

## 2026-12-11

### Rutina del blog del 11/12 (sesión 7bc090c9)
- No publicó ni redactó: sin «OK blog» desde el 01/12. Usó los scripts del worktree `keen-feynman-daa3da`, porque el checkout principal no los tiene.

## 2026-11-30

### Rutina de episodios del 30/11 (sesión 2dadf47b)
- Los scripts eligieron #28 «El juez» (último episodio, salió el 26/11), #26 «ESP32 y la Fábrica» (9.031 reproducciones) y #04 «IA personal» (4.043). Antes la sección mostraba #37, #26 y #04.
- Se subió `episodios.json` al sitio principal y a `nuevo/`; no hizo falta preparar videos nuevos. Verificado: el `episodios.json` en línea tiene 28, 26 y 4, y los videos y portadas responden 200.
- Diego recibió el WhatsApp con la lista nueva y la anterior. No se tocó el repositorio.

### Rutina del blog del 30/11 (sesión c6814faa)
- Sin aprobaciones nuevas: el borrador del #28 sigue esperando «OK blog 28» (el `.md` es del 29/11 10:38). Mientras haya un borrador esperando, `pendientes.py` no devuelve episodio nuevo, así que no se corrió el scraper de Apify (no cambiaba el resultado y costaba plata).
- La revisión de vigencia toca en diciembre (la última fue el 23/11). No se publicó nada ni se avisó a Diego.

## 2026-11-29

### Corrida de la rutina del blog del 29/11 (sesión 533754d4)

- Diego aprobó el #37 el 28/11 con «OK blog 37». La rutina lo marcó publicado, reconstruyó los dos sitios y verificó que `diegourfeig.com/blog/agente-de-ia-maneja-tu-casa-por-wifi/` responde con el título. El blog queda con 8 artículos.
- Borrador nuevo: #28 «El juez» → `blog/ep28-puede-un-agente-de-ia-evaluarse-a-si-mismo.md` en Drive, subido a `nuevo.diegourfeig.com/blog/puede-un-agente-de-ia-evaluarse-a-si-mismo/`. Se recortó porque pasaba de 900 palabras.
- **Fuentes del #28:** el paper de DeepMind sobre autocorrección (2024, con el año en el texto). Para mostrar que los jueces favorecen lo propio, la rutina cambió el paper de 2024 que traía la ficha por uno de abril de 2026; también usa el trabajo de Google y ETH Zürich de EMNLP 2026. La cita es textual del video.
- Quedó afuera lo marcado «Para confirmar» en la ficha: el ejemplo del agente de pauta de Ukelele y la pregunta sobre el presupuesto que aprobó el cliente.
- Diego recibió un solo WhatsApp con las dos novedades. La revisión mensual no tocaba (la última fue el 23/11).
- **Pendiente:** el «OK blog 28» de Diego, y que revise el cambio de fuente (paper de abril de 2026 en lugar del de la ficha).

## 2026-11-28

### Corridas de la rutina del blog del 27 y 28/11 (sesiones 1514d225 y 3d662d16)

- **27/11:** sin «OK blog» nuevo por WhatsApp, así que no se publicó nada ni se buscó episodio nuevo (con el #37 esperando, `pendientes.py` no elige otro). El borrador del #37 seguía sin estar en la prueba (`nuevo.diegourfeig.com/blog/agente-de-ia-maneja-tu-casa-por-wifi/` daba 404) porque el conector de Hostinger no estaba en la sesión. No se le escribió a Diego.
- **28/11:** el conector de Hostinger sí estuvo disponible. La rutina reconstruyó el sitio de prueba y subió el borrador del #37; la página carga con el título correcto. El video y la portada del episodio ya estaban en los dos sitios. Diego recibió el link por WhatsApp.
- Queda resuelto el pendiente del 24/11 de subir el #37 a la prueba. **Pendiente:** el «OK blog 37» de Diego para pasarlo al sitio titular.
- La revisión mensual de datos no tocaba (la última fue el 23/11).

## 2026-11-24

### Guía de voz para el blog (sesión 1a1d76b0, repo `durfeig/ia-en-1-minuto`)

- **Decisión:** la voz del blog va en un archivo de Drive que lee la rutina, `Mi unidad/Sitio diegourfeig.com/voz-diego.md`. Descartado: la voz dentro de cada ficha (se repite), `mi-estilo.md` (es la voz general de Diego, no la de un artículo) y no hacer nada (el blog seguía sonando neutro).
- La guía sale de los videos: tono directo en primera persona, párrafos de una a tres oraciones, «Ahora,» y «Ojo:», palabras como laburo o sacarle juego, sin rayas, emojis ni hashtags. Pone como ejemplo de lo que hay que evitar el tono de manual del artículo de la transformación cultural, con dos párrafos reescritos.
- Lo que no cambia para que las IA citen: el primer párrafo responde la pregunta con el dato y su fuente, cada cifra con su fuente nombrada, preguntas frecuentes que se entienden solas.
- **Pendiente:** sumar la lectura de `voz-diego.md` al prompt de la rutina `sitio-blog-ia-en-1-minuto`. Al 25/11 el prompt todavía no la menciona.

### Corrida de la rutina del blog (sesión af7941ea, 24/11 10:34 hora de Argentina)

- Sin OK nuevos por WhatsApp, así que no se publicó nada.
- Borrador del ep37 «Cómo un agente de IA maneja los aparatos de tu casa por Wi-Fi» en Drive (`blog/ep37-agente-de-ia-maneja-tu-casa-por-wifi.md`, `estado: borrador`). Fuentes: el informe IoT 2026 de Bitdefender y NETGEAR (octubre de 2026) y la documentación de la API de Hue. Quedó afuera lo marcado «Para confirmar» en la ficha.
- **Falla:** el conector de Hostinger no estaba en la sesión de la rutina, así que el borrador no llegó a `nuevo.diegourfeig.com`. Diego recibió el aviso por WhatsApp con «OK blog 37» para aprobar.
- **Pendiente:** activar el conector de Hostinger para la tarea programada y subir el borrador del ep37 a la prueba.

## 2026-11-23

### IA en 1 minuto se actualiza sola cada semana (sesión c322f3e8, rama `claude/speaker-website-design-00e595`)

- Diego eligió la opción B: una rutina semanal. Corre los lunes a las 9, elige el último episodio si tiene menos de 21 días y completa hasta tres con los más vistos en Instagram.
- Primera corrida con datos reales: el sitio pasó de mostrar el 27, el 36 y el 38 a mostrar el **#37 (Nuevo), el #26 (8,3 mil reproducciones) y el #04 (4 mil)**. Está en producción (`3d39760`).
- Solo entran los reels de la serie (#IAen1minuto) que tienen carpeta en Drive. El reel más visto de Diego, el del CAPTCHA con 2,6 millones, no es de la serie y no aparece.

### Blog para que los asistentes de IA citen el sitio (sesión 02058f15, rama `claude/keen-feynman-daa3da`, PR #3)

**Qué se decidió y por qué**
- Sí al blog, pero alimentado con el material de Diego y no con volumen. Se apoyó en el estudio GEO (KDD 2024): las citas textuales suben la visibilidad en respuestas de IA, y meter palabras clave la baja. También en que la frescura pesa.
- No a la publicación diaria, por la política de Google contra el contenido masivo sin valor propio. El ritmo es el de los episodios: 2 o 3 por semana.
- La publicación es automática, pero con un toque de Diego: cada borrador va al subdominio de prueba y pasa a producción con su OK por WhatsApp.
- Se priorizaron los artículos de fondo, uno por charla, por sobre subir todos los episodios. Subir todo de golpe se descartó: eran unos 20 artículos para revisar y una tanda grande escrita con IA es lo que Google mira con lupa.

**Qué se hizo**
- `construir.py` y `pendientes.py`, el link «Blog» en el menú y el pie, y los estilos del blog, incluidas las tablas como tarjetas en el celular.
- 7 artículos en producción:
  - de fondo: «La transformación con IA es primero cultural», «Pilotos de IA a resultados» (charla 2), «Confiar en la IA sin revisar todo» (charla 6) y «Cómo evaluar agentes de IA»;
  - de episodios: #36, #26 y #04.
- El de evaluación sale del artifact «Loops de Automejora», sin la parte interna de Ukelele. Como el artifact no cita fuentes, se buscaron fuentes nuevas para cada concepto.
- **Revisión de fuentes desactualizadas:** Diego vio citas viejas. En los tres artículos de fondo se pasó a McKinsey State of AI 2026, BCG 2026 y Microsoft 2026. Se sacó el pronóstico de Gartner 2024, porque su plazo ya venció. El MIT 2025, Gartner 2025 y Kotter quedaron, con el año escrito en el texto. Los episodios ya tenían fuentes de septiembre a noviembre de 2026.
- La rutina del blog lee la ficha `editado/epNN_blog.md` que ahora deja la edición de cada episodio (ver `durfeig/ia-en-1-minuto`, PR #4). El ep38 es el primero que tiene ficha.
- Se sumó la regla de que un OK cuenta solo si llegó después de la última edición del borrador, porque un «Ok blog todos» viejo podía publicar borradores nuevos.

**Pendiente**
- Los artículos de fondo de las charlas 3, 4, 5 y 7. La 3 se dejó para después del artículo del ep38, que trata lo mismo.
- La primera corrida completa de la rutina del blog: el modo automático bloqueó la prueba. Va a ser la del 24/11 a las 10:30, con el ep38. Hay que leer ese borrador con cuidado.
- Mergear el #1 y el #3.

### Portada con datos de McKinsey 2026 (sesión c322f3e8, commit `abdb887` en `claude/keen-feynman-daa3da`)

- «Por qué importa», la charla 2 y la pregunta frecuente sobre resultados pasaron de McKinsey 2025 y el 95% del MIT a McKinsey 2026: de cada 100 empresas, casi 90 usan IA, 37 ven un aporte a sus resultados y 6 capturan valor de verdad. La pregunta frecuente suma BCG 2026 (7,5%).
- En pantalla dice «~90», porque el informe dice «casi 9 de cada 10» y no se pudo abrir para confirmar el número exacto.
- Primero se subió a `nuevo.` y después a producción con el OK de Diego. Para `llms-full.txt` se tomó el archivo en vivo, que tiene la sección Blog, y se cambiaron solo las líneas de datos.

## 2026-11-21

### Rediseño del sitio como speaker (sesiones fe6edec1 y c322f3e8, rama `claude/speaker-website-design-00e595`)

Pedido: el mejor sitio dinámico para posicionar a Diego como speaker de datos e IA, con video de fondo y animaciones justas, revisando el contenido.

**Qué se probó y se descartó**
- Primera versión editorial, con un loop del ep36 de "IA en 1 minuto" en el hero y una cuadrícula de 100 empresas: Diego la descartó porque miraba mucho a cámara y el diseño se veía "clásico".
- Segunda versión con giroscopio 3D y el panel de CAMARCO 2026 en el hero: le gustaron los flujos de roles, pero no el átomo de fondo.
- Tercera versión (la que quedó): red de flujos 3D de fondo y video del eGO Córdoba 2026 (archivo que CACE le pasó a Diego).

**Qué se decidió y por qué**
- Video del hero: seis segundos del eGO Córdoba, recortados para sacar logo y subtítulos. Diego quiere verse hablándole a un público.
- Credenciales: Director Ejecutivo de CACE y fundador de dos empresas. Hot Sale y CyberMonday quedan como mención breve.
- Séptima charla "Cómo empezar a transformar tu empresa en dos meses" y sección de diagnóstico gratuito (cinco preguntas, llegan por mail).
- SEO y GEO: título y descripción, H1 con nombre y categoría, datos estructurados, `sitemap.xml`, `robots.txt`, 404, `llms.txt` y `llms-full.txt`, FAQ visible y tabla de roles en texto.
- Publicación: primero en `nuevo.diegourfeig.com` (sin indexar) y, con el OK de Diego, en producción. Antes se guardó el sitio anterior en el tag `respaldo-sitio-en-vivo-2026-11-21`. `diegourfeig.com` sin www pasó a redirigir a www.
- Medición: eventos al `dataLayer` y `data-track` en los botones principales, para GA4 y para tests.
- Movimiento reducido: Diego vio el sitio quieto en el teléfono (Chrome y Safari). La causa probable es que tiene activado "Reducir movimiento" (no lo confirmó). Ahora el contenido sigue moviéndose y el video tiene botón de pausa. Diego confirmó que ya se mueve.
- Contenido: las preguntas frecuentes arrancan por el eje cultural. Se sumó la sección de dolores (siete, cada uno abre su charla). Después de que Diego pidiera dolores y charlas más generales, se reescribieron las siete charlas a partir de una investigación (McKinsey y BCG 2025-2026). Diego aprobó y se pasó a producción.
- Logos de marcas rehechos, más grandes. La cinta de frases ya no usa letras en contorno, que en móvil se veían vacías.
- Se abrió el PR #1 a `main` con los 11 commits del rediseño. No se mergeó.

**Pendiente**
- Probeta: no quedó instalada. Falta el SmartCode del sitio; en el `<head>` hay un comentario que marca dónde va. Ese día `probeta.ukelele.la` no resolvía.
- Tag Manager: crear los disparadores para que GA4 registre los eventos nuevos (no hay acceso desde Claude).
- Probar el envío real de los dos formularios y el sitio en un teléfono real.
- El nombre de la segunda empresa que fundó Diego (el sitio dice "fundé dos empresas" y nombra solo Incremental).
- Decidir si quedan los cinco clientes nombrados en las preguntas frecuentes.
- Subir el tag de respaldo a GitHub, si Diego quiere.
- Propuesta sin decidir: que la sección "IA en 1 minuto" muestre sola los episodios que mejor funcionaron y el último. Opciones: A) a pedido, B) rutina semanal que lee métricas de Instagram con Apify, toma los videos del Drive, los sube a Hostinger y avisa por WhatsApp (la recomendada), C) mostrar Instagram directamente.

### Prueba de "la oficina" 3D (sesión 82398606, rama `claude/ecstatic-antonelli-e78ee1`, sin pushear)

Fork de la sesión del rediseño para explorar otra dirección, con savvia.studio y degacsid.com como referencias.
- Concepto: una habitación 3D donde cada objeto es un dolor, con tres mensajes por estación (el dolor, cómo se ve resuelto con un agente, y Diego explicándolo).
- Se probó también `estudio.html`, seis escenas con scroll y objetos realistas. Diego eligió "Volver a la oficina".
- Quedó `oficina.html` con cuatro estaciones (venta, gestión administrativa, atención al cliente, producto) y los objetos realistas de `estudio.html`. Está commiteado en la rama, sin publicar ni pushear, y Diego todavía no lo validó.
- Pendiente: que Diego valide los textos de dolor de las estaciones que propuso Claude, confirme si "precio óptimo", "dónde invertir" y "tendencias" van en Producto, y grabe videos cortos, uno por dolor, para el tercer mensaje de cada estación.
- Dato de entorno: el conector `nano-banana` falló con 404 (apunta a `gemini-2.5-flash-image-preview`, que ya no existe).
