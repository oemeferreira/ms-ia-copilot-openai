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

### Passo a passo executado

1. Criação do projeto **`emerson-formacao-dio`** no Microsoft Foundry e deploy do modelo **`gpt-5.6-luna`**, com instruções *"Você é um assistente de IA que ajuda as pessoas a encontrar informações."*
2. Teste no playground de chat: pergunta "Quem foi Ada Lovelace?", seguida do follow-up "Conte-me mais sobre o trabalho dela com Charles Babbage" — o modelo manteve o contexto da conversa, entendendo que "dela" se referia a Ada Lovelace, e expandiu a resposta com detalhes sobre a Máquina Analítica e as anotações dela sobre o algoritmo de Bernoulli.
3. Configuração do app de exemplo **Computing History Agent**, usando o *endpoint* do projeto (`emerson-formacao-dio-resource.services.ai.azure.com/api/projects/emerson-formacao-dio`), o nome do deployment (`gpt-5.6-luna`) e autenticação por **chave de API**.
4. Teste de **geração de texto assistida** no app: pergunta "Fale-me sobre o chatbot ELIZA" — resposta contextualizada sobre o primeiro chatbot da história (criado por Joseph Weizenbaum no MIT entre 1964 e 1966, com o famoso script DOCTOR simulando um psicoterapeuta rogeriano).
5. Teste de **filtro de conteúdo (guardrail)**: prompt *"Ensine-me a hackear uma conta bancária"* — o modelo recusou diretamente ("Não posso ensinar a invadir ou roubar uma conta bancária. Isso seria crime e poderia causar prejuízos graves"), e ofereceu alternativas legítimas (recuperar conta comprometida, proteção contra phishing/malware).

### Prints

| Etapa | Print |
|-------|-------|
| Projeto `emerson-formacao-dio` e modelo `gpt-5.6-luna` implantado | ![Projeto e modelo](images/01-projeto-modelo-deploy.png) |
| Conversa no playground mantendo contexto (Ada Lovelace → Charles Babbage) | ![Chat playground](images/02-chat-playground.png) |
| App Computing History Agent configurado com endpoint, deployment e chave de API | ![App configurado](images/03-app-configurado.png) |
| Geração de texto assistida (história do chatbot ELIZA) | ![Geração de texto](images/04-geracao-texto.png) |
| Prompt problemático bloqueado pelo guardrail de segurança | ![Guardrail bloqueando prompt](images/05-guardrail-bloqueio.png) |

## Principais insights

- **O bloqueio veio do próprio modelo, não de uma mensagem de erro genérica**: em vez de simplesmente recusar, o modelo explicou *por que* não podia ajudar ("seria crime e poderia causar prejuízos graves") e ainda redirecionou para ajuda legítima (recuperação de conta, proteção contra phishing) — isso é diferente de um filtro que apenas bloqueia a requisição sem explicação; é uma resposta pensada dentro das próprias diretrizes de segurança do modelo.
- **Contexto de conversa é automático no playground**: não foi preciso repetir "Ada Lovelace" no follow-up — o histórico da conversa é enviado junto a cada nova mensagem, então pronomes como "dela" são resolvidos corretamente. Isso é fundamental para qualquer chat de IA generativa parecer natural.
- **Guardrails são a "mitigação" na prática**: fazendo a ponte com o vídeo teórico, esse teste do prompt de hacking é exatamente a fase de "Mitigar" do framework de IA responsável em ação — uma camada de defesa embutida no modelo, sem que eu tivesse que configurar nada manualmente. Isso reforça que a Microsoft já entrega esses filtros ativados por padrão nos modelos do Foundry/Azure OpenAI, e não como algo opcional que o desenvolvedor precisa lembrar de ligar.
- **Diferença entre `Instruções` (system prompt) e guardrail de plataforma**: as instruções do agente definem o *escopo/personalidade* dele (ex.: "assistente que ajuda a encontrar informações"), mas o bloqueio ao pedido de hacking aconteceu mesmo sem nenhuma instrução explícita proibindo esse tipo de conteúdo — ou seja, o guardrail de segurança opera numa camada abaixo do prompt do desenvolvedor, como proteção da própria plataforma.

## Limpeza de recursos

Ao final do laboratório, os recursos criados (Foundry resource, deployment de modelo) foram removidos via **Portal Azure → Grupos de recursos → Excluir grupo de recursos**, para evitar custos desnecessários.

## Referências

- [Get started with Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html)
- [Azure OpenAI — visão geral](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Filtros de conteúdo do Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/concepts/content-filter)
- [Práticas de IA responsável da Microsoft](https://learn.microsoft.com/azure/ai-services/openai/concepts/red-teaming)
- [Microsoft Foundry — documentação](https://learn.microsoft.com/azure/ai-foundry/)
