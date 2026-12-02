# DIARIO · Sistema Solar DAM

Diario de trabajo del equipo para la evaluación del **RA1** (Entornos de Desarrollo).
Cada sesión responde a lo que pide la guía: **qué hicimos** (y en qué fase del ciclo de vida estábamos), **qué nos frenó** y **qué mejoramos**.

Equipo: Dani (PO) · Jose Luis (SM) · Rafael Graciano (Dev) · Pablo García (Dev).
Repositorio: https://github.com/Apiii57/notas-dam

---

## Fases del ciclo de vida en nuestro proyecto

| Fase | Qué hicimos nosotros | Dónde se ve |
|---|---|---|
| **Análisis (requisitos)** | Elegir la idea, escribir las 6 historias de usuario y repartir roles | `README.md`, `PROGRESO.md` |
| **Diseño** | Decidir que todo va en un único `index.html`, dividir el código en bloques numerados y comprimir las escalas | `PROGRESO.md` (apartado "Cómo está hecho") |
| **Codificación** | Pedir una función pequeña a la IA y pegarla en su bloque (Pide → Pega) | `index.html`, commits |
| **Pruebas** | Abrir la página en Chrome y mirar que la consola no dé errores (Prueba) | Notas de cada día |
| **Despliegue / entrega** | `git commit` + `git push` a GitHub cuando algo funciona (Guarda) | Historial de Git |

Modelo de trabajo: **ágil, iterativo e incremental** (Scrum + Kanban), no en cascada. Cada micro-fase recorre las cinco fases en pequeño.

---

## Día 1 · 24/11/2026

**Fase:** análisis y preparación de herramientas.

**Qué hicimos**
- Repartimos roles: Dani PO, Jose Luis SM, Rafael y Pablo Dev.
- Primera idea: una calculadora de notas medias, con su primera pantalla.
- Creamos el tablero Kanban (`kanban.html`), el `README.md` y el `PROGRESO.md`.
- Instalamos Git y subimos el repositorio a GitHub.

**Qué nos frenó**
- Git no estaba instalado y hubo que prepararlo antes de poder guardar versiones. Por eso el Día 1 tiene varios commits seguidos de "PROGRESO" (Git instalado, repo subido).

**Qué mejoramos**
- Acordamos las reglas de equipo: `git pull` antes de empezar, no tocar la misma parte del archivo dos personas a la vez y máximo 1 tarea en HACIENDO por persona.

---

## Día 2 · 25 y 26/11/2026

**Fase:** análisis (nuevas historias), diseño, codificación y pruebas.

**Qué hicimos**
- El PO cambió la idea: de la calculadora de notas al **simulador 3D del sistema solar**. Se escribieron 6 historias de usuario nuevas.
- Rehicimos `index.html` con Three.js: Sol, 8 planetas, 22 lunas, cometas Halley y Encke, cinturón de asteroides, 10 naves y los modos de agujero negro y agujero blanco.
- Dividimos el código en bloques numerados (datos, física, ruido, diseños, shaders, escena, actualizar, cámara, arranque, agujero negro).
- Probamos en Chrome sin errores en la consola.
- Actualizamos README, Kanban y el CSV de Notion.

**Qué nos frenó**
- Cambiar de idea a mitad de proyecto obligó a rehacer historias, README y Kanban (y el repositorio ya se llamaba `notas-dam`, así que se quedó con ese nombre para no romper el enlace).
- Subimos archivos a mano desde la web de GitHub y se mezcló una copia antigua con la nueva. Se ve en el historial: varios commits "Delete…" y un "Merge" para arreglarlo.
- Se hizo mucho en un solo día y se quedaron tareas sin cerrar (probar en el móvil, añadir colaboradores, crear el tablero en Notion).

**Qué mejoramos**
- Desde entonces subimos **siempre con `git push`**, nunca a mano desde la web.
- Adoptamos la regla de la **pizza margarita**: primero algo sencillo que funcione y después mejoras pequeñas.

---

## Día 3 · 01/12/2026

**Fase:** diseño, codificación, pruebas y despliegue de una micro-fase completa.

**Qué hicimos**
- Daily Scrum al empezar (1 minuto por persona: qué hice, qué hago hoy, bloqueos).
- Micro-fase **Ceres** (planeta enano del cinturón de asteroides), en 3 cambios pequeños: sus datos en `PLANETAS`, su textura con la mancha de sal del cráter Occator y que la ficha diga "Planeta enano".
- Probada en Chrome sin errores y subida con el commit `v1: Ceres, planeta enano del cinturón de asteroides`.
- Escribimos el documento del proyecto.

**Qué nos frenó**
- Las tareas pendientes de días anteriores siguen sin cerrar (probar en móvil, colaboradores en GitHub, tablero de Notion).
- El Kanban se quedó desactualizado respecto a lo que realmente estaba hecho (Ceres, agujero blanco).

**Qué mejoramos**
- Cada tarea nueva es ahora una micro-fase con el ciclo **Pide → Pega → Prueba → Guarda**; así se prueba y se entiende cada cambio antes de seguir.
- Actualizamos el Kanban y el CSV para que reflejen el estado real.

---

## Reflexión del equipo

- Lo que mejor funcionó: las micro-fases pequeñas y probar siempre antes de hacer commit.
- Lo que peor funcionó: acumular tareas de organización (móvil, colaboradores) sin cerrarlas.
- Lo que haremos distinto: cerrar las tareas pendientes de equipo en la Daily antes de empezar nuevas funciones.
