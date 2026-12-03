# DevFlow AI — Documentação da atividade

**Sistema planejado:** StudyFlow  
**Equipe:** DevFlow AI  
**Status:** documentação consolidada; integração automática entre workflows não comprovada.

## 1. Apresentação do projeto

A DevFlow AI é uma equipe de agentes de inteligência artificial organizada para simular uma equipe de desenvolvimento de software. O StudyFlow é o sistema acadêmico planejado por essa equipe.

O StudyFlow tem como objetivo apoiar estudantes na organização de cursos, atividades, prazos, notas, compromissos, prioridades e status, por meio de um calendário e de um dashboard.

A atividade consiste em produzir uma proposta de software por meio de conversas entre agentes. O foco é a colaboração, a documentação e a demonstração do funcionamento dos agentes, não a implementação do sistema StudyFlow.

## 2. Escopo conhecido do StudyFlow

O briefing confirma apenas estas áreas:

- Organização de cursos.
- Organização de atividades.
- Gerenciamento de prazos.
- Registro/organização de notas.
- Organização de compromissos.
- Definição/visualização de prioridades e status.
- Calendário.
- Dashboard.

Detalhes como campos obrigatórios, permissões, cálculo de médias, recorrência, integrações externas, tecnologias e metas de desempenho não foram confirmados no briefing. Devem permanecer identificados como recomendações ou pendências, não como requisitos aprovados.

## 3. Equipe de agentes

| Nº | Agente | Responsabilidade |
|---|---|---|
| 1 | Tech Lead AI | Coordena a equipe, distribui tarefas, acompanha dependências e trata conflitos. |
| 2 | Analista de Requisitos | Extrai requisitos, identifica ambiguidades e registra dúvidas. |
| 3 | Arquiteto de Software | Propõe arquitetura, camadas e tecnologias, distinguindo recomendações de decisões. |
| 4 | Designer UI/UX | Planeja experiência, telas, navegação e acessibilidade. |
| 5 | Desenvolvedor de Lógica de Negócio | Descreve regras, fluxos, validações e endpoints conceituais quando aplicável. |
| 6 | Desenvolvedor de Interface | Detalha telas, componentes, estados e interações, sem implementar código. |
| 7 | Engenheiro de Testes (QA) | Planeja cenários de teste e classifica inconsistências, riscos e dúvidas. |
| 8 | Gerente de Projeto | Organiza atividades, responsáveis, dependências, prazos e impedimentos. |
| 9 | Redator Técnico | Consolida as entregas em documentação técnica e registra pendências. |

**Observação sobre a quantidade:** o enunciado apresenta uma divergência: o título menciona “Estrutura de Agentes (8)”, mas enumera nove papéis, incluindo o Redator Técnico como agente 9. A equipe manteve os nove papéis, conforme a lista e a biblioteca de prompts.

## 4. Personalidade e papel dos agentes

Cada agente recebeu uma personalidade alinhada à sua função. O objetivo foi diferenciar a forma de analisar e comunicar, sem permitir que a personalidade substituísse os requisitos do projeto.

- **Tech Lead:** perfil estratégico e organizado, favorecendo priorização, coordenação e visão geral.
- **Analista de Requisitos:** perfil investigativo e objetivo, favorecendo a identificação de requisitos, ambiguidades e informações ausentes.
- **Arquiteto:** perfil técnico e pragmático, favorecendo soluções proporcionais ao escopo e a análise de trade-offs.
- **Designer UI/UX:** perfil criativo e atento à acessibilidade, favorecendo clareza, navegação e experiência do usuário.
- **Desenvolvedor de Lógica:** perfil analítico e detalhista, favorecendo regras consistentes e fluxos compreensíveis.
- **Desenvolvedor de Interface:** perfil colaborativo e lógico, favorecendo a decomposição das telas em componentes e estados.
- **QA:** perfil crítico e cuidadoso, favorecendo a identificação de lacunas e a definição de cenários verificáveis.
- **Gerente de Projeto:** perfil proativo e organizado, favorecendo a distribuição de tarefas e o acompanhamento de dependências.
- **Redator Técnico:** perfil preciso e sistemático, favorecendo padronização, rastreabilidade e registro de pendências.

## 5. Roteiro textual das interações

O roteiro abaixo descreve o processo realizado e diferencia a execução individual comprovada da integração automática que ainda não foi confirmada.

1. **Definição do briefing:** foi estabelecido que o StudyFlow seria um sistema de organização acadêmica com cursos, atividades, prazos, notas, compromissos, prioridades, status, calendário e dashboard.
2. **Criação dos agentes:** foram criados nove workflows separados no n8n, cada um com papel, personalidade, instruções e mensagem inicial próprias.
3. **Coordenação inicial:** o Agente 1 (Tech Lead) foi executado para interpretar o briefing, apontar lacunas e indicar a sequência de trabalho.
4. **Requisitos:** o Agente 2 (Analista) foi utilizado para estruturar os requisitos e registrar pontos ainda não definidos.
5. **Planejamento especializado:** as entregas foram encaminhadas aos agentes responsáveis por arquitetura (3), UX/UI (4), lógica de negócio (5) e interface (6), conforme o material disponível.
6. **Qualidade:** o Agente 7 (QA) produziu cenários preliminares de teste. Esses cenários são um plano de validação; não representam testes executados em um produto implementado.
7. **Planejamento do trabalho:** o Agente 8 (Gerente de Projeto) organizou atividades, dependências, riscos e pendências. Sua saída registrou limitações de contexto entre workflows.
8. **Consolidação:** o Agente 9 (Redator Técnico) foi executado separadamente para redigir as seções da documentação a partir das entregas já produzidas. Os agentes 2 a 8 não foram reexecutados apenas para gerar o texto.
9. **Revisão humana:** foram corrigidas afirmações não sustentadas, props inventadas, funcionalidades adicionais apresentadas como se fossem confirmadas e inconsistências entre as seções.
10. **Resultado:** foi reunida uma documentação preliminar do StudyFlow e foram registradas as limitações e decisões pendentes.

### Limitação importante da orquestração

Os workflows foram criados separadamente. A existência de prompts com instruções de colaboração não faz com que um workflow leia automaticamente a conversa ou a saída de outro. Para haver colaboração automática, o n8n precisa encaminhar explicitamente os dados entre workflows.

Houve preparação de um gatilho de execução por outro workflow no Agente 2, mas o registro disponível não confirma que o schema de entrada e a chamada entre workflows tenham sido concluídos e testados. Portanto, não se deve afirmar que a orquestração automática completa foi implementada.

## 6. Respostas às questões da atividade

### 6.1 Como o papel e a personalidade do seu agente influenciaram as decisões finais?

A divisão por papéis permitiu analisar o StudyFlow por perspectivas diferentes. O Analista de Requisitos ajudou a separar o escopo confirmado das dúvidas; o Arquiteto apresentou alternativas técnicas; o Designer e o Desenvolvedor de Interface organizaram a experiência e a estrutura das telas; o Desenvolvedor de Lógica detalhou comportamentos; o QA identificou cenários e lacunas; o Gerente de Projeto organizou dependências; e o Redator Técnico consolidou os resultados.

As personalidades influenciaram principalmente o estilo de análise e a prioridade dada a cada aspecto. Por exemplo, o QA adotou uma postura mais crítica, enquanto o Designer priorizou clareza e usabilidade. As decisões finais, entretanto, precisaram considerar o briefing e a revisão da equipe, pois sugestões dos agentes não poderiam ser tratadas automaticamente como requisitos aprovados.

### 6.2 Houve conflitos entre os agentes? Como o orquestrador poderia resolvê-los?

Sim. Foram identificadas divergências e sobreposições entre entregas. Um exemplo foi a interpretação de “Notas”: em uma entrega, o termo apareceu como anotações textuais, enquanto o escopo do StudyFlow também contempla notas acadêmicas/avaliações. Outro ponto foi a inclusão de funcionalidades adicionais, como sincronização com calendário externo, comentários, anexos e ações em lote, sem confirmação no briefing.

Também houve limitações de comunicação: como os agentes estavam em workflows separados, nem todos receberam automaticamente as entregas anteriores. Isso gerou respostas genéricas ou pedidos de materiais que não haviam sido encaminhados.

O Tech Lead pode resolver esses conflitos comparando as entregas com o briefing, identificando a origem da divergência, solicitando revisão ao agente responsável e registrando a decisão ou a pendência. O orquestrador também deve encaminhar explicitamente o contexto e as saídas anteriores ao próximo agente, em vez de depender de memória compartilhada inexistente.

### 6.3 Quais seriam os riscos se um agente estivesse mal configurado (prompt mal escrito)? Responda para cada agente.

| Agente | Risco de um prompt mal escrito |
|---|---|
| 1 — Tech Lead | Distribuir tarefas fora de ordem, ignorar dependências ou tratar sugestões como decisões aprovadas. |
| 2 — Analista de Requisitos | Inventar requisitos, deixar ambiguidades sem registro ou confundir necessidades com soluções técnicas. |
| 3 — Arquiteto | Recomendar uma arquitetura excessivamente complexa ou escolher tecnologias sem base nos requisitos. |
| 4 — Designer UI/UX | Criar telas e funcionalidades fora do escopo ou propor uma navegação incompatível com as necessidades do sistema. |
| 5 — Desenvolvedor de Lógica | Inventar regras, validações, cálculos ou endpoints que não foram definidos. |
| 6 — Desenvolvedor de Interface | Criar componentes, propriedades e interações sem respaldo nos requisitos ou nas diretrizes de UX. |
| 7 — QA | Definir resultados esperados sem regra documentada, classificar dúvidas como falhas ou afirmar que testes foram executados quando apenas foram planejados. |
| 8 — Gerente de Projeto | Inventar prazos, aprovações, responsáveis ou estados de tarefas, gerando um planejamento incorreto. |
| 9 — Redator Técnico | Omitir divergências, misturar propostas com decisões aprovadas ou declarar a documentação completa mesmo com lacunas. |

### 6.4 Que melhorias você faria ou fez para aprimorar a coordenação multiagente?

Foram adotadas ou propostas as seguintes melhorias:

1. Padronizar os prompts com objetivo, responsabilidades, entradas, regras e formato de saída.
2. Diferenciar requisito confirmado, decisão aprovada, recomendação, sugestão e pendência.
3. Reforçar que cada agente não deve inventar funcionalidades, tecnologias, prazos ou regras.
4. Encaminhar a saída real do agente anterior como entrada do próximo, junto com o briefing relevante.
5. Manter o Tech Lead responsável por revisar conflitos e encaminhar decisões.
6. Fazer o QA classificar separadamente falhas confirmadas, inconsistências documentais, riscos hipotéticos e dúvidas.
7. Fazer o Redator Técnico preservar a origem das informações e registrar lacunas, sem transformar propostas em decisões.
8. Registrar inputs, outputs e evidências das execuções para permitir rastreabilidade.
9. Testar primeiro uma chamada simples entre dois workflows antes de ampliar a integração para toda a equipe.

Essas melhorias reduzem perda de contexto, respostas genéricas, contradições e invenção de informações.

## 7. Evidências de funcionamento

A documentação de continuidade registra que os nove workflows foram criados e testados individualmente. Também registra revisões específicas dos agentes 6, 7, 8 e 9.

Para a entrega no GitHub, devem ser incluídas capturas de tela reais que mostrem:

- A estrutura dos workflows no n8n.
- As instruções e mensagens iniciais dos agentes.
- Execuções individuais com resultado.
- A saída dos agentes especialistas.
- A execução do Redator Técnico e a documentação consolidada.
- Se a integração entre workflows for concluída, uma execução que mostre o encaminhamento real de dados entre pelo menos dois agentes.

**Não inserir capturas fictícias.** Se uma evidência não estiver disponível, registrar como pendente. Ocultar chaves de API, tokens e credenciais antes de publicar qualquer print.

## 8. Organização sugerida do repositório GitHub

```text
DevFlow-AI/
├── README.md
├── docs/
│   ├── Especificacao_Tecnica_StudyFlow.md
│   ├── Roteiro_Interacoes.md
│   ├── Respostas_Atividade.md
│   └── Decisoes_e_Pendencias.md
├── prompts/
│   └── DevFlow_AI_Todos_os_Prompts_Corrigidos.docx
├── inputs/
│   └── Briefing_StudyFlow.md
├── workflows/
│   └── exports-json/
└── evidencias/
    ├── agentes/
    └── execucoes/
```

Os arquivos devem ser incluídos somente quando estiverem disponíveis e revisados. Exportações de workflows não devem conter credenciais ou segredos.

## 9. Pendências e limitações registradas

- Confirmar com o professor/equipe a divergência entre o título “8 agentes” e a enumeração de nove papéis no enunciado.
- Verificar se a chamada entre workflows foi concluída; o material disponível não comprova a integração automática completa.
- Inserir as capturas de tela reais das execuções.
- Incluir a especificação técnica consolidada do StudyFlow e a biblioteca de prompts revisados no repositório.
- Manter como preliminares as decisões técnicas e funcionais que não foram aprovadas pela equipe/professor.

## 10. Conclusão

A DevFlow AI foi estruturada como uma equipe de nove agentes especializados para planejar o StudyFlow. A experiência demonstrou a utilidade da divisão de responsabilidades e também evidenciou a importância de fornecer contexto explícito, padronizar prompts e revisar as respostas antes de consolidar decisões.

O principal aprendizado foi que a colaboração multiagente depende não apenas de prompts individuais, mas também de uma orquestração que encaminhe corretamente as informações entre os workflows. A documentação registra o que foi produzido, as limitações observadas e as melhorias necessárias, sem afirmar que o sistema StudyFlow foi implementado ou que a integração automática completa foi concluída.
