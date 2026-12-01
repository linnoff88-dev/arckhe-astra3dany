ï»¿# astra3dany ê¢â¬â un mundo 3D para enseêÂ±ar cualquier cosa

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![astra3dany](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra3dany/

**En vivo:** https://linnoff88-dev.github.io/arckhe-astra3dany/ êÂ· **GuêÂ­a de uso:** https://linnoff88-dev.github.io/arckhe-astra3dany/

Un êÂ«mundo de aprendizajeêÂ» en miniatura, en el navegador: tres estaciones, una mascota guêÂ­a, un World Tour con ritmo y exploraciêÂ³n libre.
Cada estaciêÂ³n muestra **una idea en acciêÂ³n** (antes ê¢â â despuêÂ©s) con una tarjeta que explica quêÂ© ves, quêÂ© estêÂ¡ pasando y quêÂ© debes recordar.

El primer mundo enseêÂ±a **êÂ«IA en el dêÂ­a a dêÂ­a: tres hêÂ¡bitos que evitan problemasêÂ»**, en portuguêÂ©s, para adultos que empiezan a usar IA en el trabajo:

| # | EstaciêÂ³n | HêÂ¡bito | QuêÂ© sucede |
|---|---|---|---|
| 01 | La puerta | Confirma antes de actuar | Una solicitud se bloquea y pasa a revisiêÂ³n; la segunda supera la verificaciêÂ³n, la puerta se abre y la acciêÂ³n se ejecuta |
| 02 | Los cajones | Da contexto donde la IA lee | La tarjeta de instrucciones entra en el cajêÂ³n del proyecto y los dos colegas quedan conectados |
| 03 | La verificaciêÂ³n | Verifica la fuente | El formato pasa; la verificaciêÂ³n corrige el total de 100 a 90 y deja la fecha pendiente |

Sigue la receta de la field guide **Build a Learning World** (Mark Kashef, comunidad Early AI Adopters): seis partes, ritmo de cêÂ¡mara *llegar ê¢â â acercarse ê¢â â demostrar ê¢â â mantener*, tarjetas sincronizadas y checklist de aceptaciêÂ³n. El material de estudio estêÂ¡ en [`docs/`](docs/00-INDICE.md); la sêÂ­ntesis en [`docs/05-sintese.md`](docs/05-sintese.md); el plan en [`PLANO.md`](PLANO.md); las evidencias de inspecciêÂ³n en [`evidence/revisao.md`](evidence/revisao.md).

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-astra3dany/

## InstalaciêÂ³n

Requisitos previos:

- **Node.js 20 o posterior** (desarrollado y probado con Node 24.13) y **npm**.
- Un navegador con **WebGL2** (Chrome, Edge, Firefox, Safari 15+). No necesita una GPU dedicada, pero ayuda.
- No requiere backend, clave de API, base de datos ni Blender: el sitio es 100% estêÂ¡tico.

```bash
git clone https://github.com/linnoff88-dev/arckhe-astra3dany.git
cd arckhe-astra3dany/game
npm ci                 # instala exactamente las versiones de package-lock (Vite 8.2.2, Babylon.js 9.25.0)
npm run dev            # servidor de desarrollo en http://127.0.0.1:43220
```

Otros comandos, siempre dentro de `game/`:

| Comando | QuêÂ© hace |
|---|---|
| `npm test` | 7 pruebas de la timeline y los subtêÂ­tulos del tour (`node --test`, sin navegador) |
| `npm run build` | genera el sitio estêÂ¡tico en **`../app/`** (rutas relativas, se sirve desde cualquier carpeta) |
| `npm run preview` | sirve el build de `../app/` en http://127.0.0.1:43221 para inspeccionar lo que se publicarêÂ¡ |

Sin internet, `npm run dev` funciona normalmente despuêÂ©s de `npm ci`; ningêÂºn asset proviene de una CDN.

## Uso

**Abrir:** https://linnoff88-dev.github.io/arckhe-astra3dany/ (o `npm run dev`). Agrega `?diagnostics` a la URL para ver los fps, p95 y la resoluciêÂ³n de render en una esquina del escenario.

**World Tour** (botêÂ³n naranja): ~60 segundos guiados. Por estaciêÂ³n: llegada (3 s) ê¢â â acercamiento (3 s) ê¢â â demostraciêÂ³n (6 s) ê¢â â resultado estêÂ¡tico (5 s); al final, el resumen con los tres hêÂ¡bitos.
- *Pausar / Reanudar* congela la cêÂ¡mara y la demostraciêÂ³n (tambiêÂ©n con la barra espaciadora o con el enlace êÂ«Pausar para leerêÂ» de la tarjeta).
- *Reiniciar* vuelve al inicio; *0,75êâ / 1êâ* cambia la velocidad; *Salir* o `Esc` vuelve a la vista general.
- En escritorio, la tarjeta queda a la derecha y la escena se renderiza junto a ella; en el celular, la tarjeta queda abajo. La tarjeta nunca cubre la demostraciêÂ³n.

**Explora a tu ritmo:** haz clic en un pedestal (o en los botones 01/02/03).
- *Ver de cerca y ejecutar* acerca la cêÂ¡mara y ejecuta la demostraciêÂ³n; *Repetir la demostraciêÂ³n* la ejecuta de nuevo; *Vista amplia* aleja la cêÂ¡mara; *PrêÂ³xima estaciêÂ³n* avanza; la tercera lleva al resumen.
- La frase de la tarjeta cambia junto con lo que sucede en la escena; en la estaciêÂ³n 3, los valores (total y fecha) tambiêÂ©n aparecen en texto.

**CêÂ¡mara libre** (fuera del tour):

| AcciêÂ³n | Mouse | Teclado | Touch |
|---|---|---|---|
| Orbitar | arrastrar | flechas | un dedo |
| Acercar / alejar | rueda, botones + y ê¢Ëâ | `+` / `-` | pellizcar |
| Desplazar (pan) | shift + arrastrar, botêÂ³n derecho o central | ê¢â¬â | dos dedos |
| Volver al encuadre | botêÂ³n *Reset* | `R` | botêÂ³n *Reset* |

**Reducir movimiento:** respeta `prefers-reduced-motion` del sistema y se puede activar o desactivar en la parte superior. Cuando estêÂ¡ activado, la cêÂ¡mara salta directamente a cada posiciêÂ³n en vez de animarse; las demostraciones continêÂºan.

**Fuentes y crêÂ©ditos:** enlace en el pie de la barra lateral.

## Cambiar el tema (enseêÂ±ar otra cosa)

1. Edita **`game/src/mundo.config.js`**: têÂ­tulo, intro, pêÂºblico, mascota y las tres estaciones (nombre, principio, explicaciêÂ³n, secuencia, observaciones segêÂºn el tiempo de la demo, takeaway, posiciones de cêÂ¡mara). Todo el texto del sitio proviene de ahêÂ­.
2. Si la mecêÂ¡nica de una estaciêÂ³n es diferente, crea un mêÂ³dulo en `game/src/estacoes/` con la interfaz `{ reset(), update(demoTime), foco, pick }` y regêÂ­stralo en `DEMOS` en `main.js`. Los tres mêÂ³dulos existentes sirven de modelo: son metêÂ¡foras fêÂ­sicas que ya demostraron ser legibles en primer plano.
3. Ejecuta `npm test` (las pruebas leen el config: duraciêÂ³n, pausas de 5 s, frases por fase) e inspecciona en el navegador: vista amplia, primer plano, demo, resultado, escritorio y celular.

Regla de la guêÂ­a: *cambia el tema, mantêÂ©n la receta*. Una estaciêÂ³n = un principio = una metêÂ¡fora fêÂ­sica = un cambio visible.

## LêÂ­mites conocidos

- **Mascota procedural.** Blender no estaba disponible en la mêÂ¡quina de build (aarch64), asêÂ­ que la mascota Any se genera mediante cêÂ³digo (`game/src/mascote.js`). Para usar un asset de Blender, exporta un GLB a `game/public/assets/`, indica `mascote.glb` en el config y nombra las piernas `Perna1..4` (o `Leg1..4`) para que pueda caminar.
- **TamaêÂ±o.** El bundle principal tiene ~5,8 MB (1,2 MB gzip) debido a Babylon.js; la primera carga en 4G tarda unos segundos. TodavêÂ­a no hay code-splitting.
- **Rendimiento.** Solo se midiêÂ³ en Chromium headless con WebGL por software (25ê¢â¬â35 fps), lo que no representa un dispositivo real. En una GPU comêÂºn se esperan 60 fps; en celulares antiguos, reduce `hardwareScalingLevel` en `main.js` o desactiva las sombras en `palco.js`.
- **No se probêÂ³** en un dispositivo fêÂ­sico, Safari o Firefox, ni con gestos têÂ¡ctiles reales (el pellizco solo se probêÂ³ mediante cêÂ³digo).
- **Sin audio, sin quiz, sin IA en vivo.** Las demostraciones son animaciones deterministas; la voz y la mêÂºsica quedan para una prêÂ³xima versiêÂ³n.
- **Un solo idioma.** Textos en portuguêÂ©s en el config; no hay i18n.
- **Accesibilidad parcial.** Se puede navegar por los botones y paneles con el teclado, y la tarjeta del tour tiene `aria-live`, pero la escena 3D no tiene una descripciêÂ³n alternativa ademêÂ¡s de las tarjetas.

## Publicar

`npm run build` genera `app/` (estêÂ¡tico, rutas relativas). El repositorio se sirve mediante **GitHub Pages desde la raêÂ­z de la rama `main`**, asêÂ­ que basta con hacer commit de `app/` y `guia/` y hacer push:

- App: `https://linnoff88-dev.github.io/arckhe-astra3dany/
- GuêÂ­a: `https://linnoff88-dev.github.io/arckhe-astra3dany/

TambiêÂ©n funciona en Vercel, Netlify o Here.Now apuntando a la carpeta `app/`. Publica siempre el build que inspeccionaste con `npm run preview`.

## Estructura

```
app/                          build estêÂ¡tico publicado (generado por npm run build)
guia/index.html               pêÂ¡gina landing + guêÂ­a de uso (GitHub Pages)
game/index.html               diseêÂ±o, paneles y controles
game/src/main.js              engine, escena, mêÂ¡quina de estados, tour, UI
game/src/mundo.config.js      DATOS del mundo (tema, estaciones, textos, cêÂ¡mara)
game/src/tour.js              timeline y cues del World Tour (sin Babylon, probado)
game/src/palco.js             suelo, pedestales, luces, sombras, placas de texto
game/src/mascote.js           mascota procedural / cargador GLB
game/src/camera-controls.js   êÂ³rbita, pan, zoom, teclado, touch
game/src/estacoes/*.js        las tres mecêÂ¡nicas
game/tests/tour.test.mjs      7 pruebas de timing y narraciêÂ³n
evidence/                     capturas de pantalla y revisiêÂ³n de la inspecciêÂ³n
docs/                         publicaciêÂ³n, guêÂ­a, prompt, transcripciêÂ³n, sêÂ­ntesis
```

## CrêÂ©ditos

Receta, ritmo y checklist: [Build a Learning World](https://build-a-learning-world.markkashef.chatgpt.site/) y el repo [promptadvisers/early-ai-dopters](https://github.com/promptadvisers/early-ai-dopters), de Mark Kashef. Este proyecto vuelve a implementar la receta con un tema, textos, mascota y cêÂ³digo propios. Licencia MIT.
