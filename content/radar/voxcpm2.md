---
title: VoxCPM2
description: Modelo aberto que cria e clona vozes em português. Requisitos, preços de cada lugar para rodar, instalação e uma skill para baixar.
date: '2026-12-31'
published: '2026-12-31'
modified: '2026-12-31'
tags:
- ia
- open-source
publish: true
gerado: true
tipo: ferramenta
capa: assets/86301d33-voxcpm2-capa.jpg
url: https://github.com/OpenBMB/VoxCPM
autor_projeto: OpenBMB
categoria: IA
estado: uso
por_que: Uso para criar as vozes e a narração dos meus vídeos. Fala português, roda na minha própria placa de vídeo e a licença permite uso comercial.
repositorio: https://github.com/OpenBMB/VoxCPM
licenca: Apache 2.0
---

O VoxCPM2 é um modelo aberto que lê textos em português. Você descreve a voz em uma frase, ou fornece um áudio autorizado, e ele fala. Uso para criar as vozes e a narração dos meus vídeos. Roda sem mensalidade em uma placa de vídeo com 8 GB, e há opções para quem não tem placa.

<p><a class="external" href="https://github.com/OpenBMB/VoxCPM"><strong>VoxCPM no GitHub</strong></a> · <a class="external" href="https://huggingface.co/spaces/openbmb/VoxCPM-Demo"><strong>Testar no navegador</strong></a> · <a data-router-ignore download href="/static/radar/voxcpm2/skill-voxcpm2.zip"><strong>Baixar a skill</strong></a></p>

## Ouça três vozes

As três falam a mesma frase. Foram geradas por IA a partir da descrição indicada e não são de pessoas reais.

**Documentário:** homem, 50 anos, voz grave, ritmo lento.

<audio controls preload="none" src="/static/radar/voxcpm2/documentario.mp3"></audio>

**Aula:** mulher, 30 anos, voz clara, ritmo constante.

<audio controls preload="none" src="/static/radar/voxcpm2/aula.mp3"></audio>

**Anúncio:** locutor, 30 anos, voz brilhante, ritmo rápido.

<audio controls preload="none" src="/static/radar/voxcpm2/anuncio.mp3"></audio>

## O que é

É um modelo de texto para fala da OpenBMB, com 2 bilhões de parâmetros, lançado em abril de 2026. Fala 30 idiomas, entrega áudio em 48 kHz e tem licença Apache 2.0, que permite uso comercial.

| Modo | Você fornece | Use para |
|---|---|---|
| Criar por descrição | Uma frase em inglês ou chinês sobre a voz | Inventar um personagem ou narrador |
| Clonar com estilo | Um áudio curto e, se quiser, um estilo | Manter o timbre e mudar o ritmo ou a emoção |
| Clonar com fidelidade | O áudio e o texto exato falado nele | Chegar mais perto da voz original |

Em português, o relatório técnico dos autores mede 1,94% de palavras erradas, contra 1,33% do ElevenLabs e 1,14% do Fish Audio S2. Em semelhança com a voz clonada, o VoxCPM2 marca 83,7, a maior nota entre os cinco comparados. São testes dos próprios autores e não medem sotaque nem naturalidade.

## Como funciona

Muitos modelos de voz transformam o som em uma lista de códigos e perdem detalhes nessa conversão. O VoxCPM2 trabalha com uma representação contínua do áudio, em cinco etapas:

1. **Ouvir:** o codificador local resume o áudio de referência, quando existe um.
2. **Planejar:** um modelo de linguagem lê o texto e define ritmo, pausas e ênfase.
3. **Detalhar:** um segundo modelo acrescenta as características do som, como o timbre.
4. **Desenhar:** um modelo de difusão produz o áudio em pequenos blocos e refina cada um.
5. **Converter:** o AudioVAE transforma o resultado em som de 48 kHz.

Dois ajustes vêm daí:

- `inference_timesteps` é o número de etapas de refinamento. O padrão é 10, e 20 levou quase o dobro do tempo no meu teste.
- `cfg_value` é o quanto ele segue as instruções. O padrão é 2,0, e 1,6 ajuda quando há chiado.

## Onde rodar e quanto custa

Com placa NVIDIA de 8 GB ou mais, use o próprio computador. Sem placa, comece pela demo gratuita e depois vá para o Colab ou para uma GPU por hora.

### Requisitos

| Item | Mínimo | Ideal |
|---|---|---|
| Placa NVIDIA | 8 GB de memória, CUDA 12 | 12 GB ou mais |
| Mac | Apple Silicon, 16 GB (estimativa) | 32 GB (estimativa) |
| Sem placa | 16 GB de RAM (estimativa), lento | Alugar uma GPU |
| Disco livre | 15 GB | 30 GB |
| Programas | Python 3.10 a 3.12 e FFmpeg | Python 3.12 |

### Preço de uma hora de GPU

| Serviço | Placa | Por hora |
|---|---|---|
| Colab pago | T4, 16 GB | cerca de R$ 0,70 |
| RunPod | A5000, 24 GB | R$ 1,54 |
| Hugging Face | T4, 16 GB | R$ 2,29 |
| Hostinger GPU | RTX 4090 | R$ 2,40 |
| RunPod | RTX 3090 | R$ 2,86 |
| RunPod | RTX 4090 | R$ 5,09 |
| RunComfy | 16 GB | R$ 5,66 |
| Comfy Cloud | 48 GB | R$ 10,01 |

Preços consultados em 31/12/2026, com dólar a R$ 5,72, sem impostos nem disco. O Colab vende unidades (R$ 58 por 100), e o consumo de 1,2 por hora na T4 é medição de usuários.

Na RTX 3090, 10 segundos de áudio levaram cerca de 4 segundos. Nesse ritmo, uma hora de áudio ocupa a placa por 25 a 30 minutos.

### Comparação das opções

| Opção | Preço | Para quem | Atenção |
|---|---|---|---|
| Demo no Hugging Face | Grátis | Ouvir antes de instalar | Tem fila. Não envie áudio confidencial |
| Computador próprio | Só energia | Uso frequente e privacidade | Precisa de placa ou de um Mac recente |
| ComfyUI próprio | Só energia | Quem já produz imagem e vídeo | O modelo ocupa a memória da placa |
| Google Colab | Grátis ou R$ 58 por 100 unidades | Aprender e testar | GPU sem garantia, e os arquivos somem ao fechar |
| RunPod | US$ 0,27 a US$ 0,89 por hora | Lotes de narração | O disco é cobrado à parte |
| Hostinger GPU | A partir de R$ 2,40 por hora | Pagar em reais | Cobra a hora cheia até você excluir a máquina |
| RunComfy | US$ 0,99 ou US$ 1,75 por hora | ComfyUI pronto na nuvem | 16 GB ou 24 GB |
| Comfy Cloud | US$ 20 por mês mais US$ 1,75 por hora | Quem já assina | O VoxCPM exige Custom Build |
| VPS Hostinger, sem GPU | KVM 4 a R$ 59,99 por mês, KVM 8 a R$ 119,99 | Site e automação | 24 meses adiantados. Renova a R$ 149,99 e R$ 259,99 |

> [!warning] VPS comum não substitui uma GPU
> Os planos KVM da Hostinger não têm placa de vídeo. Até em um processador topo de linha, um teste independente levou de 1,6 a 1,9 segundo por segundo de áudio, e uma VPS tende a ser mais lenta. Use a VPS para o site ou a automação e chame a GPU quando precisar gerar.

## Como instalar

### Hugging Face, sem instalar

1. Abra a [demo oficial](https://huggingface.co/spaces/openbmb/VoxCPM-Demo).
2. Escreva a descrição da voz em inglês e o texto em português.
3. Gere, ouça e baixe.

Não envie gravações de terceiros nem conteúdo confidencial.

### No seu computador

Instale o [uv](https://docs.astral.sh/uv/) e o FFmpeg. Depois:

```bash
uv venv --python 3.12
uv pip install "voxcpm==2.0.3" "torch==2.11.*" "torchaudio==2.11.*" \
  "torchcodec==0.11.*" --torch-backend=auto

uv run voxcpm design \
  --control "Warm young woman, calm pace" \
  --text "Olá! Esta é a minha voz nova." \
  --output voz.wav
```

A primeira execução baixa cerca de 5 GB. Mantenha as versões: em dezembro de 2026, a instalação sem versão trouxe o PyTorch 2.16 e parou com erro.

### No ComfyUI, em casa ou em servidor

1. No Manager, procure **ComfyUI-VoxCPM2**, instale e reinicie.
2. Para criar, use o nó **VoxCPM TTS**, com a descrição em `voice_description` e a fala em `text`.
3. Para clonar, ligue **Load Audio** ao nó **VoxCPM Voice Clone** e preencha `prompt_text` com o texto exato do áudio.
4. Ligue a saída em **Save Audio**.

Em servidor próprio, não abra a porta 8188 para a internet, porque o ComfyUI não pede senha. Use um túnel:

```bash
ssh -L 8188:127.0.0.1:8188 usuario@servidor
```

Na nuvem, o RunComfy aceita instalar qualquer nó. No Comfy Cloud, o VoxCPM não aparece na lista de nós prontos e pede um Custom Build.

### Google Colab

O <a data-router-ignore download href="/static/radar/voxcpm2/voxcpm2-colab.ipynb">notebook pronto</a> tem criação, clonagem e narração. Baixe e, no Colab, use **Arquivo > Fazer upload de notebook**. Para um teste rápido em um notebook vazio:

1. Escolha GPU em **Ambiente de execução**.
2. Instale e carregue o modelo com as células abaixo.
3. Baixe os áudios antes de fechar, porque a máquina é apagada.

```bash
!uv pip install --system -q "voxcpm==2.0.3" "torch==2.11.*" "torchaudio==2.11.*" "torchcodec==0.11.*" --torch-backend=cu128
```

```python
import torch, soundfile as sf
from voxcpm import VoxCPM
from IPython.display import Audio

modelo = VoxCPM.from_pretrained("openbmb/VoxCPM2", load_denoiser=False, optimize=False)
torch.manual_seed(42)
wav = modelo.generate(text="(Warm young woman, calm pace)Olá! Esta é a minha voz nova.")
sf.write("voz.wav", wav, modelo.tts_model.sample_rate)
Audio("voz.wav")
```

No plano grátis, a GPU não é garantida, e o Google pode encerrar sessões que rodam uma interface web para gerar conteúdo. Rode pelas células.

### GPU alugada por hora

1. Crie uma máquina com 16 GB ou mais de memória de vídeo e 40 GB de disco.
2. Entre por SSH e siga os passos de "No seu computador".
3. Baixe os áudios e **exclua** a máquina. Na Hostinger, a cobrança segue enquanto ela existir. No RunPod, a máquina parada ainda paga o disco.

> [!info] O que eu testei
> Criação, clonagem e narração em uma RTX 3090, por ComfyUI, com outro nó (comfyui-vrgamedevgirl), PyTorch 2.11 e voxcpm 2.0.3. No Mac, só a instalação e o carregamento da biblioteca, sem gerar áudio. Os passos do ComfyUI-VoxCPM2, do Colab e das GPUs alugadas seguem a documentação e ainda não foram executados.

## Como criar uma voz

1. **Descreva em três camadas:** quem fala, como é o timbre e como entrega a fala. Escreva em inglês. O texto falado fica em português.
2. **Gere três opções.** A mesma descrição produz vozes diferentes a cada vez.
3. **Escolha ouvindo** e guarde o áudio com o texto falado nele.
4. **Use esse áudio como referência** nas próximas falas. É isso que mantém a voz igual.

Monte a descrição juntando um item de cada coluna, separados por vírgula:

| Quem fala | Timbre | Entrega |
|---|---|---|
| Homem, 50 anos: `Brazilian man in his fifties` | Grave e rouco: `deep warm voice, slightly raspy` | Documentário: `slow and calm pace, documentary narration` |
| Mulher, 30 anos: `Brazilian woman in her thirties` | Claro e amigável: `clear and friendly voice, medium pitch` | Aula: `steady pace, patient teacher` |
| Locutor, 30 anos: `Brazilian male announcer in his thirties` | Brilhante: `bright and confident voice` | Comercial: `fast pace, radio commercial` |
| Jovem, 20 anos: `Young Brazilian woman in her twenties` | Suave: `soft breathy voice` | Conversa: `relaxed pace, talking to a friend` |
| Senhora idosa: `Elderly woman` | Grave e firme: `low-pitched firm voice` | Suspense: `very slow pace, telling a mystery story` |

O código abaixo continua o do Colab, com o modelo já carregado, e gera três opções:

```python
descricao = "Brazilian man in his fifties, deep warm voice, slightly raspy, slow and calm pace"
amostra = "Oi, tudo bem? Esta é uma amostra da minha voz."

for n in (1, 2, 3):
    torch.manual_seed(n)
    wav = modelo.generate(text=f"({descricao}){amostra}")
    sf.write(f"opcao-{n}.wav", wav, modelo.tts_model.sample_rate)
```

- Mude uma camada por vez quando nenhuma opção servir.
- Não há orientação oficial para sotaques regionais do Brasil. Para um sotaque específico, clone uma gravação autorizada.
- Escreva números e siglas como se fala. Divida textos longos em blocos de uma ou duas frases.

## Como clonar uma voz

> [!warning] Clone só a sua voz ou a de quem autorizou
> A licença do modelo não dá direito sobre a voz de outra pessoa. Ao publicar, informe que o áudio foi gerado por IA.

1. Grave de 5 a 30 segundos, em lugar silencioso, com uma pessoa só e sem música.
2. Fale no tom que você quer no resultado, porque ele também é copiado.
3. Transcreva palavra por palavra, com pontuação.
4. Gere informando o áudio e a transcrição.

```python
wav = modelo.generate(
    text="Este texto novo sai com a voz da gravação.",
    reference_wav_path="minha-voz.wav",
    prompt_wav_path="minha-voz.wav",
    prompt_text="Texto exato que foi falado na gravação.",
)
sf.write("clone.wav", wav, modelo.tts_model.sample_rate)
```

Para mudar o ritmo ou a emoção, passe só `reference_wav_path` e comece o texto com o estilo, como `(slightly faster, cheerful tone)`. A voz fica menos fiel.

## Baixe a skill e peça ao assistente

A skill **voxcpm2** ensina um assistente de código, como o Claude Code, a verificar a máquina, recomendar onde rodar, transformar o seu pedido em uma descrição, gerar as opções e narrar com a voz escolhida.

<p><a data-router-ignore download href="/static/radar/voxcpm2/skill-voxcpm2.zip"><strong>Baixar skill-voxcpm2.zip</strong></a></p>

Ou instale pelo terminal, na pasta do seu projeto (macOS e Linux):

```bash
mkdir -p .claude/skills
curl -fL -o skill-voxcpm2.zip https://thyagoluciano.com.br/static/radar/voxcpm2/skill-voxcpm2.zip
unzip skill-voxcpm2.zip -d .claude/skills
```

Depois, abra o assistente e peça em português:

```text
Crie a voz de um narrador de documentário, uns 50 anos, grave e calmo.
Gostei da opção 2. Narre o arquivo roteiro.txt com ela.
Quero clonar a minha voz a partir de gravacao.wav.
```

O assistente não ouve o resultado, então a escolha continua sendo sua. Para clonar, ele pergunta antes de quem é a voz.

## Erros comuns

| O que aparece | O que fazer |
|---|---|
| `'torch.jit' has no attribute 'script'` | O PyTorch é novo demais. Instale as versões indicadas aqui. |
| `unexpected keyword argument 'seed'` | O exemplo do GitHub usa `seed`, que a versão 2.0.3 não aceita. Chame `torch.manual_seed(42)` antes. |
| `429 Too Many Requests` | O Hugging Face limitou o acesso sem login. Espere alguns minutos ou use `hf auth login`. |
| `Could not load libtorchcodec` | Instale o FFmpeg e a versão indicada do `torchcodec`. |
| `CUDA out of memory` | Feche o que usa a placa e divida o texto. |
| Cada áudio sai com uma voz | Falta a referência. Guarde a opção escolhida e use em todas as falas. |
| Fala acelerada ou com chiado | Divida o texto e baixe `cfg_value` para 1,6. |
| Erro no Mac com MPS | Carregue com `device="cpu"`. Fica mais lento. |

## Fontes

Consultadas em 31/12/2026.

- **Projeto:** [código e documentação](https://github.com/OpenBMB/VoxCPM), [relatório técnico](https://arxiv.org/abs/2606.06928), [modelo](https://huggingface.co/openbmb/VoxCPM2) e [nó ComfyUI-VoxCPM2](https://github.com/Saganaki22/ComfyUI-VoxCPM2)
- **Preços:** [Colab](https://colab.research.google.com/signup), [Hugging Face](https://huggingface.co/pricing), [RunPod](https://www.runpod.io/pricing), [Hostinger GPU](https://www.hostinger.com/br/gpu-hosting), [Hostinger VPS](https://www.hostinger.com/br/servidor-vps), [RunComfy](https://www.runcomfy.com/pricing) e [Comfy Cloud](https://www.comfy.org/cloud/pricing)
- **Medições de terceiros:** [consumo do Colab](https://fastero.com/blog/colab-compute-units), [regras do Colab](https://research.google.com/colaboratory/faq.html) e [teste em processador](https://sleepingrobots.com/dreams/voxcpm-strix-halo)

Guia feito com apoio de IA.
