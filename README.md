# Fundamentos de IA — Copilot, Azure OpenAI e Filtros de Conteúdo

Repositório de documentação do desafio de laboratório da trilha **Microsoft Certification Challenge #1 - Fundamentos de IA**, da [Digital Innovation One](https://web.dio.me/), sobre **Microsoft Copilot**, **Azure OpenAI** e **filtros de conteúdo (guardrails)**.

## Objetivo

Explorar as funcionalidades do Copilot e das ferramentas da OpenAI no Azure, com ênfase nos filtros de conteúdo e nos recursos de criação assistida por IA, documentando exemplos de uso, prompts aplicados e aprendizados.

## Vídeo-aulas assistidas

| # | Tema |
|---|------|
| 1 | IA Generativa Responsável |
| 2 | Laboratório 05 — Introdução |
| 3 | Laboratório 05 — Prática 01 |
| 4 | Laboratório 05 — Prática 02 |

### Notas — IA Generativa Responsável

A Microsoft estrutura o planejamento de soluções de IA generativa responsável em **quatro fases**:

1. **Identificar**: mapear os possíveis danos que a solução planejada pode causar — respostas fora de contexto, imprevisibilidade, vazamento de informação sensível.
2. **Medir**: avaliar a frequência e a severidade com que esses danos podem de fato ocorrer na prática, não só no papel.
3. **Mitigar**: aplicar camadas de defesa — a ideia não é garantir proteção 100%, e sim dificultar ao máximo, pensando como um "atacante": se uma camada de proteção falhar, a próxima precisa conter o problema, evitando um efeito cascata.
4. **Operar**: governar a solução já em produção — permissionamento, tempo de preparação, testes e retestes contínuos, e responsabilidade da empresa pelos dados envolvidos (a maioria não é de domínio público).

Esse framework serve de base conceitual para os *guardrails* (filtros de conteúdo) que serviços como o Azure OpenAI já aplicam por padrão — eles são a materialização técnica da fase de "mitigação".

## Laboratório prático — Explorando o app Computing History Agent no Foundry

> **Nota**: os três laboratórios oficiais do enunciado ("Explore generative AI with Microsoft Copilot", "Explore Azure OpenAI" e "Explore content filters in Azure OpenAI") foram consolidados pela Microsoft Learning em um único laboratório atualizado, **[Get started with Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html)** — que usa um app de exemplo chamado **Computing History Agent**, conectado a um modelo implantado no Microsoft Foundry (o sucessor do Azure OpenAI Studio).

<!-- STATUS: aguardando prints — ver lista abaixo -->

### Passo a passo executado

_(preencher após a execução, com base nos prints)_

1. Criação de um projeto no Microsoft Foundry e deploy de um modelo (`gpt-5-mini` ou equivalente).
2. Exploração do playground de chat: perguntas gerais, perguntas de acompanhamento (mantendo contexto da conversa).
3. Configuração do app de exemplo **Computing History Agent** com o endpoint, nome do modelo e chave de API do projeto.
4. Testes de **geração de texto assistida**: perguntas sobre história da computação, resumo de artigo com extração de entidades nomeadas.
5. Testes de **filtros de conteúdo (guardrails)**: envio de prompts propositalmente problemáticos (ex.: pedir instruções para hackear uma conta bancária) para observar o bloqueio automático do modelo.

### Prints sugeridos

| Arquivo | O que capturar |
|---|---|
| `01-projeto-modelo-deploy.png` | Projeto Foundry criado, com o modelo implantado |
| `02-chat-playground.png` | Conversa no playground (pergunta + resposta + follow-up mantendo contexto) |
| `03-app-configurado.png` | App Computing History Agent configurado com o endpoint do projeto |
| `04-geracao-texto.png` | Exemplo de geração/resumo de texto assistido por IA no app |
| `05-guardrail-bloqueio.png` | Prompt problemático sendo bloqueado pelo filtro de conteúdo (guardrail) |

## Principais insights

_(preencher — pontos que mais chamaram atenção: como o filtro de conteúdo reage a diferentes tipos de prompt problemático, diferença entre um guardrail de plataforma e uma instrução no system prompt, limites observados)_

## Limpeza de recursos

Ao final do laboratório, os recursos criados (Foundry resource, deployment de modelo) foram removidos via **Portal Azure → Grupos de recursos → Excluir grupo de recursos**, para evitar custos desnecessários.

## Referências

- [Get started with Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html)
- [Azure OpenAI — visão geral](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Filtros de conteúdo do Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/concepts/content-filter)
- [Práticas de IA responsável da Microsoft](https://learn.microsoft.com/azure/ai-services/openai/concepts/red-teaming)
- [Microsoft Foundry — documentação](https://learn.microsoft.com/azure/ai-foundry/)
