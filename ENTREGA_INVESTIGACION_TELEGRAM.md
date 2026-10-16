# 🔄 Entrega: investigación del retraso de Telegram

> Este archivo es para que lo lea el Claude que corre **en la VP3** y siga
> la investigación desde acá, sin que Luis tenga que volver a explicar
> nada. Se armó desde la notebook, donde no se puede probar todo porque
> hace falta un proceso elevado (UAC) de verdad para confirmar la última
> hipótesis.
>
> Cuando se resuelva, documentar en `CAMBIOS_RECIENTES.md` como siempre,
> y se puede borrar este archivo (es una entrega de trabajo, no
> documentación permanente).

---

## El síntoma que reportó Luis

Desde hace unos días, a **Luis, HER y ARI** (los tres por igual) les tarda
mucho el aviso de Telegram después de hacer un récord — a veces varios
minutos, aunque la lectura en vivo (v19) debería avisar casi al instante.

**Prueba cronometrada que se hizo con Luis:** jugó, hizo un récord real
(222.486.980 puntos), y se midió en vivo contra Supabase y Telegram.
Tardó **15 minutos y 16 segundos** en aparecer. Resultó que en el medio
Luis había apagado el VP3 (lo cual también dispara la sincronización al
cerrar) — así que ese caso puntual tiene una explicación parcial, pero
quedó un hallazgo de fondo que es el sospechoso real.

---

## Lo que se descartó (no perder tiempo revisando esto de nuevo)

- **Telegram en sí:** se mandó un mensaje de prueba directo a la API,
  respondió en menos de 1 segundo. El bot, el token y el grupo andan
  perfectos.
- **Volumen de mensajes / rate limit de Telegram:** solo 3 records en los
  últimos 2 días. No hay manera de que Telegram esté limitando por
  exceso de tráfico.
- **El código o el ZIP publicado desactualizados:** se comparó byte por
  byte el `MAQUINAS_VP3.zip` que sirve GitHub Pages contra el del
  repositorio — son idénticos. El actualizador sigue **activando** (no
  desactivando) la lectura en vivo.
- **El enganche de `core.vbs` faltante:** esto pareció ser el problema al
  principio (`REVISAR_VP3.bat` decía "la llamada dentro del timer: NO"),
  pero era un **bug del diagnóstico**, no del sistema real: el chequeo
  buscaba el nombre viejo de la llamada (`VP3EnVivo`), y v19 la renombró
  a `VP3EnVivoTick`. **Ya se corrigió** (ver más abajo) — confirmado con
  el reporte nuevo: `la llamada dentro del timer: SI (v19)`.
- **La lógica del mutex en sí:** se armó una prueba de carrera real (dos
  procesos intentando tomar el mismo mutex `Global\...` en el mismo
  instante, 160 veces en total, incluyendo con el namespace `Global\`
  real). **0 fallas de 160.** La lógica pura de "quién gana el mutex" es
  sólida.

---

## Lo que SÍ se confirmó: dos procesos corriendo a la vez

En la máquina de Luis (`DESKTOP-IDHCSN1`), `REVISAR_VP3.bat` (ya
corregido) mostró esto, **dos veces seguidas, con una actualización
completa en el medio**:

```
*** HAY 2 COPIAS CORRIENDO A LA VEZ (deberia ser 1) ***
  pid 4444  arranco: 10/16/2026 14:57:15
  pid 5600  arranco: 10/16/2026 14:57:15
```

Las dos arrancaron en el **mismo segundo exacto**. Luis confirmó por
captura del Administrador de Tareas que esto **no es una foto de
transición** (un proceso que está por cerrarse solo) — las dos copias
quedan corriendo sostenidas, una con uso de CPU activo.

Esto es casi seguro la causa de fondo del retraso: dos copias de
`subir_puntajes.exe` leyendo y escribiendo los mismos archivos
(`VP3_LIVE\*.nv`, `avisos_pendientes.json`, `vp3_script_log.txt`...) se
pueden pisar entre sí y confundir la detección de cambios.

---

## Correcciones ya publicadas (están en el repo y en el ZIP)

1. **`REVISAR_VP3.bat` reconoce el marcador v19.** Antes buscaba
   `"On Error Resume Next : VP3EnVivo"` (nombre viejo). Ahora reconoce
   `VP3EnVivoTick` con el número de versión capturado, con el patrón
   viejo como respaldo por compatibilidad.
2. **`REVISAR_VP3.bat` muestra la hora de arranque de cada proceso** si
   hay más de una copia de `subir_puntajes.exe` corriendo — así se puede
   saber si es un proceso viejo pegado o dos arrancando juntos.

Ambos cambios: commits recientes en `main` (buscar en `git log` los que
dicen "FIX: REVISAR_VP3.bat..." y "REVISAR_VP3.bat: muestra la hora de
arranque..."). Ya verificado que el ZIP publicado en GitHub Pages tiene
estos cambios.

---

## La hipótesis actual — SIN CONFIRMAR, necesita admin de verdad

**Control de Integridad Obligatorio de Windows (Mandatory Integrity
Control / UAC)**, que es una capa de seguridad **separada** de los
permisos normales (DACL).

### La teoría, paso a paso:

1. `ACTUALIZAR_VP3.bat` se auto-eleva con UAC (permisos de administrador)
   y, en su último paso, lanza el watchdog
   (`WATCHDOG_invisible.vbs` → `WATCHDOG_subir_puntajes.bat` →
   `WATCHDOG_supervisor.ps1` → `subir_puntajes.exe`).
2. Cuando un proceso **elevado** crea un objeto de Windows (como un
   mutex) **sin especificar nada en contra**, Windows le pone
   automáticamente una etiqueta de integridad **"Alta"**.
3. Ya se documentó antes (31-ago y 1-sep-2026, ver comentarios en
   `WATCHDOG_supervisor.ps1` y `subir_puntajes.py`) que **PinUP Popper
   tiene su propio arranque automático** configurado en su base de datos
   (`GlobalSettings.StartupBatch`), que lanza el mismo
   `WATCHDOG_invisible.vbs` — pero esa vez **sin admin** (integridad
   "Media", normal). Esto se confirmó en la máquina de **Her**.
4. Windows tiene una política por defecto llamada **"No Write Up"**: un
   proceso de integridad Media **no puede tomar acceso de escritura**
   sobre un objeto etiquetado como integridad Alta — **aunque la lista
   de permisos (DACL) diga "Todos: control total"**. Son dos capas de
   seguridad totalmente separadas.
5. El arreglo de agosto (`WorldSid` en la DACL, tanto en
   `WATCHDOG_supervisor.ps1` como en `subir_puntajes.py`) **solo cubrió
   la DACL**. Nunca tocó la etiqueta de integridad.
6. Si `CreateMutexW` falla por este motivo, el código de error que
   devuelve **no es 183** (`ERROR_ALREADY_EXISTS`) — probablemente sea
   `5` (`ERROR_ACCESS_DENIED`). El código actual, tanto en
   `subir_puntajes.py` como en `WATCHDOG_supervisor.ps1`, **solo chequea
   si el código es 183** para decidir "ya hay otra instancia, me cierro".
   Con cualquier otro código, el proceso sigue como si no hubiera
   ningún conflicto — **exactamente el bug que estamos viendo**.

### Por qué quedó sin confirmar desde la notebook:

Para reproducirlo hace falta un mutex REALMENTE creado por un proceso
elevado (UAC real), y desde la notebook eso dispara un cartel interactivo
que nadie puede apretar en una sesión no interactiva. Se intentó simular
poniéndole a mano una etiqueta "Alta" a un mutex desde un proceso normal
(sin elevar) — **falló** (`SetSecurityInfo` devolvió error 1299, parece
que hace falta ser realmente elevado para subir una etiqueta por encima
del propio nivel). Así que la teoría está bien fundada en cómo funciona
Windows (es comportamiento documentado, no es una suposición al aire),
pero falta la prueba empírica real.

---

## Qué hacer ahora, en orden

### 1. Confirmar la premisa (lo más rápido y lo primero)

Preguntarle a Luis: **¿usa PinUP Popper para abrir el VP3? ¿Tiene algo
configurado para que arranque solo con Windows?** Si la respuesta es
"no uso Popper" o "no tiene arranque automático", **toda esta hipótesis
se cae** y hay que buscar la causa en otro lado (revisar de nuevo
`cerrar_procesos_viejos.ps1`, ver si `ACTUALIZAR_VP3.bat` se está
corriendo dos veces por accidente, etc.).

Si la respuesta es "sí" — seguir con el paso 2.

### 2. Reproducir el escenario real, con permisos de verdad

Con acceso real a la máquina (esto es lo que la notebook no puede
hacer):

1. Cerrar todo (`cerrar_procesos_viejos.ps1` o reiniciar).
2. Correr `ACTUALIZAR_VP3.bat` (va a pedir UAC, elevado de verdad) y
   dejar que levante el watchdog.
3. Confirmar que el mutex `Global\VP3_SubirPuntajes_SingleInstance_Mutex`
   existe y está en manos del proceso elevado.
4. Simular el segundo camino: lanzar `WATCHDOG_invisible.vbs`
   **manualmente, SIN elevar** (doble click normal, sin "ejecutar como
   administrador").
5. Ver si aparece una segunda copia de `subir_puntajes.exe` corriendo.
   Si aparece, confirmado.

Si se puede, usar herramientas como `Process Explorer` (Sysinternals) o
un script en PowerShell que llame directo a `CreateMutex` para leer el
código de error exacto que devuelve el segundo intento, y confirmar que
es `5` y no `183`.

### 3. Si se confirma, el arreglo

Dos caminos posibles, no excluyentes:

**(a) Arreglar el chequeo de error** en los dos lugares
(`subir_puntajes.py` función `asegurar_instancia_unica`, y
`WATCHDOG_supervisor.ps1`): si el código de error es `5`
(`ACCESS_DENIED`) al intentar abrir/crear el mutex, tratarlo **también**
como "ya hay otra instancia" (no solo el 183), ya que en la práctica
significa lo mismo: alguien más ya es dueño del mutex y no lo podemos
tocar.

Esto es el arreglo más simple y de menor riesgo — no hace falta tocar
SACLs ni etiquetas de integridad, solo ampliar qué códigos de error se
interpretan como "ya hay otro corriendo".

**(b) Evitar el choque de integridad desde la raíz:** hacer que el
lanzamiento final de `ACTUALIZAR_VP3.bat` (el `start wscript.exe
WATCHDOG_invisible.vbs`) **no herede la elevación** — que arranque con
el token normal del usuario, igual que lo hace Popper. Así los dos
caminos SIEMPRE corren al mismo nivel y nunca se da el choque. Es más
robusto pero más difícil de implementar bien (requiere tomar el token de
`explorer.exe` o una tarea programada configurada para correr sin
privilegios elevados).

**Recomendación:** probar primero (a), que es rápido y de bajo riesgo.
Si por algún motivo no alcanza, ir por (b).

### 4. Antes de publicar — regla de siempre de este proyecto

**Testear antes de publicar.** Esto toca el mecanismo que evita procesos
duplicados en las tres máquinas de producción — no se publica sin probar
que: (1) de verdad arregla el caso con Popper + Actualizar en paralelo,
y (2) no rompe el caso normal (un solo camino de arranque, que es la
mayoría de los casos). Documentar en `CAMBIOS_RECIENTES.md` al terminar,
como con todo lo demás.

---

## Archivos relevantes para esta investigación

| Archivo | Qué tiene |
|---|---|
| `subir_puntajes.py` (función `asegurar_instancia_unica`, ~línea 87) | El mutex del lado del `.exe` |
| `WATCHDOG_supervisor.ps1` | El mutex del lado del watchdog (v6) |
| `cerrar_procesos_viejos.ps1` | Limpieza de procesos antes de actualizar |
| `ACTUALIZAR_VP3.bat` (línea ~293) | Dónde se lanza `WATCHDOG_invisible.vbs` al final |
| `MAQUINAS_VP3/WATCHDOG_invisible.vbs` | Primer eslabón de la cadena del watchdog |
| `WATCHDOG_subir_puntajes.bat` | Segundo eslabón, llama a `WATCHDOG_supervisor.ps1` |
| `REVISAR_VP3.bat` | El diagnóstico, ya corregido (ver arriba) |
