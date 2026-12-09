---
title: CapiJump Pro
description: 'Arcade vertical de saltos com a capivara Capi: 5 mundos e 50 fases. Como foi feito com IA, o que deu errado na publicação e o que ainda falta testar.'
date: '2026-12-04'
published: '2026-12-04'
modified: '2026-12-09'
tags:
- games
- gamedev
- ia
publish: true
gerado: true
tipo: game
capa: assets/5ddf8a31-capijump-pro-capa.webp
genero: Arcade de plataforma
plataformas: Android, iOS
---

O CapiJump Pro é um arcade vertical para celular. Você guia o Capi, uma capivara aventureira, por plataformas que sobem pela tela. Ele pula sozinho a cada plataforma pisada, e você decide para que lado ir, colhe laranjas e desvia da gangue do Barão Carcará, que roubou as Laranjas Douradas.

É o terceiro jogo da Zaboo Games nas lojas e o primeiro que não é puzzle. Foi feito com IA, como os outros, para aprender e experimentar, e está no Google Play e na App Store. Neste texto eu conto como o jogo funciona, como foi feito, o que deu errado na publicação e o que ainda não testei.

[![[assets/e1ad5e03-shihtzudoku-google-play-badge.png|180]]](https://play.google.com/store/apps/details?id=com.zaboogames.capiJumpPro) [![[assets/02ae3ec8-shihtzudoku-app-store-badge.png|160]]](https://apps.apple.com/br/app/capijump-pro/id6842192441)

A [ficha do jogo no portal](https://zaboogames.com/apps/capijump-pro/) tem as capturas de tela e os documentos de privacidade e suporte.

![[assets/807563fe-capijump-pro-menu.webp|Menu inicial do CapiJump Pro, com o Modo História, o Arcade infinito, os Heróis e as Missões]]
*O menu inicial: Modo História com 5 mundos, Arcade infinito, Heróis e Missões.*

## Como o jogo funciona

- **Incline o celular** para mover o Capi para os lados. Se o aparelho não tiver sensor de movimento, o jogo passa sozinho para o toque.
- **Toque na tela no ar** para dar uma cabeçada giratória, que derrota inimigos e acerta os chefes.
- **Colha laranjas.** Elas funcionam como a proteção do Capi, como os anéis do Sonic: com pelo menos uma, o primeiro golpe não encerra a corrida, só espalha as laranjas pela tela.
- **Chegue ao topo** de cada fase e derrote o chefe no fim de cada mundo para abrir o próximo.

Cada fase esconde 3 estrelas douradas. Há plataformas que quebram, vitórias-régias que se movem, molas, balões, gelo e esteiras, além de power-ups como o escudo de bolha d'água e a pimenta que funciona como foguete. O guia completo, com a tabela de inimigos e as alturas dos pulos, está no [blog do portal](https://zaboogames.com/blog/como-jogar-capijump-pro/).

![[assets/82a15a69-capijump-pro-mapa-de-fases.webp|Mapa do Mundo 1 do CapiJump Pro, o Pantanal Alagado, com as fases 1-1 a 1-5 e os outros quatro mundos bloqueados no topo]]
*O mapa do Mundo 1, o Pantanal Alagado. Cada mundo tem 10 fases.*

## De 100 fases para 50

O plano original era maior: 10 mundos com os biomas brasileiros, 100 fases e 10 chefes, do Pantanal até uma base orbital. O jogo publicado tem 5 mundos e 50 fases.

O motivo foi o gerador de fases. No começo, cada fase sorteava trechos de um mesmo conjunto de dez, e o "tema" dependia só do número da fase, então se repetia em todo mundo. Entre um mundo e outro mudavam só números pequenos, como a largura das plataformas. Alguns elementos, como espinhos temporizados e esteiras, nunca apareciam nos primeiros mundos.

Por isso escrevi à mão os roteiros das 50 fases dos mundos 1 a 5. Cada mundo tem uma assinatura que estreia nele e passa para os seguintes: deslizantes e balsa no Pantanal, elevadores e molas em cadeia na Floresta Amazônica, espinhos temporizados na Caatinga, neblina e gelo na Serra, e esteiras na Metrópole. As 10 fases de cada mundo seguem o mesmo molde: a primeira apresenta a novidade sem risco, a quinta é uma reviravolta curta, e a última é o chefe. Os mundos 6 a 10 continuam no gerador antigo e ficaram para uma atualização.

![[assets/428136a0-capijump-pro-historia.webp|Tela de história do Mundo 1: o plano do Barão Carcará, a gangue em ação e o salto ao resgate]]
*Cada mundo abre com uma história em três passos. Esta é a do Mundo 1, "O roubo no Pantanal".*

## Como trabalhei com a IA

O código é Flutter com o motor Flame, escrito com o Claude Code e também com os modelos da Gemini. O repositório guarda o documento de design do jogo, a história e os prompts de arte antes do código. Os mundos 1 a 5 têm um documento de level design que explica as decisões, e o código dos roteiros é a fonte da verdade.

A arte e o som também são gerados por IA. Os scripts do repositório geram as imagens dos personagens e dos cenários, transformam clipes de animação em quadros e montam as folhas de sprites. Os personagens são 21: o Capi, 10 chefes e 10 tipos de inimigos. O áudio é gerado no ComfyUI com o Stable Audio: um loop por mundo, uma variação para o chefe e efeitos sonoros. Como a arte é gerada por IA, declarei isso nas duas lojas.

Os segredos (chaves de anúncio, de compra e de assinatura) ficam fora do repositório. Um script de verificação recusa o build de loja se encontrar ID de anúncio de teste, chave de teste de compras, o botão de testes ligado ou link de privacidade ausente. Esse script evitou que um botão "Desbloquear tudo (teste)" fosse publicado.

![[assets/87f83e68-capijump-pro-herois.webp|Tela de Heróis e Skins do CapiJump Pro, com o Capi equipado, quatro trajes e outros heróis ainda bloqueados]]
*A tela de heróis: o Capi equipado, quatro trajes e os outros heróis marcados como "em breve".*

## O que deu errado na publicação

A parte da publicação rendeu mais lições do que o jogo. Anotei todas num documento para os próximos apps. As principais:

- **O app fechava ao abrir, só na versão de loja.** A biblioteca de anúncios traz outras duas, e o otimizador de código do Android removia uma classe que elas precisam. Em modo de teste tudo funcionava. A correção foi uma regra para manter essas classes, e agora abro o pacote de loja num emulador antes de enviar.
- **Os botões de som não desligavam nada.** Eles gravavam a preferência, mas a música que já estava tocando não parava. Descobri tarde, e agora testo todo interruptor ao vivo, no aparelho.
- **A Apple bloqueou o envio por causa da China.** Ao adicionar a versão, o App Store Connect exigiu, só para a China continental, uma avaliação de segurança e uma declaração de conteúdo gerado por IA. Para um estúdio independente, a saída prática é tirar a China continental da disponibilidade, e é uma decisão para tomar antes de abrir a ficha.
- **O upload para iPad foi rejeitado.** Um jogo só em retrato precisa ser declarado só para iPhone, senão a Apple exige as quatro orientações.
- **Detalhes de loja.** A Play recusou capturas com proporção maior que 2:1 e converteu o preço de R$ 14,90 para R$ 14,99, e tive de corrigir à mão onde importava.

Também deixei de usar o "AuthKey" errado do RevenueCat duas vezes, e um preenchimento automático do navegador colocou um e-mail pessoal no campo de política de privacidade antes de eu notar. Passei a ler cada campo antes de salvar.

## Anúncios e compra

O jogo é gratuito, com anúncios entre as fases e vídeos opcionais para reviver ou dobrar as laranjas. O Pro é uma compra única de cerca de R$ 15, sem assinatura, que tira os anúncios. O consentimento nega por padrão: sem a resposta do usuário, nenhum anúncio é pedido. O app trata os jogadores como adultos, e essa escolha de público definiu as declarações das duas lojas.

Se você jogar, me conta onde travou e quais fases pareceram injustas.

## Para ler mais

- [Como jogar CapiJump Pro: controles, itens, mundos e chefes](https://zaboogames.com/blog/como-jogar-capijump-pro/)
- O [portal Zaboo Games](https://zaboogames.com), com os puzzles [Shih Tzudoku](https://zaboogames.com/pt/play/shih-tzudoku/) e [Shih Tzu Paths](https://zaboogames.com/pt/play/shihtzu-paths/), que também rodam no navegador.
