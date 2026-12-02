# PROGRESO · Sistema Solar DAM

Archivo para retomar el trabajo cada día. **Leedlo al empezar y actualizadlo al terminar.**

---

## Contexto del proyecto

- **Asignatura:** 1º DAM · Proyecto "De Cero a App Web: SCRUM + Kanban + IA + Git".
- **Regla de oro (la pizza margarita):** primero 1 pantalla sencilla que funcione y después mejoras en micro-fases. Nosotros dirigimos y la IA escribe el código.
- **Requisito:** la app tiene que funcionar en un único `index.html`, sin servidores ni bases de datos.
- **Desde el Día 2 la app es 3D** con la librería Three.js, que se carga de internet (CDN jsDelivr). Sin conexión sale un aviso.

## Equipo y roles

| Rol | Persona |
|---|---|
| Product Owner (PO): decide prioridades | Dani |
| Scrum Master (SM): tiempos, bloqueos y regla de 1 tarea en HACIENDO | Jose Luis |
| Dev | Rafael Graciano |
| Dev | Pablo García |

Todos somos Devs. Los roles se pueden cambiar si el grupo lo decide.

## Idea elegida: Simulador del Sistema Solar

> **Cambio de idea (25/11/2026):** la primera idea era una calculadora de notas medias. El PO decidió cambiarla por un simulador del sistema solar con las lunas de cada planeta, sus movimientos y cometas. El repositorio y la carpeta siguen llamándose `notas-dam` para no romper el enlace de GitHub.

Una página que muestra el Sol, los 8 planetas girando con sus periodos reales, las lunas principales de cada planeta y los cometas Halley y Encke. Se puede acelerar el tiempo, hacer zoom y pulsar cada astro para ver su ficha.

### Historias de usuario
1. Como estudiante, quiero ver el Sol y los planetas girando para entender cómo se mueve el sistema solar.
2. Como estudiante, quiero ver las lunas de cada planeta girando a su alrededor para saber cuántas tiene y cómo se mueven.
3. Como estudiante, quiero ver un cometa con su órbita alargada y su cola para entender en qué se diferencia de un planeta.
4. Como estudiante, quiero acelerar, parar o invertir el tiempo para ver movimientos que en la realidad tardan años.
5. Como estudiante, quiero pulsar en un astro y ver su ficha con datos reales para aprender sobre él.
6. Como estudiante, quiero hacer zoom y moverme por el mapa, también en el móvil, para verlo desde cualquier sitio.

## Archivos de la carpeta

| Archivo | Qué es |
|---|---|
| `index.html` | La app. Se abre con doble clic. |
| `kanban.html` | Tablero Kanban en HTML (plan B, solo guarda en el navegador de quien lo usa). |
| `kanban-notion.csv` | Tareas para importar en Notion y crear el tablero Kanban. |
| `README.md` | Presentación del proyecto y reglas de Git. |
| `Presentacion.html` | Presentación para clase (combinada con la versión visual de Graciano). Todas las imágenes van dentro. |
| `Documento del proyecto.pdf` | Documento del proyecto (14 páginas, con los planetas realistas). |
| `DIARIO.md` | Diario de cada sesión: qué hicimos, qué nos frenó y qué mejoramos. |
| `PROGRESO.md` | Este archivo: dónde estamos y qué toca. |

## Cómo está hecho `index.html` (para explicarlo en clase)

El código está dividido en 9 bloques numerados:

1. **Datos**: arrays `PLANETAS` y `COMETAS` con valores reales (periodos, diámetros, inclinaciones, órbitas). Para añadir una luna basta con una línea.
2. **Física**: `t` = días desde el 1/1/2000. Planetas y lunas: ángulo = inicial + 360° × t / periodo. Cometas y Nereida: **ecuación de Kepler** (`M = E − e·sen E`) resuelta con el método de Newton. `posicionOrbital` coloca cada punto en 3D según la inclinación y el nodo de su órbita.
3. **Ruido procedural**: ruido *simplex* 3D y `fbm` (varias capas de ruido) para crear superficies aleatorias pero naturales.
4. **Diseños**: una función por planeta y luna que decide el color de cada punto de la esfera (bandas, manchas, cráteres, casquetes…).
5. **Shaders** (programas de la tarjeta gráfica): superficie animada del Sol, brillo de las atmósferas y anillos con sombra.
6. **Escena 3D**: cámara, luz del Sol, estrellas y Vía Láctea, planetas, lunas, cometas (partículas) y cinturón de asteroides.
7. **Actualizar**: en cada fotograma se recalculan las posiciones según la fecha.
8. **Cámara y controles**: OrbitControls, viaje suave hasta el astro elegido y ficha de información.
9. **Arranque**: pantalla de carga, descarga de las fotos de la Tierra y la Luna, y bucle principal.
10. **Agujero negro TON 618**: un shader que lanza un rayo por píxel y lo curva paso a paso con la ecuación de la luz en la métrica de Schwarzschild (`aceleración = −1,5·h²·r/|r|⁵`, con el radio del horizonte = 1). Cuando el rayo cruza el plano del disco se suma el color del gas (temperatura según la distancia + efecto Doppler + corrimiento al rojo gravitatorio); si cae dentro del horizonte queda negro; si escapa, se pinta el fondo de estrellas.

11. **Agujero blanco** (dentro de la sección 10): el mismo shader con `uBlanco = 1`. Un agujero blanco es un agujero negro con el tiempo al revés: misma gravedad por fuera (los rayos se curvan igual), pero nada puede entrar y todo sale. Por eso los rayos que en el negro caían al horizonte aquí traen luz (núcleo brillante del tamaño de la sombra), el gas sale en espiral hacia fuera desde el mismo horizonte (sin hueco de la ISCO) y hay ondas de materia que se alejan. Botón "⚪ Agujero blanco" o `index.html#AgujeroBlanco`.

Las naves están en el array `SATELITES` y sus modelos 3D en `MODELOS` (hechos con cajas, cilindros y antenas).

**Escala:** distancia en pantalla = `30 + 75 × √(distancia en UA)`, y los planetas se dibujan mucho más grandes de lo real. Si no, no se vería nada.

---

## Estado del Día 1 (24/11/2026)

### ✅ Hecho
- Roles asignados (propuesta).
- Primera idea (calculadora de notas), primera pantalla, Kanban y README.
- Git instalado, repositorio creado y subido: https://github.com/Apiii57/notas-dam

## Estado del Día 2 (25/11/2026)

### ✅ Hecho
- **Cambio de idea:** simulador del sistema solar. Historias de usuario nuevas.
- `index.html` rehecho entero:
  - Sol y 8 planetas con periodos reales, en su posición aproximada de hoy.
  - 22 lunas: Luna; Fobos y Deimos; Ío, Europa, Ganímedes y Calisto; Mimas, Encélado, Tetis, Dione, Rea, Titán y Jápeto; Miranda, Ariel, Umbriel, Titania y Oberón (órbitas casi de canto por la inclinación de Urano); Proteo, Tritón (retrógrada) y Nereida (muy excéntrica).
  - Cometas Halley (retrógrado, 75 años) y Encke (3,3 años) con cola de polvo y cola de iones que apuntan en sentido contrario al Sol.
  - Controles: pausa, invertir el tiempo, velocidad, botón "Hoy", mostrar u ocultar órbitas, nombres y cometas.
  - Zoom con la rueda o pellizcando, arrastrar para moverse, clic en un astro para seguirlo y ver su ficha.
- README, Kanban (`kanban.html`) y CSV de Notion actualizados con las tareas nuevas.
- **Versión 3D profesional** con Three.js:
  - Tierra y Luna con fotos reales (nubes, brillo del océano, luces nocturnas); resto de planetas y lunas con texturas procedurales detalladas (desde el Día 4, casi todos los planetas usan fotos reales).
  - Sol animado con bloom, atmósferas, anillos de Saturno con sombra, anillos de Urano, ejes inclinados reales.
  - Colas de cometa con partículas, cinturón de asteroides, estrellas y Vía Láctea.
  - Cámara que viaja al astro, lo sigue y se coloca en su lado iluminado. Enlaces directos tipo `index.html#Saturno`.
  - Probada en Chrome: carga sin errores en la consola.
- **Naves y satélites**: ISS, Hubble, GPS, geoestacionario, James Webb (L2), MRO (Marte), Parker Solar Probe, Voyager 1 y 2 y New Horizons, con modelos 3D y fichas.
- **Modo agujero negro TON 618** con trazado de rayos relativista (sombra, anillo de fotones, disco doblado, Doppler, lente gravitacional, chorros opcionales). Botón arriba a la derecha.

- Quitada la sorpresa del eclipse (el susto).
- **Modo agujero blanco** con su ficha explicativa, probado en Chrome sin errores.

### ⏳ Pendiente
- [ ] **Confirmar en grupo** el cambio de idea y los roles.
- [ ] **Probar `index.html`** en el navegador del PC y en el móvil.
- [x] **Subir los cambios a GitHub** (`git add .`, `git commit`, `git push`).
- [x] ~~Crear el tablero en Notion~~: no hace falta (02/12/2026). El tablero del equipo es `kanban.html`.
- [ ] **Añadir colaboradores** en GitHub (Settings → Collaborators): Jose Luis, Rafael y Pablo.
- [ ] Los demás hacen `git clone https://github.com/Apiii57/notas-dam.git`.

## Estado del Día 3 (01/12/2026)

### ✅ Hecho
- Daily Scrum preparado (guion de 1 min por persona).
- **Micro-fase: Ceres** (planeta enano del cinturón de asteroides). Cambios en `index.html`:
  - Una entrada nueva en `PLANETAS` (entre Marte y Júpiter) con `enano: true` y datos reales.
  - Su textura en `DISENOS.Ceres`: roca con cráteres y la mancha brillante de sal del cráter Occator.
  - La ficha pone "Planeta enano" en vez de "Planeta".
  - Probado en Chrome: sin errores en la consola, se ve dentro del cinturón y la ficha sale bien. Enlace directo: `index.html#Ceres`.

## Estado del Día 4 (02/12/2026)

### ✅ Hecho
- **Presentación** rediseñada: estilo de informe técnico, capturas reales de la app y grafo real de Git.
- **Micro-fase: planetas más realistas**. Cambios en `index.html`:
  - Mercurio, Marte, Júpiter, Saturno, Urano y Neptuno usan **mapas reales** (fotos de Messenger, Viking, Cassini y Voyager montadas por Solar System Scope, CC BY 4.0). Se cargan desde jsDelivr con un commit fijo (`TEXTURAS_PLANETAS` y `FOTOS_PLANETAS`, bloque 1).
  - Nueva función `materialFoto` (bloque 6): en Mercurio y Marte la misma foto hace de relieve.
  - Venus sigue dibujada por código (su mapa real es el suelo visto por radar, pero desde fuera solo se ven nubes) y ahora tiene un color crema más suave, como en las fotos reales.
  - Si una foto no carga, se usa el dibujo por código de `DISENOS` (igual que con la Tierra).
  - Probado en Edge: sin errores en la consola; capturas de los 7 planetas revisadas.
- **Micro-fase: mejores diseños por código** (lo que no tiene foto). Cambios en `index.html`:
  - Bloque 3: funciones nuevas `crearLineas` e `intensidadLineas` (grietas en arco sobre la esfera).
  - Venus: nubes estiradas por el viento, con forma de "Y" tumbada, collar polar claro y vórtices en los polos.
  - Ío: calderas de lava de distintos tamaños con halo oscuro, lava caliente en algunas, anillos rojos de los penachos (como Pele), escarcha blanquecina y polos pardos.
  - Europa: grietas largas en arco (lineae), terreno caótico y la cara de atrás más rojiza.
  - Ganímedes (zonas oscuras antiguas, surcos y cráteres con rayos), Calisto (cuenca Valhalla con anillos), Titán (dunas bajo la niebla y capucha polar) y Tritón (piel de melón y casquete rosado con vetas de géiseres).
  - Bloque 5, brillo de las atmósferas: ahora es máximo sobre el borde del planeta y se apaga suave hacia fuera. Antes la capa se veía como un anillo con el borde cortado (sobre todo en Venus, Marte y Titán).
  - Probado en Chrome (capturas de Venus, Marte, Tierra, Neptuno, Ío, Europa y Titán): sin errores en la consola.
- **`Presentacion.html`**: la presentación anterior combinada con la de Graciano (portada con imagen, títulos en mayúsculas, fotos con esquinas cortadas y animaciones). Todas las imágenes van dentro del archivo.
- **`Documento del proyecto.pdf` rehecho**: 14 páginas con índice, los 8 planetas y Ceres renderizados con sus mapas reales, las 6 lunas dibujadas por código, funcionalidades y bloques al día, y el diario con el Día 4.

---

## Siguientes tareas (por prioridad)

1. **Probar en el móvil** y corregir lo que se vea mal.
2. **Planetas enanos**: ~~Ceres~~ ✅ · falta Plutón (con Caronte). Plutón tiene la órbita bastante elíptica (e = 0,25) e inclinada 17°, así que habrá que moverlo con la ecuación de Kepler, como los cometas.
3. **Modo escala real**: un botón para ver las distancias reales y darse cuenta de lo vacío que está el espacio.
4. **Versión sin internet**: guardar Three.js dentro de la carpeta para que funcione sin conexión.

Ideas para más adelante (solo si sobra tiempo): más cometas, rastro de la órbita al moverse, sonido, y un modo "quiz" con preguntas sobre los planetas.
