# 🌤️ Chatbot de Clima no Telegram (n8n + OpenWeather)

Este projeto é um **chatbot de clima para Telegram**, desenvolvido no **n8n**, que consulta a API do **OpenWeather** e retorna a temperatura atual de uma cidade informada pelo usuário.

O fluxo foi construído com foco em:

* Simplicidade
* Boas práticas de automação no n8n
* Uso seguro de variáveis de ambiente

---

## 🚀 Funcionalidades

* 📩 Recebe mensagens do Telegram
* 🧹 Normaliza o texto do usuário (acentos, maiúsculas, espaços)
* 🌍 Consulta a API do OpenWeather
* 🌡️ Retorna a temperatura atual em °C
* ❌ Exibe mensagem amigável quando a cidade não é encontrada

---

## 🛠️ Tecnologias Utilizadas

* **n8n** – Plataforma de automação
* **Telegram Bot API** – Comunicação com usuários
* **OpenWeather API** – Dados meteorológicos
* **JavaScript (expressões do n8n)** – Tratamento de texto

---

## 📋 Pré-requisitos

Antes de utilizar o workflow, você precisa:

1. Ter uma instância do **n8n** ativa
2. Criar um **bot no Telegram** via @BotFather
3. Criar uma conta no **OpenWeather** e gerar uma API Key

---

## 🔐 Variáveis de Ambiente

Configure as seguintes variáveis no n8n:

```env
TELEGRAM_BOT_TOKEN=seu_token_do_telegram
OPENWEATHER_API_KEY=sua_api_key_do_openweather
```

Essas variáveis são utilizadas diretamente nos nodes do workflow.

---

## 📥 Como Importar o Workflow

1. Copie o JSON do workflow
2. No n8n, clique em **Import Workflow**
3. Cole o JSON e confirme
4. Configure as credenciais do Telegram
5. Ative o workflow

---

## 💬 Como Usar

No Telegram, envie uma mensagem para o bot no formato:

```
Cidade,UF
```

### Exemplos válidos:

* `São Paulo,SP`
* `rio de janeiro,rj`
* `Curitiba, PR`

O bot responde com:

```
🌤️ A temperatura em São Paulo é de 23°C.
```

---

## ❌ Tratamento de Erros

Caso a cidade não seja encontrada, o bot retorna:

```
❌ Cidade não encontrada.
Use o formato Cidade,UF (ex.: São Paulo,SP).
```

---

## 🧠 Lógica do Workflow

1. **Telegram Trigger** – Recebe a mensagem do usuário
2. **Set (Edit Fields)** – Normaliza o texto
3. **HTTP Request** – Consulta a API do OpenWeather
4. **If** – Verifica se a resposta é válida
5. **Set (mensagem)** – Monta a resposta
6. **Telegram Send Message** – Envia a resposta ao usuário

---

## 📌 Boas Práticas Aplicadas

* Uso de variáveis de ambiente
* Tratamento de erro com `continueOnFail`
* Normalização de entrada do usuário
* Separação clara de sucesso e erro

---

