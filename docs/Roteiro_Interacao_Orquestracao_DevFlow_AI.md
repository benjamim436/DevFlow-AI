# Roteiro de Interação e Orquestração dos Agentes — DevFlow AI

## 1. Objetivo

Este documento apresenta a organização do trabalho realizado pelos nove agentes de IA do DevFlow AI durante a elaboração da proposta do sistema StudyFlow.

O processo foi organizado em etapas, nas quais cada agente recebeu uma responsabilidade específica, contribuindo com uma perspectiva diferente do desenvolvimento de software.

## 2. Entrada inicial do projeto

O ponto de partida foi o briefing do StudyFlow, que apresentou a proposta de um sistema acadêmico para organizar:

- Cursos;
- Atividades acadêmicas;
- Prazos;
- Notas;
- Compromissos;
- Prioridades;
- Status;
- Calendário;
- Dashboard.

Esse briefing serviu como referência para orientar os agentes e manter as propostas relacionadas ao objetivo principal do sistema.

## 3. Etapas de trabalho dos agentes

### Agente 1 — Tech Lead AI

Responsável pela coordenação geral do projeto, interpretação do briefing e organização das responsabilidades dos demais agentes.

Sua função é manter o trabalho alinhado ao objetivo do StudyFlow e identificar possíveis inconsistências entre as entregas.

### Agente 2 — Analista de Requisitos

Responsável por analisar o briefing e identificar os requisitos funcionais e não funcionais do sistema.

Sua contribuição consiste em organizar as necessidades do StudyFlow e apontar informações que precisam de esclarecimento.

### Agente 3 — Arquiteto de Software

Responsável por elaborar uma proposta de organização técnica do sistema.

Considera aspectos de arquitetura, componentes e possíveis tecnologias, mantendo como pendentes as decisões que ainda não foram aprovadas.

### Agente 4 — Designer UI/UX

Responsável por planejar a experiência do usuário e a organização visual do StudyFlow.

Sua atuação considera a facilidade de navegação, a organização das informações e a apresentação das funcionalidades.

### Agente 5 — Desenvolvedor de Lógica de Negócio

Responsável por analisar os comportamentos e as regras de negócio relacionadas às funcionalidades do sistema.

Sua contribuição busca detalhar como as funcionalidades devem se comportar, respeitando o escopo definido no briefing.

### Agente 6 — Desenvolvedor de Interface

Responsável por estruturar a proposta de interface, incluindo telas, componentes e interações.

Sua entrega apresentou seis áreas principais: Dashboard, Courses, Activities, Activity Details, Calendar & Commitments e Notes.

A área Notes representa anotações textuais e não deve ser confundida automaticamente com as notas acadêmicas previstas no escopo.

### Agente 7 — Engenheiro de Testes (QA)

Responsável por planejar os testes e analisar possíveis problemas relacionados aos requisitos e funcionalidades.

Produziu 17 cenários preliminares, identificados de SF-T01 a SF-T17.

Esses cenários representam um planejamento de testes, não resultados de testes executados em uma aplicação funcional.

### Agente 8 — Gerente de Projeto

Responsável por organizar as atividades, dependências, riscos e planejamento geral do projeto.

Sua entrega apresentou uma proposta de gerenciamento. Parte do planejamento permaneceu genérica devido à ausência de transmissão automática das entregas dos agentes anteriores.

### Agente 9 — Redator Técnico

Responsável por consolidar as informações em uma documentação técnica organizada.

Sua proposta reuniu aspectos de requisitos, arquitetura, interface, regras de negócio, qualidade, planejamento e pontos de atenção.

As informações que ainda não tinham aprovação foram mantidas como propostas ou pendências.

## 4. Organização do fluxo de trabalho

A sequência lógica de colaboração foi organizada da seguinte maneira:

1. O Tech Lead interpreta o briefing e organiza as responsabilidades.
2. O Analista de Requisitos identifica e documenta as necessidades do sistema.
3. O Arquiteto de Software e o Designer UI/UX elaboram propostas técnicas e visuais.
4. Os desenvolvedores de Lógica de Negócio e Interface detalham os comportamentos e a estrutura da interface.
5. O QA planeja cenários para avaliar as funcionalidades propostas.
6. O Gerente de Projeto organiza as atividades, dependências e riscos.
7. O Redator Técnico consolida as informações produzidas na documentação.

Essa sequência representa a organização metodológica do trabalho, não uma cadeia de execução automática comprovada entre os workflows.

## 5. Execução e integração dos workflows

Os nove agentes foram configurados como workflows individuais no n8n Cloud e testados separadamente.

As entregas produzidas foram utilizadas como base para a elaboração e revisão da documentação do StudyFlow.

Entretanto, não foi comprovada a integração automática ponta a ponta entre todos os workflows. Portanto, não se considera que todas as informações tenham sido transmitidas automaticamente de um agente para outro.

Essa limitação foi considerada durante a consolidação do projeto, principalmente nas entregas de gerenciamento e documentação técnica.

## 6. Pontos identificados durante o processo

Durante a análise das entregas, foram identificadas algumas situações que exigiram atenção:

- Algumas propostas apresentaram funcionalidades que não estavam confirmadas no briefing.
- Determinadas entregas ficaram genéricas por falta de contexto anterior.
- Algumas informações precisaram ser revisadas para evitar contradições.
- Foi necessário diferenciar requisitos confirmados de sugestões e decisões pendentes.
- A integração automática entre os workflows permaneceu como uma melhoria futura.

## 7. Melhorias propostas para a orquestração

Para aprimorar a colaboração entre os agentes, foram identificadas as seguintes melhorias:

- Padronizar o formato de entrada e saída de cada agente.
- Encaminhar explicitamente as entregas necessárias para os agentes seguintes.
- Definir dependências entre as etapas.
- Solicitar que cada agente identifique informações confirmadas, sugestões e pendências.
- Implementar uma revisão de consistência pelo Tech Lead.
- Registrar divergências e decisões tomadas durante o processo.
- Validar a comunicação entre workflows antes de considerar a orquestração automática concluída.

## 8. Considerações finais

O DevFlow AI demonstrou como agentes especializados podem contribuir para diferentes etapas da elaboração de uma proposta de software.

A divisão de responsabilidades permitiu analisar o StudyFlow sob perspectivas de requisitos, arquitetura, experiência do usuário, lógica de negócio, interface, qualidade, gerenciamento e documentação.

Apesar de os workflows terem sido testados individualmente, a integração automática completa permanece como uma possibilidade de evolução do projeto.

O processo também demonstrou a importância de fornecer contexto adequado, estabelecer limites para cada agente e revisar as informações antes de consolidá-las em uma documentação final.
