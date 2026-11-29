# AGENTS.md — instrucciones para asistentes de código (Codex y otros)

**Antes de hacer cualquier cosa, lee `CLAUDE.md` completo y síguelo.** Vale para cualquier asistente, no solo
para Claude: ahí están el mapa de archivos, cómo probar la app, cómo publicar y las reglas que no se rompen.
Después revisa `docs/` (sobre todo `docs/PLAN.md`, sección "PRÓXIMAS tareas", y `docs/DATOS.md`).
Responde siempre en español sencillo.

## Reglas clave (repetidas de CLAUDE.md; si algo choca, gana la más estricta)
1. **Trabaja siempre en una rama `prueba/...`** (por ejemplo `prueba/fantasma`). Nunca programes directo en `main`.
2. **Un commit por parte** de la tarea. Autor: `elbracho1503 <332559409+elbracho1503@users.noreply.github.com>`.
   Nunca uses un correo real: el repositorio es público.
3. **NUNCA hagas merge ni push sin la aprobación del usuario.** Ni a `main` ni a ninguna rama.
4. **Nunca reescribas historial**: nada de rebase, reset, amend ni push --force, ni siquiera en ramas de prueba.
   Para corregir algo, haz un commit nuevo.
5. **Nunca borres ni muevas archivos** sin dar antes la lista exacta y recibir la aprobación del usuario.
6. **No toques los datos guardados** (`localStorage`, IndexedDB) sin una migración segura: solo se agregan claves
   y campos, nunca se borran ni se renombran. Todo campo nuevo también debe aceptarse en la importación de copias
   (`// ---------- COPIA DE SEGURIDAD`). Detalle en `docs/DATOS.md`.
7. **Planes comerciales, precios, venta o estrategia de negocio nunca van a GitHub.** Solo en `docs/privado/`
   (ignorado por git).
8. **Si cambias la app** (`mirun.html`, `css/app.css`, `js/app.js` u otro archivo cacheado), **sube `CACHE_NAME`
   en `sw.js`** (una vez por rama). Un archivo nuevo también va en `FILES_TO_CACHE`.
9. **Prueba solo lo que cambia**, con datos ficticios, y deja el navegador como estaba (sin datos de prueba).
10. Sin scripts externos (la CSP solo permite código propio, Google Fonts y tiles de OpenStreetMap). Íconos = SVG
    en línea (Lucide), nunca emojis como íconos.
11. Trabajo incremental: no reconstruyas la app. Pide aprobación antes de cambios grandes.
12. Al terminar un cambio: actualiza el doc afectado y agrega una línea a `docs/CAMBIOS.md` con el costo aproximado
    en tokens, y dile ese costo al usuario.
13. La tarea **"animaciones de la mascota" está reservada para Claude Code**: no la empieces (ver `docs/PLAN.md`).

## Terminar cada respuesta
Antes de responder, revisa: ¿hice exactamente lo que se pidió, sin agregar cosas? ¿toqué archivos que no tenían que
ver? ¿hay algún riesgo? ¿probé de verdad? ¿respeté `CLAUDE.md`? Nunca digas "probado" o "funciona" si no lo
ejecutaste y viste el resultado; si no se pudo probar, escribe "NO PROBADO" y por qué.

**Termina cada respuesta con una línea:** `Autorrevisión: OK` o `Autorrevisión: <lo que no pude verificar o lo que me preocupa>`.

## PAQUETE PARA EL AUDITOR
El usuario revisa el trabajo con otro chat (el auditor), que solo ve lo que el usuario le pega.
Entrega el paquete cuando el usuario lo pida ("paquete para el auditor", "audita", "revisa lo que hiciste") o cuando
el cambio tenga riesgo (publicar o desplegar, borrar/mover/sobrescribir archivos, datos personales o sensibles,
claves o tokens, cambios en cómo se leen o escriben los datos guardados). Con riesgo, entrégalo sin que lo pida y
avisa: "Este cambio tiene riesgo, te dejo el paquete para el auditor."

Va al final de la respuesta, **en un único bloque de código** para copiarlo de una vez, con las **8 secciones**.
Pega la salida **REAL** de los comandos git (no la inventes ni la resumas). En este proyecto la sección 4 lleva
**el diff completo de `js/app.js`** (`git diff main..HEAD -- js/app.js`), además de lo que tenga riesgo en otros
archivos. Si pasa de ~300 líneas, pega completas las partes con riesgo, resume el resto e indica qué omitiste.

```
=== PAQUETE PARA EL AUDITOR ===
PROYECTO / RAMA / COMMIT: MiRun / <rama> / <hash corto o "sin commit">
1. LO QUE SE PIDIÓ: <fiel a la petición>
2. LO QUE HICE: <lista corta, en lenguaje sencillo; decisiones tomadas>
3. ARCHIVOS CAMBIADOS: <salida real de git status --short y git diff --stat main..HEAD>
4. CAMBIOS REALES: <diff completo de js/app.js: git diff main..HEAD -- js/app.js; y lo que tenga riesgo en otros archivos>
5. PRUEBAS: <comando + resultado real / NO PROBADO y por qué>
6. RIESGOS: <cada riesgo con archivo y línea, o "ninguno detectado">
7. DUDAS: <lo que no pude verificar, o "ninguna">
8. QUÉ DEBE PROBAR EL USUARIO: <pasos sencillos, primero en modo prueba>
=== FIN ===
```

Datos sensibles: el paquete sale de este PC hacia otro chat. Antes de entregarlo, reemplaza por `[OCULTO]` cualquier
dato personal o sensible, contraseña, token o clave, y avísalo en RIESGOS.

Si el usuario pega algo del auditor ("muéstrame el diff de X", "ejecuta tal prueba"), entrega solo eso, con la salida
real. Si el auditor señala un error, verifícalo: si tiene razón, corrígelo (commit nuevo) y entrega un paquete nuevo;
si crees que se equivoca, explícalo con evidencia (salida real, línea exacta).
