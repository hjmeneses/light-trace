# Light Trace

*An OBS filter for images and text: a line of light runs along every outline of the source.*

Filtro para **OBS Studio** que traza los contornos de una imagen o un texto y hace correr una línea de luz por cada uno, como el efecto Vegas de After Effects: cada letra tiene su propia luz, y los huecos (el de la A, la R o la O) también.

*[English below](#english)*

![Light Trace sobre el texto STREAMING: con la fuente visible, con la fuente atenuada y en modo eléctrico](images/light-trace.png)

<sub>Capturas del filtro en OBS sobre una fuente de texto: la luz a medio recorrido con la fuente visible, con la fuente atenuada, y con el temblor eléctrico. / Captures from OBS: halfway through with the source visible, with the source dimmed, and with electric jitter.</sub>

## Descarga e instalación

Descarga el último [release](https://github.com/hjmeneses/light-trace/releases/latest) (compilado para OBS 33):

- **Windows:** con OBS cerrado, descomprime el `.zip` en `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./light-trace-<versión>-x86_64-linux-gnu.deb`.
- **macOS:** instala el `.pkg`.

Luego, en una fuente de imagen o texto: **Filtros → + → Light Trace** (en español, **Trazo de luz**).

Para dispararlo con ▶ y mover el progreso sin abrir las propiedades, usa el dock [Shader Dock](https://github.com/hjmeneses/shader-dock) (nativo) o [Schnusky Shader Dock](https://github.com/hjmeneses/schnusky-shader-dock) (de navegador).

> ¿Solo quieres algo rápido sin instalar un plugin? [Schnusky Modern TV](https://github.com/hjmeneses/schnusky-modern-tv) tiene `trazo-de-luz.shader` para obs-shaderfilter. Este plugin es la versión completa: sigue cada contorno en orden, letra por letra y con sus huecos, en lugar de barrer la imagen.

## Cómo funciona

Un shader no puede recorrer un contorno en orden: cada píxel se calcula solo, sin saber de qué contorno es ni en qué punto de su recorrido está. Este filtro hace esa parte en la CPU:

1. Cuando la fuente cambia (otro texto, otra fuente, otro archivo, otro tamaño), la dibuja una vez en una textura y la copia a la memoria.
2. Traza los contornos cerrados con *marching squares*: cada letra, cada hueco, cada mancha.
3. Guarda cada contorno como una línea ordenada, con la posición de cada punto en su recorrido.
4. En cada cuadro dibuja cada contorno como una cinta fina (el núcleo) en una textura, la desenfoca para el resplandor y lo suma sobre la fuente. Cuesta poco: no se vuelve a trazar nada.

Funciona con fuentes de **imagen** y **texto** (GDI+ y FreeType). En otras fuentes deja pasar la imagen sin cambios, porque trazar un video en cada cuadro sería mucho más pesado.

## Propiedades

| Grupo | Propiedad | Qué hace |
|---|---|---|
| Animación | En bucle / Duración | La luz da vueltas sin parar; una vuelta dura lo indicado |
| Animación | Progreso | Sin bucle: de 0 % (no salió) a 100 % (ya recorrió todo), para animarlo desde fuera o desde el dock |
| Animación | Desfase entre contornos | Cada letra arranca un poco después que la anterior, de izquierda a derecha |
| Animación | Sentido | Horario o antihorario |
| Animación | Huecos | Al revés del exterior (sigue el borde de la tinta), en el mismo sentido, o sin luz |
| Animación | Punto de arranque | Dónde sale la luz en cada contorno; 0 es su punto más alto |
| Luz | Largo de la estela | Qué fracción del contorno queda encendida detrás de la cabeza |
| Luz | Contorno ya recorrido | Brillo tenue que deja la luz al pasar |
| Luz | Grosor del núcleo, color del núcleo | La línea brillante |
| Luz | Tamaño, fuerza y color del resplandor | El halo alrededor |
| Luz | Ampliar el lienzo | Agranda la fuente unos px por lado para que el halo no se corte |
| Temblor eléctrico | Parpadeo | La energía se corta y vuelve a tramos |
| Temblor eléctrico | Sacudida del núcleo, velocidad | El núcleo tiembla hacia los lados |
| Contornos | Contorno de | Transparencia (alfa) o brillo, para logos sobre fondo negro |
| Contornos | Umbral del contorno | Dónde se corta: más bajo engorda el contorno, más alto lo adelgaza |
| Contornos | Largo mínimo de un contorno | Ignora manchitas y ruido del suavizado |
| Contornos | Mostrar contornos trazados | Prueba: cada contorno de un color, de oscuro a claro en el sentido del recorrido |
| Contornos | Volver a trazar | Por si la fuente cambió y el filtro no se enteró |

## Compilar

Igual que la [plantilla oficial de plugins de OBS](https://github.com/obsproject/obs-plugintemplate): `cmake --preset windows-x64` y `cmake --build build_x64 --config RelWithDebInfo`. Las pruebas del trazador no necesitan OBS: `tests/test_contours.c` se compila solo con `src/contours.c`.

## macOS y Linux

El plugin se compila en CI para macOS y Ubuntu con cada cambio. Además, su efecto de GPU (`data/effects/light-trace.effect`) se revisó sin abrir OBS con la misma traducción a GLSL que hace OBS en macOS y Linux, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D: compila en los dos. La revisión encontró dos cosas que OpenGL no acepta (`[unroll]` y una conversión `(float)i`), que impedían cargar el efecto en macOS y Linux; están corregidas desde la versión 0.1.1. También se probó en OBS 33 real. El efecto carga sin errores en OpenGL y en Direct3D en Windows, y en OpenGL con Mesa en Ubuntu 26.04 (WSL). En ese Ubuntu el plugin se instaló con el `.deb` de la release, OBS lo cargó y en las capturas la luz recorre el contorno de un texto. Falta probarlo en una Mac; si algo se ve distinto ahí, abre un issue.

En Linux, el `.deb` instala en `/usr`, donde busca plugins el OBS del PPA de Ubuntu (`ppa:obsproject/obs-studio`). El `.deb` de OBS que se publica en GitHub instala en `/usr/local` y no busca en `/usr`. Con ese OBS, enlaza `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/light-trace.so` en `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` y `/usr/share/obs/obs-modules/plugins/light-trace` en `/usr/local/share/obs/obs-modules/plugins/`.

> **Nota:** hasta la versión 0.1.2, el `.deb` usa la carpeta anterior de OBS: en esas rutas, cambia `obs-modules/plugins` por `obs-plugins`. Las versiones siguientes usan la carpeta nueva y piden OBS 33 o más nuevo.

## Transparencia y uso de IA

Siguiendo las [directrices de recursos de OBS](https://obsproject.com/forum/resources/) y la [política de IA de OBS Studio](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **Asistencia de IA:** Este plugin se desarrolló con apoyo de asistentes de programación de IA para la implementación en C (trazador *marching squares* y filtro GPU), las pruebas, el CI multiplataforma y la documentación, bajo dirección, revisión y pruebas del autor.
- **Verificación y pruebas:** Incluye pruebas unitarias independientes del trazador de contornos (`tests/test_contours.c`), compilación en CI para Windows, macOS y Ubuntu, y pruebas en vivo en OBS Studio 33.

---

## English

A filter for **OBS Studio** that traces the outlines of an image or a text and runs a line of light along each one, like the Vegas effect in After Effects: every letter has its own light, and so do the holes (the one in A, R or O).

![Light Trace on the text STREAMING: with the source visible, with the source dimmed and in electric mode](images/light-trace.png)

<sub>Captures of the filter in OBS on a text source: the light halfway through with the source visible, with the source dimmed, and with electric jitter.</sub>

### Download and install

Download the latest [release](https://github.com/hjmeneses/light-trace/releases/latest) (built for OBS 33):

- **Windows:** with OBS closed, unzip the `.zip` into `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./light-trace-<version>-x86_64-linux-gnu.deb`.
- **macOS:** install the `.pkg`.

Then, on an image or text source: **Filters → + → Light Trace** (in Spanish, **Trazo de luz**).

To fire it with ▶ and move the progress without opening the properties, use the [Shader Dock](https://github.com/hjmeneses/shader-dock) (native) or [Schnusky Shader Dock](https://github.com/hjmeneses/schnusky-shader-dock) (browser) dock.

> Just want something quick without installing a plugin? [Schnusky Modern TV](https://github.com/hjmeneses/schnusky-modern-tv) has `en/light-trace.shader` for obs-shaderfilter. This plugin is the full version: it follows each outline in order, letter by letter and with its holes, instead of sweeping the image.

### How it works

A shader cannot walk an outline in order: each pixel is computed on its own, without knowing which outline it belongs to or where along its path it is. This filter does that part on the CPU:

1. When the source changes (another text, font, file or size), it renders it once into a texture and copies it to memory.
2. It traces the closed outlines with *marching squares*: each letter, each hole, each speck.
3. It keeps each outline as an ordered line, with the position of every point along its path.
4. Every frame it draws each outline as a thin ribbon (the core) into a texture, blurs it for the glow and adds it over the source. It is cheap: nothing is traced again.

It works with **image** and **text** sources (GDI+ and FreeType). On other sources it passes the image through unchanged, because tracing a video every frame would be much heavier.

### Properties

| Group | Property | What it does |
|---|---|---|
| Animation | Loop / Duration of one lap | The light keeps going around; one lap lasts the time set |
| Animation | Progress | Without loop: from 0 % (it has not started) to 100 % (it has gone over everything), to animate it from outside or from the dock |
| Animation | Delay between outlines | Each letter starts a little after the previous one, from left to right |
| Animation | Direction | Clockwise or counterclockwise |
| Animation | Holes | Opposite to the outside (follows the ink edge), in the same direction, or no light |
| Animation | Start point | Where the light starts on each outline; 0 is its highest point |
| Light | Trail length | What fraction of the outline stays lit behind the head |
| Light | Already traced outline | Faint glow the light leaves as it passes |
| Light | Core width, core colour | The bright line |
| Light | Glow size, strength and colour | The halo around it |
| Light | Expand canvas for the glow | Grows the source a few px on each side so the halo is not cut off |
| Electric jitter | Flicker | The energy drops out and comes back in stretches |
| Electric jitter | Core shake, jitter speed | The core trembles sideways |
| Outlines | Outline from | Transparency (alpha) or brightness, for logos on black |
| Outlines | Outline threshold | Where it is cut: lower fattens the outline, higher thins it |
| Outlines | Minimum outline length | Ignores specks and anti-aliasing noise |
| Outlines | Show traced outlines | Test: each outline in its own colour, from dark to light in the direction of travel |
| Outlines | Trace again | In case the source changed and the filter did not notice |

### Build

Like the official [OBS plugin template](https://github.com/obsproject/obs-plugintemplate): `cmake --preset windows-x64` and `cmake --build build_x64 --config RelWithDebInfo`. The tracer tests do not need OBS: `tests/test_contours.c` builds with `src/contours.c` alone.

### macOS and Linux

The plugin is built in CI for macOS and Ubuntu on every change. Its GPU effect (`data/effects/light-trace.effect`) was also checked without opening OBS, using the same GLSL translation OBS performs on macOS and Linux and compiling the result with glslang (the OpenGL reference compiler), as well as with the Direct3D compiler: it compiles on both. The check found two things OpenGL rejects (`[unroll]` and a `(float)i` cast) that kept the effect from loading on macOS and Linux; they are fixed as of version 0.1.1. It was also tried in real OBS 33. The effect loads without errors on OpenGL and Direct3D on Windows, and on OpenGL with Mesa on Ubuntu 26.04 (WSL). On that Ubuntu the plugin was installed from the release `.deb`, OBS loaded it, and in the captures the light runs along the outline of a text. It still needs a try on a Mac; if something looks different there, please open an issue.

On Linux, the `.deb` installs to `/usr`, where the OBS from the Ubuntu PPA (`ppa:obsproject/obs-studio`) looks for plugins. The OBS `.deb` published on GitHub installs to `/usr/local` and does not look in `/usr`. With that OBS, link `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/light-trace.so` into `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` and `/usr/share/obs/obs-modules/plugins/light-trace` into `/usr/local/share/obs/obs-modules/plugins/`.

> **Note:** up to version 0.1.2, the `.deb` uses the previous OBS folder: in those paths, replace `obs-modules/plugins` with `obs-plugins`. Later versions use the new folder and require OBS 33 or newer.

### Development Transparency & AI Disclosure

In compliance with the [OBS Project Resource Guidelines](https://obsproject.com/forum/resources/) and the [OBS AI/Machine Learning Policy](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **AI Assistance:** This plugin was developed with the assistance of AI coding tools for C implementation (marching squares contour tracer and GPU filter), tests, cross-platform CI, and documentation, under the author's direction, review, and testing.
- **Verification & Testing:** Includes standalone unit tests for the contour tracer (`tests/test_contours.c`), automated CI builds for Windows, macOS, and Ubuntu, and live testing in OBS Studio 33.

## License

GPL-2.0-or-later
