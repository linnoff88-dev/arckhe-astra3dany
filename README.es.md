# astra3dany â€” un mundo 3D para enseÃ±ar cualquier cosa

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![astra3dany](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**En vivo:** https://linnoff88-dev.github.io/ Â· **GuÃ­a de uso:** https://linnoff88-dev.github.io/

Un Â«mundo de aprendizajeÂ» en miniatura, en el navegador: tres estaciones, una mascota guÃ­a, un World Tour con ritmo y exploraciÃ³n libre.
Cada estaciÃ³n muestra **una idea en acciÃ³n** (antes â†’ despuÃ©s) con una tarjeta que explica quÃ© ves, quÃ© estÃ¡ pasando y quÃ© debes recordar.

El primer mundo enseÃ±a **Â«IA en el dÃ­a a dÃ­a: tres hÃ¡bitos que evitan problemasÂ»**, en portuguÃ©s, para adultos que empiezan a usar IA en el trabajo:

| # | EstaciÃ³n | HÃ¡bito | QuÃ© sucede |
|---|---|---|---|
| 01 | La puerta | Confirma antes de actuar | Una solicitud se bloquea y pasa a revisiÃ³n; la segunda supera la verificaciÃ³n, la puerta se abre y la acciÃ³n se ejecuta |
| 02 | Los cajones | Da contexto donde la IA lee | La tarjeta de instrucciones entra en el cajÃ³n del proyecto y los dos colegas quedan conectados |
| 03 | La verificaciÃ³n | Verifica la fuente | El formato pasa; la verificaciÃ³n corrige el total de 100 a 90 y deja la fecha pendiente |

Sigue la receta de la field guide **Build a Learning World** (Mark Kashef, comunidad Early AI Adopters): seis partes, ritmo de cÃ¡mara *llegar â†’ acercarse â†’ demostrar â†’ mantener*, tarjetas sincronizadas y checklist de aceptaciÃ³n. El material de estudio estÃ¡ en [`docs/`](docs/00-INDICE.md); la sÃ­ntesis en [`docs/05-sintese.md`](docs/05-sintese.md); el plan en [`PLANO.md`](PLANO.md); las evidencias de inspecciÃ³n en [`evidence/revisao.md`](evidence/revisao.md).

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

## InstalaciÃ³n

Requisitos previos:

- **Node.js 20 o posterior** (desarrollado y probado con Node 24.13) y **npm**.
- Un navegador con **WebGL2** (Chrome, Edge, Firefox, Safari 15+). No necesita una GPU dedicada, pero ayuda.
- No requiere backend, clave de API, base de datos ni Blender: el sitio es 100% estÃ¡tico.

```bash
git clone https://github.com/linnoff88-dev/astra3dany.git
cd astra3dany/game
npm ci                 # instala exactamente las versiones de package-lock (Vite 8.2.2, Babylon.js 9.25.0)
npm run dev            # servidor de desarrollo en http://127.0.0.1:43220
```

Otros comandos, siempre dentro de `game/`:

| Comando | QuÃ© hace |
|---|---|
| `npm test` | 7 pruebas de la timeline y los subtÃ­tulos del tour (`node --test`, sin navegador) |
| `npm run build` | genera el sitio estÃ¡tico en **`../app/`** (rutas relativas, se sirve desde cualquier carpeta) |
| `npm run preview` | sirve el build de `../app/` en http://127.0.0.1:43221 para inspeccionar lo que se publicarÃ¡ |

Sin internet, `npm run dev` funciona normalmente despuÃ©s de `npm ci`; ningÃºn asset proviene de una CDN.

## Uso

**Abrir:** https://linnoff88-dev.github.io/ (o `npm run dev`). Agrega `?diagnostics` a la URL para ver los fps, p95 y la resoluciÃ³n de render en una esquina del escenario.

**World Tour** (botÃ³n naranja): ~60 segundos guiados. Por estaciÃ³n: llegada (3 s) â†’ acercamiento (3 s) â†’ demostraciÃ³n (6 s) â†’ resultado estÃ¡tico (5 s); al final, el resumen con los tres hÃ¡bitos.
- *Pausar / Reanudar* congela la cÃ¡mara y la demostraciÃ³n (tambiÃ©n con la barra espaciadora o con el enlace Â«Pausar para leerÂ» de la tarjeta).
- *Reiniciar* vuelve al inicio; *0,75Ã— / 1Ã—* cambia la velocidad; *Salir* o `Esc` vuelve a la vista general.
- En escritorio, la tarjeta queda a la derecha y la escena se renderiza junto a ella; en el celular, la tarjeta queda abajo. La tarjeta nunca cubre la demostraciÃ³n.

**Explora a tu ritmo:** haz clic en un pedestal (o en los botones 01/02/03).
- *Ver de cerca y ejecutar* acerca la cÃ¡mara y ejecuta la demostraciÃ³n; *Repetir la demostraciÃ³n* la ejecuta de nuevo; *Vista amplia* aleja la cÃ¡mara; *PrÃ³xima estaciÃ³n* avanza; la tercera lleva al resumen.
- La frase de la tarjeta cambia junto con lo que sucede en la escena; en la estaciÃ³n 3, los valores (total y fecha) tambiÃ©n aparecen en texto.

**CÃ¡mara libre** (fuera del tour):

| AcciÃ³n | Mouse | Teclado | Touch |
|---|---|---|---|
| Orbitar | arrastrar | flechas | un dedo |
| Acercar / alejar | rueda, botones + y âˆ’ | `+` / `-` | pellizcar |
| Desplazar (pan) | shift + arrastrar, botÃ³n derecho o central | â€” | dos dedos |
| Volver al encuadre | botÃ³n *Reset* | `R` | botÃ³n *Reset* |

**Reducir movimiento:** respeta `prefers-reduced-motion` del sistema y se puede activar o desactivar en la parte superior. Cuando estÃ¡ activado, la cÃ¡mara salta directamente a cada posiciÃ³n en vez de animarse; las demostraciones continÃºan.

**Fuentes y crÃ©ditos:** enlace en el pie de la barra lateral.

## Cambiar el tema (enseÃ±ar otra cosa)

1. Edita **`game/src/mundo.config.js`**: tÃ­tulo, intro, pÃºblico, mascota y las tres estaciones (nombre, principio, explicaciÃ³n, secuencia, observaciones segÃºn el tiempo de la demo, takeaway, posiciones de cÃ¡mara). Todo el texto del sitio proviene de ahÃ­.
2. Si la mecÃ¡nica de una estaciÃ³n es diferente, crea un mÃ³dulo en `game/src/estacoes/` con la interfaz `{ reset(), update(demoTime), foco, pick }` y regÃ­stralo en `DEMOS` en `main.js`. Los tres mÃ³dulos existentes sirven de modelo: son metÃ¡foras fÃ­sicas que ya demostraron ser legibles en primer plano.
3. Ejecuta `npm test` (las pruebas leen el config: duraciÃ³n, pausas de 5 s, frases por fase) e inspecciona en el navegador: vista amplia, primer plano, demo, resultado, escritorio y celular.

Regla de la guÃ­a: *cambia el tema, mantÃ©n la receta*. Una estaciÃ³n = un principio = una metÃ¡fora fÃ­sica = un cambio visible.

## LÃ­mites conocidos

- **Mascota procedural.** Blender no estaba disponible en la mÃ¡quina de build (aarch64), asÃ­ que la mascota Any se genera mediante cÃ³digo (`game/src/mascote.js`). Para usar un asset de Blender, exporta un GLB a `game/public/assets/`, indica `mascote.glb` en el config y nombra las piernas `Perna1..4` (o `Leg1..4`) para que pueda caminar.
- **TamaÃ±o.** El bundle principal tiene ~5,8 MB (1,2 MB gzip) debido a Babylon.js; la primera carga en 4G tarda unos segundos. TodavÃ­a no hay code-splitting.
- **Rendimiento.** Solo se midiÃ³ en Chromium headless con WebGL por software (25â€“35 fps), lo que no representa un dispositivo real. En una GPU comÃºn se esperan 60 fps; en celulares antiguos, reduce `hardwareScalingLevel` en `main.js` o desactiva las sombras en `palco.js`.
- **No se probÃ³** en un dispositivo fÃ­sico, Safari o Firefox, ni con gestos tÃ¡ctiles reales (el pellizco solo se probÃ³ mediante cÃ³digo).
- **Sin audio, sin quiz, sin IA en vivo.** Las demostraciones son animaciones deterministas; la voz y la mÃºsica quedan para una prÃ³xima versiÃ³n.
- **Un solo idioma.** Textos en portuguÃ©s en el config; no hay i18n.
- **Accesibilidad parcial.** Se puede navegar por los botones y paneles con el teclado, y la tarjeta del tour tiene `aria-live`, pero la escena 3D no tiene una descripciÃ³n alternativa ademÃ¡s de las tarjetas.

## Publicar

`npm run build` genera `app/` (estÃ¡tico, rutas relativas). El repositorio se sirve mediante **GitHub Pages desde la raÃ­z de la rama `main`**, asÃ­ que basta con hacer commit de `app/` y `guia/` y hacer push:

- App: `https://linnoff88-dev.github.io/
- GuÃ­a: `https://linnoff88-dev.github.io/

TambiÃ©n funciona en Vercel, Netlify o Here.Now apuntando a la carpeta `app/`. Publica siempre el build que inspeccionaste con `npm run preview`.

## Estructura

```
app/                          build estÃ¡tico publicado (generado por npm run build)
guia/index.html               pÃ¡gina landing + guÃ­a de uso (GitHub Pages)
game/index.html               diseÃ±o, paneles y controles
game/src/main.js              engine, escena, mÃ¡quina de estados, tour, UI
game/src/mundo.config.js      DATOS del mundo (tema, estaciones, textos, cÃ¡mara)
game/src/tour.js              timeline y cues del World Tour (sin Babylon, probado)
game/src/palco.js             suelo, pedestales, luces, sombras, placas de texto
game/src/mascote.js           mascota procedural / cargador GLB
game/src/camera-controls.js   Ã³rbita, pan, zoom, teclado, touch
game/src/estacoes/*.js        las tres mecÃ¡nicas
game/tests/tour.test.mjs      7 pruebas de timing y narraciÃ³n
evidence/                     capturas de pantalla y revisiÃ³n de la inspecciÃ³n
docs/                         publicaciÃ³n, guÃ­a, prompt, transcripciÃ³n, sÃ­ntesis
```

## CrÃ©ditos

Receta, ritmo y checklist: [Build a Learning World](https://build-a-learning-world.markkashef.chatgpt.site/) y el repo [promptadvisers/early-ai-dopters](https://github.com/promptadvisers/early-ai-dopters), de Mark Kashef. Este proyecto vuelve a implementar la receta con un tema, textos, mascota y cÃ³digo propios. Licencia MIT.
