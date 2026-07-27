# 🤖 Sistema Multiagentes com IA no n8n

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-IA-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google_Calendar-Agendamentos-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Dados-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

## 📖 Sobre o projeto

Sistema inteligente de atendimento desenvolvido com n8n utilizando uma arquitetura de múltiplos agentes especializados.

O sistema recebe mensagens de texto ou áudio pelo Telegram, transcreve gravações com Inteligência Artificial, identifica a intenção do usuário e encaminha automaticamente a solicitação para o especialista adequado.

Os agentes disponíveis são:

- Agente de Suporte;
- Agente Financeiro;
- Agente de Customer Success.

Cada especialista possui responsabilidades, ferramentas, memória e regras próprias.

## 📷 Preview

![Workflow principal](assets/workflow-principal.png)

## 🎯 Problema resolvido

Atendimentos empresariais costumam envolver diferentes áreas e tipos de solicitação.

Sem uma triagem adequada, mensagens podem ser:

- enviadas ao setor errado;
- respondidas fora de contexto;
- tratadas manualmente;
- esquecidas;
- duplicadas;
- encaminhadas com atraso.

O projeto utiliza um agente principal para classificar cada solicitação e distribuir o atendimento automaticamente entre especialistas.

## 🏗️ Arquitetura

```text
Telegram
   │
   ▼
Texto ou áudio
   │
   ├── Texto
   │
   └── Áudio → Transcrição com Gemini
   │
   ▼
Agente Principal
   │
   ├── Agente de Suporte
   ├── Agente Financeiro
   └── Agente de Customer Success
   │
   ▼
Resposta no Telegram
```

## 🧠 Agentes

### Agente Principal

Responsável por:

- identificar a intenção;
- selecionar o especialista;
- acionar o workflow correto;
- entregar a resposta ao usuário;
- tratar situações não classificadas.

### Agente de Suporte

Responsável por:

- dúvidas conceituais;
- educação financeira;
- explicação de produtos;
- orientações técnicas sem recomendação personalizada.

### Agente Financeiro

Responsável por:

- pagamentos;
- boletos;
- segunda via;
- vencimentos;
- situação da conta;
- consulta da base financeira.

### Agente de Customer Success

Responsável por:

- qualificação;
- relacionamento;
- intenção de investimento;
- contato com assessor;
- agendamento pelo Google Calendar.

## 🚀 Funcionalidades

- Atendimento pelo Telegram;
- suporte a mensagens de texto;
- suporte a mensagens de áudio;
- transcrição automática;
- classificação de intenção;
- arquitetura Supervisor + Especialistas;
- workflows independentes;
- memória conversacional;
- consulta financeira;
- geração de segunda via;
- agendamento de reuniões;
- integração com Google Calendar;
- criação de videoconferência;
- resposta automática;
- tratamento de falhas;
- roteamento entre agentes.

## 🛠️ Tecnologias

- n8n;
- Google Gemini;
- Telegram Bot API;
- Google Calendar;
- Google Sheets;
- IA Generativa;
- Prompt Engineering;
- Workflow Automation;
- Memory Buffer;
- Multi-Agent Architecture.

## 📂 Estrutura do projeto

```text
sistema-multiagentes-n8n/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── assets/
│   └── workflow-principal.png
│
├── workflows/
│   ├── agente-principal.json
│   ├── subagente-suporte.json
│   ├── subagente-financeiro.json
│   └── subagente-cs.json
│
├── data/
│   └── atendimento-clientes-exemplo.xlsx
│
└── docs/
    ├── arquitetura.md
    ├── descricao-dos-agentes.md
    ├── prompt-agente-principal.md
    ├── prompt-agente-suporte.md
    ├── prompt-agente-financeiro.md
    ├── prompt-agente-cs.md
    ├── regras-de-roteamento.md
    ├── estrutura-da-base-financeira.md
    └── cenarios-de-teste.md
```

## 📚 Documentação

- [Arquitetura](docs/arquitetura.md)
- [Descrição dos agentes](docs/descricao-dos-agentes.md)
- [Prompt do agente principal](docs/prompt-agente-principal.md)
- [Prompt do agente de suporte](docs/prompt-agente-suporte.md)
- [Prompt do agente financeiro](docs/prompt-agente-financeiro.md)
- [Prompt do agente de Customer Success](docs/prompt-agente-cs.md)
- [Regras de roteamento](docs/regras-de-roteamento.md)
- [Estrutura da base financeira](docs/estrutura-da-base-financeira.md)
- [Cenários de teste](docs/cenarios-de-teste.md)

## ⚙️ Como executar

### 1. Acesse o n8n

Utilize:

- n8n Cloud;
- instalação local;
- Docker;
- servidor próprio.

### 2. Importe os subagentes

Importe primeiro:

```text
workflows/subagente-suporte.json
workflows/subagente-financeiro.json
workflows/subagente-cs.json
```

### 3. Configure os subagentes

Configure:

- Gemini;
- Google Sheets;
- Google Calendar;
- memória;
- ferramentas;
- credenciais.

### 4. Importe o agente principal

Importe:

```text
workflows/agente-principal.json
```

### 5. Atualize as referências internas

No agente principal, selecione os workflows correspondentes para:

- AgenteSuporte;
- AgenteFinanceiro;
- AgenteCS.

### 6. Configure o Telegram

Crie um bot e configure sua credencial no Telegram Trigger e no nó de resposta.

### 7. Configure o Gemini

Adicione uma credencial válida para:

- agente principal;
- subagentes;
- transcrição de áudio.

### 8. Configure o Google Sheets

Importe a planilha demonstrativa para o Google Sheets e configure o subagente financeiro.

### 9. Configure o Google Calendar

Defina:

- calendário;
- participantes;
- duração da reunião;
- criação de videoconferência;
- envio de convites.

### 10. Teste os fluxos

Teste separadamente:

1. suporte;
2. financeiro;
3. Customer Success;
4. agente principal;
5. mensagens em texto;
6. mensagens de áudio.

### 11. Ative os workflows

Ative primeiro os subagentes e depois o agente principal.

## 🧪 Exemplos

### Suporte

```text
O que é Selic?
```

### Financeiro

```text
Preciso da segunda via do meu boleto.
```

### Customer Success

```text
Quero marcar uma reunião com um assessor.
```

## 🔐 Segurança

Antes de publicar ou reutilizar:

- remova credenciais;
- substitua IDs de workflow;
- remova tokens;
- não publique URLs privadas;
- utilize dados fictícios;
- revise os JSONs;
- não exponha informações reais de clientes.

## 📚 Aprendizados

Este projeto aplica conceitos de:

- sistemas multiagentes;
- agentes especializados;
- orquestração de workflows;
- classificação de intenção;
- engenharia de prompts;
- integração entre APIs;
- memória conversacional;
- tratamento de áudio;
- transcrição com IA;
- automação financeira;
- automação de agendamentos;
- separação de responsabilidades;
- tratamento de falhas.

## 🔮 Melhorias futuras

- adicionar um agente comercial;
- criar histórico em banco de dados;
- substituir planilhas por PostgreSQL;
- adicionar painel de métricas;
- integrar com WhatsApp;
- criar observabilidade e logs;
- implementar autenticação;
- adicionar testes automatizados;
- usar banco vetorial;
- criar sistema de avaliação das respostas;
- adicionar fallback para atendimento humano.

## 📄 Licença

Este projeto está licenciado sob a licença MIT.
