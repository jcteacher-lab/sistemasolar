# Simulador del Sistema Solar

[![Licencia: GPL v3](https://img.shields.io/badge/Licencia-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)]()
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)]()
[![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-success)]()

Simulador interactivo del Sistema Solar en un único archivo HTML. Renderiza **122 cuerpos** —Sol, 8 planetas, 80 satélites, 5 planetas enanos, 4 objetos transneptunianos grandes, 6 asteroides, 4 centauros, 6 troyanos de Júpiter y 8 cometas— con **órbitas keplerianas reales** (elementos J2000), más dos **cinturones como aproximación física ligera**: 1 500 asteroides numerados reales y 1 200 objetos clásicos del cinturón de Kuiper, con sus elementos orbitales de la NASA/JPL. Incluye rastros de trayectoria, panel de datos físicos por cuerpo y control total de cámara (zoom, desplazamiento e inclinación). Arranca en la **fecha actual**. Diseñado para crecer: el motor soporta añadir asteroides, cometas o planetas enanos sin tocar el código de renderizado.
https://jcteacher-lab.github.io/sistemasolar/

Incluye una **guía de ejercicios académica en LaTeX** que usa el simulador como laboratorio virtual para aplicar las leyes de Kepler y la gravitación universal.

---

## Tabla de contenidos

1. [Características](#1-características)
2. [Instalación y ejecución](#2-instalación-y-ejecución)
3. [Estructura del repositorio](#3-estructura-del-repositorio)
4. [Controles](#4-controles)
5. [Arquitectura del código](#5-arquitectura-del-código)
6. [Modelo físico](#6-modelo-físico)
7. [Los cuerpos del simulador, explicados](#7-los-cuerpos-del-simulador-explicados)
8. [Cómo añadir nuevos astros](#8-cómo-añadir-nuevos-astros)
9. [Documentación académica](#9-documentación-académica)
10. [Roadmap](#10-roadmap)
11. [Limitaciones conocidas](#11-limitaciones-conocidas)
12. [Contribuir](#12-contribuir)
13. [Referencias](#13-referencias)
14. [Autor](#14-autor)
15. [Licencia](#15-licencia)
16. [Agradecimientos](#16-agradecimientos)
17. [Proyectos relacionados](#17-proyectos-relacionados)

---

## 1. Características

- **Órbitas reales** basadas en elementos keplerianos J2000 (`a`, `e`, `i`, `Ω`, `ϖ`, `L`, `P`) resueltos con la ecuación de Kepler.
- **122 cuerpos en el catálogo**: Sol, 8 planetas, 80 satélites (de la Luna y Fobos a las irregulares retrógradas de Júpiter, Saturno, Urano y Neptuno, Caronte, las lunas pequeñas de Plutón —Estigia, Nix, Cerbero, Hidra— y Disnomia), 5 planetas enanos IAU (Ceres, Plutón, Haumea, Makemake, Eris), 4 transneptunianos grandes (Orco, Quaoar, Gonggong, Sedna), 6 asteroides (Vesta, Palas, Higía, Juno, Eros, Bennu), 4 centauros (Quirón, Cariclo, Folo, Neso), 6 troyanos de Júpiter (Héctor, Agamenón, Aquiles, Patroclo, Néstor, Príamo) y 8 cometas (Halley, Encke, 67P, 19P, 81P, 9P, 103P, 29P).
- **Cinturón de asteroides con elementos reales** (no decoración visual): 1 500 asteroides numerados del cinturón principal, cada uno con sus elementos osculantes `[a, e, i, Ω, ϖ, L]` de la **NASA/JPL Small-Body Database** (época JD 2461200.5, 2026-06-09), propagados con el mismo motor kepleriano. La distribución real reproduce los **huecos de Kirkwood** (resonancias con Júpiter cerca de 2.50 y 2.82 UA).
- **Cinturón de Kuiper con elementos reales**: 1 200 objetos transneptunianos **clásicos** (muestra al azar con semilla fija de los 3 308 con `a` entre 42 y 47.5 UA, `e < 0.30`, perihelio `> 36` UA e `i ≤ 35°` en la SBDB, `sb-class=TNO`), misma capa de puntos y motor kepleriano, en tono hielo azulado. Casilla propia para mostrarlo u ocultarlo y entrada **🧊 Cinturón de Kuiper** en el buscador que encuadra ~52 UA.
- **Anillos planetarios con aproximación real** (no un dibujo fijo): los cuatro gigantes tienen anillos de **partículas keplerianas** —Saturno 2 635, Júpiter 720, Urano 920, Neptuno 630— cada una con periodo `P = 2π√(r³/GM)` según su distancia real al centro, así el borde interno gira más rápido que el externo (en Saturno: borde interno del anillo B ≈7.9 h, borde externo del A ≈14.3 h). Bandas con **radios reales en km** y densidad según su profundidad óptica aproximada (Saturno D/C/B/división de Cassini/A/F, con Cassini casi vacía; Júpiter halo/principal/Amaltea/Tebe; los anillos estrechos de Urano con ε dominante; Galle/Le Verrier/Lassell/Arago/Adams en Neptuno), en el **plano ecuatorial** de cada planeta con su inclinación axial real (Saturno 26.7°, Júpiter 3.1°, Urano 97.8°, Neptuno 28.3°), mitad trasera tras el disco y mitad delantera sobre él, con **sombra cilíndrica del planeta** sobre el anillo. Casilla **Anillos planetarios** y entradas **💍 Anillos de…** en 🔍 Localizar que encuadran cada sistema de cerca. Como el simulador es un mapa cenital, desde arriba los anillos se ven abiertos; con el control **Inclinación de vista** se aprecia la elipse.
- **Sondas interestelares con trayectorias reales**: las cinco sondas en trayectoria de escape —**Pioneer 10, Pioneer 11, Voyager 1, Voyager 2 y New Horizons**— con su recorrido desde el día siguiente al lanzamiento hasta su posición actual, desde vectores heliocéntricos de **NASA/JPL Horizons** (muestreo cada 10 días, simplificado con tolerancia de 0.005 UA para conservar las asistencias gravitatorias). Casilla **Sondas interestelares** apagada por defecto (cerca de la Tierra las cinco trayectorias se enciman con las órbitas planetarias); etiquetas al acercar el zoom y entradas **🛰** en 🔍 Localizar que centran y siguen cada sonda, con panel de lanzamiento, distancia al Sol y velocidad heliocéntrica. En fechas pasadas la trayectoria se dibuja solo hasta ese día; en fechas futuras se extrapola en línea recta con la velocidad Horizons más reciente.
- **Comparar planetas**: botón **🪐 Comparar planetas** (tecla `C`) con los 8 planetas lado a lado y **diámetros a escala entre sí** (nombre, diámetro en km y múltiplo de la Tierra), más los 5 planetas enanos a la misma escala. Pensado para clase: caben unos 11 Tierras en fila dentro de Júpiter.
- **Eventos del año**: el panel 📅 Fecha lista los **equinoccios, solsticios y el perihelio/afelio terrestres** del año de la simulación, calculados desde la órbita kepleriana de la Tierra del propio modelo (longitud eclíptica geocéntrica del Sol con corrección de precesión; distancia Tierra–Sol mínima/máxima). Clic en un evento salta a esa fecha, y el HUD muestra siempre el **próximo evento**. Aproximación didáctica: en 2026 el modelo da el solsticio de diciembre el 21 dic 20:45 UTC (almanaque: 20:50).
- **Elementos reales también en lunas y cuerpos menores**: satélites desde vectores de estado NASA/JPL Horizons en J2000 (inclinaciones respecto a la eclíptica: lunas de Saturno ≈27°, de Urano ≈98°, Tritón ≈130°); planetas enanos, transneptunianos, asteroides y cometas desde la Small-Body Database.
- **Arranca en la fecha actual** (antes en J2000) y la **fecha de la simulación se muestra siempre** en el HUD en español (p. ej. «📅 20 dic 2026 · 12:00 UTC»), actualizándose al correr o cambiar la velocidad. El HUD es **compacto** (máx. 360 px, ayuda en líneas cortas) y su detalle —escala, tamaños, ayuda y nota del modelo— se pliega con el botón **«?»**, dejando solo título y fecha; en móvil arranca plegado.
- **Motor jerárquico** Sol → planetas → lunas (posiciones relativas al cuerpo padre).
- **Rastros de trayectoria** con longitud limitada y desvanecimiento suave.
- **Panel de datos** por cuerpo seleccionado: masa, radio, semieje mayor, excentricidad, inclinación, periodo, distancia al primario, velocidad orbital (vis-viva) y aceleración gravitatoria.
- **Zoom profundo** (×0.03 hasta ×60 000): desde Eris/Sedna (alejando el zoom más allá del encuadre de ~70 UA) hasta la órbita de la Luna. En móvil, **pinza táctil** para zoom, arrastre con un dedo y **panel de datos inferior** sobre los controles.
- **Inclinación de vista** ajustable (0°–80°) para apreciar la tridimensionalidad de las órbitas; el seguimiento de un astro se mantiene centrado también al inclinar (la cámara sigue su altura fuera de la eclíptica).
- **Escala visible**: barra de escala dinámica y aviso de exageración de tamaños cuando se aplica.
- **Modo escala real** para comparar tamaños verdaderos.
- **Localizar y seguir un astro**: botón emergente **🔍 Localizar** (arriba a la derecha, tecla `L`) con buscador de los 122 cuerpos agrupados por tipo —también busca por cuerpo padre, p. ej. «saturno» lista sus lunas, y sin acentos—. Al elegir uno, la cámara lo centra con el zoom acorde a su órbita, queda resaltado con un anillo pulsante y el **seguimiento** lo mantiene centrado mientras corre la simulación; se sale con «✕ Dejar de seguir», «Vista general», arrastrando la vista o con `Esc`. El buscador incluye además **☄ Cinturón de asteroides** (encuadra ~3.8 UA), **🧊 Cinturón de Kuiper** (encuadra ~52 UA), los **💍 anillos** de los cuatro gigantes y las cinco **🛰 sondas interestelares**.
- **Etiquetas de asteroides en otro color**: los asteroides con nombre (Vesta, Palas, Higía, Juno, Eros, Bennu) y los demás cuerpos menores —centauros, troyanos de Júpiter y cometas— llevan una **etiqueta ámbar con rombo ◆**, distinta de la etiqueta pálida sin fondo de los planetas, para distinguirlos de un vistazo. Aparecen al acercar el zoom (la vista completa no se satura), respetan la casilla **Etiquetas** y el cuerpo seleccionado siempre se nombra. Los 1 500 puntos del cinturón siguen sin etiqueta. La leyenda «◆ etiqueta ámbar: asteroide / cuerpo menor» está en el HUD y en el buscador 🔍 Localizar, donde esos cuerpos también van en ámbar con rombo.
- **Ir a una fecha específica**: botón **📅 Fecha** junto a 🔍 Localizar (arriba a la derecha, tecla `F`) con selector de día, **«Ir a esta fecha»** y atajo **«Hoy»**. Al saltar, los 122 cuerpos y los dos cinturones (1 500 asteroides + 1 200 objetos de Kuiper) se pintan en su posición de ese día (misma aproximación kepleriana) y la simulación queda en **pausa** para verla con calma; con «▶ Reanudar» sigue corriendo desde ahí. Útil para un cumpleaños, una alineación o una fecha futura.
- **Presets de cámara**: sistema completo (~70 UA; Eris ~95 UA, Gonggong ~90 y Sedna ~83 quedan fuera en su posición actual y se ven alejando el zoom), transneptunianos (50 UA, cinturón de Kuiper), interiores, Tierra–Luna.
- **Sin dependencias**: HTML + CSS + JavaScript puro.
- **Guía de ejercicios en LaTeX** con marco teórico de Kepler y gravitación universal.

---

## 2. Instalación y ejecución

1. Descarga o copia el contenido del simulador en un archivo llamado `index.html`.
2. Ábrelo con doble clic en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
3. Listo. No requiere servidor web ni conexión a internet.

```bash
git clone https://github.com/jcteacher-lab/sistemasolar.git
cd sistemasolar
python3 -m http.server 8000
# Luego abre en tu navegador:
http://localhost:8000
```

---

## 3. Estructura del repositorio

```
sistemasolar/
├── README.md                          ← este archivo
├── LICENSE                            ← texto legal GNU GPL v3
├── index.html                         ← el simulador
├── Makefile                           ← compila todo (simulador + guía)
├── .gitignore                         ← exclusiones para Git
└── docs/
    ├── guia-ejercicios/
    │   ├── guia-ejercicios.tex        ← guía académica en LaTeX
    │   ├── Makefile                   ← compila solo la guía
    │   ├── bibliografia.bib           ← referencias BibTeX (opcional)
    │   └── README.md                  ← instrucciones de compilación
    └── capturas/
        └── .gitkeep                   ← placeholder de capturas
```

### Archivos principales

| Archivo | Descripción |
|---|---|
| `index.html` | Simulador completo, autocontenido. |
| `docs/guia-ejercicios/guia-ejercicios.tex` | Guía de ejercicios académica (portada, marco teórico, 6 bloques de ejercicios, apéndices, bibliografía). |
| `Makefile` | Compila el PDF de la guía y sirve el simulador localmente. |
| `LICENSE` | Texto legal completo de la GNU GPL v3. |

---

## 4. Controles

### Ratón / trackpad

| Acción | Resultado |
|---|---|
| Arrastrar | Desplazar la cámara |
| Rueda del ratón | Zoom hacia el cursor |
| Clic sobre un cuerpo | Seleccionar y ver sus datos |

### Táctil (móvil/tableta)

| Acción | Resultado |
|---|---|
| Arrastrar con un dedo | Desplazar la cámara |
| Pinza con dos dedos | Zoom centrado entre ambos |
| Toque sobre un cuerpo | Seleccionar y ver sus datos (panel inferior en móvil, sobre los controles) |

### Teclado

| Tecla | Acción |
|---|---|
| `Espacio` | Pausar / reanudar |
| `+` / `-` | Zoom in / zoom out al centro |
| `L` | Abrir el buscador **🔍 Localizar** |
| `F` | Abrir el selector **📅 Fecha** (con los eventos del año) |
| `C` | Abrir **🪐 Comparar planetas** |
| `Esc` | Cerrar buscador/fecha/comparar / deseleccionar y dejar de seguir |

### Botones de la interfaz

- **Sistema completo** — encuadra ~70 UA (Eris, Gonggong y Sedna quedan fuera hoy; aleja el zoom para verlos).
- **Transneptunianos** — encuadra 50 UA: cinturón de Kuiper (Plutón, Haumea, Makemake, Quaoar, Orco).
- **Interiores** — Mercurio a Marte.
- **Tierra–Luna** — zoom extremo al sistema Tierra–Luna con seguimiento activado.
- **Pausa / Reanudar** — control del flujo temporal.
- **Rastros** — muestra u oculta las trayectorias dibujadas.
- **Órbitas** — muestra u oculta las elipses de planetas y cuerpos mayores (las de lunas tienen su propia casilla, independiente).
- **Escala real** — desactiva la exageración de tamaños.
- **Velocidad del tiempo** — de 0 a 400 días simulados por segundo real.
- **Inclinación de vista** — de 0° (vista cenital) a 80° (casi lateral).
- **🔍 Localizar** — buscador emergente de los 122 astros (agrupados por tipo, con filtro al escribir) + el cinturón; al hacer clic en uno lo centra, lo resalta y activa el seguimiento. Con el seguimiento activo aparece abajo la barra «🎯 Siguiendo: …» con **✕ Dejar de seguir** y **Vista general**.
- **📅 Fecha** — selector emergente de día: **Ir a esta fecha** pinta todos los astros y los cinturones en su posición de ese día y deja la simulación en pausa; **Hoy** vuelve a la fecha actual. Incluye la lista de **eventos del año** (equinoccios, solsticios, perihelio/afelio terrestres; clic para saltar a cada uno, el próximo va resaltado). La fecha de la simulación y el próximo evento se ven siempre en el HUD (arriba a la izquierda).
- **🪐 Comparar planetas** — panel con los 8 planetas a escala de diámetro y los planetas enanos a la misma escala (las distancias no están a escala).
- **Seguir selección** — la cámara se centra en el cuerpo elegido (también se activa sola al localizar un astro).
- **Órbitas de lunas** — activa o desactiva las órbitas de los satélites.
- **Cinturón de asteroides** — muestra u oculta la capa de 1 500 asteroides reales.
- **Cinturón de Kuiper** — muestra u oculta la capa de 1 200 objetos clásicos reales (42–47.5 UA).
- **Anillos planetarios** — muestra u oculta los anillos de partículas de los cuatro gigantes (se resuelven al acercar el zoom; en 🔍 Localizar, «💍 Anillos de Saturno» los encuadra de cerca).
- **Sondas interestelares** — muestra u oculta las trayectorias reales Horizons de Pioneer 10/11, Voyager 1/2 y New Horizons (apagada por defecto; etiquetas al acercar; en 🔍 Localizar, cada **🛰** se centra y se sigue).
- **Etiquetas** — muestra u oculta los nombres; además se filtran según el zoom (planetas siempre; enanos/transneptunianos al acercar; asteroides y demás cuerpos menores más cerca, con **etiqueta ámbar y rombo ◆** distinta de la de los planetas; satélites en zoom profundo). El cuerpo seleccionado siempre se nombra, aunque las etiquetas estén apagadas.

---

## 5. Arquitectura del código

El archivo se divide en 11 secciones numeradas y comentadas:

| Sección | Contenido |
|---|---|
| 1. Constantes | Factores de conversión (UA, masas, GM, época J2000). |
| 2. Catálogo | Array `CATALOG` con todos los cuerpos. |
| 3. Utilidades orbitales | `solveKepler`, `relPos`, `orbitPoints`. |
| 4. Estado global | Cámara, tiempo, flags de visualización. |
| 5. Cámara y proyección | Transformación mundo→pantalla. |
| 6. Renderizado | `drawOrbits`, `drawTrails`, `drawBodies`, `drawScaleBar`. |
| 7. Bucle principal | Integración temporal + rastros + `requestAnimationFrame`. |
| 8. Panel de datos | Generación del HTML del panel. |
| 9. Interacción | Ratón, teclado y *picking*. |
| 10. Controles | Vinculación de botones y sliders. |
| 10b. Localizar y seguir | Buscador de astros, encuadre por tipo y seguimiento. |
| 10c. Ir a una fecha | Selector de día, salto temporal y fecha visible en el HUD. |
| 10d. Eventos y comparar | Equinoccios/solsticios/perihelio-afelio del modelo y comparación de tamaños. |
| 11. Arranque | `resize`, estrellas, primer frame. |

---

## 6. Modelo físico

### Posición orbital

Para cada cuerpo con elementos `(a, e, i, Ω, ϖ, L, P)` y tiempo `t` en días desde J2000:

1. **Anomalía media**: `M = L + n·t − ϖ` con `n = 2π / P`.
2. **Anomalía excéntrica** `E`: Newton-Raphson sobre `E − e·sin E = M`.
3. **Posición en el plano orbital**:
   - `x_v = a·(cos E − e)`
   - `y_v = a·√(1−e²)·sin E`
4. **Rotación por argumento del periastro** `ω = ϖ − Ω`.
5. **Rotación por inclinación** `i`.
6. **Rotación por ascensión del nodo** `Ω`.

### Datos derivados

- **Velocidad orbital** (vis-viva): `v = √(GM · (2/r − 1/a))`.
- **Aceleración gravitatoria**: `g = GM / r²`.
- **Escala de dibujo**: píxeles reales vs. dibujados, con factor de exageración.

---

## 7. Los cuerpos del simulador, explicados

El catálogo suma **122 cuerpos** con órbita, rastro, etiqueta y panel de datos propios, más **2 700 puntos** de los dos cinturones. Esta sección explica qué es cada grupo, qué cuerpos incluye y de dónde salen sus datos. Para ver cualquiera, usa el botón **🔍 Localizar** (tecla `L`): busca por nombre o por cuerpo padre.

### El Sol

La estrella central y raíz del motor jerárquico: todos los demás cuerpos orbitan alrededor de él (o de su planeta). Concentra el 99.86 % de la masa del Sistema Solar, por eso el modelo kepleriano —cada cuerpo sigue una elipse alrededor de su padre— es una buena aproximación didáctica.

### Los 8 planetas

Se dividen en **rocosos** (Mercurio, Venus, Tierra, Marte: pequeños, densos, cerca del Sol) y **gigantes** (Júpiter y Saturno, de gas; Urano y Neptuno, de hielo). Entre Marte y Júpiter está el cinturón de asteroides; más allá de Neptuno, el de Kuiper.

| Planeta | Distancia al Sol (UA) | Año (días terrestres) | Radio (km) | Qué lo distingue |
|---|---:|---:|---:|---|
| Mercurio | 0.387 | 88 | 2 440 | El más pequeño y rápido; la órbita más excéntrica de los ocho |
| Venus | 0.723 | 225 | 6 052 | Casi gemelo de la Tierra en tamaño; gira retrógrado y muy lento |
| Tierra | 1.000 | 365.25 | 6 371 | El único con vida conocida; su Luna es desproporcionadamente grande |
| Marte | 1.524 | 687 | 3 390 | El planeta rojo; tiene el volcán más alto (Monte Olimpo) |
| Júpiter | 5.203 | 4 333 | 69 911 | El gigante: 11 Tierras de diámetro, 318 masas terrestres |
| Saturno | 9.537 | 10 759 | 58 232 | Sus anillos de hielo; tan poco denso que flotaría en agua |
| Urano | 19.189 | 30 685 | 25 362 | Gira «tumbado»: su eje está inclinado ≈98° |
| Neptuno | 30.070 | 60 189 | 24 622 | El más lejano; los vientos más rápidos del Sistema Solar |

Con el botón **🪐 Comparar planetas** (tecla `C`) se ven lado a lado con los diámetros a escala entre sí.

### Planetas enanos (5)

Cuerpos redondos por su propia gravedad que no «limpiaron» su órbita de otros objetos, según la definición de la IAU (2006). El simulador incluye los cinco reconocidos oficialmente:

| Planeta enano | Distancia (UA) | Año | Dónde está |
|---|---:|---:|---|
| Ceres | 2.77 | 4.6 años | En el cinturón de asteroides; el mayor de sus cuerpos |
| Plutón | 39.59 | 249 años | En el cinturón de Kuiper, en resonancia 3:2 con Neptuno |
| Haumea | 43.06 | 283 años | Kuiper; gira tan rápido que tiene forma de balón de rugby |
| Makemake | 45.57 | 308 años | Kuiper; superficie rojiza de metano helado |
| Eris | 67.93 | 560 años | Disco disperso; su descubrimiento motivó reclasificar a Plutón |

### Objetos transneptunianos grandes (4)

Cuerpos helados más allá de Neptuno que aún no son planetas enanos oficiales, aunque varios probablemente lo sean: **Orco** (39.4 UA, también en resonancia 3:2, como un «anti-Plutón»), **Quaoar** (43.2 UA, con anillos propios), **Gonggong** (66.9 UA, órbita muy excéntrica) y **Sedna** (semieje de 543.7 UA y periodo de ≈12 700 años: hoy está a ≈83 UA, cerca de su perihelio, y se alejará hasta más de 900 UA; es de los objetos más distantes conocidos).

### Cinturón de asteroides: 6 con nombre + 1 500 puntos

Entre Marte y Júpiter (2.2–3.2 UA) orbitan millones de rocas, restos de un planeta que la gravedad de Júpiter no dejó formarse. El simulador dibuja **1 500 asteroides numerados reales** como capa de puntos —cada uno con sus elementos orbitales de la NASA/JPL— y seis de ellos además como cuerpos del catálogo con datos propios: **Vesta, Palas, Higía y Juno** (de los más grandes del cinturón) y dos cercanos a la Tierra, **Eros** y **Bennu** (este último, visitado por la misión OSIRIS-REx). Esos seis —y también los centauros, troyanos y cometas— se reconocen en el cielo por su **etiqueta ámbar con rombo ◆**, de otro color que la de los planetas; los 1 500 puntos del cinturón no llevan etiqueta. En la distribución real se notan los **huecos de Kirkwood**: zonas casi vacías cerca de 2.50 y 2.82 UA donde las resonancias con Júpiter expulsan a los asteroides.

### Cinturón de Kuiper: 1 200 puntos

Más allá de Neptuno (42–47.5 UA en esta muestra) se extiende un anillo de cuerpos helados, el «congelador» del Sistema Solar primitivo, de donde vienen muchos cometas de periodo corto. Se dibujan **1 200 objetos clásicos reales** con elementos de la NASA/JPL (sin plutinos ni objetos del disco disperso). Plutón, Haumea, Makemake, Orco y Quaoar viven dentro de este cinturón.

### Centauros (4)

Cuerpos con órbitas inestables entre Júpiter y Neptuno, a mitad de camino entre asteroide y cometa: **Quirón** (a veces muestra coma, como un cometa), **Cariclo** (el primero con anillos conocidos), **Folo** y **Neso**. Su vida en esa zona es corta a escala astronómica: los planetas gigantes acaban expulsándolos o empujándolos hacia el Sol.

### Troyanos de Júpiter (6)

Asteroides atrapados en los puntos de Lagrange L4 y L5 de Júpiter, 60° por delante y por detrás del planeta en su misma órbita. El simulador incluye **Héctor, Agamenón, Aquiles, Patroclo, Néstor y Príamo**, nombrados por héroes de la guerra de Troya.

### Cometas (8)

Núcleos de hielo y polvo en órbitas muy excéntricas; al acercarse al Sol subliman y forman la coma y las colas. Incluidos: **Halley** (periodo 76 años; vuelve en 2061), **Encke** (3.3 años, el periodo más corto conocido), **67P/Churyumov–Gerasimenko** (visitado por Rosetta), **19P/Borrelly, 81P/Wild 2, 9P/Tempel 1, 103P/Hartley 2** (todos visitados por sondas) y **29P/Schwassmann–Wachmann 1**, que estalla en erupciones periódicas lejos del Sol.

### Satélites: 80 lunas

Cada luna orbita alrededor de su planeta con elementos reales derivados de vectores de estado de NASA/JPL Horizons. Están las principales y muchas menores, incluidas irregulares retrógradas (capturadas, con órbitas inclinadas y en sentido contrario):

| Cuerpo padre | Lunas | Cuáles |
|---|---:|---|
| Tierra | 1 | Luna |
| Marte | 2 | Fobos, Deimos |
| Júpiter | 18 | Ío, Europa, Ganímedes, Calisto (las galileanas), Amaltea, Metis, Adrastea, Tebe, Himalia, Elara, Pasífae, Sinope, Lisitea, Carme, Ananké, Leda, Calírroe, Temisto |
| Saturno | 22 | Titán, Encélado, Rea, Jápeto, Mimas, Tetis, Dione, Hiperión, Febe, Pan, Atlas, Prometeo, Pandora, Epimeteo, Jano, Helene, Telesto, Calipso, Polideuces, Metone, Palene, Ante |
| Urano | 19 | Miranda, Ariel, Umbriel, Titania, Oberón, Cordelia, Ofelia, Bianca, Crésida, Desdémona, Julieta, Porcia, Rosalinda, Belinda, Puck, Calibán, Sicorax, Próspero, Setebos |
| Neptuno | 12 | Tritón (retrógrada, probablemente un objeto de Kuiper capturado), Proteo, Nereida, Náyade, Talasa, Despina, Galatea, Larisa, Hipocampo, Halimede, Sao, Neso |
| Plutón | 5 | Caronte (tan grande que ambos giran en torno a un punto entre los dos), Estigia, Nix, Cerbero, Hidra |
| Eris | 1 | Disnomia |

Detalles que vale la pena buscar con 🔍 Localizar: **Europa** y **Encélado** esconden océanos bajo el hielo; **Titán** tiene atmósfera densa y lagos de metano; **Ío** es el cuerpo más volcánico conocido; las lunas de Urano orbitan casi perpendiculares a la eclíptica porque el planeta gira tumbado.

### De dónde salen los datos: elementos reales NASA/JPL

Ninguna posición está inventada ni puesta «a ojo»:

- **Planetas**: elementos keplerianos J2000 de la NASA/JPL (*Approximate Positions of the Planets*).
- **Lunas**: elementos osculantes eclípticos derivados de vectores de estado de **NASA/JPL Horizons** en J2000 (por eso las inclinaciones del panel son respecto a la eclíptica: Saturno ≈27°, Urano ≈98°, Tritón ≈130°).
- **Sondas interestelares**: vectores de estado heliocéntricos eclípticos J2000 de **NASA/JPL Horizons** (Pioneer 10 `-23`, Pioneer 11 `-24`, Voyager 1 `-31`, Voyager 2 `-32`, New Horizons `-98`; centro Sol `500@10`), muestreados cada 10 días desde el día siguiente al lanzamiento hasta diciembre de 2026 y simplificados a 342 puntos con tolerancia de 0.005 UA.
- **Enanos, transneptunianos, asteroides, centauros, troyanos, cometas y los dos cinturones**: elementos osculantes de la **NASA/JPL Small-Body Database** (los 1 500 asteroides con época JD 2461200.5, 2026-06-09; Kuiper y cometas con la época propia de cada solución), con la longitud media propagada a J2000.

### Qué tan exacto es: una aproximación ligera, declarada

El motor mueve cada cuerpo sobre una **elipse kepleriana fija** alrededor de su padre: sin perturbaciones entre cuerpos, sin precesión y sin física N-cuerpos. Es la aproximación correcta para enseñar —las posiciones son buenas cerca de la época de los elementos y se degradan lejos de ella— pero **no son efemérides** de precisión. Otras simplificaciones honestas: los tamaños se exageran por defecto para que se vean (hay modo **Escala real**); los cinturones son muestras de objetos descubiertos, no la población total; algunas masas menores sin medición directa se estimaron con densidad supuesta (solo afecta al panel de datos); Caronte se dibuja respecto a Plutón y la fase de Disnomia es aproximada. El detalle completo está en [Limitaciones conocidas](#11-limitaciones-conocidas).

---

## 8. Cómo añadir nuevos astros

Añade entradas al array `CATALOG`:

```javascript
{
  id: 'ceres',
  name: 'Ceres',
  kind: 'Planeta enano',
  parent: 'sun',
  radius: 473,              // km
  mass: 9.3835e20,          // kg
  gm: 6.263e10,             // m³/s²
  color: '#9b8f7d',
  el: { a: 2.766, e: 0.0760, i: 10.594, om: 80.393, wbar: 73.597, L: 95.989 },
  P: 1681.63                // días
}
```

**Campos obligatorios:**

| Campo | Descripción |
|---|---|
| `id` | Identificador único (string). |
| `name` | Nombre para mostrar. |
| `kind` | Categoría (`Planeta`, `Satélite`, `Planeta enano`, …). |
| `parent` | `id` del cuerpo padre, o `null` si es raíz. |
| `radius` | Radio en km. |
| `mass` | Masa en kg. |
| `color` | Color CSS del cuerpo. |
| `el` | Elementos keplerianos (obligatorio si `parent ≠ null`). |
| `P` | Periodo orbital en días. |
| `gm` | Parámetro gravitacional estándar (m³/s²). |

>  Consulta el [README de la guía](docs/guia-ejercicios/README.md) para más detalles sobre el catálogo.

---

## 9. Documentación académica

El proyecto incluye una **guía de ejercicios académica en LaTeX** pensada para usar el simulador como laboratorio virtual en cursos de física, astronomía o mecánica celeste.

### Contenido de la guía

| Sección | Descripción |
|---|---|
| **Portada institucional** | Con datos del autor, institución, asignatura y fecha. |
| **Resumen y palabras clave** | Resumen ejecutivo del material didáctico. |
| **Presentación** | Objetivos de aprendizaje y cómo usar la guía. |
| **Marco teórico** | Leyes de Kepler (con deducción de la 3.ª ley desde Newton), gravitación universal, cantidades orbitales derivadas (vis-viva, aceleración, escape, densidad). |
| **Bloque 0** | Familiarización con el simulador. |
| **Bloque 1** | Tablas de datos de los 8 planetas (radio, masa, a, e, i, T, perihelio, afelio, v). |
| **Bloque 2** | Tablas de datos de las 16 lunas principales. |
| **Bloque 3** | Ejercicios de las tres leyes de Kepler, incluida la verificación numérica de T²/a³. |
| **Bloque 4** | Gravitación universal: fuerza, aceleración, gravedad superficial, velocidad de escape. |
| **Bloque 5** | Cantidades orbitales: vis-viva, comparación de velocidades, satélites artificiales. |
| **Bloque 6** | Proyecto final: añadir un astro al catálogo, investigación corta, pregunta abierta. |
| **Apéndices** | Constantes y fórmulas, datos de referencia para el docente, rúbrica de evaluación. |
| **Bibliografía** | 8 referencias (Kepler, Newton, NASA JPL, IAU, Vallado, Murray & Dermott). |

### Compilar la guía

#### Requisitos

- **TeX Live** (Linux/macOS) o **MiKTeX** (Windows), con los paquetes `babel-spanish`, `siunitx`, `tcolorbox`, `longtable`, `fancyhdr`, `hyperref`.
- **Overleaf** (alternativa sin instalación).

#### Compilación local

```bash
# Desde la raíz del proyecto
make guia

# O manualmente
cd docs/guia-ejercicios
pdflatex guia-ejercicios.tex
pdflatex guia-ejercicios.tex   # segunda pasada para referencias e índice
```

El PDF resultante queda en `docs/guia-ejercicios/guia-ejercicios.pdf`.

#### Compilación en Overleaf

1. Crea un proyecto vacío en <https://www.overleaf.com>.
2. Sube `docs/guia-ejercicios/guia-ejercicios.tex`.
3. Pulsa **Recompile**.

### Personalizar la guía

Busca el bloque **"DATOS DEL AUTOR"** al inicio de `guia-ejercicios.tex`:

```latex
\newcommand{\autor}{<<TU NOMBRE COMPLETO>>}
\newcommand{\institucion}{<<TU INSTITUCIÓN / UNIVERSIDAD>>}
\newcommand{\facultad}{<<FACULTAD / DEPARTAMENTO>>}
\newcommand{\asignatura}{<<ASIGNATURA / CURSO>>}
\newcommand{\profesor}{<<PROFESOR / TUTOR>>}
\newcommand{\correo}{<<tu.correo@institucion.edu>>}
\newcommand{\ciudad}{<<CIUDAD, PAÍS>>}
```

Sustituye cada `<<...>>` por tus datos.

---

## 10. Roadmap

- [x] Planetas del Sistema Solar con elementos J2000 reales.
- [x] Principales lunas de Marte, Júpiter, Saturno, Urano y Neptuno.
- [x] Rastros, panel de datos, zoom profundo, inclinación de vista.
- [x] Guía de ejercicios académica en LaTeX (Kepler, gravitación, tablas, rúbrica).
- [x] **Cinturón de asteroides** con 1 500 elementos orbitales reales (NASA/JPL SBDB).
- [x] **Planetas enanos y transneptunianos** (Ceres, Plutón, Eris, Makemake, Haumea, Orco, Quaoar, Gonggong, Sedna).
- [x] **Cometas** con alta excentricidad e inclinación (Halley, Encke, 67P, 19P, 81P, 9P, 103P, 29P).
- [x] **Más lunas menores** (80 satélites, incl. irregulares retrógradas y lunas pequeñas de Plutón), **centauros** (Quirón, Cariclo, Folo, Neso) y **troyanos de Júpiter** (Héctor, Agamenón, Aquiles, Patroclo, Néstor, Príamo), con elementos reales Horizons/SBDB.
- [x] Arranque en fecha actual, pinza táctil, panel de datos en móvil, etiquetas según zoom.
- [x] **Cinturón de Kuiper** como capa de puntos con elementos reales (1 200 objetos clásicos SBDB).
- [x] **Comparar planetas** a escala de diámetro y **eventos del año** (equinoccios, solsticios, perihelio/afelio) en el panel de fecha.
- [x] **Anillos planetarios** de los cuatro gigantes como partículas keplerianas por bandas reales.
- [x] **Sondas interestelares** (Pioneer 10/11, Voyager 1/2, New Horizons) con trayectorias reales NASA/JPL Horizons desde su lanzamiento.
- [ ] **Texturas** opcionales por planeta.
- [x] **Búsqueda** de cuerpos por nombre (botón 🔍 Localizar).
- [ ] **Persistencia** del estado de cámara en `localStorage`.
- [x] **Modo efemérides**: introducir una fecha y saltar a ella (botón 📅 Fecha; fecha de simulación siempre visible).
- [ ] **Versión en inglés** de la guía de ejercicios.

---

## 11. Limitaciones conocidas

- **Modelo kepleriano sin perturbaciones ni precesión** (declarado en el HUD): aproximación didáctica, no efemérides. Las posiciones se degradan lejos de la época de los elementos.
- **Cinturones**: muestras de 1 500 asteroides numerados y 1 200 objetos clásicos de Kuiper (sesgadas a objetos descubiertos/confirmados, no la población total; la de Kuiper excluye plutinos y disco disperso por criterio); precisión tal como entrega la API (a a 0.001 UA, ángulos a 0.01°; en Kuiper la época es la propia de cada solución SBDB). Ceres/Palas/Juno/Vesta aparecen también como punto del cinturón además de su cuerpo del catálogo.
- **Eventos**: fechas calculadas del modelo kepleriano con corrección de precesión; pueden diferir minutos u horas del almanaque (sin perturbaciones ni nutación).
- **Caronte y Disnomia**: Caronte usa la separación y el periodo del sistema Plutón–Caronte con la orientación de Horizons (el baricentro queda fuera del modelo); Disnomia no tiene efemérides en Horizons y su fase es aproximada.
- **Masas estimadas**: Sedna, la mayoría de cometas, centauros, troyanos y lunas menores sin GM publicado no tienen medición directa de masa; se estimó con densidad supuesta por tipo/sistema (declarada en los comentarios del catálogo) y solo afecta al panel de datos. El radio de Disnomia tiene incertidumbre publicada.
- **Escala de tamaños exagerada por defecto**: mínimo de 2.6 px para visibilidad. El HUD indica cuándo se aplica exageración.
- **Cálculo en CPU con Canvas 2D**: 122 cuerpos con órbita/rastro/etiqueta (etiquetas filtradas por zoom; satélites solo en zoom profundo) + 2 700 puntos de los cinturones y 4 905 partículas de anillos sin órbita, rastro ni etiqueta (los anillos solo se calculan cuando el planeta está en pantalla y el anillo se resuelve); fluido en equipos modestos.
- **Anillos**: aproximación ligera —partículas en órbitas circulares keplerianas por bandas de radios reales, sin colisiones, resonancias de borde ni estructura fina (sin anillo E/Febe de Saturno ni arcos longitudinales de Adams); la densidad por banda sigue la profundidad óptica aproximada, no un conteo real de partículas. Los radios se miden en radios planetarios sobre el disco dibujado: con «Escala real» es la escala verdadera y con el disco mínimo exagerado el anillo se exagera en la misma proporción.
- **Sondas interestelares**: la trayectoria empieza el día siguiente al lanzamiento (no en la plataforma) y está simplificada con tolerancia de 0.005 UA (≈750 000 km) sobre el muestreo Horizons de 10 días; entre puntos se interpola en línea recta y después de diciembre de 2026 se extrapola con la velocidad más reciente, sin perturbaciones futuras. El marcador es simbólico (rombo), no a escala.
- **Sin física N-cuerpos**: cada cuerpo sigue su órbita kepleriana alrededor de su padre sin influencia de otros.

---

## 12. Contribuir

Este proyecto es software libre bajo GPL v3 y **todas las contribuciones son bienvenidas**.

1. Haz *fork* del repositorio.
2. Crea una rama: `git checkout -b feature/cinturon-asteroides`.
3. Haz commit: `git commit -m "feat: añade cinturón de asteroides"`.
4. Haz push: `git push origin feature/cinturon-asteroides`.
5. Abre un *pull request*.

### Buenas prácticas

- Mantén el estilo del código (comentarios numerados por sección).
- Si añades cuerpos al `CATALOG`, documenta la fuente de los elementos orbitales.
- Si modificas el motor, actualiza esta documentación (`README.md`).
- Si modificas la guía, recompila el PDF antes de hacer commit.
- Al ser GPL v3, tus contribuciones se integrarán bajo la misma licencia.

### Ideas especialmente buscadas

- Catálogo completo de asteroides del cinturón principal.
- Anillos difusos (E de Saturno, Febe) y arcos de Adams con estructura longitudinal.
- Cálculo de perturbaciones de Júpiter sobre los asteroides.
- Migración del render a WebGL.
- Traducción de la guía al inglés, francés o portugués.

---

## 13. Referencias

- **Elementos orbitales planetarios (J2000)**: NASA JPL, *Approximate Positions of the Planets* — <https://ssd.jpl.nasa.gov/planets/approx_pos.html>
- **Cinturón y cuerpos menores (elementos osculantes)**: NASA/JPL Small-Body Database (SBDB) — <https://ssd.jpl.nasa.gov/tools/sbdb_lookup.html>
- **Satélites y sondas interestelares (vectores de estado J2000)**: NASA/JPL Horizons — <https://ssd.jpl.nasa.gov/horizons/>
- **Datos físicos de planetas y lunas**: NASA Planetary Fact Sheet — <https://nssdc.gsfc.nasa.gov/planetary/factsheet/>
- **Parámetros gravitacionales estándar (GM)**: IAU 2015 Resolution B3.
- **Ecuación de Kepler y órbitas elípticas**: Vallado, *Fundamentals of Astrodynamics*.

---

## 14. Autor

**MTI. Juan Carlos Santiago Sánchez**
- GitHub: [@jcteacher-lab](https://github.com/jcteacher-lab)
- Correo: juancarlos.santiago.cb161@dgeti.sems.gob.mx

## 15. Licencia

**Simulador del Sistema Solar**

Copyright (C) 2026

Este programa es **software libre**: puedes redistribuirlo y/o modificarlo bajo los términos de la **GNU General Public License** tal como la publica la Free Software Foundation, ya sea la **versión 3** de la Licencia, o (a tu elección) cualquier versión posterior.

Este programa se distribuye con la esperanza de que sea útil, pero **SIN NINGUNA GARANTÍA**; ni siquiera la garantía implícita de **COMERCIABILIDAD** o **IDONEIDAD PARA UN PROPÓSITO PARTICULAR**. Consulta la GNU General Public License para más detalles.

Deberías haber recibido una copia de la GNU General Public License junto con este programa. Si no es así, consulta <https://www.gnu.org/licenses/>.

### Resumen de la licencia

| | |
|---|---|
| **Licencia** | GNU General Public License v3.0 |
| **SPDX** | `GPL-3.0-or-later` |
| **Copyright** | (C) 2026 |
| **Texto legal completo** | [LICENSE](./LICENSE) · [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.txt) |

> **Importante**: para que el proyecto esté correctamente licenciado bajo GPL v3, además de este `README.md` debes incluir en la raíz del repositorio un archivo llamado `LICENSE` (sin extensión) con el texto legal completo. Puedes obtenerlo con:
>
> ```bash
> curl -o LICENSE https://www.gnu.org/licenses/gpl-3.0.txt
> ```

---

## 16. Agradecimientos

Inspirado en la larga tradición de simuladores orbitales abiertos (NASA Eyes on the Solar System, Solar System Scope, Orbit Simulator de PhET) y construido con la idea de que **cualquier persona pueda extenderlo añadiendo una línea al catálogo**.

La revisión y actualización de esta versión —revisión de código, ampliación del catálogo con datos NASA/JPL, cinturones de asteroides y de Kuiper con elementos reales, anillos planetarios de partículas keplerianas, trayectorias de sondas interestelares con datos Horizons y las funciones 🔍 Localizar, 📅 Fecha, comparar planetas y eventos del año— se realizó con apoyo de **Muse, asistente de IA de revisión**, bajo la dirección y criterio del autor.

## 17. Proyectos relacionados

- [Simulador de Tiro Parabólico](https://jcteacher-lab.github.io/tiroparabolico) —
  Simulador educativo de movimiento de proyectiles con Canvas 2D.
- [Analizador de parábolas](https://github.com/jcteacher-lab/analizadordeparabolas) —
  Herramienta didáctica para explorar la parábola: cambia a, h y k con deslizadores y observa cómo se traslada el vértice.
- [Graficador dinámico de parábolas](https://github.com/jcteacher-lab/Graficador_dinamico_parabolas) —
  Simulador educativo que construye la **gráfica y la ecuación de una parábola** a partir de sus elementos geométricos: **Vértice**, **Foco** y **Directriz**.

  > *"El Sistema Solar no es un lugar, es un proceso."* — Carl Sagan (paráfrasis)

---

**Hecho con ❤️ y con libertad — GPL v3 garantiza que seguirá siendo libre.**

