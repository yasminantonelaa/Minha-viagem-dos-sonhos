# Realizando Minha Viagem dos Sonhos ✈️🏖️🏔️🏕️

Um joguinho web *cozy* em pixel art sobre uma família de três pessoas (o Pai, a Esposa e a Filha) planejando e curtindo as férias dos sonhos.

---

## Como jogar

1. Abra o arquivo `realizando-minha-viagem-dos-sonhos.html` em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari). Não precisa instalar nada nem estar conectado à internet.
2. Clique em **Começar Aventura**.
3. Siga as 4 fases abaixo.

> Dica: o som começa no primeiro clique. Use o botão de alto-falante no canto superior para ligar ou desligar.

## As fases

### Fase 1: Escolha do Destino
O Pai escolhe entre três cartões postais animados:
- **Praia Tropical:** mar azul-turquesa, coqueiros e uma casinha de praia.
- **Montanhas com Neve:** picos ao pôr do sol e um chalé alpino com a chaminé fumegando.
- **Acampamento na Floresta:** uma clareira à beira de um riacho, com barraca e fogueira.

### Fase 2: Arrumando as Malas
- O guarda-roupa compartilhado tem 25 itens misturados: de praia, de neve, de acampamento e neutros (escova de dentes, câmera, ursinho e livro).
- **Clique** num item e depois numa mala, ou **arraste** o item até ela. Para devolver um item ao guarda-roupa, clique nele dentro da mala.
- Cada mala (Pai, Esposa e Filha) precisa de **pelo menos 3 itens**.
- Ao clicar em **Terminar Mala**, o jogo confere tudo. Se houver item que não combina com o destino, ou alguma mala com menos de 3 itens, aparece um aviso dizendo exatamente o que está errado, e os itens errados piscam em vermelho. A viagem só começa quando tudo estiver certo.

### Fase 3: A Viagem
- **Praia e Acampamento:** o carro da família, com as malas no teto, sai da cidade e chega ao litoral ou à floresta.
- **Neve:** o carro vai até o aeroporto e depois o avião decola rumo às montanhas nevadas.
- Para pular a animação, use o botão **Pular**.

### Fase 4: Decoração no Destino
Decore o cenário à vontade pela barra inferior, que tem abas de categorias.

| Destino | Ambientes |
|---|---|
| Praia Tropical | Área Externa (Praia) e Interior (Casinha de Praia) |
| Montanhas com Neve | Área Externa (Neve) e Interior (Chalé Alpino) |
| Acampamento na Floresta | Área Externa à Beira do Riacho |

**Controles:**
- **Colocar:** escolha um item na barra e clique no cenário. O item continua selecionado, para você colocar vários.
- **Mover:** arraste qualquer item ou personagem.
- **Virar:** clique uma vez num item.
- **Remover:** clique com o botão direito no item ou use a **Borracha**.
- **Cancelar a seleção:** botão direito ou tecla `Esc`.
- **Família:** na aba *Família*, escolha o Pai, a Esposa ou a Filha e clique no cenário para levá-los até lá.

**A família reage ao lugar onde é colocada:**
- **Na água** (mar ou riacho): ganha boia e fica nadando e chapinhando.
- **Em cadeiras, sofás, troncos, camas e na rede:** senta.
- **Perto da fogueira do acampamento:** assa marshmallow.
- **Na beira do riacho:** pesca.
- **Perto do boneco de neve, da lareira ou da mesa de chocolate quente:** segura uma caneca quentinha.
- **Clique num personagem** para trocar a pose: acenar, sentar, ler, tomar água de coco, fazer anjinho na neve e outras.

**📸 Tirar Foto de Recordação:** esconde a interface e gera uma foto polaroid da cena, com legenda. Dá para salvar a imagem.

A qualquer momento, o botão **Recomeçar / Escolher Outro Destino** leva de volta à escolha do destino, para você testar as três viagens.

## Detalhes técnicos

- Um único arquivo HTML, feito com HTML5 Canvas, CSS e JavaScript puro, **sem nenhuma dependência externa**.
- Todos os gráficos são desenhados por código em pixel art: personagens, cerca de 70 itens de decoração, 25 itens de mala, 5 cenários, o carro e o avião. Isso inclui contorno escuro automático nos sprites, sombras e luzes quentes.
- O texto do jogo usa uma fonte bitmap própria, com acentos do português.
- Os sons são sintetizados com a Web Audio API: cliques, zíper de mala, ondas, vento, fogueira, riacho com passarinhos e música da viagem.
- A tela é responsiva e o jogo funciona com mouse ou toque.

## Créditos

- **Criação e direção:** Yasmin Antonela
