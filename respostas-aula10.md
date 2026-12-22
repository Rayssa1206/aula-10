1. width: 100% com content-box:width vale só para o conteúdo. O navegador soma padding + border por fora da largura (e margin como espaço externo), fazendo o elemento ultrapassar 100% e gerar overflow. *(Com `border-box`, `padding` e border já entram no width.)
2. Altura vs. excedente (`.avisos`): `height`/`max-height` define o tamanho limite da caixa; overflow (visible, hidden, auto, `scroll`) define o que fazer com o conteúdo que passa** desse limite (por padrão vaza; com overflow-y: auto cria rolagem).
3. Posicionamento vs. float:
* Reservam espaço no fluxo: static, relative e sticky.
* Saem do fluxo (sem reservar espaço): absolute e fixed.
* float: sai do fluxo normal de blocos, mas ainda desvia texto e conteúdo em linha ao redor (diferente de `absolute`/`fixed`).
4. z-index preso em A: o z-index só compete dentro do mesmo contexto de empilhamento (*stacking context*). Se A tem nível 1, nenhum filho de A (mesmo com z-index: 9999) consegue passar por cima de B se B estiver num nível superior ou acima na ordem de pintura do pai.
5. Ordem visual vs. HTML: leitores de tela e Tab seguem a **ordem do HTML (DOM), mas o CSS pode mudar apenas a aparência visual (com order, reverse, Grid, position ou margens negativas), causando confusão na navegação e acessibilidade.
