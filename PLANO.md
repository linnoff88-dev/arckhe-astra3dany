# PLANO â€” astra3dany: um mundo 3D pra ensinar qualquer coisa

**SuposiÃ§Ã£o (o assunto nÃ£o foi especificado):** o primeiro mundo ensina **"IA no dia a dia: 3 hÃ¡bitos que evitam problemas"**, em portuguÃªs, pra pÃºblico adulto leigo (perfil ARCKHÉ). MantÃ©m a receita do guia (trÃªs mecanismos comprovadamente legÃ­veis em close-up: portÃ£o, gavetas, conferÃªncia) e troca a liÃ§Ã£o. Todo o texto e a definiÃ§Ã£o das estaÃ§Ãµes ficam em `game/src/mundo.config.js`, entÃ£o trocar o assunto Ã© editar um arquivo.

## Resultado

Um site estÃ¡tico (Vite + Babylon.js) com:
- um palco em miniatura com 3 pedestais (X = âˆ’3, 0, 3) e um mascote guia ("Any");
- **World Tour** ritmado (~60 s): chegar 3 s â†’ aproximar 3 s â†’ demonstrar 6 s â†’ segurar 5 s por estaÃ§Ã£o, card sincronizado, Pause/Retomar/Reiniciar/Sair;
- **exploraÃ§Ã£o livre**: orbit, zoom, pan, reset, teclado, touch; clicar num pedestal abre a estaÃ§Ã£o; rodar/repetir demo;
- **recap** final com os 3 takeaways;
- reduced-motion, layout mobile, sem IA ao vivo (animaÃ§Ãµes determinÃ­sticas);
- testes `node --test` do timeline/cues; evidÃªncias de inspeÃ§Ã£o no browser em `evidence/`.

## Mapa de estaÃ§Ãµes

| # | PrincÃ­pio | MetÃ¡fora fÃ­sica | AÃ§Ã£o visÃ­vel (antes â†’ depois) | Takeaway |
|---|---|---|---|---|
| 1 | **Confirme antes de agir** | PortÃ£o entre um pedido e uma roda de aÃ§Ã£o | Pedido 1 chega, portÃ£o fechado, desvia pra revisÃ£o. Pedido 2 passa na checagem, portÃ£o abre, roda gira. | "PeÃ§a pra IA confirmar antes de agir: enviar, pagar, apagar." |
| 2 | **DÃª contexto onde a IA lÃª** | TrÃªs gavetas (pessoal, projeto, tarefa) + um card de instruÃ§Ãµes + dois colegas | Card entra na gaveta do projeto; os dois colegas acendem conectados. | "Guarde as instruÃ§Ãµes do projeto num lugar sÃ³. Todo mundo (e a IA) lÃª o mesmo." |
| 3 | **Confira a fonte** | Um registro e uma fonte, dois selos (formato / fonte) | Formato passa. ConferÃªncia: total 100 â†’ 90; data â†’ "desconhecida". | "Resposta bem formatada nÃ£o Ã© resposta certa. Confira contas e fontes; o que nÃ£o tem fonte fica em aberto." |

Fonte da estaÃ§Ã£o 3: 20 + 30 + 40 = 90, sem data.

## Arquivos

```
game/index.html               layout acessÃ­vel, painÃ©is, controles
game/src/main.js              engine, cena, mÃ¡quina de estados, UI
game/src/style.css            tipografia, paleta, responsivo
game/src/mundo.config.js      DADOS: assunto, mascote, 3 estaÃ§Ãµes, textos (sem Babylon)
game/src/tour.js              timeline de cÃ¢mera + cues (sem Babylon, testado)
game/src/camera-controls.js   orbit/zoom/pan/reset/teclado/touch
game/src/palco.js             chÃ£o, pedestais, luzes, sombras, materiais
game/src/mascote.js           mascote procedural + andar; loader GLB opcional
game/src/estacoes/portao.js   estaÃ§Ã£o 1 (build/reset/update)
game/src/estacoes/gavetas.js  estaÃ§Ã£o 2
game/src/estacoes/conferencia.js estaÃ§Ã£o 3
game/tests/tour.test.mjs      timing, holds, cues
evidence/revisao.md           o que foi inspecionado e medido
README.md                     rodar, editar o assunto, publicar
docs/                         material baixado + sÃ­ntese
```

## Ordem de build (prompt Â§09)

1. Palco + mascote placeholder + 1 estaÃ§Ã£o + loading/erro.
2. EstaÃ§Ã£o 1 completa: demo, cÃ¢mera, card, pause, replay, reset. Inspecionar no browser.
3. Mascote final (procedural, jÃ¡ que nÃ£o hÃ¡ Blender nesta mÃ¡quina) e andar entre estaÃ§Ãµes.
4. EstaÃ§Ãµes 2 e 3 com close-ups distintos.
5. World Tour + exploraÃ§Ã£o livre + recap.
6. QA: desktop 1280, mobile 390, teclado, reduced-motion, pause/resume, replay, console vazio, fps.
7. `npm run build`, inspecionar o build, registrar evidÃªncias, commit local.

## Checklist de aceite (prompt Â§10)

- [x] Mascote reconhecÃ­vel de frente e em 3/4; pÃ©s no chÃ£o; nada faltando
- [x] Labels nÃ­tidos no close; cards nÃ£o cobrem a demo
- [x] Cada estaÃ§Ã£o: 1 antes/depois visÃ­vel; legenda bate com o estado; takeaway segura 5 s
- [x] Recap traz os 3 princÃ­pios
- [x] Tour chega ao recap sozinho; Pause congela tudo; Replay/troca/Reset sem estado velho
- [x] Orbit, zoom, pan, touch, teclado, reduced-motion funcionam
- [x] Mobile legÃ­vel e rolÃ¡vel, sem scroll horizontal
- [x] Sem erro de runtime; frame timing registrado; build de produÃ§Ã£o inspecionado

## Fora de escopo

Blender/GLB real (sem Blender aqui), voz/mÃºsica, quiz, publicaÃ§Ã£o (push/deploy) â€” nÃ£o pedidos.
