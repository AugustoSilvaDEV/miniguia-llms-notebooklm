# LLMs e Engenharia de Prompts: Miniguia de Estudo com NotebookLM

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO com o objetivo de utilizar a Inteligência Artificial como ferramenta de aprendizagem ativa.

O tema escolhido para o meu Caderno Temático foi **Large Language Models (LLMs) e Engenharia de Prompts**, com foco em compreender como os modelos de linguagem funcionam, como podem ser utilizados e quais são suas limitações, riscos e boas práticas.

O estudo foi organizado com apoio do NotebookLM, utilizando fontes selecionadas para realizar uma pesquisa orientada, testar diferentes prompts e consolidar os principais conhecimentos adquiridos.

---

## Objetivos

Os principais objetivos deste estudo foram:

* Compreender o que são Large Language Models (LLMs);
* Entender de forma básica como os modelos de linguagem processam textos;
* Compreender o conceito de tokens e janela de contexto;
* Entender a relação entre escalabilidade, parâmetros e dados de treinamento;
* Conhecer os principais conceitos de Engenharia de Prompts;
* Compreender técnicas como Zero-shot, Few-shot e Chain of Thought;
* Identificar limitações dos LLMs, como alucinações e vieses;
* Refletir sobre aspectos éticos e de privacidade relacionados à Inteligência Artificial;
* Desenvolver prompts mais claros, objetivos e reutilizáveis.

---

# 1. Curadoria de Fontes

Para a construção do caderno temático, foram selecionadas fontes abertas relacionadas a LLMs, Transformers, aprendizado few-shot, alinhamento de modelos e Engenharia de Prompts.

### Fonte 1 — Attention Is All You Need

**Autores:** Ashish Vaswani et al.
**Ano:** 2017
**Identificador:** arXiv:1706.03762

O trabalho apresenta a arquitetura Transformer, baseada no mecanismo de atenção, que se tornou fundamental para a evolução dos modelos modernos de linguagem.

Link: https://arxiv.org/abs/1706.03762

---

### Fonte 2 — Language Models are Few-Shot Learners

**Autores:** Tom B. Brown et al.
**Ano:** 2020
**Identificador:** arXiv:2005.14165

O estudo apresenta o GPT-3 e demonstra como modelos de linguagem de grande escala podem realizar tarefas utilizando poucos exemplos fornecidos diretamente no prompt.

Link: https://arxiv.org/abs/2005.14165

---

### Fonte 3 — Training Language Models to Follow Instructions with Human Feedback

**Autores:** Long Ouyang et al.
**Ano:** 2022
**Identificador:** arXiv:2203.02155

O trabalho apresenta o InstructGPT e explora o uso de feedback humano para melhorar a capacidade dos modelos de seguir instruções e produzir respostas mais alinhadas às intenções dos usuários.

Link: https://arxiv.org/abs/2203.02155

---

### Fonte 4 — Prompt Engineering Guide

**Organização:** DAIR.AI

Material de referência sobre Engenharia de Prompts, apresentando conceitos e técnicas como:

* Zero-shot Prompting;
* Few-shot Prompting;
* Chain of Thought;
* elementos de um prompt;
* boas práticas para elaboração de instruções.

Link: https://github.com/dair-ai/prompt-engineering-guide

---

### Fonte 5 — Guia de Engenharia de Prompts

**Fonte:** OpenAI Help Center

Material utilizado como referência complementar para compreender como instruções mais claras e estruturadas podem contribuir para respostas mais úteis dos modelos de IA.

Link: https://help.openai.com/en/articles/6654000-comprehensive-step-by-step-guide-to-prompt-engineering-with-chatgpt

---

# 2. Principais Conceitos Estudados

## 2.1 O que são LLMs?

Large Language Models, ou Modelos de Linguagem de Grande Escala, são modelos de Inteligência Artificial treinados com grandes quantidades de dados para identificar padrões e gerar linguagem.

Eles podem ser utilizados em diversas tarefas, como:

* geração de textos;
* resumo de documentos;
* tradução;
* classificação;
* análise de informações;
* atendimento ao cliente;
* geração de ideias;
* auxílio à programação;
* pesquisa e aprendizagem.

Um ponto importante é que um LLM não deve ser tratado como uma fonte infalível de conhecimento. O modelo pode produzir informações incorretas ou inventadas.

---

## 2.2 Tokens

Tokens são unidades utilizadas pelo modelo para representar o texto.

Dependendo do sistema de tokenização, um token pode representar:

* uma palavra;
* parte de uma palavra;
* um caractere;
* sinais de pontuação.

Os modelos processam os textos por meio dessas unidades.

---

## 2.3 Janela de Contexto

A janela de contexto representa a quantidade de tokens que o modelo consegue considerar durante uma interação.

Quanto maior a janela de contexto disponível, maior pode ser a quantidade de informações fornecidas ao modelo de uma só vez.

Isso é especialmente importante para tarefas envolvendo:

* documentos extensos;
* grandes quantidades de código;
* análise de conversas;
* comparação de informações;
* síntese de vários conteúdos.

---

## 2.4 Escalabilidade dos LLMs

A evolução dos LLMs está relacionada ao aumento de fatores como:

* quantidade de parâmetros;
* quantidade e qualidade dos dados;
* capacidade computacional;
* técnicas de treinamento;
* arquitetura dos modelos.

Modelos maiores podem apresentar capacidades mais avançadas em determinadas tarefas, mas tamanho não significa automaticamente maior qualidade em todos os cenários.

Um modelo maior também pode exigir mais recursos computacionais e não elimina a necessidade de avaliação humana.

---

# 3. Engenharia de Prompts

Engenharia de Prompts é o processo de elaborar instruções para orientar um modelo de Inteligência Artificial a produzir uma resposta adequada a determinado objetivo.

Um bom prompt pode especificar:

1. **Contexto** — qual é o cenário;
2. **Papel** — qual função o modelo deve assumir;
3. **Instrução** — o que deve ser realizado;
4. **Conteúdo de suporte** — informações adicionais;
5. **Restrições** — limites que devem ser respeitados;
6. **Formato de saída** — como a resposta deve ser apresentada;
7. **Exemplos** — demonstrações do resultado esperado.

---

# 4. Técnicas de Prompting

## Zero-shot Prompting

O modelo recebe apenas a instrução, sem exemplos.

**Exemplo:**

> Explique o conceito de Inteligência Artificial generativa em cinco tópicos.

É útil quando a tarefa é simples e o modelo consegue generalizar a partir da própria instrução.

---

## Few-shot Prompting

O prompt apresenta exemplos para ajudar o modelo a entender o padrão esperado.

**Exemplo:**

> Classifique os comentários como POSITIVO ou NEGATIVO.
>
> "Produto excelente!" → POSITIVO
> "Não gostei do produto." → NEGATIVO
> "A entrega foi muito rápida." → ?

O modelo utiliza os exemplos como referência para produzir a próxima resposta.

---

## Chain of Thought

É uma técnica relacionada à orientação do modelo para trabalhar com etapas intermediárias em determinadas tarefas de raciocínio.

Na prática, para obter respostas mais úteis, pode-se solicitar que o modelo apresente uma explicação resumida e verificável dos critérios ou etapas utilizados, em vez de simplesmente solicitar uma resposta sem contexto.

---

## Divisão de Tarefas

Uma tarefa complexa pode ser dividida em subtarefas menores.

Por exemplo:

1. Identificar as informações principais;
2. Organizar as informações;
3. Comparar os resultados;
4. Produzir uma conclusão.

Essa abordagem pode tornar o processo mais organizado e facilitar a avaliação da resposta.

---

# 5. Limitações e Riscos

## Alucinações

Um LLM pode gerar informações incorretas, inexistentes ou apresentadas de maneira convincente.

Por isso, informações importantes devem ser verificadas em fontes confiáveis.

---

## Viés

Se os dados utilizados no desenvolvimento ou treinamento apresentarem determinados vieses, o modelo pode reproduzir ou amplificar esses padrões.

Por isso, é importante analisar criticamente as respostas produzidas.

---

## Privacidade

Dados pessoais e informações sensíveis devem ser tratados com cuidado.

No contexto brasileiro, é importante considerar a LGPD (Lei Geral de Proteção de Dados) e evitar o uso inadequado de informações pessoais, como CPF, endereço e outros dados identificáveis.

---

## Revisão Humana

A revisão humana continua sendo importante porque os LLMs podem:

* cometer erros;
* interpretar instruções de maneira inadequada;
* apresentar informações desatualizadas;
* reproduzir vieses;
* gerar informações inventadas.

A Inteligência Artificial deve ser utilizada como ferramenta de apoio, e não como substituta automática da avaliação crítica.

---

# 6. Engenharia de Prompts — Testes Realizados

Durante o estudo, foram exploradas diferentes formas de estruturar prompts para observar como a clareza e a quantidade de contexto influenciam as respostas.

## Teste 1 — Prompt Simples

**Prompt:**

> O que é um LLM?

**Objetivo:** verificar a capacidade do modelo de responder a uma pergunta direta.

**Resultado esperado:** uma definição geral de LLM.

**Observação:** respostas simples são rápidas, mas podem não apresentar a profundidade necessária para um estudo.

---

## Teste 2 — Prompt com Contexto

**Prompt:**

> Estou estudando Inteligência Artificial e sou iniciante no assunto. Explique o que é um LLM, utilizando uma linguagem simples e apresente três exemplos de aplicações práticas.

**Objetivo:** verificar se fornecer contexto e especificar o público melhora a resposta.

**Observação:** o modelo tende a adaptar a complexidade e a estrutura da explicação ao contexto fornecido.

---

## Teste 3 — Prompt com Formato de Saída

**Prompt:**

> Explique o conceito de Engenharia de Prompts para um estudante iniciante. Organize a resposta em: definição, importância, técnicas, exemplo prático e principais cuidados.

**Objetivo:** controlar a estrutura da resposta.

**Observação:** definir previamente o formato facilita a leitura e a utilização posterior do conteúdo.

---

## Teste 4 — Few-shot

**Prompt:**

> Classifique cada conceito como "TÉCNICA", "RISCO" ou "CONCEITO".
>
> Zero-shot → TÉCNICA
> Alucinação → RISCO
> Token → CONCEITO
> Few-shot → ?

**Objetivo:** testar a utilização de exemplos para orientar o comportamento do modelo.

**Resultado esperado:** TÉCNICA.

---

# 7. Cicatrizes e Troubleshooting

Durante a utilização de LLMs, alguns problemas podem aparecer mesmo quando o prompt parece adequado.

| Problema                                      | Possível causa        | Estratégia de melhoria                   |
| --------------------------------------------- | --------------------- | ---------------------------------------- |
| Resposta muito genérica                       | Pouco contexto        | Adicionar contexto e objetivo            |
| Resposta muito longa                          | Falta de limite       | Definir tamanho ou formato               |
| Resposta fora do formato                      | Instrução ambígua     | Especificar claramente a estrutura       |
| Informação possivelmente incorreta            | Alucinação            | Solicitar fontes e verificar informações |
| Modelo interpreta a tarefa de forma diferente | Prompt pouco claro    | Reformular a instrução                   |
| Resposta inconsistente                        | Critérios indefinidos | Fornecer exemplos e critérios            |

Uma das principais conclusões foi que um prompt mais detalhado não é necessariamente melhor. O objetivo é fornecer as informações necessárias de maneira clara, organizada e sem ambiguidades.

---

# 8. Miniguia de Estudo

## Resumo Rápido

### LLM

Modelo de linguagem treinado em grandes quantidades de dados para reconhecer padrões e gerar linguagem.

### Token

Unidade básica utilizada pelo modelo para processar texto.

### Janela de Contexto

Limite de tokens que pode ser considerado pelo modelo em uma determinada interação.

### Prompt

Instrução utilizada para orientar o comportamento ou a resposta do modelo.

### Engenharia de Prompts

Prática de elaborar, testar e aprimorar instruções para obter resultados mais adequados dos modelos de Inteligência Artificial.

### Zero-shot

Execução de uma tarefa sem fornecer exemplos.

### Few-shot

Execução de uma tarefa utilizando exemplos fornecidos no próprio prompt.

### Chain of Thought

Abordagem relacionada à decomposição e explicação de etapas de raciocínio para determinadas tarefas.

### Alucinação

Geração de informações incorretas ou inventadas pelo modelo.

### Viés

Tendência sistemática que pode aparecer nos resultados do modelo, inclusive como reflexo dos dados e processos utilizados em seu desenvolvimento.

---

# 9. Glossário

| Termo                  | Definição                                                                        |
| ---------------------- | -------------------------------------------------------------------------------- |
| **LLM**                | Large Language Model, ou Modelo de Linguagem de Grande Escala.                   |
| **Token**              | Unidade utilizada para representar partes do texto.                              |
| **Prompt**             | Instrução fornecida ao modelo.                                                   |
| **Contexto**           | Informações utilizadas para orientar a resposta.                                 |
| **Few-shot**           | Técnica que utiliza exemplos no prompt.                                          |
| **Zero-shot**          | Técnica que não fornece exemplos.                                                |
| **Alucinação**         | Informação incorreta ou inventada gerada pelo modelo.                            |
| **Viés**               | Tendência que pode influenciar os resultados do modelo.                          |
| **Janela de Contexto** | Quantidade máxima de tokens considerada em uma interação.                        |
| **Transformer**        | Arquitetura baseada em mecanismos de atenção, fundamental para os LLMs modernos. |
| **RLHF**               | Aprendizado por reforço a partir de feedback humano.                             |
| **Prompt Engineering** | Processo de criação e otimização de prompts.                                     |

---

# 10. Prompts Reutilizáveis

## Prompt para Estudar um Conceito

> Explique o conceito de [CONCEITO] para uma pessoa iniciante em Inteligência Artificial. Utilize linguagem simples, apresente uma definição, um exemplo prático, aplicações e três pontos importantes para memorizar.

---

## Prompt para Resumir uma Fonte

> Analise o conteúdo fornecido e produza um resumo estruturado. Separe em: conceitos principais, argumentos importantes, exemplos, limitações e conclusões. Não invente informações que não estejam presentes na fonte.

---

## Prompt para Revisão

> Crie 10 perguntas de múltipla escolha sobre [TEMA]. Apresente quatro alternativas em cada questão e informe o gabarito somente ao final.

---

## Prompt para Comparação

> Compare [CONCEITO A] e [CONCEITO B]. Apresente definição, vantagens, limitações, aplicações e diferenças principais. Organize a resposta em uma tabela.

---

## Prompt para Identificação de Riscos

> Analise a solução descrita abaixo e identifique possíveis riscos relacionados a privacidade, segurança, viés, desinformação e uso inadequado. Para cada risco, explique a causa e sugira uma medida de mitigação.

---

## Prompt para Aprofundamento

> Estou estudando [TEMA]. Apresente primeiro uma explicação para iniciante e depois aprofunde progressivamente o assunto. Ao final, liste os cinco conceitos que eu deveria dominar antes de avançar para um nível intermediário.

---

# 11. Conclusões

O desenvolvimento deste projeto permitiu compreender que utilizar Inteligência Artificial de maneira eficiente não significa apenas fazer perguntas ao modelo.

A qualidade da interação depende da capacidade de definir objetivos, fornecer contexto, estabelecer restrições e avaliar criticamente os resultados.

Também foi possível perceber que LLMs possuem grande potencial para aprendizagem, produtividade, geração de conteúdo e automação, mas apresentam limitações que tornam a revisão humana e a verificação das informações importantes.

A Engenharia de Prompts surge, portanto, como uma habilidade prática para melhorar a comunicação entre pessoas e modelos de Inteligência Artificial.

O principal aprendizado foi que a IA funciona melhor como uma ferramenta de apoio ao pensamento e à aprendizagem quando utilizada com contexto, objetivos claros e pensamento crítico.

---

# 12. Evidências do Projeto

Para demonstrar a execução prática no NotebookLM, serão adicionadas evidências como:

* [ ] Print da criação do caderno no NotebookLM;
* [ ] Print das fontes adicionadas;
* [ ] Print dos prompts utilizados;
* [ ] Print das respostas geradas;
* [ ] Print de uma etapa de comparação ou revisão das informações.

As imagens serão organizadas na pasta `evidencias/` do repositório.

---

# 13. Estrutura do Repositório

```text
miniguia-llms-notebooklm/
│
├── README.md
│
├── fontes/
│   └── referencias.md
│
├── evidencias/
│   ├── notebooklm-fontes.png
│   ├── notebooklm-prompts.png
│   └── notebooklm-resultados.png
│
└── materiais/
    └── miniguia-estudo.md
```

---

# Autor

**José Augusto Abreu da Silva**

Projeto desenvolvido para o desafio da DIO, utilizando Inteligência Artificial como ferramenta de aprendizagem ativa.
