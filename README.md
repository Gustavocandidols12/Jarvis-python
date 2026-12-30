# JARVIS em Python - Open Source

Assistente virtual para Linux, feito em Python e inspirado no JARVIS. Ele ouve você, responde com voz, enxerga pela webcam, entende gestos da mão e controla o computador (e um celular Android).

O assistente responde com a personalidade **JASPER** (descontraído e de humor ácido). A palavra de ativação continua sendo **"Jarvis"**.

> [!WARNING]
> Alguns comandos **desligam o computador**: falar "desligar" ou "encerrar", ou fazer o gesto de médio + polegar (fora do modo mouse, com os gestos desbloqueados). Para fechar só o assistente, diga **"fechar Jasper"** ou aperte `Q`.

## Índice
1. [Como funciona](#como-funciona)
2. [Funcionalidades](#funcionalidades)
3. [Requisitos](#requisitos)
4. [Instalação passo a passo](#instalação-passo-a-passo)
5. [Primeira execução](#primeira-execução)
6. [Comandos de voz](#comandos-de-voz)
7. [Gestos](#gestos)
8. [Visual: orbes, humores e janela](#visual-orbes-humores-e-janela)
9. [Celular Android](#celular-android)
10. [Modo dev](#modo-dev)
11. [Configuração](#configuração)
12. [Privacidade e segurança](#privacidade-e-segurança)
13. [Estrutura do projeto](#estrutura-do-projeto)
14. [Solução de problemas](#solução-de-problemas)

## Como funciona

```
Microfone → wake word → gravação → Faster-Whisper (texto) → intenção ─┐
Webcam    → MediaPipe (mão) → gesto ──────────────────────────────────┼→ brain.py → ação → voz (edge-tts)
Teclado   → caixa de comandos / terminal ─────────────────────────────┘
```

- A **transcrição da fala** roda no seu computador (modelo `small`, em CPU).
- As **respostas inteligentes** vêm da API da Groq (`openai/gpt-oss-20b`), e a análise de imagem usa o modelo definido em `vision.py`.
- A **voz** é gerada pelo `edge-tts` (online) e tocada pelo `mpv`.
- Há proteção contra eco, para o assistente não obedecer à própria voz.

## Funcionalidades

| Área | O que faz |
|---|---|
| Conversa | Perguntas e respostas por IA, saudações, personalidade |
| Sistema | Volume, mídia, navegador, editor de código, atualização do sistema |
| Tempo | Hora, clima atual e previsão, timers, despertador |
| Organização | Notas, lembretes, resumo do que foi conversado |
| Arquivos | Localiza, lista e abre arquivos pelo nome aproximado |
| Câmera | Descreve o que vê, identifica objetos, tira foto, grava vídeo |
| Imagens | Cria imagens pelo Pollinations.ai e salva em `~/ImagesIA` |
| Celular | Espelhamento, apps, notificações, Wi-Fi, Bluetooth, bateria |
| Desenvolvimento | Propõe mudanças no próprio código, com sua aprovação |

## Requisitos

**Hardware:** computador com webcam, microfone e alto-falante.

**Software:**
- Linux baseado em Ubuntu (ex.: Linux Mint XFCE), em sessão **X11**, pois o controle de mouse e janela usa `xdotool`.
- **Python 3.12** (as dependências foram testadas nessa versão).
- Internet para a instalação, a IA, a voz, o clima e as imagens.

## Instalação passo a passo

### 1. Pacotes do sistema
```bash
sudo apt update
sudo apt install -y git python3-venv python3-dev python3-tk libportaudio2 pulseaudio-utils mpv xdg-utils xdotool x11-utils xclip ffmpeg
```

Opcionais, conforme o que você quiser usar:

| Pacote | Para quê |
|---|---|
| `adb scrcpy` | Celular Android |
| `libreoffice eog` | Abrir documentos e imagens |
| VS Code (`code`) | Comando de abrir o editor |
| `wine` | Comando do Mario 64 |
| `kitty` | Ativação por palmas |

### 2. Baixar o projeto
Copie o endereço no botão **Code** do repositório:
```bash
git clone ENDERECO_DO_REPOSITORIO
cd NOME_DA_PASTA
```

### 3. Criar o ambiente virtual
```bash
python3 --version        # deve mostrar 3.12.x
python3 -m venv venv
source venv/bin/activate
```
O terminal passa a mostrar `(venv)`. Repita o `source` sempre que abrir um novo terminal.

### 4. Instalar as bibliotecas
```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install --no-deps openwakeword==0.6.0
```
O `openwakeword` vai separado, com `--no-deps`, porque no Python 3.12 a instalação normal recua para uma versão antiga, incompatível com o código.

### 5. Configurar as chaves
```bash
cp .env.example .env
nano .env
```
```env
GROQ_API_KEY="sua_chave_groq"
PORCUPINE_ACCESS_KEY="sua_chave_aqui"
SENHA_SUDO=""
```

| Variável | Obrigatória? | Uso |
|---|---|---|
| `GROQ_API_KEY` | Sim, para a IA | Crie em [console.groq.com](https://console.groq.com) |
| `PORCUPINE_ACCESS_KEY` | Não | [Picovoice](https://console.picovoice.ai/). Deixe `sua_chave_aqui` para usar o openWakeWord |
| `SENHA_SUDO` | Não | Só para o comando "atualizar sistema". Fica em texto puro no `.env` |

Com o openWakeWord, a frase reconhecida é **"Hey Jarvis"**.

### 6. Ajustar caminhos pessoais
O código tem caminhos da máquina do autor. Ajuste o que for usar:

| Arquivo | O que trocar |
|---|---|
| `dev_agent.py` | `PASTA_PROJETO`: a pasta onde você clonou (necessário para o modo dev) |
| `detector_palmas.py` | `JARVIS_CMD`: caminho do `main.py` |
| `brain.py` | `PASTA_MARIO64`, `URL_CHAT_ZAI` e o comando do gesto "indicador + médio" |

## Primeira execução
```bash
source venv/bin/activate
python3 main.py
```
Na primeira vez, os modelos de voz são baixados, então demora mais.

1. A janela **JARVIS Interface** abre com a câmera e os orbes.
2. Diga **"Jarvis"** (ou "Hey Jarvis") e aguarde o bipe.
3. Fale o comando, por exemplo "que horas são?".

### Atalho no terminal (opcional)
Adicione ao `~/.bashrc`, trocando o caminho, e rode `source ~/.bashrc`:
```bash
alias jarvis='cd /caminho/do/projeto && source venv/bin/activate && python3 main.py'
```

### Outras formas de usar
- **Caixa de comandos:** janela em que você digita e aperta Enter (`Esc` limpa).
- **Terminal:** no prompt `JARVIS>`, digite o comando. Encerrar e sair são bloqueados ali.
- **Teclas na janela:** `M` liga o modo surdo e `Q` fecha.
- **Palmas:** `python3 detector_palmas.py` abre ou fecha o assistente.

## Comandos de voz
Exemplos. A lista de variações está em `listen.py`, e há um guia em [`comandos_voz_jarvis.txt`](comandos_voz_jarvis.txt).

| Categoria | Diga |
|---|---|
| Som e mídia | "aumentar volume", "diminuir volume", "silenciar", "ativa o som", "pausar", "próxima música" |
| Voz do assistente | "para de falar", "fala de novo" |
| Tela | "tela cheia", "recarregar", "clica" |
| Modo mouse | "ativa o mouse", "desativa o mouse" |
| Informação | "que horas são", "como está o clima", "previsão do tempo" |
| Timers | "coloca um timer de 10 minutos", "tem timer ativo", "cancela o timer" |
| Despertador | "para o despertador" |
| Notas | "não esquece...", "me lembra de...", "minhas anotações", "apaga a nota" |
| Memória | "o que conversamos hoje" |
| Internet | "pesquisa...", "abrir navegador", "pesquisa no youtube", "abrir instagram", "abre o chat da zai" |
| Arquivos | "onde está...", "abre o arquivo...", "quais arquivos tem" |
| Câmera | "o que você vê", "o que é isso", "tira uma foto", "iniciar gravação", "parar gravação" |
| Imagens | "cria uma imagem de..." |
| Sistema | "abre o editor", "atualizar sistema", "abrir mario 64" |
| Janela | "sai da tela", "volta pra tela", "fica maior", "fica menor", "vai pro canto", "vai pra esquerda" |
| Encerrar | "só isso" (encerra a sessão), "fechar Jasper" (fecha o programa), "desligar" (**desliga o PC**) |

## Gestos
Os gestos começam **bloqueados**. Mostre só o mindinho para desbloquear.

**Gerais**

| Dedos estendidos | Ação |
|---|---|
| Mindinho | Bloqueia/desbloqueia |
| Polegar + indicador | Liga/desliga o modo mouse |

**Modo normal (desbloqueado)**

| Dedos estendidos | Ação |
|---|---|
| Médio + polegar | ⚠️ **Desliga o computador** |
| Indicador + mindinho + polegar | Abre o VS Code |
| Punho fechado | Liga/desliga o som |
| Indicador + médio + polegar | Liga a voz do assistente |
| Quatro dedos, sem polegar | Desliga a voz do assistente |
| Só o polegar | Tecla `F` (tela cheia). Só funciona depois de usar o modo mouse uma vez |
| Indicador + médio | Comando pessoal do autor (microfone do celular). Precisa ser adaptado |

**Modo mouse** (a posição da mão move o cursor)

| Dedos estendidos | Ação |
|---|---|
| Indicador | Rola para baixo |
| Indicador + médio | Rola para cima |
| Indicador + médio + polegar | Clique |
| Quatro dedos, sem polegar | `Shift + N` (próximo vídeo no YouTube) |
| Punho fechado | Barra de espaço (pausar) |
| Médio + polegar | Fecha o assistente |

## Visual: orbes, humores e janela

### Orbes
São 80 orbes que vagam pela tela. Cada grupo tem um papel:

| Grupo | Cor | Quando se destaca |
|---|---|---|
| Núcleo | Cor do humor | Sempre |
| Voz | Âmbar | Ao falar (onda sonora) |
| Áudio | Ciano-claro | Ao gravar sua fala |
| Visão | Verde | Ao usar a câmera |
| IA | Violeta | Ao pensar |
| Celular | Laranja | Em comandos do celular |
| Curinga | Cinza | Ajuda o grupo ativo |

Para o visual antigo, use `DESIGN_CLASSICO = True` no `main.py`.

### Humores e horários
O humor muda o filtro da câmera, as cores e o movimento dos orbes.
- Às **11:35** ele avisa a hora de estudar (modo de 25 minutos).
- Às **13:25** ele avisa a hora do café.
- Das **19h às 6h** ele pode "dormir" e acorda ao falar.

### Janela
A janela se move sozinha, pode sair da tela quando ociosa e foge quando o mouse chega perto. Para desativar, use `AUTONOMIA_ATIVA`, `ESQUIVA_ATIVA` e `HUMOR_ATIVO` em `window.py`.

## Celular Android
1. Instale: `sudo apt install -y adb scrcpy`
2. No celular, ative as **Opções do desenvolvedor** e a **Depuração USB**.
3. Conecte o cabo USB e autorize o computador na tela do celular.
4. Confira com `adb devices`.

Exemplos: "espelhar celular", "abre no celular whatsapp", "bateria do celular", "print do celular", "notificações do celular". Textos digitados no celular perdem os acentos.

## Modo dev
1. Diga **"modo dev"** e descreva o que quer.
2. A IA pergunta o que faltar, gera a alteração e testa em separado.
3. Responda **sim** para aplicar e reiniciar, ou **não** para descartar. Sem resposta, a mudança é revertida.
4. Para sair, diga **"sair do modo dev"**.

Há backup em `.dev_backups/`, mas faça um commit antes e revise o código gerado.

## Configuração

| O que mudar | Onde | Padrão |
|---|---|---|
| Cidade do clima | `CIDADE`, `LATITUDE`, `LONGITUDE` em `utilities.py` | Brasília |
| Modelo de texto | `GROQ_MODELO` em `config.py` | `openai/gpt-oss-20b` |
| Modelo de visão | `GROQ_VISION_MODELO` em `vision.py` | ver arquivo |
| Modelo de transcrição | `WHISPER_MODEL_SIZE` em `listen.py` | `small` |
| Sensibilidade da wake word | `WAKE_WORD_SENSIBILIDADE` em `listen.py` | 0.7 |
| Despertador | `alarm.py` | 07:30, ligado |
| Sons do despertador | `PASTA_SONS` em `alarm.py` | `~/Music/Indie` |
| Duração da gravação | `REC_TIME_SEGUNDOS` em `recording.py` | 5 minutos |
| Frases e cores | `config.py` | |

## Privacidade e segurança
- Pedidos à IA e imagens analisadas vão para a **Groq**; o texto falado vai para o serviço de voz da **Microsoft**; pedidos de imagem vão para o **Pollinations.ai**.
- Dados salvos no computador: `jarvis_memory.json`, `jarvis_notes.json` e `GravacaoCamera/` (no projeto), `~/Jarvis_frames` e `~/ImagesIA`.
- Nunca envie o `.env`, senhas ou chaves ao GitHub.
- O assistente executa comandos no seu computador. Leia o código antes de usar.

## Estrutura do projeto

| Arquivo | Função |
|---|---|
| `main.py` | Câmera, gestos e loop principal |
| `brain.py` | Transforma voz e gestos em ações |
| `listen.py` | Wake word, gravação, transcrição e intenções |
| `voice.py` | Síntese de voz |
| `config.py` | Configurações, cores e frases |
| `personality.py`, `emotions.py` | Personalidade e humores |
| `orbs.py`, `graphics.py` | Orbes; visual clássico e HUD |
| `window.py` | Movimento da janela |
| `gestures.py` | Detecção dos dedos |
| `command_box.py`, `command_box_proc.py` | Caixa de comandos |
| `phone.py`, `phone_commands.py` | Celular e terminal |
| `dev_agent.py`, `jarvis_test.py` | Modo dev e testes |
| `alarm.py`, `notes.py`, `memory.py` | Despertador, notas e memória |
| `vision.py`, `recording.py`, `image_gen.py` | Visão, gravação e imagens |
| `file_manager.py`, `utilities.py` | Arquivos; clima, timers e IA |
| `detector_palmas.py` | Ativação por palmas |

## Solução de problemas

| Problema | O que fazer |
|---|---|
| Câmera não encontrada | `ls /dev/video*` e feche outros programas que a usem |
| `PortAudio library not found` | `sudo apt install libportaudio2` |
| `No module named ...` | Ative o `venv` e repita o passo 4 |
| Assistente mudo | Instale o `mpv`, confira a internet e diga "fala de novo" |
| Não reconhece "Jarvis" | Tente "Hey Jarvis" e ajuste a sensibilidade |
| IA não responde | Confira a `GROQ_API_KEY` e o terminal |
| Caixa de comandos não abre | `pip install PyQt5` e leia o erro no terminal |
| Gestos não respondem | Desbloqueie com o mindinho |
| Janela não se move | Use sessão X11 e instale `xdotool x11-utils` |
