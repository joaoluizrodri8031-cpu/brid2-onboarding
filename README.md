# Onboarding de clientes — Brid2

Escopo do processo de onboarding: o fluxo em atos, o mapa de tarefas e a hierarquia de agentes que executa cada parte.

Abra `index.html` no navegador para ver as três telas interativas. As imagens estão em `imagens/` e a estrutura em `dados/onboarding.json`.

![Fluxo em atos](imagens/1-fluxo-em-atos.png)

## Fluxo em atos

Cada ato só avança quando o **Revisor** confere o portão no fim dele.

### Ato 1 — Fechamento

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Gestor de projeto | Envia a proposta |
| 1.2 | Cliente | Assina o contrato |
| 1.3 | Cliente | Faz o pagamento |
| 1.4 | Agente Operações | Cria pasta e subpastas |
| 1.5 | Agente Operações | Ativa o cliente na base |

**Portão:** Cliente ativo na base

### Ato 2 — Boas-vindas

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Gestor de projeto | Manda as boas-vindas |
| 2.2 | Gestor de projeto | Cria o grupo no WhatsApp |
| 2.3 | Cliente | Envia acessos e logos |
| 2.4 | Agente Operações | Confere os acessos |

**Portão:** Acessos completos

### Ato 3 — Briefing

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Gestor de projeto | Envia o link do formulário |
| 3.2 | Cliente | Preenche o briefing |
| 3.3 | Agente Inteligência | Gera a ficha do cliente |
| 3.4 | Agente Inteligência | Lista lacunas p/ o kickoff |

**Portão:** Ficha do cliente pronta

### Ato 4 — Imersão

| Passo | Responsável | Tarefa |
|---|---|---|
| 4.1 | Agente Inteligência | Pesquisa concorrentes |
| 4.2 | Agente Inteligência | Audita o perfil atual |
| 4.3 | Gestor de projeto | Conduz o kickoff |
| 4.4 | Cliente | Valida as informações |

**Portão:** Ficha validada

### Ato 5 — Estratégia

| Passo | Responsável | Tarefa |
|---|---|---|
| 5.1 | Agente Estrategista | Rascunha a estratégia |
| 5.2 | Agente Estrategista | Define posicionamento e tom |
| 5.3 | Gestor de projeto | Apresenta a estratégia |
| 5.4 | Cliente | Aprova o posicionamento |

**Portão:** Posicionamento aprovado

### Ato 6 — Primeiro mês

| Passo | Responsável | Tarefa |
|---|---|---|
| 6.1 | Agente Conteúdo | Gera o calendário editorial |
| 6.2 | Agente Conteúdo | Escreve legendas e roteiros |
| 6.3 | Designer | Produz as peças |
| 6.4 | Cliente | Aprova os materiais |

**Portão:** Entra na rotina mensal

## Hierarquia de agentes

![Hierarquia de agentes](imagens/3-hierarquia-de-agentes.png)

- **Gestor de projeto** — decide, aprova e fala com o cliente. Nenhum agente fala direto com o cliente.
- **Designer** — equipe humana; produz as peças.
- **Orquestrador** (pensa) — planeja o trabalho e distribui as tarefas aos executores.
- **Executores** (fazem):
  - **Operações**: Cria pasta e subpastas; Ativa o cliente na base; Confere os acessos
  - **Inteligência**: Gera a ficha do cliente; Lista lacunas p/ o kickoff; Pesquisa concorrentes; Audita o perfil atual
  - **Estrategista**: Rascunha a estratégia; Define posicionamento e tom
  - **Conteúdo**: Gera o calendário editorial; Escreve legendas e roteiros
- **Revisor** (confere e avisa) — fora da cadeia dos executores: confere cada entrega contra o checklist, monitora prazos no ClickUp e devolve ao executor ou avisa o gestor.
- **Ficha do cliente** — gerada no passo 3.3 a partir do briefing; fonte única que todos os agentes leem.

## Mapa de tarefas

![Mapa de tarefas](imagens/2-mapa-de-tarefas.png)
