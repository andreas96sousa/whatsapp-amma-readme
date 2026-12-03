# 🌿 AMMA Digital — Plataforma Integrada de Atendimento WhatsApp

> **Sistema Centralizado de Atendimento WhatsApp Oficial da Autarquia Municipal do Meio Ambiente (AMMA — Eusébio/CE)**  
> Arquitetura corporativa de alta performance integrada com a **Meta WhatsApp Cloud API (Graph API v23.0+)**, Inteligência Artificial **Google Gemini**, **Quadro Kanban de Processos Ambientais com SLA Legal**, **Módulo Geoespacial de Denúncias**, **Campanhas de Broadcast Anti-bloqueio**, **Dashboard BI em Tempo Real** e **Gestão Multissetorial com 15 Atendentes Oficiais Simultâneos**.

---

## 📑 Sumário

1. [Visão Geral da Solução](#-1-visão-geral-da-solução)
2. [Arquitetura do Sistema & Diagramas de Fluxo](#-2-arquitetura-do-sistema--diagramas-de-fluxo)
   - [Diagrama de Arquitetura Geral](#diagrama-de-arquitetura-geral)
   - [Ciclo de Vida da Sessão de Atendimento](#ciclo-de-vida-da-sessão-de-atendimento)
   - [Fluxo do Kanban e SLA Legal](#fluxo-do-kanban-e-sla-legal)
3. [Stack Tecnológico](#-3-stack-tecnológico)
4. [Estrutura Completa do Repositório](#-4-estrutura-completa-do-repositório)
5. [Modelagem de Dados & Banco de Dados (PostgreSQL + Prisma)](#-5-modelagem-de-dados--banco-de-dados-postgresql--prisma)
6. [Mapeamento Completo dos Módulos e Funcionalidades (67 Requisitos)](#-6-mapeamento-completo-dos-módulos-e-funcionalidades-67-requisitos)
   - [Módulo 1: Inteligência Artificial e Automação (Google Gemini)](#módulo-1-inteligência-artificial-e-automação-google-gemini)
   - [Módulo 2: Central de Atendimento Operacional (`/chat`)](#módulo-2-central-de-atendimento-operacional-chat)
   - [Módulo 3: Módulo Kanban de Processos Ambientais (`/kanban`)](#módulo-3-módulo-kanban-de-processos-ambientais-kanban)
   - [Módulo 4: Dashboard BI Executivo, Supervisão & Auditoria (`/dashboard`)](#módulo-4-dashboard-bi-executivo-supervisão--auditoria-dashboard)
   - [Módulo 5: Campanhas de Transmissão / Broadcast (`/campaigns`)](#módulo-5-campanhas-de-transmissão--broadcast-campaigns)
   - [Módulo 6: Módulo Geoespacial de Denúncias (`/geo`)](#módulo-6-módulo-geoespacial-de-denúncias-geo)
   - [Módulo 7: Gerador de QR Codes Dinâmicos & Totens (`/qr-generator`)](#módulo-7-gerador-de-qr-codes-dinâmicos--totens-qr-generator)
   - [Módulo 8: Painel de Configurações Gerais & Governança (`/settings`)](#módulo-8-painel-de-configurações-gerais--governança-settings)
7. [Setorização Especializada da AMMA & Equipe Oficial (15 Atendentes)](#-7-setorização-especializada-da-amma--equipe-oficial-15-atendentes)
8. [API Pública de Protocolos Ambientais (`/api/public`)](#-8-api-pública-de-protocolos-ambientais-apipublic)
9. [Segurança, Criptografia e Webhook Meta](#-9-segurança-criptografia-e-webhook-meta)
10. [Guia de Instalação, Configuração e Execução Local](#-10-guia-de-instalação-configuração-e-execução-local)
11. [Acesso na Rede Local (Multi-dispositivos / Wi-Fi)](#-11-acesso-na-rede-local-multi-dispositivos--wi-fi)
12. [Scripts Disponíveis e Testes Automatizados](#-12-scripts-disponíveis-e-testes-automatizados)
13. [Licença e Direitos](#-13-licença-e-direitos)

---

## 📌 1. Visão Geral da Solução

O **AMMA Digital** é a plataforma tecnológica central desenvolvida para a **Autarquia Municipal do Meio Ambiente de Eusébio/CE (AMMA)**. Seu objetivo é digitalizar, acelerar e auditar 100% dos atendimentos, denúncias ambientais, vistorias técnicas e solicitações de licenciamento municipal que chegam via WhatsApp.

### 🎯 Principais Objetivos e Diferenciais:
- **Atendimento Oficial Unificado:** Vários atendentes e fiscais atuam simultaneamente no mesmo número oficial de WhatsApp da prefeitura sem colisões.
- **SLA de 15 Dias Úteis:** Controle rígido de prazos legais administrativos com alertas visuais automatizados no Kanban.
- **Tolerância a Falhas com Mensageria:** Recepção de mensagens pela Meta Cloud API em fila assíncrona Redis (BullMQ), garantindo resposta ao webhook em menos de 200ms e zero perda de mensagens.
- **Inteligência Artificial Integrada:** IA generativa aplicada para transcrição de áudios de munícipes, análise de sentimento ao vivo, sugestão de respostas institucionais, resumo estruturado pós-atendimento e alerta de termos ofensivos.
- **Privacidade & LGPD:** Proteção de dados com API pública segregada por princípio de *Privacy by Design*, além de criptografia simétrica AES-256 de chaves de sistema.

---

## 🏗️ 2. Arquitetura do Sistema & Diagramas de Fluxo

### Diagrama de Arquitetura Geral

```mermaid
graph TD
    subgraph Municipe["Munícipe / WhatsApp"]
        A[WhatsApp App / Web]
    end

    subgraph MetaCloud["Infraestrutura Meta"]
        B[Meta WhatsApp Cloud API v23.0+]
    end

    subgraph BackendApp["Backend NestJS (:3000)"]
        C[Webhook Controller]
        CGuard[Meta Signature Guard HMAC SHA-256]
        D[(Redis Queue - BullMQ)]
        E[WhatsApp Events Processor]
        F[(PostgreSQL + Prisma ORM)]
        G[Socket.io Gateway]
        H[AI Module - Google Gemini]
        I[REST APIs: Chat, Kanban, BI, Settings, Public]
    end

    subgraph FrontendApp["Frontend Next.js 14 (:3001)"]
        J[Web App Router - React / Tailwind]
        K[Socket.io Client - Realtime Sync]
        L[Client API Axios / Fetch Dinâmico]
    end

    A <-->|Mensagens Oficiais| B
    B -->|Webhook POST /webhook| CGuard
    CGuard --> C
    C -->|Enfileiramento <200ms| D
    D -->|Processamento Assíncrono| E
    E -->|Leitura / Escrita| F
    E -->|Push de Mensagens e Status| G
    E -->|Classificação / Resumo| H
    G <-->|WebSockets Bidirecional| K
    K <--> J
    J <-->|Requisições REST| L
    L <-->|Consultas e Mutações| I
    I -->|Persistência| F
```

---

### Ciclo de Vida da Sessão de Atendimento

Toda conversa no sistema percorre estados estritos modelados no enum `SessionStatus`:

```mermaid
stateDiagram-v2
    [*] --> BOT_ROUTING: Mensagem Inicial do Cidadão
    BOT_ROUTING --> INBOX_PENDING: Cidadão escolhe opção do Menu URA (1 a 4)
    BOT_ROUTING --> INBOX_PENDING: Fallback (Texto aberto não numérico)
    INBOX_PENDING --> IN_PROGRESS: Atendente clica em "Assumir Conversa"
    IN_PROGRESS --> IN_ANALYSIS: Pausa Técnica / Agendamento de Vistoria
    IN_ANALYSIS --> IN_PROGRESS: Retorno de Vistoria / Nova mensagem do Cidadão
    IN_PROGRESS --> INBOX_PENDING: Transferência de Setor / Reatribuição
    IN_PROGRESS --> FINISHED: Atendente clica em "Finalizar Atendimento"
    FINISHED --> [*]: Disparo do NPS (1 a 5 estrelas) e Histórico Salvo
```

---

### Fluxo do Kanban e SLA Legal

O Kanban de Processos Ambientais mapeia a tramitação oficial do município em 5 etapas consecutivas:

```mermaid
graph LR
    C1[1. Triagem Inicial] --> C2[2. Em Análise Técnica]
    C2 --> C3[3. Vistoria Agendada]
    C3 --> C4[4. Aguardando Pagamento de Taxa]
    C4 --> C5[5. Concluído]

    subgraph SLARules["Regras de SLA Legal (15 Dias Úteis)"]
        direction TB
        V[🟢 Verde: Até 5 dias de processo - No prazo]
        A[🟡 Amarelo: Entre 6 e 12 dias - Alerta]
        R[🔴 Vermelho: Acima de 12 dias - Urgente / Crítico]
    end
```

---

## 🛠️ 3. Stack Tecnológico

### **Backend (NestJS)**
| Tecnologia | Versão / Biblioteca | Papel no Sistema |
|---|---|---|
| **Node.js** | `>= 18.0.0` | Ambiente de execução JavaScript/TypeScript |
| **NestJS** | `10.x` | Framework MVC corporativo modular e injeção de dependências |
| **Prisma ORM** | `5.x` | Modelagem, migrações tipadas e interface com o banco de dados |
| **PostgreSQL** | `14+` | Banco de dados relacional principal |
| **Redis** | `6+` | Armazenamento em memória para filas e gerenciamento de estado |
| **BullMQ** | `5.x` | Fila de processamento assíncrono para os eventos do WhatsApp |
| **Socket.io** | `4.x` | WebSockets para comunicação bidirecional em tempo real |
| **@google/genai** | `0.1.x` | SDK oficial do Google Gemini AI para automações cognitivas |
| **Passport + JWT** | `10.x` | Autenticação stateless, guards e autorização baseada em cargos (RBAC) |
| **BCrypt** | `5.x` | Hashing unidirecional seguro de senhas dos operadores |
| **Axios** | `1.7.x` | Cliente HTTP para chamadas à Meta Graph API v23.0 |

### **Frontend (Next.js)**
| Tecnologia | Versão / Biblioteca | Papel no Sistema |
|---|---|---|
| **Next.js** | `14.2.x` | Framework React com App Router, SSR e Server Actions |
| **React** | `18.3.x` | Biblioteca de interface reativa |
| **TypeScript** | `5.7.x` | Tipagem estática em 100% dos componentes e utilitários |
| **Tailwind CSS** | `3.4.x` | Framework de estilização com paleta personalizada da AMMA |
| **Lucide React** | `0.475.x` | Biblioteca de ícones modernos e semânticos |
| **Socket.io-client**| `4.8.x` | Cliente de WebSockets para push em tempo real |
| **Zod** | `3.24.x` | Validação de schemas e formulários no frontend |
| **DOMPurify** | `3.2.x` | Sanitização preventiva contra ataques XSS em renderizações HTML |
| **QRCode** | `1.5.x` | Gerador de QR Codes dinâmicos em alta resolução |

---

## 📂 4. Estrutura Completa do Repositório

```text
amma-whatsapp/
├── docs/                                  # Documentações complementares de APIs
│   └── public-api.md                      # Especificação e contrato da API Pública LGPD
├── frontend/                              # Aplicação Frontend Next.js 14
│   ├── public/                            # Favicons, sons de notificação e assets estáticos
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   └── login/page.tsx         # Tela de login com atalhos de demonstração dos 15 operadores
│   │   │   ├── (workspace)/               # Rotas protegidas pelo layout com menu lateral
│   │   │   │   ├── campaigns/page.tsx     # Disparador e monitor de campanhas em massa
│   │   │   │   ├── chat/page.tsx          # Central de atendimento em tempo real
│   │   │   │   ├── dashboard/page.tsx     # BI executivo, supervisão dos 15 atendentes e ranking
│   │   │   │   ├── geo/page.tsx           # Mapa georreferenciado de ocorrências ambientais
│   │   │   │   ├── kanban/page.tsx        # Quadro Kanban de processos com SLA legal
│   │   │   │   ├── qr-generator/page.tsx  # Gerador de QR codes dinâmicos para totens
│   │   │   │   ├── settings/page.tsx      # Configurações de operadores, setores, tags e horários
│   │   │   │   ├── checklist/page.tsx     # Catálogo interativo de homologação das 67 funções
│   │   │   │   └── layout.tsx             # Shell de navegação do workspace com menu lateral
│   │   │   ├── uploads/[...path]/route.ts # Proxy interno para streaming de anexos e mídias
│   │   │   ├── layout.tsx                 # Root layout com fonts e metadados
│   │   │   └── middleware.ts              # Validação de rotas protegidas e cookies JWT
│   │   ├── components/                    # Componentes modulares
│   │   │   ├── chat/                      # ChatWindow, AiAssistantPanel, QuickRepliesBar, etc.
│   │   │   ├── conversation-list/         # ConversationList, ConversationItem, filtros de setores
│   │   │   ├── dashboard/                 # AuditTimeline, AgentGrid, MetricCard
│   │   │   ├── kanban/                    # KanbanColumn, KanbanCardComponent
│   │   │   ├── sidebar/                   # SidebarBoxes, NavigationMenu
│   │   │   └── sector/                    # SectorStatsPanel, DepartmentBadge
│   │   ├── hooks/                         # useAiFeatures, useSettingsData, useSocket
│   │   ├── lib/                           # api.ts (Axios + auto-host), socket.ts (Socket.io)
│   │   └── types/                         # Interfaces TypeScript para conversas, mensagens, Kanban
│   ├── package.json                       # Dependências e scripts do frontend
│   ├── tailwind.config.ts                 # Tema visual customizado (cores esmeralda e floresta)
│   └── tsconfig.json                      # Configurações do TypeScript
├── prisma/
│   ├── schema.prisma                      # Modelagem do banco de dados relacional
│   └── seed.ts                            # Seed de população inicial com 15 atendentes oficiais
├── public/                                # Diretório do backend para upload de mídias de atendimento
│   └── uploads/                           # Imagens, áudios e documentos enviados pelos cidadãos
├── src/                                   # Backend NestJS
│   ├── common/                            # Filtros globais, guards e utilitários
│   │   ├── guards/meta-signature.guard.ts # Validação de assinatura HMAC SHA-256
│   │   └── utils/crypto.util.ts           # Criptografia simétrica AES-256
│   ├── database/                          # PrismaModule e PrismaService
│   ├── modules/
│   │   ├── ai/                            # Serviço e rotas do Google Gemini AI
│   │   ├── auth/                          # Autenticação JWT, login e guards RBAC
│   │   ├── campaigns/                     # Gerenciamento de campanhas e cadência anti-bloqueio
│   │   ├── conversations/                 # Mensagens, caixas, notas internas e transferência
│   │   ├── geo/                           # Ocorrências geográficas com latitude/longitude
│   │   ├── meta-api/                      # Envio de mensagens e mídias via Meta Graph API
│   │   ├── public-api/                    # Endpoint seguro de consulta de protocolos municipais
│   │   ├── queues/                        # Processador assíncrono BullMQ (whatsapp-events)
│   │   ├── realtime/                      # Gateway Socket.io para push em tempo real
│   │   ├── settings/                      # Gerenciamento de operadores, departamentos, tags e horários
│   │   ├── supervision/                   # Cálculo de TMR, TMA, ranking e modo espião
│   │   └── webhook/                       # Recepção, handshake e enfileiramento de eventos Meta
│   ├── app.module.ts                      # Módulo raiz do NestJS
│   └── main.ts                            # Inicialização da aplicação, CORS e bind 0.0.0.0
├── docker-compose.yml                     # Provisionamento automático de PostgreSQL e Redis
├── ngrok.yml                              # Configuração de túnel seguro com domínio estático
├── package.json                           # Scripts e dependências do backend
├── tsconfig.json                          # Configuração TypeScript do backend
└── README.md                              # Documentação oficial do projeto
```

---

## 🗄️ 5. Modelagem de Dados & Banco de Dados (PostgreSQL + Prisma)

O schema do banco de dados foi construído com arquitetura **Multi-Tenant nativa**, garantindo total separação de dados por órgão municipal ou número:

### Principais Entidades e Relacionamentos:

```text
┌─────────────────┐       1:N       ┌─────────────────────┐
│     Tenant      │────────────────>│     Department      │
└────────┬────────┘                 └──────────┬──────────┘
         │ 1:N                                 │ 1:N
         ▼                                     ▼
┌─────────────────┐       1:N       ┌─────────────────────┐
│      User       │────────────────>│ ConversationSession │
└────────┬────────┘                 └──────────┬──────────┘
         │ 1:N                                 │ 1:N
         ▼                                     ▼
┌─────────────────┐       1:N       ┌─────────────────────┐
│  Message (User) │<────────────────│       Message       │
└─────────────────┘                 └──────────▲──────────┘
                                               │ 1:N
                                    ┌──────────┴──────────┐
                                    │       Contact       │
                                    └─────────────────────┘
```

### Detalhamento das Tabelas Principais:

1. **`tenants`:** Armazena a organização municipal, identificadores da Meta (`waba_id`, `phone_number_id`) e token de sistema criptografado (`system_user_token_enc`).
2. **`departments`:** Representa os setores oficiais da AMMA com suas respectivas chaves de menu URA (`routing_key`).
3. **`users`:** Operadores com perfil de acesso estrito (`ADMIN`, `SUPERVISOR`, `AGENT`), e-mail único e hash de senha BCrypt.
4. **`user_departments`:** Tabela associativa N:N mapeando quais atendentes podem atuar em quais setores da Autarquia.
5. **`contacts`:** Cidadãos identificados pelo número internacional do WhatsApp (`wa_id`, ex: `5585999998888`), contagem de não lidos e metadados.
6. **`conversation_sessions`:** Representa a sessão de atendimento. Contém status (`BOT_ROUTING`, `INBOX_PENDING`, `IN_PROGRESS`, `IN_ANALYSIS`, `FINISHED`), notas internas, notas de satisfação NPS (`rating`), e campos preenchidos por IA (`ai_sentiment`, `ai_summary`, `ai_category`, `ai_is_offensive`, `ai_extracted`).
7. **`messages`:** Todas as mensagens recebidas e enviadas, com identificador oficial da Meta (`wam_id`), direção (`INBOUND`, `OUTBOUND`), tipo (`TEXT`, `IMAGE`, `AUDIO`, `DOCUMENT`, `LOCATION`, etc.), link de mídia e status de entrega (`PENDING`, `SENT`, `DELIVERED`, `READ`, `FAILED`).
8. **`campaigns` & `campaign_recipients`:** Estrutura de campanhas de transmissão, com total de destinatários, contadores de envio/entrega/falha e dados variáveis por cidadão.

---

## 🌟 6. Mapeamento Completo dos Módulos e Funcionalidades (67 Requisitos)

Abaixo está o detalhamento técnico de cada um dos módulos que compõem os 67 requisitos de homologação:

---

### Módulo 1: Inteligência Artificial e Automação (Google Gemini)

Integrado via SDK oficial `@google/genai` com fallback resiliente de modelos (`gemini-2.5-flash-lite`, `gemini-2.5-flash`):

- **Chatbot Generativo:** Responde a perguntas frequentes sobre regras de descarte, poda de árvores, taxas ambientais e horários de coleta municipal.
- **Transcrição de Áudios em Texto:** Munícipes costumam relatar denúncias por áudio no WhatsApp. O sistema extrai o conteúdo do áudio e gera a transcrição legível no chat do operador.
- **Resumo Automático de Conversas:** Ao encerrar um chamado, a IA sintetiza o histórico em um parágrafo estruturado com: *Causa Raiz*, *Ações Realizadas* e *Encaminhamento Técnico*.
- **Análise de Sentimento ao Vivo:** Mede em tempo real a temperatura emocional do munícipe (`Positivo`, `Neutro` ou `Negativo`), alertando o operador com indicador visual no card.
- **Sugestão de Respostas Inteligentes:** O atendente recebe 3 sugestões de mensagens formais institucionais prontas para envio com 1 clique com base no contexto recente.
- **Classificação Automática de Assuntos:** Detecta se o tema é *Poluição Sonora*, *Corte Irregular de Árvore*, *Despejo de Efluentes* ou *Licenciamento*.
- **Detecção de Conteúdo Ofensivo & Denúncias Falsas:** Alerta imediato ao operador caso a mensagem contenha ofensas graves, desacato ou indícios de trote.
- **Tradução Multilíngue Instantânea:** Suporte para atendimento a cidadãos estrangeiros e turistas com tradução bilateral em tempo real.
- **Extração de Protocolos por IA:** Lê a narrativa do cidadão e extrai automaticamente campos como: Nome, CPF, Endereço da Ocorrência, Ponto de Referência e Tipo de Infração.
- **Previsão de Picos de Atendimento:** Análise estatística preditiva para alertar a coordenação sobre prováveis aumentos no fluxo de denúncias (ex: após chuvas fortes ou datas comemorativas).

---

### Módulo 2: Central de Atendimento Operacional (`/chat`)

Interface reativa desenhada sob a experiência consagrada do WhatsApp Web:

- **Navegação por 4 Caixas Operacionais:**
  - 📥 **Caixa de Entrada:** Triados pela URA e aguardando um atendente assumir.
  - 💬 **Em Atendimento:** Chamados ativos sob responsabilidade do operador logado.
  - ⏳ **Em Análise:** Chamados em vistoria externa ou aguardando laudo pericial.
  - ✅ **Finalizados:** Histórico integral de conversas arquivadas.
- **Auto-Scroll Instantâneo:** Ao alternar de conversa, o chat rola imediatamente até o rodapé da mensagem mais recente, sem animações lentas.
- **Envio Otimista:** A mensagem digitada aparece instantaneamente na tela do operador antes mesmo do retorno da API da Meta.
- **Identificação do Atendente nas Mensagens:** Balões de mensagens enviadas mostram o nome do fiscal ou operador responsável no topo.
- **Atalhos de Expansão de Texto (`!snippets`):** Digitar `!` no campo de texto abre menu de atalhos (`!taxas`, `!documentos`, `!horario`, `!denuncia`) expandindo textos longos padronizados.
- **Agendamento de Mensagens:** Modal de programação para envio automático em horário futuro (+30min, +1h, amanhã às 08:00 ou data específica).
- **Pesquisa de Satisfação NPS:** No momento do encerramento, o sistema dispara automaticamente mensagem solicitando avaliação de 1 a 5 estrelas ⭐.
- **Macros em Lote:** Seleção múltipla de conversas na lista para aplicar tags, transferir de setor ou finalizar chamados simultaneamente.
- **Notas Internas (Comentários Privados):** Bloco de anotações internas visível apenas para os fiscais e operadores, sem envio ao munícipe.
- **Player de Áudio e Visualizador de Anexos Integrado:** Reprodução direta de mensagens de voz e visualização de fotos/documentos PDF dentro da aplicação sem download externo.

---

### Módulo 3: Módulo Kanban de Processos Ambientais (`/kanban`)

Quadro visual de fluxo para coordenadores e fiscais:

- **5 Colunas Oficiais de Fluxo:**
  1. `Triagem Inicial`
  2. `Em Análise Técnica`
  3. `Vistoria Agendada`
  4. `Aguardando Pagamento`
  5. `Concluído`
- **Drag-and-Drop Reativo:** Movimentação fluida de cartões com atualização instantânea no banco de dados e notificação em tempo real via WebSockets.
- **Alerta Visual de SLA (Prazo Legal de 15 Dias Úteis):**
  - 🟢 **Borda Verde:** Processo aberto há até 5 dias (Dentro do prazo).
  - 🟡 **Borda Amarela:** Aberto entre 6 e 12 dias (Atenção necessária).
  - 🔴 **Borda Vermelha:** Acima de 12 dias úteis (Crítico / Atrasado).
- **Métricas por Coluna:** Indicadores no topo de cada coluna informando a quantidade de processos e tempo médio de retenção daquela fase.
- **Alternância Kanban ↔ Tabela Lista:** Botão de alternância rápida entre exibição de colunas ou listagem tabular para exportação e auditoria.
- **Filtros Avançados:** Filtro por setor, atendente responsável, período e busca por número de protocolo.

---

### Módulo 4: Dashboard BI Executivo, Supervisão & Auditoria (`/dashboard`)

Painel de controle para gestores e diretores da AMMA:

- **Indicadores Executivos Globais:** Total de conversas no dia/mês, TMR (Tempo Médio de Primeira Resposta), TMA (Tempo Médio de Atendimento) e Índice CSAT/NPS.
- **Supervisão ao Vivo dos 15 Atendentes:** Grid em tempo real indicando:
  - 🟢 **Atendendo:** Em conversa ativa com o cidadão.
  - 🔵 **Ocioso:** Disponível na fila sem chamados atribuídos.
  - 🟡 **Pausa / Foco:** Redigindo relatório ou em vistoria de campo.
- **Modo Espião Silencioso:** Coordenadores podem abrir qualquer conversa em andamento e acompanhar a digitação em tempo real, com opção de clicar em **"Assumir Atendimento"**.
- **Ranking de Produtividade & Pódio:** Reconhecimento dos melhores operadores com pódio de destaque (🥇 Ouro, 🥈 Prata, 🥉 Bronze) baseado em volume de resolução e satisfação do cidadão.
- **Exportação Analítica em CSV (Compatível com Excel):** Geração de relatórios com codificação UTF-8 com BOM para abertura perfeita no Microsoft Excel.
- **Trilha de Auditoria (Logs):** Rastreabilidade de quem assumiu, transferiu, finalizou ou editou dados de cada protocolo municipal.

---

### Módulo 5: Campanhas de Transmissão / Broadcast (`/campaigns`)

Disparo de comunicados públicos em massa com conformidade às políticas da Meta:

- **Variáveis Dinâmicas:** Personalização com `{{nome}}` do cidadão registrado no cadastro.
- **Cadência Anti-Bloqueio:** Controle de vazão com intervalo automático (400ms por mensagem) para evitar flagging de spam pela Meta.
- **Segmentação Precisa:** Disparo para toda a base, ou filtrado por setor de interesse (ex: apenas contatos de *Licenciamento*).
- **Pré-visualização WhatsApp Web:** Visualização fiel do balão de mensagem antes de confirmar o disparo oficial.
- **Métricas de Entrega:** Gráficos de barra com porcentagem de mensagens *Enviadas*, *Entregues* e eventuais *Falhas*.

---

### Módulo 6: Módulo Geoespacial de Denúncias (`/geo`)

Mapeamento georreferenciado das infrações ambientais:

- **Pins no Mapa com Coordenadas GPS:** Exibição das ocorrências enviadas via compartilhamento de localização do WhatsApp.
- **Filtro por Categoria de Ocorrência:**
  - 🔊 Poluição Sonora e Perturbação do Sossego
  - 🌳 Corte ou Poda Irregular de Árvores
  - 🗑️ Descarte Irregular de Resíduos e Entulho
  - 🔥 Queimadas Urbanas
- **Rotas com 1 Clique:** Botões diretos para abrir a localização no **Google Maps** ou **Waze** nos aparelhos dos fiscais de viatura.

---

### Módulo 7: Gerador de QR Codes Dinâmicos & Totens (`/qr-generator`)

Ferramenta para criação de pontos de contato nos equipamentos públicos:

- **Identidade Visual AMMA:** Renderização com logotipo da autarquia e cores institucionais.
- **Mensagem Pré-configurada:** O munícipe aponta a câmera e o WhatsApp já abre com o texto pré-digitado (ex: *"Olá, gostaria de registrar uma solicitação de poda"*).
- **Presets de Aplicação:** Formatos adequados para totens de atendimento, cartazes de parques ecológicos e panfletos informativos.
- **Exportação de Imagem:** Download em alta definição (formato PNG).

---

### Módulo 8: Painel de Configurações Gerais & Governança (`/settings`)

Administração total do ecossistema:

- **Gestão de Operadores (RBAC):** Criação, edição, redefinição de senhas e ativação/desativação dos 15 operadores.
- **Etiquetas e Tags Coloridas:** Cadastro de marcadores customizados (*Urgente*, *Notificação Emitida*, *Aguardando Vistoria*) sincronizados entre todos os operadores.
- **Departamentos & Chaves de URA:** Gerenciamento dos setores e dos números de redirecionamento do menu automático.
- **Templates de Respostas Rápidas:** Criação e manutenção dos modelos de respostas reutilizáveis.
- **Horário de Expediente & Mensagem de Ausência:** Configuração de turnos de trabalho (ex: Segunda a Sexta, das 08h às 17h) e resposta automática para mensagens fora do horário.

---

## 👥 7. Setorização Especializada da AMMA & Equipe Oficial (15 Atendentes)

O sistema conta com **15 operadores oficiais** cadastrados na base de dados (através do comando `npx prisma db seed`), distribuídos pelos setores estratégicos da Autarquia:

| Atendente | Setor / Lotação | Perfil (RBAC) | E-mail de Acesso | Opção Menu URA |
|---|---|---|---|---|
| **Carlos Silva** | Coordenadoria Geral | `ADMIN` | `carlos.admin@amma.gov.br` | Todos |
| **Mariana Costa** | Supervisão de Atendimento | `SUPERVISOR` | `mariana.super@amma.gov.br` | Todos |
| **Ana Souza** | Licenciamento Ambiental | `AGENT` | `ana.lic@amma.gov.br` | Opção 1 |
| **Bruno Rocha** | Licenciamento Ambiental | `AGENT` | `bruno.lic@amma.gov.br` | Opção 1 |
| **Camila Martins** | Licenciamento Ambiental | `AGENT` | `camila.lic@amma.gov.br` | Opção 1 |
| **Lucas Pereira** | Licenciamento Ambiental | `AGENT` | `lucas.lic@amma.gov.br` | Opção 1 |
| **Renato Lima** | Fiscalização e Denúncias | `AGENT` | `renato.fisc@amma.gov.br` | Opção 2 |
| **Fernanda Dias** | Fiscalização e Denúncias | `AGENT` | `fernanda.fisc@amma.gov.br` | Opção 2 |
| **Rodrigo Alves** | Fiscalização e Denúncias | `AGENT` | `rodrigo.fisc@amma.gov.br` | Opção 2 |
| **Juliana Ramos** | Fiscalização e Denúncias | `AGENT` | `juliana.fisc@amma.gov.br` | Opção 2 |
| **Gabriel Castro** | Educação Ambiental | `AGENT` | `gabriel.edu@amma.gov.br` | Opção 3 |
| **Beatriz Santos** | Educação Ambiental | `AGENT` | `beatriz.edu@amma.gov.br` | Opção 3 |
| **Thiago Ribeiro** | Educação Ambiental | `AGENT` | `thiago.edu@amma.gov.br` | Opção 3 |
| **Patricia Gomes** | Protocolo e Certidões | `AGENT` | `patricia.prot@amma.gov.br` | Opção 4 |
| **Diego Ferreira** | Protocolo e Certidões | `AGENT` | `diego.prot@amma.gov.br` | Opção 4 |

> 🔑 **Senha Padrão para Todos os Usuários do Seed:** `Amma@2026`  
> Na tela de login (`/login`), há botões de **acesso rápido em 1 clique** para testes rápidos de cada perfil.

---

## 🌐 8. API Pública de Protocolos Ambientais (`/api/public`)

Projetada com conformidade à **LGPD** e ao princípio de *Privacy by Design*. Sistemas municipais externos (como Portal da Transparência, Ouvidoria Geral ou Secretaria de Obras) podem consultar o andamento dos processos sem expor dados pessoais dos cidadãos.

### Endpoint: Consultar Status de Protocolo

```http
GET /api/public/protocol/:number
Host: localhost:3000
x-api-key: AMMA_PUB_KEY_2026_xP9q
```

#### Exemplo em cURL:
```bash
curl -X GET "http://localhost:3000/api/public/protocol/AMMA-2026-0101" \
  -H "x-api-key: AMMA_PUB_KEY_2026_xP9q"
```

#### Resposta de Sucesso (`200 OK`):
```json
{
  "protocol": "AMMA-2026-0101",
  "status": "Em Análise Técnica / Vistoria",
  "statusCode": "IN_PROGRESS",
  "department": "Fiscalização Ambiental",
  "openedAt": "2026-09-10T14:30:00.000Z",
  "closedAt": null,
  "daysOpen": 4,
  "slaLimitDays": 15,
  "slaStatus": "REGULAR",
  "lastUpdate": "2026-09-14T11:20:00.000Z"
}
```

---

## 🔒 9. Segurança, Criptografia e Webhook Meta

1. **Validação de Assinatura HMAC SHA-256 (`X-Hub-Signature-256`):**
   - O NestJS captura o buffer bruto do corpo da requisição (`rawBody: true` no `main.ts`).
   - O guard [MetaSignatureGuard](file:///c:/Users/Andreas%20Sousa/Documents/Codes/amma-whatsapp/src/common/guards/meta-signature.guard.ts) calcula o hash HMAC utilizando o `META_APP_SECRET`. Requisições não assinadas ou adulteradas são rejeitadas com `403 Forbidden`.
2. **Criptografia Simétrica de Tokens:**
   - Tokens de acesso da Meta e segredos armazenados no banco são cifrados com AES-256-CBC via utilitário `crypto.util.ts` utilizando a chave mestre de 32 bytes (`ENCRYPTION_KEY`).
3. **Controle de Acesso Baseado em Funções (RBAC):**
   - Rotas administrativas e de supervisão exigem perfil `ADMIN` ou `SUPERVISOR`, enquanto rotas operacionais de atendimento são acessíveis por `AGENT`.

---

## 🚀 10. Guia de Instalação, Configuração e Execução Local

### **Pré-requisitos**
- **Node.js** v18 ou superior instalado
- **PostgreSQL** rodando (porta 5432)
- **Redis** rodando (porta 6379)
- *(Opcional)* Docker Desktop

---

### **Passo 1: Subir PostgreSQL e Redis com Docker (Recomendado)**

Caso queira subir os bancos em segundos sem instalar nada manualmente:

```bash
docker-compose up -d
```

---

### **Passo 2: Instalar Dependências**

```bash
# Na raiz do projeto (Backend NestJS)
npm install

# Na pasta do Frontend (Next.js)
cd frontend
npm install
cd ..
```

---

### **Passo 3: Configurar Variáveis de Ambiente**

Crie o arquivo `.env` na raiz do projeto com base no modelo abaixo:

```env
PORT=3000
NODE_ENV=development

# Banco de Dados PostgreSQL
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/whatsapp_db?schema=public"

# Redis para Filas BullMQ
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# Autenticação JWT
JWT_SECRET=super_secret_jwt_key_atendimento_whatsapp_2026
JWT_EXPIRES_IN=8h

# Meta WhatsApp Cloud API (v23.0+)
META_VERIFY_TOKEN=amma_meta_verify_token_2026
META_APP_SECRET=seu_app_secret_da_meta
META_GRAPH_VERSION=v23.0

# Chave Criptográfica AES-256 (Exatamente 32 caracteres)
ENCRYPTION_KEY=12345678901234567890123456789012

# Inteligência Artificial Google Gemini
GEMINI_API_KEY=sua_chave_do_google_ai_studio
```

E no frontend (`frontend/.env.local`):

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_SOCKET_URL=http://localhost:3000
```

---

### **Passo 4: Executar Migrações do Prisma e Criar os 15 Atendentes**

```bash
# Executa migrações no banco de dados
npx prisma migrate dev --name init

# Alimenta o banco com configurações e os 15 operadores
npx prisma db seed
```

---

### **Passo 5: Iniciar o Backend e o Frontend**

Abra dois terminais:

**Terminal 1 — Backend NestJS (Porta 3000):**
```bash
npm run start:dev
```

**Terminal 2 — Frontend Next.js (Porta 3001):**
```bash
cd frontend
npm run dev
```

Abra o navegador em: **[http://localhost:3001](http://localhost:3001)**

---

## 📱 11. Acesso na Rede Local (Multi-dispositivos / Wi-Fi)

O sistema foi especialmente adaptado para permitir que **fiscais e operadores utilizem celulares, tablets ou outros notebooks conectados na mesma rede Wi-Fi**:

1. Descubra o IP do seu computador na rede local (no Windows, execute `ipconfig` no terminal, ex: `172.16.10.92` ou `192.168.1.100`).
2. O servidor frontend e o backend já estão configurados com binding em `0.0.0.0` para aceitar conexões externas.
3. No navegador de qualquer dispositivo conectado na mesma rede Wi-Fi, acesse:
   ```text
   http://SEU_IP_LOCAL:3001
   ```
4. O frontend detecta automaticamente o IP acessado e direciona a API REST e o Socket.IO para a porta `3000` do mesmo IP, funcionando perfeitamente sem erros de conexão!

---

## ⚡ 12. Scripts Disponíveis e Testes Automatizados

### **Scripts da Raiz (Backend)**
| Comando | Descrição |
|---|---|
| `npm run start:dev` | Inicia o servidor NestJS em modo watch (recarregamento automático) |
| `npm run build` | Compila o projeto TypeScript gerando o diretório `dist/` |
| `npx prisma studio` | Abre a interface gráfica para visualização e edição direta das tabelas do banco |
| `node test-webhook.js` | Dispara um webhook simulado de mensagem recebida para validar a ingestão |
| `node test-flow.js` | Executa o teste de fluxo completo com resposta da URA |
| `node encrypt-token.js`| Utilitário CLI para criptografar tokens da Meta antes de inserir no banco |

### **Scripts da Pasta `frontend/`**
| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor Next.js em modo desenvolvimento na porta `3001` |
| `npm run build` | Valida tipagens e gera o bundle de produção otimizado |
| `npm run lint` | Executa a checagem estática de código com o ESLint |

### **Scripts da Pasta `baileys-service/` (Linha Auxiliar)**
| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o microserviço Baileys em modo desenvolvimento (`tsx watch`) na porta `4000` |
| `npm run build` | Compila o microserviço TypeScript para `dist/` |
| `npm start` | Executa o microserviço compilado (`node dist/index.js`) |

> **Arquitetura Híbrida:** O atendimento oficial permanece 100% na **Meta Cloud API**. O `baileys-service/` atua como linha auxiliar on-premise para buscar fotos de perfil automaticamente (com atualização diária de 24h) e disparar convites de redirecionamento para o número oficial `(85) 3260-3836`.

---

## ⚖️ 13. Licença e Direitos

Projeto concebido e desenvolvido para a modernização, transparência e eficiência dos serviços da **Autarquia Municipal do Meio Ambiente de Eusébio — CE (AMMA)**.  
Todos os direitos reservados à administração pública municipal.
