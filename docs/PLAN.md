# Plan por etapas

Estado: ⬜ pendiente · 🟨 en curso · ✅ hecho.

| # | Etapa | Estado |
|---|---|---|
| D | Diseño azul, menú inferior, saludo con nombre, sexo opcional, abdomen + cintura | ✅ 2026-11-01 |
| 0 | Proteger datos: aviso si no se pudo guardar, `mirun_schema`, importación con campos nuevos, recordatorio de copia | ✅ 2026-11-02 |
| 1 | Tipos de actividad: `type`, GPS para correr/caminar/bici, registro a mano (tipo, hora, duración, intensidad), calorías por MET, récords solo de carrera | ✅ 2026-11-02 |
| 2 | Racha + calendario + metas diarias/semanales + días de descanso + pantalla Inicio | ✅ 2026-11-02 |
| 3 | Logros (19 medallas: actividades, racha, semana, horas, km, distancias de carrera, variedad) y aviso "¡Nuevo logro!" | ✅ 2026-11-02 |
| 4 | Mediciones: elegir cuáles seguir, pecho/cadera/hombros/antebrazo con instrucciones, estatura en perfil, IMC ✅ · silueta ⬜ (esperando imágenes del usuario) | 🟨 |
| 4b | Menú con "+" central, Perfil arriba, descanso programado por semana | ✅ 2026-11-02 |
| 3b | Logros por categorías con nombres del diseñador, 3 estados (bloqueado, desbloqueado, legendario) | ✅ 2026-11-02 |
| 3c | Mascota MIRUN Monster: Inicio (con mensaje según el día), aviso de logro, GPS, menú "+", formularios, historial vacío, IMC | ✅ 2026-11-02 |
| P | Publicado en GitHub Pages (v5, caché v11). Carpeta ordenada (`css/`, `js/`, `img/`) y conectada a Git | ✅ 2026-11-02 |

## PRÓXIMAS tareas (en este orden; definido por el usuario 2026-11-28)
Estado de partida: `main` limpio y publicado con caché v46 (voz elegida y zona de ritmo ya hechas).
Cada tarea va en su propia rama `prueba/...`, un commit por parte, sin merge ni push hasta que el usuario apruebe
(ver `AGENTS.md` y `CLAUDE.md`).

1. ✅ 2026-11-30 (rama `prueba/fantasma`, sin merge todavía). **Corredor fantasma** (mediano; es el pendiente 24 de la tabla de abajo). Descripción del usuario:
   "Corredor fantasma: correr contra una carrera propia anterior; punto fantasma en el mapa y aviso por voz de la
   diferencia (ej. 'vas 20 m adelante'). Solo usa datos del propio teléfono."
   Notas para hacerlo: la carrera anterior se elige de las propias carreras con GPS (`history`, ruta con `routeOf`);
   el punto fantasma va en el mapa del GPS (`// ---------- MAPA CON CALLES` / `ROUTE DRAWING`); la voz usa `say()`
   (respeta la voz elegida en Perfil). Nada sale del teléfono. Pensar cómo convive con la zona de ritmo y los
   intervalos (hoy la zona se apaga en intervalos) y proponerlo al usuario antes de programar.
2. ✅ 2026-12-01 (rama `prueba/desafio`, sin merge todavía). **Desafío por código** (mediano; pendiente 25). Descripción del usuario:
   "Desafío por código: al terminar una carrera, generar un código con distancia, tiempo y nombre (NUNCA la ruta GPS
   ni la ubicación); un amigo lo ingresa, corre la misma distancia y la app compara. Desafío de confianza, sin
   servidor."
   Notas: el código no debe llevar coordenadas, ruta, fecha exacta ni ningún otro dato personal además del nombre
   que la persona acepte compartir. Sin servidor ni scripts externos (CSP).
3. **Animaciones de la mascota**: **reservada para Claude Code.** Otro asistente no debe empezarla ni tocar la
   sección `// ---------- MASCOTA`, su CSS (`MASCOTA (Brío`, `MASCOTA: movimiento`) ni `img/mascota/` y las
   carpetas de los otros personajes.

Futuro (después de la app nativa + servidor y cuentas, no ahora): carrera en vivo con amigos (ver F7 abajo).

## Próximas etapas (en este orden, aprobado por el usuario 2026-11-02)
| # | Etapa | Estado |
|---|---|---|
| 6 | **Perfil y objetivos**: foto de perfil, objetivo físico, nivel de actividad; la copia de seguridad incluye perfil, metas y foto | ✅ 2026-11-02 |
| 6b | Unidades kg/lb y km/millas (solo al mostrar; se guarda en km y kg) | ✅ 2026-11-04 |
| 6c | Aviso de voz en millas: con unidades imperiales avisa (voz y vibración) cada milla y dice "Milla N"; los splits siguen por km | ✅ 2026-11-05 (rama `prueba/pendientes`) |
| 6d | Limpieza: redondear segundos de metas y peso de medidas guardados en unidades imperiales. Solo valores nuevos: ritmo a 0,1 s/km (a segundo entero el 38 % de los ritmos en min/mi se verían 1 s distintos), distancia de meta al metro, peso a 0,01 kg | ✅ 2026-11-05 (rama `prueba/pendientes`) |
| 7 | **Ícono de la app**: mascota con la M (192, 512, maskable 512, 180 iPhone) | ✅ 2026-11-03 |
| 7b | Ícono maskable para Android: ícono nuevo (M con cuernos) al 80 % sobre fondo #061a4a, no se corta en el círculo | ✅ 2026-11-04 |
| 7c | Ícono nuevo: emblema M dorado y azul con órbitas sobre azul marino (192, 512, 180 y maskable al 80 % sobre #01184C, el mismo fondo de la imagen, sin unión visible; ninguna punta fuera del círculo del 80 %) | ✅ 2026-11-09 (rama `prueba/icono`) |
| 7d | Ícono nuevo: M con rayo y órbitas doradas (192, 512, 180 y maskable al 80 % sobre su propio fondo #011553; nada fuera del círculo del 80 %) | ✅ 2026-11-18 (rama `prueba/ajustes`) |
| 8 | **Modo bolsillo**: botón que bloquea los toques durante el GPS (la pantalla se sigue viendo); se desbloquea manteniendo presionado el candado 1,5 s | ✅ 2026-11-02 |
| 9 | **Evolución**: pestaña "Evolución" (antes Cuerpo) con vistas Actividad / Cuerpo; minutos y distancia por semana o mes, ritmo promedio, comparación con el período anterior; filtros 4 semanas, 3 meses, 1 año, Todo | ✅ 2026-11-04 |
| 9c | Evolución: mostrar mejor la comparación cuando el período anterior tiene muy poca actividad (ej. +555 %). Si el cambio pasa de +200 % se muestra "antes N min / N km" (`EVO_MAX_PCT`) | ✅ 2026-11-05 (rama `prueba/pendientes`) |
| 10 | Editar actividades, con Deshacer | ✅ 2026-11-04 (rama) |
| 11 | Calendario completo: ‹ › entre "Últimas 4 semanas" y cada mes hasta el de la primera actividad, con días cumplidos y minutos del mes (`renderCal`, solo lee datos) | ✅ 2026-11-06 (rama `prueba/mascota`) |
| 12 | Silueta del cuerpo con medidas encima (masculina, femenina o neutra según el perfil) | ✅ 2026-11-03 |
| 12b | Líneas finas de cada etiqueta al punto del cuerpo en las 3 figuras (`BODY_PTS`, `drawBodyLines`) | ✅ 2026-11-05 |
| 13 | Usar poses sin uso: Decidido, Agotado, Frustrado. Más mascota con movimiento (CSS) y lista de personajes (`CHARACTERS`) | ✅ 2026-11-06 (rama `prueba/mascota`) |
| 14 | Pasos estimados en actividades GPS (distancia ÷ largo de paso según estatura), mostrados como aproximados (≈) | ✅ 2026-11-04 |
| 15 | Pulido de diseño con Impeccable (modo revisión) antes de Play Store | ⬜ |
| 16 | Pantalla de bienvenida solo la primera vez y sin datos guardados (`#welcome`, `mirun_welcomed`): nombre, unidades, sexo, estatura y peso opcionales; Empezar / Saltar | ✅ 2026-11-05 |
| 16b | Si el usuario no elige sexo, usar neutro (x) en vez de masculino por defecto (solo perfiles nuevos) | ✅ 2026-11-05 (rama `prueba/pendientes`) |
| 17 | Selector de personaje "Elige tu compañero" en Perfil: Brío (principal, por defecto), Zafira, Nova y Tizón; se guarda en el perfil y en la copia | ✅ 2026-11-09 (rama `prueba/personajes`) |
| 18 | Mapa grande: "Ver mapa" en Historial y resumen, pantalla completa con zoom y arrastre con los dedos, vistas calles y línea (línea sin internet) | ✅ 2026-11-06 (rama `prueba/celebracion`) |
| 19 | Celebración al cumplir la meta del día (una vez por día): sonido Web Audio, vibración, confeti y mascota; "Sonidos" en Perfil (en la copia); respeta reducir movimiento | ✅ 2026-11-06 (rama `prueba/celebracion`) |
| 20 | Mascota más viva: flota más, gestos espontáneos cada 8–10 s en Inicio (saltito, inclinación, pose), salto marcado al tocarla; pausa con app oculta y nada con reducir movimiento | ✅ 2026-11-06 (rama `prueba/celebracion`) |
| 21 | Pasada de alineación: centrar títulos, números grandes, tarjetas cortas y pantallas vacías; listas y formularios siguen a la izquierda | ⬜ |
| 22 | Pausa automática y tiempo en movimiento en actividades con GPS (2 min / 25 m; sigue sola a 15 m; pregunta a los 10 min; interruptor en Perfil) | ✅ 2026-11-18 (rama `prueba/autopausa`) |
| 22b | Los entrenos por intervalos desactivan la pausa automática (`autoPauseOn`, 2026-11-27) | ✅ |
| 23 | Mis rutinas: crear/editar/borrar rutinas de fuerza (menú "+"), sesión con series, cuenta regresiva y pausa (retoma si se cierra la app), guardar como actividad "Flexiones, abdominales, burpees" con el detalle (visible en Historial, no editable) y rutinas en la copia | ✅ 2026-11-18 (rama `prueba/rutinas`, merge a main) |
| 23b | Pendiente pequeño: si queda una rutina sin terminar y se cierra la caja del GPS, mostrar un aviso de la rutina en Inicio | ⬜ |
| 24 | (mediano) Corredor fantasma: correr contra una carrera propia anterior; punto fantasma en el mapa y aviso por voz de la diferencia (ej. "vas 20 m adelante"). Solo usa datos del propio teléfono | ✅ 2026-11-30 (rama `prueba/fantasma`): lista del mismo tipo con "Mejor N km", por km con los splits, voz cada 500 m y al pasarlo, punto gris en el mapa, sigue si se cierra la app, resultado en resumen, Historial y copia |
| 25 | (mediano) Desafío por código: al terminar una carrera, generar un código con distancia, tiempo y nombre (NUNCA la ruta GPS ni la ubicación); un amigo lo ingresa, corre la misma distancia y la app compara. Desafío de confianza, sin servidor | ✅ 2026-12-01 (rama `prueba/desafio`): código con comprobación, nombre editable, Compartir/Copiar, pegar el mensaje completo, recibidos (10), reto como fantasma a ritmo parejo, resultado en resumen, Historial y copia |
| 26 | Mis rutinas en modo guiado (un ejercicio a la vez, "Serie lista", descanso que pone la persona, por ejercicio o circuito, ¿Guardar esta sesión?) | ✅ 2026-11-24 (rama `prueba/rutinas2`) |
| 27 | Planeador de la semana: rutina por día en "Mi semana" y "Hoy toca" en Inicio con minutos promedio y Empezar | ✅ 2026-11-24 (rama `prueba/rutinas2`) |

## Hecho — rama `prueba/actividades` (2026-11-04). Sin merge ni push hasta que el usuario apruebe
- Pasos estimados (`// ---------- PASOS`, no se guardan): resumen GPS, "Tu actividad de hoy" e Historial
  ("≈ N pasos" en caminar/correr con distancia; un solo aviso si falta la estatura).
- Editar actividades (`// ---------- EDITAR ACTIVIDAD`, hoja `#editSheet`, barra `#undoBar` "Deshacer" 8 s).
  Campos nuevos `origDate` y `edited` (ver `docs/DATOS.md`); importación acepta ambos y no duplica.
- Pruebas hechas (navegador 390x844, localStorage restaurado): cada campo, GPS y a mano, km y mi,
  validaciones, Deshacer idéntico byte a byte, resto del historial idéntico, racha/Inicio, récords y logros
  se recalculan, copia vieja, y prueba obligatoria: 2 ediciones de fecha → `origDate` = la primera; importar
  la copia previa no duplica. Caché v17.

## Plan de la etapa 6b — Unidades (rama `prueba/unidades`, 2026-11-03)
- **Regla:** los datos se guardan SIEMPRE en kg y km (y ritmo en min/km). Solo se convierte al mostrar
  y al leer lo que la persona escribe. No se toca nada guardado en localStorage.
- Nuevo campo opcional `profile.units`: `'metric'` (km, kg; por defecto) o `'imperial'` (mi, lb).
  Sin el campo = métrico, así las copias de seguridad viejas siguen funcionando. La importación acepta `units`.
- Funciones de conversión en una sección nueva `// ---------- UNIDADES` de `js/app.js`.
- Pantallas: GPS (distancia y ritmo), resumen al terminar, historial y totales, carrera a mano,
  récords (ritmos), medidas (peso), IMC, logros (descripciones de distancia), metas (distancia y ritmo
  objetivo), Inicio (actividad de hoy), perfil (peso).
- Se mantienen en km a propósito: nombres de distancias de carrera (5 km, 10 km, media maratón),
  los splits por kilómetro y el aviso por voz en cada km. Medidas del cuerpo y estatura siguen en cm.
- Caché `sw.js` → v15. Pruebas en tamaño celular con km/kg y con mi/lb.

## Prioridad alta futura (2026-11-04)
| # | Proyecto | Estado |
|---|---|---|
| F4 | App nativa con Capacitor: pasos reales todo el día (Health Connect) + GPS con pantalla apagada (F4). Plan por etapas N0–N4 en `docs/NATIVA.md` | ⬜ (plan escrito 2026-11-05) |

## Futuro grande (cada uno es un proyecto; se planea aparte antes de empezar)
| # | Proyecto | Qué implica |
|---|---|---|
| F1 | **Cuentas y respaldo en la nube** | Servidor (ej. Firebase o Supabase), inicio de sesión. Base para todo lo siguiente. La copia manual deja de ser necesaria. |
| F2 | **Comunidad de amigos** | Elegir amigos y ver entre ustedes logros, rachas y metas. Requiere F1 y reglas de privacidad. |
| F6 | **Recordatorios** ("¡no pierdas tu racha!") con la app cerrada | Requiere servidor de notificaciones o app nativa. Incluye el aviso "Hoy toca: [rutina]" del planeador de la semana (ver docs/NATIVA.md). |
| F7 | **Carrera en vivo con amigos** | Ver la posición de los demás durante la carrera. Después de la app nativa (F4) y de servidor y cuentas (F1). Requiere permiso explícito, solo visible para invitados y borrado al terminar. |

Ver docs/privado/NEGOCIO.md (local)

## Reglas de la racha (implementadas)
- Un día cuenta si la suma de minutos de actividad ≥ mínimo (por defecto 20, configurable 10–60).
- Actividades que se cruzan en el tiempo se unen (no se cuentan dos veces).
- Días de descanso (máx. 3 por semana): no rompen la racha ni la suman.
- El día de hoy solo rompe la racha cuando termina.
- La actividad cuenta para el día en que **empezó**.

## Pruebas hechas (2026-11-02, navegador en tamaño celular)
Racha con datos cada 2 días = 1 · agregar ayer = 3 · cruce gimnasio+yoga = 40 min (no 60) ·
descanso mar/jue → racha 5 · tope 3 descansos · validación de duración y fecha futura ·
importar copia con bici y tipo inventado (bici se conserva, lo inventado se descarta, récords sin cambio) ·
recuperar caminata GPS a medias → guardada como caminata con 126 kcal.
Logros: al abrir por primera vez no se anuncian los que ya tenías · dos logros nuevos salen uno tras otro · contador "7 de 19".
