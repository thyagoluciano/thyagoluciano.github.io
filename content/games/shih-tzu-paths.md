---
title: Shih Tzu Paths
description: 'Puzzle de ligar caminhos com Shih Tzus: 160 níveis, desafio diário e editor de fases. Como foi feito com IA, a reprovação da Apple e o que aprendi.'
date: '2026-12-04'
published: '2026-12-04'
modified: '2026-12-04'
tags:
- games
- gamedev
- ia
publish: true
gerado: true
tipo: game
capa: assets/437de1ff-shihtzu-paths-capa.webp
genero: Puzzle de lógica
plataformas: Android, iOS, Web
---

O Shih Tzu Paths é um puzzle de ligar pares. Cada Shih Tzu precisa chegar até a caminha da mesma cor, os caminhos não podem se cruzar e, para vencer, é preciso cobrir todas as casas do tabuleiro. É o segundo puzzle que publico depois do [Shih Tzudoku](https://zaboogames.com/pt/play/shih-tzudoku/), e foi feito com IA, como o primeiro, para aprender e experimentar.

Você pode jogar de graça no navegador, sem instalar nada, ou baixar o app. Neste texto eu conto como o jogo funciona, como organizei o trabalho, o que a Apple reprovou e o que mudou por causa disso, e o que ainda não testei.

<p><a class="external" href="https://zaboogames.com/pt/play/shihtzu-paths/"><strong>Jogar no navegador</strong></a></p>

[![[assets/e1ad5e03-shihtzudoku-google-play-badge.png|180]]](https://play.google.com/store/apps/details?id=br.com.tatubolagames.shihtzupaths) [![[assets/02ae3ec8-shihtzudoku-app-store-badge.png|160]]](https://apps.apple.com/us/app/shih-tzu-paths/id6831713846)

![[assets/217097d6-shihtzu-paths-tabuleiro.webp|Uma fase do Shih Tzu Paths: três caminhos já traçados e uma casa ainda por ligar]]
*Uma fase fácil de 5×5. Você desenha cada caminho com o dedo.*

## Como o jogo funciona

As regras cabem em três linhas:

1. Conecte cada Shih Tzu até a patinha da mesma cor.
2. Os caminhos não podem se cruzar nem se sobrepor.
3. Todas as casas livres do tabuleiro devem ser preenchidas.

A terceira regra mudou o jogo. No começo, o protótipo dava a vitória assim que todos os pares estavam ligados, mesmo com casas vazias. Só que o gerador de níveis só aceita tabuleiros com uma única solução que cobre a grade inteira. Ou seja, a garantia de solução única não valia para o que o jogador precisava fazer. Passei a exigir os dois: pares ligados e grade cheia. Quando o jogador liga todos os pares mas ainda sobram casas, o jogo avisa "Falta cobrir o tabuleiro".

![[assets/2b4aa687-shihtzu-paths-vitoria.webp|O painel de vitória do Shih Tzu Paths, com três estrelas e os botões Próxima Fase e Mapa de Mundos]]
*O painel de vitória espera você escolher. Antes, ele sumia sozinho depois de 1,4 segundo.*

## Os níveis são conferidos antes de chegar a você

No protótipo, cada nível era gerado dentro do aparelho, a partir de uma semente. Funcionava, mas ninguém conseguia conferir um nível antes de o jogador chegar a ele, e tabuleiros maiores podiam travar a tela. Mudei isso: uma ferramenta de linha de comando gera os níveis, prova que cada um tem uma única solução e grava tudo em um arquivo. O app só lê esse arquivo.

A campanha começou com 100 níveis, de 4×4 até 9×9. Depois acrescentei quatro mundos com tabuleiros de 10×10 e 11×11, e mais dois mundos com a regra do petisco, de que falo adiante. Hoje são 160 níveis em 16 mundos.

Os 100 primeiros níveis ficaram congelados: um teste falha se qualquer um deles mudar, porque o progresso do jogador (as estrelas) é guardado pelo número da fase. Também tentei tabuleiros de 12×12 e o gerador não conseguiu. Não descobri o motivo, então deixei de fora.

O **desafio diário** usa um conjunto de 365 tabuleiros de 10×10 e 11×11, escolhidos entre 1.200 candidatos. Dos que têm prova de solução única, ficaram os que mais exigem do solver. Todo aparelho mostra o mesmo tabuleiro no mesmo dia, e depois de um ano a sequência recomeça.

![[assets/3a0ee340-shihtzu-paths-11x11.webp|Uma fase 11×11 do Shih Tzu Paths com quinze pares, parte deles já ligada]]
*Uma fase de 11×11 com 15 pares, do mundo "Mítico".*

## Como trabalhei com a IA

Usei o mesmo método do Shih Tzudoku, com o Claude Code e também os modelos da Gemini. Cada decisão importante vira um registro curto, com o contexto, o que foi decidido, as alternativas descartadas e as consequências. O repositório tem mais de 60 desses registros, e cerca de 20 são do Paths. Cada etapa tem um diário, e a regra é a mesma de sempre: o que não foi testado precisa ser registrado como não testado.

Uma decisão que mudou o custo do projeto foi reaproveitar o motor do Shih Tzudoku (gerador de números aleatórios, armazenamento, anúncios e consentimento) sem mexer nele. O Paths tem tipos próprios para caminhos, porque generalizar o motor poderia quebrar o jogo que já estava publicado e gera receita. Se aparecer um terceiro puzzle de grade, vale rever isso com dois exemplos reais.

## A Apple reprovou, e foi bom

A Apple reprovou o jogo pelas guidelines 4.3(a) e 4.3(b), as de apps repetidos. A leitura deles era que o Shih Tzu Paths é um Numberlink (o gênero de ligar pares) com tema de cachorro, igual ao que já existe. O que o jogo tinha de próprio, o solver e a garantia de solução única, o jogador não vê.

Eu precisava de uma regra que o jogador sentisse. Foram duas:

- **O petisco colorido.** Uma casa marcada com a cor de um par só aceita o caminho dessa cor. Como é preciso cobrir a grade inteira, o caminho daquela cor é obrigado a passar pelo petisco, e os outros têm de desviar. Pontes, portais e hexágonos já existem em jogos do gênero, então descartei. Um petisco só tira soluções, nunca cria, o que permitiu ao gerador partir de um tabuleiro com várias soluções e ir acrescentando petiscos até sobrar uma.
- **O editor de fases.** Você monta o seu tabuleiro, o jogo verifica se ele tem uma única solução e gera um código de texto para passar a outra pessoa. O código só carrega o tabuleiro, nunca a solução, e quem recebe sempre passa pelo solver. Como o app é aberto a crianças, não há texto livre nem servidor.

Testei os dois no simulador do iPhone, com toques reais. Um achado que os testes automáticos não pegavam: no iPhone, o editor ficava cortado e os botões de verificar e jogar saíam da tela.

## Anúncios e crianças

Como o jogo é simples e crianças podem jogar, decidi tratar os anúncios como voltados a crianças: anúncios sempre não personalizados, classificação G e nenhum pedido de rastreamento. Retirei o pedido de rastreamento do iPhone e as permissões de identificador de anúncio do Android.

Isso reduz a receita, e não sei quanto. Também não é parecer jurídico: a decisão sobre o público foi minha, e a conformidade com as regras das lojas precisa de revisão de quem entende. O jogo é gratuito, com anúncios entre as fases, e uma compra única remove os anúncios, sem conta e sem assinatura.

Se você jogar, me conta o que achou, principalmente dos mundos com petisco e do editor.

## Para ler mais

- [Como jogar Shih Tzu Paths: regras e primeiros níveis](https://zaboogames.com/blog/como-jogar-shih-tzu-paths/)
- [5 dicas para resolver puzzles de ligar caminhos](https://zaboogames.com/blog/dicas-puzzles-de-caminhos/)
- [Como projetamos a dificuldade dos níveis](https://zaboogames.com/blog/dificuldade-dos-niveis-shih-tzu-paths/)
- A [ficha do jogo no portal](https://zaboogames.com/apps/shihtzu-paths/), com os links das lojas, e o [portal Zaboo Games](https://zaboogames.com), com os outros jogos.
