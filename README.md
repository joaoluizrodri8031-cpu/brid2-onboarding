# Processos Brid2

Fluxos de trabalho da Brid2 organizados em atos, com o responsável de cada passo (cliente, equipe ou agente de IA) e a hierarquia de agentes que executa cada parte. Baseado no card modelo de onboarding do Workspace VX.

| Processo | Página | Passos | Onde a IA entra |
|---|---|---|---|
| Onboarding de clientes | https://joaoluizrodri8031-cpu.github.io/brid2-onboarding/ | 22 | Inteligência (5), Estrategista (1) |
| Onboarding de social media | https://joaoluizrodri8031-cpu.github.io/brid2-onboarding/social/ | 8 | Conteúdo (1) |
| Onboarding de tráfego pago | https://joaoluizrodri8031-cpu.github.io/brid2-onboarding/trafego/ | 13 | Públicos (2) |
| Configuração de CRM | https://joaoluizrodri8031-cpu.github.io/brid2-onboarding/crm/ | 6 | — |
| Onboarding de sites e LPs | https://joaoluizrodri8031-cpu.github.io/brid2-onboarding/sites/ | 15 | Conteúdo (3), Desenvolvimento (1) |

Cada página tem o fluxo em atos, o mapa de tarefas e a hierarquia de agentes. Os dados estruturados estão em `dados/` e as imagens em `imagens/`.

**Regra de divisão:** o que exige acesso a contas, logins e códigos do cliente fica com a equipe; pesquisa, análise, texto e estrutura ficam com os agentes. Todo ato termina num portão conferido pelo Revisor.

## Onboarding de clientes

![Onboarding de clientes](imagens/onboarding-fluxo.png)

### Ato 1 — Fechamento

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Cliente | Assinatura do contrato |
| 1.2 | Cliente | Pagamento inicial |
| 1.3 | Gestor de projeto | Criação de pasta |
| 1.4 | Gestor de projeto | Cadastro do cliente no WS |
| 1.5 | Gestor de projeto | Card em Documentação |
| 1.6 | Gestor de projeto | Cadastro na cobrança |
| 1.7 | Gestor de projeto | Cria o grupo no WhatsApp |

**Portão:** Cliente cadastrado e no grupo

### Ato 2 — Boas-vindas

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Gestor de projeto | Recepção no grupo |
| 2.2 | Gestor de projeto | Solicita acessos e IDV |
| 2.3 | Gestor de projeto | Valida acessos (call) |

**Portão:** Acessos validados

### Ato 3 — Briefing

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Gestor de projeto | Envia o link do briefing |
| 3.2 | Agente Inteligência | Validação do briefing |
| 3.3 | Gestor de projeto | Salva briefing na pasta |
| 3.4 | Gestor de projeto | Completa o card do cliente |
| 3.5 | Agente Inteligência | Lista lacunas p/ kickoff |

**Portão:** Card do cliente completo

### Ato 4 — Imersão e estratégia

| Passo | Responsável | Tarefa |
|---|---|---|
| 4.1 | Agente Inteligência | Pesquisa de concorrentes |
| 4.2 | Agente Inteligência | Auditoria de perfis |
| 4.3 | Agente Inteligência | Análise SWOT |
| 4.4 | Agente Estrategista | Estratégia |
| 4.5 | Equipe | Valida análise e estratégia |
| 4.6 | Gestor de projeto | Agenda o kickoff |
| 4.7 | Gestor de projeto | Kickoff efetuado |

**Portão:** Kickoff realizado

## Onboarding de social media

![Onboarding de social media](imagens/social-fluxo.png)

### Ato 1 — Preparação

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Gestor de projeto | Auditoria dos perfis |
| 1.2 | Gestor de projeto | Cadastro no MLabs |

**Portão:** Perfis prontos

### Ato 2 — Planejamento

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Agente Conteúdo | Calendário editorial inicial |
| 2.2 | Designer | Padrão de IDV e design |

**Portão:** Calendário e IDV prontos

### Ato 3 — Aprovação

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Equipe | Aprova calendário e IDV |
| 3.2 | Gestor de projeto | Call de aprovação c/ cliente |

**Portão:** Aprovado pelo cliente

### Ato 4 — Produção

| Passo | Responsável | Tarefa |
|---|---|---|
| 4.1 | Designer | Produção de peças |
| 4.2 | Cliente | Aprova primeiras postagens |

**Portão:** Primeiras postagens aprovadas

## Onboarding de tráfego pago

![Onboarding de tráfego pago](imagens/trafego-fluxo.png)

### Ato 1 — Contas e rastreio

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Gestor de tráfego | Validação de acessos |
| 1.2 | Gestor de tráfego | Auditoria das contas |
| 1.3 | Gestor de tráfego | Validação de pixels |
| 1.4 | Gestor de tráfego | Configura conversões |
| 1.5 | Gestor de tráfego | Configura CRM e funil |

**Portão:** Contas e rastreio prontos

### Ato 2 — Públicos

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Gestor de tráfego | Confirma objetivos e verbas |
| 2.2 | Agente Públicos | Gera personas e públicos |
| 2.3 | Agente Públicos | Sugere exclusões |
| 2.4 | Gestor de tráfego | Revisão final do público |

**Portão:** Públicos aprovados

### Ato 3 — Lançamento

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Gestor de tráfego | Solicita os criativos |
| 3.2 | Cliente | Aprova criativos no grupo |
| 3.3 | Gestor de tráfego | Sobe as campanhas |
| 3.4 | Gestor de tráfego | Confere o rastreamento |

**Portão:** Campanhas no ar

## Configuração de CRM

![Configuração de CRM](imagens/crm-fluxo.png)

### Ato 1 — Conta

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Gestor de projeto | Envia link de criação |
| 1.2 | Gestor de projeto | Confirma criação da conta |

**Portão:** Conta criada

### Ato 2 — Configuração

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Gestor de projeto | Estágios, TAGs e qualidades |
| 2.2 | Gestor de projeto | Subdomínio de cada funil |
| 2.3 | Gestor de projeto | Configuração dos funis |

**Portão:** Funis configurados

### Ato 3 — Validação

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Gestor de projeto | Validação do CRM |

**Portão:** CRM validado

## Onboarding de sites e LPs

![Onboarding de sites e LPs](imagens/sites-fluxo.png)

### Ato 1 — Conteúdo

| Passo | Responsável | Tarefa |
|---|---|---|
| 1.1 | Agente Conteúdo | Análise do briefing |
| 1.2 | Agente Conteúdo | Referências externas |
| 1.3 | Agente Conteúdo | Estrutura e conteúdo |
| 1.4 | Cliente | Aprovação com o cliente |
| 1.5 | Gestor de projeto | Verifica material pendente |

**Portão:** Conteúdo aprovado

### Ato 2 — Preparação

| Passo | Responsável | Tarefa |
|---|---|---|
| 2.1 | Gestor de projeto | Acesso e compra do domínio |
| 2.2 | Gestor de projeto | Card para o webdesigner |

**Portão:** Card do webdesigner pronto

### Ato 3 — Construção

| Passo | Responsável | Tarefa |
|---|---|---|
| 3.1 | Webdesigner | Versão online p/ aprovação |
| 3.2 | Cliente | Validação com o cliente |

**Portão:** Página validada

### Ato 4 — Rastreamento

| Passo | Responsável | Tarefa |
|---|---|---|
| 4.1 | Agente Desenvolvimento | TAGs globais e snippets |
| 4.2 | Webdesigner | Scripts, pixels e CTAs |
| 4.3 | Webdesigner | Script de UTM (CRM) |

**Portão:** Rastreamento configurado

### Ato 5 — Publicação

| Passo | Responsável | Tarefa |
|---|---|---|
| 5.1 | Gestor de projeto | Teste em celular e desktop |
| 5.2 | Webdesigner | Configura domínio/hosting |
| 5.3 | Webdesigner | Publicação final |

**Portão:** Site publicado
