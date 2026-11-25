# astra3dany ê¢â¬â um mundo 3D pra ensinar qualquer coisa

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![astra3dany](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**Ao vivo:** https://linnoff88-dev.github.io/ êÂ· **Guia de uso:** https://linnoff88-dev.github.io/

Um "mundo de aprendizagem" em miniatura, no browser: trêÂªs estaêÂ§êÂµes, um mascote-guia, um World Tour ritmado e exploraêÂ§êÂ£o livre.
Cada estaêÂ§êÂ£o mostra **uma ideia acontecendo** (antes ê¢â â depois) com um card que explica o que vocêÂª vêÂª, o que estêÂ¡ acontecendo e o que lembrar.

O primeiro mundo ensina **"IA no dia a dia: trêÂªs hêÂ¡bitos que evitam problemas"**, em portuguêÂªs, pra adultos que comeêÂ§am a usar IA no trabalho:

| # | EstaêÂ§êÂ£o | HêÂ¡bito | O que acontece |
|---|---|---|---|
| 01 | O portêÂ£o | Confirme antes de agir | Um pedido êÂ© barrado e vai pra revisêÂ£o; o segundo passa na checagem, o portêÂ£o abre e a aêÂ§êÂ£o roda |
| 02 | As gavetas | DêÂª contexto onde a IA lêÂª | O card de instruêÂ§êÂµes entra na gaveta do projeto e os dois colegas ficam conectados |
| 03 | A conferêÂªncia | Confira a fonte | O formato passa; a conferêÂªncia corrige o total de 100 pra 90 e deixa a data em aberto |

Segue a receita do field guide **Build a Learning World** (Mark Kashef, comunidade Early AI Adopters): seis partes, ritmo de cêÂ¢mera *chegar ê¢â â aproximar ê¢â â demonstrar ê¢â â segurar*, cards sincronizados e checklist de aceite. O material de estudo estêÂ¡ em [`docs/`](docs/00-INDICE.md); a sêÂ­ntese em [`docs/05-sintese.md`](docs/05-sintese.md); o plano em [`PLANO.md`](PLANO.md); as evidêÂªncias de inspeêÂ§êÂ£o em [`evidence/revisao.md`](evidence/revisao.md).

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## InstalaêÂ§êÂ£o

PrêÂ©-requisitos:

- **Node.js 20 ou mais novo** (desenvolvido e testado com Node 24.13) e **npm**.
- Um browser com **WebGL2** (Chrome, Edge, Firefox, Safari 15+). NêÂ£o precisa de GPU dedicada, mas ajuda.
- Nada de backend, chave de API, banco ou Blender: o site êÂ© 100% estêÂ¡tico.

```bash
git clone https://github.com/linnoff88-dev/astra3dany.git
cd astra3dany/game
npm ci                 # instala exatamente as versêÂµes do package-lock (Vite 8.2.2, Babylon.js 9.25.0)
npm run dev            # servidor de desenvolvimento em http://127.0.0.1:43220
```

Outros comandos, sempre dentro de `game/`:

| Comando | O que faz |
|---|---|
| `npm test` | 7 testes do timeline e das legendas do tour (`node --test`, sem browser) |
| `npm run build` | gera o site estêÂ¡tico em **`../app/`** (caminhos relativos, serve de qualquer pasta) |
| `npm run preview` | serve o build de `../app/` em http://127.0.0.1:43221 pra inspecionar o que vai pro ar |

Sem internet o `npm run dev` funciona normalmente depois do `npm ci`; nenhum asset vem de CDN.

## Uso

**Abrir:** https://linnoff88-dev.github.io/ (ou o `npm run dev`). Acrescente `?diagnostics` êÂ  URL pra ver fps, p95 e resoluêÂ§êÂ£o de render no canto do palco.

**World Tour** (botêÂ£o laranja): ~60 segundos guiados. Por estaêÂ§êÂ£o: chegada (3 s) ê¢â â aproximaêÂ§êÂ£o (3 s) ê¢â â demonstraêÂ§êÂ£o (6 s) ê¢â â resultado parado (5 s); no fim, o recap com os trêÂªs hêÂ¡bitos.
- *Pausar / Retomar* congela cêÂ¢mera e demonstraêÂ§êÂ£o (tambêÂ©m pela barra de espaêÂ§o ou pelo link "Pausar pra ler" no card).
- *Reiniciar* volta ao inêÂ­cio; *0,75êâ / 1êâ* muda a velocidade; *Sair* ou `Esc` volta pra visêÂ£o geral.
- No desktop o card fica êÂ  direita e a cena êÂ© renderizada ao lado dele; no celular o card fica embaixo. O card nunca cobre a demonstraêÂ§êÂ£o.

**Explorar no seu ritmo:** clique num pedestal (ou nos botêÂµes 01/02/03).
- *Ver de perto e rodar* aproxima a cêÂ¢mera e roda a demonstraêÂ§êÂ£o; *Repetir a demonstraêÂ§êÂ£o* roda de novo; *Vista ampla* recua; *PrêÂ³xima estaêÂ§êÂ£o* avanêÂ§a; a terceira leva ao recap.
- A frase do card muda junto com o que estêÂ¡ acontecendo na cena; na estaêÂ§êÂ£o 3 os valores (total e data) aparecem tambêÂ©m em texto.

**CêÂ¢mera livre** (fora do tour):

| AêÂ§êÂ£o | Mouse | Teclado | Touch |
|---|---|---|---|
| Orbitar | arrastar | setas | um dedo |
| Aproximar / afastar | roda, botêÂµes + e ê¢Ëâ | `+` / `-` | pinêÂ§a |
| Deslocar (pan) | shift + arrastar, botêÂ£o direito ou do meio | ê¢â¬â | dois dedos |
| Voltar ao enquadramento | botêÂ£o *Reset* | `R` | botêÂ£o *Reset* |

**Reduzir movimento:** respeita `prefers-reduced-motion` do sistema e pode ser alternado no topo. Com ele ligado a cêÂ¢mera pula direto pra cada pose em vez de animar; as demonstraêÂ§êÂµes continuam.

**Fontes e crêÂ©ditos:** link no rodapêÂ© da barra lateral.

## Trocar o assunto (ensinar outra coisa)

1. Edite **`game/src/mundo.config.js`**: têÂ­tulo, intro, pêÂºblico, mascote e as trêÂªs estaêÂ§êÂµes (nome, princêÂ­pio, explicaêÂ§êÂ£o, sequêÂªncia, observaêÂ§êÂµes por tempo da demo, takeaway, poses de cêÂ¢mera). Todo o texto do site vem daêÂ­.
2. Se a mecêÂ¢nica de uma estaêÂ§êÂ£o for diferente, crie um mêÂ³dulo em `game/src/estacoes/` com a interface `{ reset(), update(demoTime), foco, pick }` e registre em `DEMOS` no `main.js`. Os trêÂªs mêÂ³dulos existentes servem de molde: sêÂ£o metêÂ¡foras fêÂ­sicas que jêÂ¡ se mostraram legêÂ­veis em close-up.
3. Rode `npm test` (os testes leem o config: duraêÂ§êÂ£o, holds de 5 s, frases por fase) e inspecione no browser: vista ampla, close-up, demo, resultado, desktop e celular.

Regra do guia: *mude o assunto, mantenha a receita*. Uma estaêÂ§êÂ£o = um princêÂ­pio = uma metêÂ¡fora fêÂ­sica = uma mudanêÂ§a visêÂ­vel.

## Limites conhecidos

- **Mascote procedural.** Blender nêÂ£o estava disponêÂ­vel na mêÂ¡quina de build (aarch64), entêÂ£o o mascote Any êÂ© gerado em cêÂ³digo (`game/src/mascote.js`). Pra usar um asset Blender, exporte um GLB pra `game/public/assets/`, aponte `mascote.glb` no config e nomeie as pernas `Perna1..4` (ou `Leg1..4`) pra ganhar o andar.
- **Tamanho.** O bundle principal tem ~5,8 MB (1,2 MB gzip) por causa do Babylon.js; a primeira carga em 4G leva alguns segundos. NêÂ£o hêÂ¡ code-splitting ainda.
- **Desempenho.** SêÂ³ foi medido em Chromium headless com WebGL por software (25ê¢â¬â35 fps), o que nêÂ£o representa um dispositivo real. Em GPU comum espera-se 60 fps; em celulares antigos, reduza `hardwareScalingLevel` no `main.js` ou desligue as sombras no `palco.js`.
- **NêÂ£o testado** em aparelho fêÂ­sico, Safari ou Firefox, nem com gestos de toque reais (a pinêÂ§a foi exercitada sêÂ³ por cêÂ³digo).
- **Sem êÂ¡udio, sem quiz, sem IA ao vivo.** As demonstraêÂ§êÂµes sêÂ£o animaêÂ§êÂµes determinêÂ­sticas; voz/mêÂºsica ficam pra uma prêÂ³xima versêÂ£o.
- **Uma lêÂ­ngua.** Textos em portuguêÂªs no config; nêÂ£o hêÂ¡ i18n.
- **Acessibilidade parcial.** BotêÂµes e painêÂ©is sêÂ£o navegêÂ¡veis por teclado e o card do tour êÂ© `aria-live`, mas a cena 3D em si nêÂ£o tem descriêÂ§êÂ£o alternativa alêÂ©m dos cards.

## Publicar

`npm run build` gera `app/` (estêÂ¡tico, caminhos relativos). O repositêÂ³rio serve pelo **GitHub Pages a partir da raiz da branch `main`**, entêÂ£o basta commitar `app/` e o `guia/` e fazer push:

- App: `https://linnoff88-dev.github.io/
- Guia: `https://linnoff88-dev.github.io/

Serve igualmente em Vercel, Netlify ou Here.Now apontando pra pasta `app/`. Publique sempre o build que foi inspecionado no `npm run preview`.

## Estrutura

```
app/                          build estêÂ¡tico publicado (gerado por npm run build)
guia/index.html               pêÂ¡gina landing + guia de uso (GitHub Pages)
game/index.html               layout, painêÂ©is e controles
game/src/main.js              engine, cena, mêÂ¡quina de estados, tour, UI
game/src/mundo.config.js      DADOS do mundo (assunto, estaêÂ§êÂµes, textos, cêÂ¢mera)
game/src/tour.js              timeline e cues do World Tour (sem Babylon, testado)
game/src/palco.js             chêÂ£o, pedestais, luzes, sombras, placas de texto
game/src/mascote.js           mascote procedural / loader GLB
game/src/camera-controls.js   orbit, pan, zoom, teclado, touch
game/src/estacoes/*.js        as trêÂªs mecêÂ¢nicas
game/tests/tour.test.mjs      7 testes de timing e narraêÂ§êÂ£o
evidence/                     screenshots e revisêÂ£o da inspeêÂ§êÂ£o
docs/                         post, guia, prompt, transcriêÂ§êÂ£o, sêÂ­ntese
```

## CrêÂ©ditos

Receita, ritmo e checklist: [Build a Learning World](https://build-a-learning-world.markkashef.chatgpt.site/) e o repo [promptadvisers/early-ai-dopters](https://github.com/promptadvisers/early-ai-dopters), de Mark Kashef. Este projeto reimplementa a receita com assunto, textos, mascote e cêÂ³digo prêÂ³prios. LicenêÂ§a MIT.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe