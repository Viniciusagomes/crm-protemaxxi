# Aba Tutoriais travando o navegador (01/12/2026)

O Vinícius abriu a aba Tutoriais e a tela ficou parada em "Carregando…".

## Causa
- Os 6 tutoriais estão publicados, mas **nenhum MP4 foi enviado ao bucket `tutoriais`** ainda.
- `vTutoriais()` chamava `tutUrls(l).then(render)` a cada desenho. Com um pedido em andamento, `tutUrls` voltava na hora
  (`TUT.pedindo`), o `then(render)` redesenhava, que chamava `tutUrls` de novo… um laço de microtarefas que trava a aba.
- Quando o pedido de links falhava inteiro (`data` nulo), nada era marcado e a tela voltava a pedir sem parar.

## O que mudou (`js/tutoriais.js`, `?v=20261201a`)
- Não chama `tutUrls` enquanto um pedido está em andamento; só redesenha quando um pedido terminou de verdade.
- Pedido que falha inteiro marca os vídeos como "Vídeo ainda não enviado" (o dono vê o botão "⬆ Enviar vídeo").

## Validação
- `tests/tutoriais.cjs`: casos novos (falha inteira = um pedido só; redesenhos durante o pedido não disparam outro).
  Com o código antigo o teste trava, com o novo passa. `node tests/rodar-todos.cjs` 43/43.
- Sem revisão do Codex (mudança pequena, só tela).

## Pendente (Vinícius)
Enviar os 6 MP4 pela própria aba (estão em `Desktop\Video Tutorial`, de 8,8 a 11 MB cada, abaixo do limite de 50 MB).
