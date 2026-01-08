# Chatbot de Clima no Telegram com n8n + OpenWeather

Este repositório contém um chatbot de clima construído no **Telegram** utilizando **n8n**.  
O bot recebe uma mensagem com **Cidade,UF** (ex.: `São Paulo,SP`), consulta a **OpenWeather API** e retorna uma mensagem amigável com a **temperatura atual**, **sensação térmica** e um resumo do **estado do tempo** (com ícones conforme a condição climática).

**Bot no Telegram:** [@driman_tempo_bot](https://t.me/driman_tempo_bot)

---

## Objetivo

Consolidar o uso de automações e integrações no n8n por meio de um fluxo completo:

- Captura de mensagem no Telegram
- Normalização e tratamento de entrada
- Consulta a uma API externa (OpenWeather)
- Processamento e extração de dados
- Resposta formatada e amigável ao usuário
- Tratamento de erros (cidade inválida / não encontrada)

---

## Como usar (para o usuário final)

1. Abra o bot no Telegram: **@driman_tempo_bot**
2. Envie uma mensagem no formato:

   **Cidade,UF**

   Exemplos:
   - `Canela,RS`
   - `São Paulo,SP`
   - `Belo Horizonte,MG`

3. O bot responderá com:
   - condição do clima (ex.: céu limpo, nublado, chuva)
   - temperatura atual e sensação térmica
   - mínima e máxima (quando disponível)
   - umidade, vento e nebulosidade (quando disponíveis)

### Exemplo de resposta
  ☀️ Clima agora em Canela/BR
  • Condição: céu limpo
  • Temperatura: 18°C (sensação 18°C)
  • Mín/Máx: 16°C / 19°C
  • Umidade: 64%
  • Vento: 2.6 m/s
  • Nuvens: 0%

📝 Céu limpo — ótimo para atividades ao ar livre.
  
### Caso de erro (cidade inválida)

  Se a cidade não for encontrada ou o formato estiver incorreto:
    ❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).

---

## O que foi utilizado

- **Telegram Bot API** (para receber e responder mensagens)
- **n8n** (para orquestrar o workflow)
- **OpenWeather API** (endpoint de clima atual)
- **JavaScript (Code node)** (para normalizar entrada e formatar resposta final)

---

## Arquitetura do Workflow (n8n)

O workflow foi estruturado para ser simples, robusto e fácil de avaliar.  
A sequência de nós segue este padrão:

### 1) Telegram Trigger
- Inicia o workflow sempre que uma nova mensagem de texto chega ao bot.

### 2) Set Node (captura de entrada)
- Captura a mensagem recebida e armazena em uma variável chamada **`queue`**.
- Armazena também o **`chat_id`**, necessário para responder ao usuário.

### 3) Code Node (normalização de entrada)
Aplica normalizações para evitar falhas na consulta:
- remove espaços duplicados
- remove espaços em torno da vírgula
- converte para minúsculo
- (opcional) remove acentos
- gera um formato compatível com consulta: `cidade,uf,br`

Exemplo:
- Entrada: `Canela, RS`
- Saída: `canela,rs,br`

### 4) HTTP Request (OpenWeather)
Realiza a chamada ao endpoint:

`https://api.openweathermap.org/data/2.5/weather`

Parâmetros enviados:
- `queue` → mantém a variável exigida no desafio
- `q` → parâmetro oficial da API para pesquisa por cidade (utilizado para funcionamento real)
- `units=metric` → Celsius
- `lang=pt_br` → respostas em português
- `appid` → chave da API via variável de ambiente

### 5) IF Node (validação)
Valida se a resposta é válida verificando a existência de **`main.temp`**.

- Se existir, segue para o fluxo de sucesso
- Caso contrário, segue para o fluxo de erro

> O HTTP Request é configurado para não interromper o fluxo em falhas, permitindo que o IF trate os casos de erro.

### 6) Code Node (formatação da mensagem)
Cria uma mensagem detalhada e amigável, incluindo:
- ícone com base no clima (sol, nuvens, chuva, neblina, etc.)
- descrição do tempo
- temperatura atual e sensação térmica
- mínima/máxima
- umidade, vento e nebulosidade (se existirem)
- uma recomendação curta baseada na condição (ex.: “leve guarda-chuva”)

### 7) Telegram Send Message (sucesso)
Envia a mensagem final ao usuário usando o `chat_id`.

### 8) Telegram Send Message (erro)
Envia uma mensagem padrão quando a cidade não é encontrada ou a resposta é inválida.

---

## Arquivos do repositório

- `workflow-chatbot-telegram.json`  
  Workflow exportado do n8n (sem credenciais embutidas).

- `README.md`  
  Documentação do projeto (este arquivo).

- (Opcional) `docker-compose.yml`  
  Caso você utilize Docker para rodar o n8n.

---

## Como importar o workflow no n8n (para avaliador/reprodução)

1. Acesse o painel do n8n
2. Vá em **Workflows**
3. Clique em **Import from File**
4. Selecione `workflow-chatbot-telegram.json`
5. Salve o workflow
6. Configure as credenciais (conforme seção abaixo)
7. Ative o workflow

---

## Credenciais e variáveis esperadas (exigência do desafio)

Este projeto espera as seguintes variáveis:

- `OPENWEATHER_API_KEY` → chave da API OpenWeather
- `TELEGRAM_BOT_TOKEN` → token do bot do Telegram

**Importante:** o JSON exportado do workflow não contém tokens/segredos.  
As credenciais devem ser inseridas no n8n (Credentials) e/ou variáveis de ambiente.

---

## Testes realizados

- Testado com múltiplas cidades válidas (ex.: Canela/RS, São Paulo/SP, Belo Horizonte/MG)
- Testado com cidade inválida para validar tratamento de erro
- Verificado que a mensagem final é consistente e amigável

---

## Segurança

Este repositório é público para avaliação, portanto:
- **não inclui tokens reais**
- não inclui chaves privadas no workflow exportado
- segredos devem ser configurados apenas no ambiente do n8n / credentials

---

## Autor

Projeto desenvolvido para o desafio “Bot de Clima no Telegram com n8n”.

