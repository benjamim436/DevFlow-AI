# DevFlow AI — StudyFlow

Projeto acadêmico de um ecossistema multiagente para apoiar o planejamento e a documentação de um sistema de organização acadêmica chamado **StudyFlow**.

## Objetivo

O DevFlow AI simula uma equipe de desenvolvimento de software formada por agentes especializados. Cada agente contribui com uma etapa do planejamento, análise, arquitetura, interface, lógica, qualidade, gerenciamento e documentação.

O StudyFlow é o sistema usado como estudo de caso. Seu escopo inicial contempla organização de cursos, atividades acadêmicas, prazos, notas, compromissos, prioridades, status, calendário e painel principal.

## Agentes

| Nº | Agente | Responsabilidade |
|---|---|---|
| 1 | Tech Lead AI | Orientação técnica e coordenação |
| 2 | Analista de Requisitos | Levantamento e organização de requisitos |
| 3 | Arquiteto de Software | Proposta de arquitetura |
| 4 | Designer UI/UX | Planejamento da experiência e interface |
| 5 | Desenvolvedor de Lógica | Regras e lógica de negócio |
| 6 | Desenvolvedor de Interface | Estrutura da interface |
| 7 | Engenheiro de QA | Estratégia e cenários de teste |
| 8 | Gerente de Projeto | Planejamento, entregas e riscos |
| 9 | Redator Técnico | Consolidação da documentação |

> Observação: o enunciado apresenta uma divergência entre o título “8 agentes” e a enumeração de nove funções. O projeto considera as nove funções enumeradas.

## Estrutura do repositório

```text
DevFlow-AI/
├── README.md
├── docs/
│   ├── Documentacao_Entrega_DevFlow_AI_StudyFlow.md
│   ├── Especificacao_Tecnica_StudyFlow.md
│   └── Projeto_DevFlow_AI.pdf
├── prompts/
│   └── DevFlow_AI_Todos_os_Prompts_Corrigidos.docx
├── agentes/
│   ├── Agente_6_Interface.txt
│   ├── Agente_7_QA_Revisao.txt
│   └── Agente_8_Gerenciamento.txt
└── evidencias/
    └── capturas-de-tela-das-execucoes-e-workflows
```

Os nomes acima representam a organização sugerida. Inclua somente os arquivos que realmente estiverem disponíveis; não crie evidências ou resultados que não foram produzidos.

## Como o trabalho foi realizado

Os agentes foram configurados como workflows individuais no n8n e testados individualmente. A integração automática completa entre todos os workflows não foi confirmada. Portanto, este repositório não afirma que houve uma orquestração ponta a ponta totalmente automatizada.

A especificação do StudyFlow é preliminar: propostas técnicas e decisões ainda não confirmadas devem ser tratadas como sugestões ou pontos pendentes, não como requisitos aprovados. Os cenários de QA são planejados e não representam testes executados em uma implementação funcional.

## Conteúdo da entrega

- Documentação do projeto e respostas às questões da atividade.
- Prompts revisados dos agentes.
- Especificação técnica preliminar do StudyFlow.
- Arquivos de apoio dos agentes disponíveis.
- Evidências reais da configuração e dos testes individuais, quando adicionadas.

## Segurança

Não publique credenciais, tokens, chaves de API, cookies, links privados de acesso ou dados pessoais. Antes de exportar workflows do n8n, verifique se os arquivos JSON não contêm credenciais ou informações secretas.
