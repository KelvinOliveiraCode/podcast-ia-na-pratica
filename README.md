# Podcast "IA na Prática" - projeto com IAs generativas

Projeto do Desafio DIO: criar um podcast usando IAs generativas, com prompts documentados.

## Tema

"Agentes de IA: o que eles são e como começar a construir"

## Prompts usados

### 1. Título

> Você é um copywriter especialista em podcasts de tecnologia. Crie 10 títulos curtos (máx. 6 palavras) para um episódio sobre agentes de IA para desenvolvedores iniciantes. Evite clichê ("desvendando", "mundo da IA"). Devolva só a lista.

Escolhido: **Agentes de IA: do zero ao primeiro agente**

### 2. Roteiro

> Você é um roteirista de podcast. Escreva um episódio de 3 minutos, tom conversado e direto, sobre "o que é um agente de IA e como começar".
> Estrutura: gancho de 15s, definição em 30s, um exemplo prático de 60s, erros comuns em 45s, fecho com dica em 30s.
> Regras: frases curtas, sem jargão sem explicação, uma ideia por parágrafo, no máximo 450 palavras. Português do Brasil.

### 3. Roteiro com variáveis

> Refaça o roteiro mantendo a estrutura, mas parametrize: `{{tema}}`, `{{publico}}`, `{{duracao}}`, `{{exemplo}}`. Preencha com tema="agentes de IA", publico="devs iniciantes", duracao="3 min", exemplo="agente que organiza um backlog de sprint".

### 4. Capa (Midjourney)

> capa de podcast, estilo editorial escuro, fundo grafite com linhas de circuito sutis, um hexágono roxo brilhante ao centro simbolizando um agente, tipografia grande "IA NA PRÁTICA", composição centralizada, alto contraste, --ar 1:1 --v 6

### 5. Áudio (Eleven Labs)

> Voz em português do Brasil, tom calmo e próximo, velocidade natural, pausas curtas entre parágrafos.

Neste projeto o áudio foi sintetizado localmente (TTS do Windows) a partir do roteiro, por falta de integração com o Eleven Labs no ambiente. O arquivo está em `audio/podcast.wav`.

## Estrutura do repositório

```
prompts/        prompts usados, em ordem
roteiro/        roteiro final e versão com variáveis
audio/          podcast.wav (áudio sintetizado do roteiro)
README.md       este documento
```
