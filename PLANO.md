# PLANO ê¢â¬â astra3dany: um mundo 3D pra ensinar qualquer coisa

**SuposiêÂ§êÂ£o (o assunto nêÂ£o foi especificado):** o primeiro mundo ensina **"IA no dia a dia: 3 hêÂ¡bitos que evitam problemas"**, em portuguêÂªs, pra pêÂºblico adulto leigo (perfil ARCKHê). MantêÂ©m a receita do guia (trêÂªs mecanismos comprovadamente legêÂ­veis em close-up: portêÂ£o, gavetas, conferêÂªncia) e troca a liêÂ§êÂ£o. Todo o texto e a definiêÂ§êÂ£o das estaêÂ§êÂµes ficam em `game/src/mundo.config.js`, entêÂ£o trocar o assunto êÂ© editar um arquivo.

## Resultado

Um site estêÂ¡tico (Vite + Babylon.js) com:
- um palco em miniatura com 3 pedestais (X = ê¢Ëâ3, 0, 3) e um mascote guia ("Any");
- **World Tour** ritmado (~60 s): chegar 3 s ê¢â â aproximar 3 s ê¢â â demonstrar 6 s ê¢â â segurar 5 s por estaêÂ§êÂ£o, card sincronizado, Pause/Retomar/Reiniciar/Sair;
- **exploraêÂ§êÂ£o livre**: orbit, zoom, pan, reset, teclado, touch; clicar num pedestal abre a estaêÂ§êÂ£o; rodar/repetir demo;
- **recap** final com os 3 takeaways;
- reduced-motion, layout mobile, sem IA ao vivo (animaêÂ§êÂµes determinêÂ­sticas);
- testes `node --test` do timeline/cues; evidêÂªncias de inspeêÂ§êÂ£o no browser em `evidence/`.

## Mapa de estaêÂ§êÂµes

| # | PrincêÂ­pio | MetêÂ¡fora fêÂ­sica | AêÂ§êÂ£o visêÂ­vel (antes ê¢â â depois) | Takeaway |
|---|---|---|---|---|
| 1 | **Confirme antes de agir** | PortêÂ£o entre um pedido e uma roda de aêÂ§êÂ£o | Pedido 1 chega, portêÂ£o fechado, desvia pra revisêÂ£o. Pedido 2 passa na checagem, portêÂ£o abre, roda gira. | "PeêÂ§a pra IA confirmar antes de agir: enviar, pagar, apagar." |
| 2 | **DêÂª contexto onde a IA lêÂª** | TrêÂªs gavetas (pessoal, projeto, tarefa) + um card de instruêÂ§êÂµes + dois colegas | Card entra na gaveta do projeto; os dois colegas acendem conectados. | "Guarde as instruêÂ§êÂµes do projeto num lugar sêÂ³. Todo mundo (e a IA) lêÂª o mesmo." |
| 3 | **Confira a fonte** | Um registro e uma fonte, dois selos (formato / fonte) | Formato passa. ConferêÂªncia: total 100 ê¢â â 90; data ê¢â â "desconhecida". | "Resposta bem formatada nêÂ£o êÂ© resposta certa. Confira contas e fontes; o que nêÂ£o tem fonte fica em aberto." |

Fonte da estaêÂ§êÂ£o 3: 20 + 30 + 40 = 90, sem data.

## Arquivos

```
game/index.html               layout acessêÂ­vel, painêÂ©is, controles
game/src/main.js              engine, cena, mêÂ¡quina de estados, UI
game/src/style.css            tipografia, paleta, responsivo
game/src/mundo.config.js      DADOS: assunto, mascote, 3 estaêÂ§êÂµes, textos (sem Babylon)
game/src/tour.js              timeline de cêÂ¢mera + cues (sem Babylon, testado)
game/src/camera-controls.js   orbit/zoom/pan/reset/teclado/touch
game/src/palco.js             chêÂ£o, pedestais, luzes, sombras, materiais
game/src/mascote.js           mascote procedural + andar; loader GLB opcional
game/src/estacoes/portao.js   estaêÂ§êÂ£o 1 (build/reset/update)
game/src/estacoes/gavetas.js  estaêÂ§êÂ£o 2
game/src/estacoes/conferencia.js estaêÂ§êÂ£o 3
game/tests/tour.test.mjs      timing, holds, cues
evidence/revisao.md           o que foi inspecionado e medido
README.md                     rodar, editar o assunto, publicar
docs/                         material baixado + sêÂ­ntese
```

## Ordem de build (prompt êÂ§09)

1. Palco + mascote placeholder + 1 estaêÂ§êÂ£o + loading/erro.
2. EstaêÂ§êÂ£o 1 completa: demo, cêÂ¢mera, card, pause, replay, reset. Inspecionar no browser.
3. Mascote final (procedural, jêÂ¡ que nêÂ£o hêÂ¡ Blender nesta mêÂ¡quina) e andar entre estaêÂ§êÂµes.
4. EstaêÂ§êÂµes 2 e 3 com close-ups distintos.
5. World Tour + exploraêÂ§êÂ£o livre + recap.
6. QA: desktop 1280, mobile 390, teclado, reduced-motion, pause/resume, replay, console vazio, fps.
7. `npm run build`, inspecionar o build, registrar evidêÂªncias, commit local.

## Checklist de aceite (prompt êÂ§10)

- [x] Mascote reconhecêÂ­vel de frente e em 3/4; pêÂ©s no chêÂ£o; nada faltando
- [x] Labels nêÂ­tidos no close; cards nêÂ£o cobrem a demo
- [x] Cada estaêÂ§êÂ£o: 1 antes/depois visêÂ­vel; legenda bate com o estado; takeaway segura 5 s
- [x] Recap traz os 3 princêÂ­pios
- [x] Tour chega ao recap sozinho; Pause congela tudo; Replay/troca/Reset sem estado velho
- [x] Orbit, zoom, pan, touch, teclado, reduced-motion funcionam
- [x] Mobile legêÂ­vel e rolêÂ¡vel, sem scroll horizontal
- [x] Sem erro de runtime; frame timing registrado; build de produêÂ§êÂ£o inspecionado

## Fora de escopo

Blender/GLB real (sem Blender aqui), voz/mêÂºsica, quiz, publicaêÂ§êÂ£o (push/deploy) ê¢â¬â nêÂ£o pedidos.
