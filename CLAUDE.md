# MiRun — guía para IAs (leer esto primero)

App web (PWA) de actividad física: correr con GPS, mediciones corporales, metas y (en desarrollo)
rachas y logros. Todo en español. Lema: "Tu cuerpo, tu mejor versión".
Sin servidor ni cuentas: los datos viven en `localStorage` del teléfono. Funciona sin internet.
Publicada en GitHub Pages: https://elbracho1503.github.io/mirun/

## Cómo trabajar aquí (ahorrar tokens)
- La app está en 3 archivos: `mirun.html` (pantallas, ~380 líneas), `css/app.css` (estilos), `js/app.js` (lógica).
  **No leas ninguno completo**: busca el marcador de la sección
  (`grep -n "MARCADOR" js/app.js`) y lee solo ese bloque.
- Antes de explorar, revisa `docs/`: probablemente la respuesta ya está ahí.
- Al terminar un cambio: actualiza el doc afectado y agrega una línea a `docs/CAMBIOS.md`
  con el costo aproximado en tokens. Decirle al usuario ese costo.
- Decisiones → `docs/DECISIONES.md`. Avance por etapas → `docs/PLAN.md`.

## Probar la app
- Servidor local sin dependencias: `node .claude/serve.js` → http://localhost:8080/mirun.html
  (configurado en `.claude/launch.json` como "mirun"). No entrega `sw.js`, así no hay caché vieja.
- Si un navegador ya tiene el Service Worker, borrar caché / desregistrarlo para ver cambios.
- Probar sin GPS real: guardar un `mirun_current` falso en localStorage y usar "Guardarla así".
- El navegador integrado no registra Service Workers en localhost. El modo offline se prueba en el celular real.

## Archivos
| Archivo | Qué es |
|---|---|
| `mirun.html` | Estructura HTML de las pantallas (sin estilos ni código) |
| `css/app.css` | Todos los estilos |
| `js/app.js` | Toda la lógica (secciones con marcadores `// ---------- NOMBRE`) |
| `index.html` | Solo redirige a `mirun.html` |
| `AGENTS.md` | Instrucciones para otros asistentes (Codex): remite a este archivo, reglas clave y formato del PAQUETE PARA EL AUDITOR |
| `sw.js` | Service Worker (modo sin internet). `CACHE_NAME` = versión de caché. Las imágenes de la mascota NO están en `FILES_TO_CACHE`: la app manda el mensaje `mascota` (`syncCharacterCache`) y se guardan solo las del compañero elegido |
| `manifest.json` | Instalación como app (íconos en `img/iconos/`: 192, 512 y 1024 "any", `icon-512-maskable.png` e `icon-1024-maskable.png` (imagen al 80 % para el círculo de Android; los de 1024 no van al caché del Service Worker), 180 para iPhone) |
| `lib/leaflet.*` | Librería de mapas, copia local. No editar |
| `img/mascota/` | 15 poses de **Brío**, la mascota principal (antes "MIRUN Monster"; PNG 256 px transparentes) |
| `img/zafira/`, `img/nova/`, `img/tizon/`, `img/rayo/`, `img/jade/` | Poses de los otros personajes (PNG 256 px; en Nova, Tizón y Rayo una pose apunta a otro archivo, ver `CHARACTERS`) |
| `img/siluetas/` | Siluetas del cuerpo: masculina, femenina, neutra (PNG 640 px de alto, transparentes) |
| `img/og-mirun.png` | Vista previa del enlace (WhatsApp y otros): logo del rayo, 1200x630 sobre azul marino. Etiquetas `og:` en el `<head>` de `mirun.html` con rutas completas a GitHub Pages. No va al caché |
| `img/bienvenida.jpg` | Imagen de la pantalla de bienvenida (600 px, 80 KB, sí va al caché) |
| `img/icono-original.png`, `img/siluetas-original.png`, `img/bienvenida-original.jpg` | Imágenes originales del usuario (no van al caché) |
| `.gitignore` | Excluye `respaldo/` de GitHub |
| `.claude/herramientas/` | Scripts Node sin dependencias: `png_lib.js` (leer/escribir PNG), `recortar.js` (cortar hoja de poses 3x5), `cortar4x4.js` (hoja 4x4 con la tabla de Zafira; uso en su encabezado) |
| `respaldo/` | Copias de versiones anteriores de `mirun.html` antes de cambios grandes. También `respaldo/personajes-original/`: hojas de poses originales de Zafira, Nova, Tizón, Rayo y Jade (no se suben a GitHub) |
| `docs/DATOS.md` | Esquema de datos en `localStorage` |
| `docs/DISENO.md` | Colores, componentes y reglas visuales |
| `docs/DECISIONES.md` | Decisiones tomadas y pendientes |
| `docs/PLAN.md` | Plan por etapas y estado |
| `docs/CAMBIOS.md` | Registro de cambios con costo en tokens |
| `docs/PROMPTS.md` | Prompts para generar imágenes (siluetas, ícono) y lecciones aprendidas |
| `docs/LICENCIAS.md` | Licencias de terceros: Lucide (íconos, ISC) y Leaflet |
| `docs/NATIVA.md` | Plan para la app nativa con Capacitor (F4): instalación, migración de datos, Health Connect, GPS con pantalla apagada |

## Mapa de mirun.html
Los números de línea cambian; busca por marcador. CSS → `css/app.css`, HTML → `mirun.html`, `//` → `js/app.js`.

| Zona | Marcador |
|---|---|
| CSS base (variables en `:root`) | `<style>` |
| CSS del diseño azul (encima del base) | `DISEÑO v5` |
| Cabecera (botón Perfil con engranaje y "Perfil") y menú inferior con "+" | `<header>`, `Menú inferior`, `id="plusSheet"` (CSS: `MENÚ CON "+"`, `BOTÓN PERFIL DE LA CABECERA`) |
| CSS de Inicio, calendario, chips | `INICIO: racha` |
| Pantallas HTML | `<!-- HOME SCREEN`, `RUN SCREEN`, `GOAL`, `HISTORY`, `INTERVALOS` (`id="tab-ivl"`), `DESAFÍO POR CÓDIGO` (`id="tab-desafio"`), `REGISTRAR` (`id="tab-add"`), `RECORDS`, `BODY`, `PROFILE` |
| Formulario de actividad y carrera a mano (HTML): pantalla Registrar, se abre desde el "+" (`data-plus="manual"` / `"carrera"`) | `id="actForm"`, `id="manForm"` |
| Resumen al terminar: la carrera ya quedó guardada; "Guardar" cierra y "Descartar" la quita con confirmación (`btnSumDiscard`, `sumRunDate`) | `id="summaryOverlay"` |
| Íconos SVG de Lucide (`ICONS`, `ico('nombre')`; licencia en `docs/LICENCIAS.md`). Nunca emojis como íconos | `// ---------- ÍCONOS` (CSS: `.ico` en `DISEÑO 2`) |
| Lectura/escritura de datos, versión `SCHEMA` | `// ---------- STORAGE` |
| Frases motivacionales (`PHRASES`, `dailyPhrase`: una por día y lugar, `mirun_phrases`; fe solo con `profile.faith`) | `// ---------- FRASES` (HTML Perfil: `id="profFaith"`, GPS: `id="runPhrase"`) |
| Mascota: personajes (`CHARACTERS`, `DEFAULT_CHAR`, `poseSrc`), qué pose va en cada momento (`MASCOT`, `mascotMsg`) y reacciones (`mascotReact`, `mascotTap`, gestos espontáneos `mascotGesture`) | `// ---------- MASCOTA` (CSS: `MASCOTA (Brío` y `MASCOTA: movimiento`) |
| Lista de actividades (`ACTIVITIES`, MET) | `// ---------- TIPOS DE ACTIVIDAD` |
| Pestañas (`showTab`, `data-goto`) | `// ---------- TABS` |
| Perfil en secciones Tú / Compañero / Avisos / Mapa / Mis datos, se guarda al cambiar (`saveProfile`, `PROF_FIELDS`; interruptores `.switch`): saludo, foto (`mirun_photo`; "Ajusta tu foto" `openPhotoCrop`, HTML `id="photoCrop"`), "Elige tu compañero" (`renderCharPick`, `setCharacter`, `profile.character`), objetivo y nivel (`GOAL_TYPES`, `LEVEL_WEEK`) | `// ---------- PROFILE` |
| Metas (carrera, racha, semanal, descanso) | `// ---------- GOAL` |
| Ruta liviana para carreras nuevas (`lightRoute`, `routeOf` lee `route` nuevo y `path` viejo) | `// ---------- RUTA LIVIANA` |
| Dibujo de ruta (canvas) | `// ---------- ROUTE DRAWING` |
| Mapa con calles (Leaflet). Leaflet NO se carga al abrir: `loadLeaflet()` lo pide al entrar al GPS o al pedir un mapa con calles; evento `leafletready` redibuja; sin internet, línea | `// ---------- MAPA CON CALLES` |
| Mapa grande a pantalla completa ("Ver mapa" en Historial y resumen; zoom y arrastre; línea sin internet) | `// ---------- MAPA GRANDE` (HTML: `id="bigMap"`, CSS: `MAPA GRANDE`) |
| Historial: solo la lista, la más nueva arriba, agrupada por semana con su total (`histWeekHead`); por partes: 4 semanas con actividad y "Ver más" (`histWeeks`), mapas pequeños dibujados al verse (`histIO`); incluye "≈ N pasos" y el detalle de rutina `routineDetail` | `// ---------- HISTORY` |
| Pasos estimados (`stepsOf`, `stepsTxt`; no se guardan) | `// ---------- PASOS` |
| Editar actividad (hoja, `origDate`, `edited`) y barra "Deshacer" | `// ---------- EDITAR ACTIVIDAD` (HTML: `id="editSheet"`, `id="undoBar"`; CSS: `EDITAR ACTIVIDAD`) |
| Carrera a mano | `// ---------- CARRERA A MANO` |
| Récords | `// ---------- RECORDS` |
| Mediciones (`MEASURES`, medidas a seguir, IMC, silueta `BODY_POS`, puntos del cuerpo `BODY_PTS` y líneas `drawBodyLines`) y gráfico compartido `drawChart` | `// ---------- CUERPO` (CSS: `SILUETA DEL CUERPO`) |
| Evolución: vistas Actividad / Cuerpo, períodos, gráficos y comparación (`renderEvo`) | `// ---------- EVOLUCIÓN` (HTML: `id="evoTabs"`, CSS: `EVOLUCIÓN`) |
| GPS, tiempo, calorías, splits | `// ---------- RUN LOGIC` |
| Zona de ritmo (`goal.zone`, `readZone`, `zoneTick`: ritmo de los últimos 30 s o 100 m, aviso por voz si 20 s fuera, máx. 1 por minuto; apagada en intervalos; en el GPS va plegada en un `<details>` "+ Zona de ritmo (opcional)", `renderZoneSum`) | `// ---------- ZONA DE RITMO` (HTML: `id="zoneRun"`, `id="zoneInd"`, Metas `zoneGoalA/B`; CSS: `ZONA DE RITMO`) |
| Desafío por código (`chalMake`, `chalParse`: formato `MIRUN1-T-metros-segundos-Nombre-CC` con comprobación y valores posibles; nunca ruta ni ubicación; hoja "Retar a un amigo" `openChal` con nombre editable, Compartir/Copiar; recibidos `chalList` / `mirun_challenges` (10); aceptar = fantasma a ritmo parejo con `chal`; `chalRead` (botón, pegar o Enter; siempre responde; el leído sale una vez en la lista con "Nuevo", `chalNew`); enlace `mirun.html?reto=CÓDIGO` (`chalLink`; al abrir lo lee `ENLACE DEL DESAFÍO` al final del archivo y quita el parámetro); resultado en el campo `challenge`. `CHAL_T` y `CHAL_PACE` van arriba por el Historial) | `// ---------- DESAFÍO POR CÓDIGO` (HTML: `id="tab-desafio"`, `id="chalSheet"`, `id="sumChalRow"`; "+" `data-plus="desafio"`; Historial `data-chal`; CSS: `DESAFÍO POR CÓDIGO`) |
| Corredor fantasma (`ghost`, `ghostNext`, `ghostTick`: avanza por km con los splits de esa actividad y el tiempo en movimiento; voz cada 500 m y al pasarlo, máx. 1 por minuto; punto gris en el mapa `ghostPoint` si empiezas a < 200 m; resultado `ghostSummary`; lista del mismo tipo con "Mejor N km" `ghostBests` (`ghostOk`: con GPS, aunque ya no tenga mapa); no va con intervalos) | `// ---------- CORREDOR FANTASMA` (HTML: `id="ghostPre"`, `id="btnGhostPick"`, `id="ghostList"`, `id="ghostInd"`, `id="sumGhost"`; Historial `data-ghost-run`; CSS: `CORREDOR FANTASMA`) |
| Pausa automática (quieta 2 min / 25 m, sigue sola a 15 m; `autoPause`, `autoResume`, `autoPausedSeconds`) | `// ---------- PAUSA AUTOMÁTICA` (HTML: `id="autoPauseBox"`, CSS: `PAUSA AUTOMÁTICA`) |
| Voz (y "Voz" elegida en Perfil: `profile.voiceName`, `chosenVoice`, `renderVoicePick`) | `// ---------- AVISO POR VOZ`, `// ---------- ELEGIR LA VOZ` |
| Carrera en curso / iniciar / terminar (`body.gpsOn` mientras se registra) | `// ---------- CARRERA EN CURSO` (CSS: `GPS EN CURSO`) |
| Modo bolsillo (bloqueo de toques durante el GPS: capa opaca en toda la pantalla, candado arriba, debajo tiempo y distancia grandes solo para ver, `lockStats` desde `updateDisplay`; el arco es `.lockArc`, no `.ring`, que es el anillo de Inicio) | `// ---------- MODO BOLSILLO` (HTML: `id="lockOverlay"`) |
| Pantalla encendida | `// ---------- PANTALLA ENCENDIDA` |
| Racha, minutos por día, Inicio (anillo "Tu meta de hoy" `setRing`, fila Racha/Semana/Mejor racha, tira de 7 días `renderWeekStrip` y "Ver calendario" `btnCalToggle`), calendario (`renderCal`, `calMonth`), saludo de regreso (`welcomeBack`), registrar actividad | `// ---------- RACHA Y REGISTRO` (HTML: `id="calGrid"`, CSS: `INICIO: racha`) |
| Planeador de la semana: datos (`weekPlan`, `mirun_weekplan`) y tarjeta "Hoy toca" de Inicio (`renderTodayPlan`, `routineAvgMin`) | `// ---------- PLANEADOR DE LA SEMANA` (HTML: `id="todayPlan"`, `id="rtWeek"`; "Mi semana" = tira de 7 días `renderWeek` en MIS RUTINAS, resumen `id="rtWeekSum"`) |
| Intervalos con GPS (menú "+"): entrenos guardados (`ivlPlans`, `mirun_intervals`), editor, elegir (`ivlNext`), motor durante la carrera (`ivl`, `ivlTick`, `ivlCue`, `renderIvlBox`; sin pausa automática) y detalle en el Historial (`ivlDetail`) | `// ---------- INTERVALOS` (HTML: `id="tab-ivl"`, `id="ivlBox"`, `id="ivlPre"`; CSS: `INTERVALOS`) |
| Mis rutinas (menú "+"): lista, editor (`EXERCISES`, `routines`, `mirun_routines`) | `// ---------- MIS RUTINAS` (HTML: `id="tab-rutinas"`, CSS: `MIS RUTINAS`) |
| Sesión de rutina: modo guiado (`buildOrder`, `guidedDone`, `renderGuided`: un ejercicio a la vez, descanso, por ejercicio/circuito) y vista de lista para sesiones viejas; cuenta regresiva, pausa, retomar (`mirun_session`) y guardar como actividad con `routine` | `// ---------- SESIÓN DE RUTINA` (HTML: `id="rtSesView"`) |
| Celebración de la meta del día (`maybeCelebrate`, `playCheer`, `celebrate`; `mirun_celebrated`, `profile.sounds`) | `// ---------- CELEBRACIÓN` (CSS: `CELEBRACIÓN`, HTML Perfil "Sonidos y vibración": `id="profSounds"`) |
| Logros (`ACH`), próximo logro (`nextAchievement`), medallas y aviso "¡Nuevo logro!" | `// ---------- LOGROS` (CSS: `LOGROS: medallas`, HTML: `id="achOverlay"`) |
| Exportar / importar copia (botones en Perfil: `id="backupPanel"`), "Espacio usado" (`renderSpace`, `spaceCheck`), `navigator.storage.persist()` | `// ---------- COPIA DE SEGURIDAD` |
| Liberar espacio en Perfil: borra solo mapas de actividades viejas no favoritas (`freeCandidates`, `btnFreeSpace`) | `// ---------- LIBERAR ESPACIO` (HTML: `id="freeBox"`) |
| Carreras que no cupieron en la memoria: guardadas aparte en IndexedDB `mirun_rescue` (`saveRunToHistory`, `rescueSave`, `rescueAll`) | `// ---------- RESCATE` |
| Bienvenida (solo la primera vez y sin datos; `mirun_welcomed`) | `// ---------- BIENVENIDA` (HTML: `id="welcome"`, CSS: `BIENVENIDA`) |

## Publicar (GitHub Pages)
- Esta carpeta es el repositorio Git (`origin` = github.com/elbracho1503/mirun, rama `main`).
  Publicar = commit + `git push`; GitHub Pages actualiza en 1–2 min. **Solo cuando el usuario lo pida.**
- Autor de los commits: `elbracho1503 <332559409+elbracho1503@users.noreply.github.com>` (correo privado de GitHub, ya configurado).
  Nunca usar un correo real.
  El repositorio es **público** y el correo de cada commit queda visible.
- `respaldo/` está en `.gitignore` (no se sube).

## Reglas que no se rompen
1. **Nunca perder datos del usuario.** No borrar ni renombrar claves de `localStorage` ni campos
   existentes; solo agregar. Detalle en `docs/DATOS.md`.
2. Si se agrega un campo a un registro, actualizar también la **importación de copias**
   (`COPIA DE SEGURIDAD`), que solo acepta campos conocidos.
3. Si cambia `mirun.html`, `css/app.css`, `js/app.js` (o cualquier archivo cacheado), **subir `CACHE_NAME` en `sw.js`**.
   Un archivo nuevo se agrega también a `FILES_TO_CACHE`.
4. Sin scripts externos: la CSP del `<head>` solo permite código propio, Google Fonts y
   tiles de OpenStreetMap. Íconos = SVG en línea.
5. Trabajo incremental: no reconstruir la app. Pedir aprobación antes de cambios grandes.
6. App inclusiva: el sexo es opcional y nunca bloquea funciones ni mediciones.
7. El nombre de la app es **MiRun** (decisión del usuario; no cambiarlo).
8. Planes comerciales, precios, venta o estrategia de negocio NUNCA van en archivos que se suban a GitHub. Van solo en docs/privado/ (ignorado por git).
9. Nunca reescribir historial (rebase, reset, amend, push --force) sin aprobación previa del usuario, ni siquiera en ramas de prueba.
