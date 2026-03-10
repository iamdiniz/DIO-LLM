# 🧠 Miniguia de Estudos: Inteligência Artificial Generativa e LLMs

> **Projeto desenvolvido para o Desafio de Projeto da DIO**  
> Caderno Temático criado com apoio do NotebookLM | Curadoria + Engenharia de Prompts + Miniguia Final

---

## 📌 Sumário

1. [Contexto e Objetivos](#-contexto-e-objetivos)
2. [Curadoria de Fontes](#-curadoria-de-fontes)
3. [Engenharia de Prompts e Cicatrizes](#-engenharia-de-prompts-e-cicatrizes)
4. [Miniguia de Estudo — Entrega Final](#-miniguia-de-estudo--entrega-final)
   - [Resumos Estruturados](#resumos-estruturados)
   - [Glossário](#glossário)
   - [Prompts Reutilizáveis](#prompts-reutilizáveis)

---

## 🎯 Contexto e Objetivos

### Tema Escolhido
**Inteligência Artificial Generativa e Large Language Models (LLMs)**

### Por que esse tema?
A IA Generativa transformou a forma como desenvolvemos software, criamos conteúdo e resolvemos problemas. Entender o funcionamento dos LLMs — de forma sólida e estruturada — é hoje uma das competências mais valorizadas no mercado de tecnologia. Este caderno nasce da necessidade de organizar esse conhecimento de maneira prática e acessível.

### Objetivos de Estudo

| # | Objetivo | Status |
|---|----------|--------|
| 1 | Compreender a arquitetura Transformer e por que ela revolucionou o processamento de linguagem natural | ✅ |
| 2 | Entender o processo de pré-treinamento e fine-tuning de LLMs | ✅ |
| 3 | Dominar os conceitos de prompt engineering e suas técnicas principais | ✅ |
| 4 | Explorar os casos de uso reais e limitações dos modelos generativos | ✅ |
| 5 | Identificar boas práticas para uso responsável de IA (RAG, grounding, hallucination) | ✅ |

---

## 📚 Curadoria de Fontes

Abaixo estão as 5 fontes abertas selecionadas e carregadas no NotebookLM. Todas são gratuitas, em inglês ou português, e de alta relevância acadêmica/técnica.

---

### Fonte 1 — Attention Is All You Need (Paper Original — Vaswani et al., 2017)
- **Tipo:** Paper Acadêmico (PDF)
- **Link:** [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- **Por que escolhi:** Este é o artigo que introduziu a arquitetura Transformer, base de todos os LLMs modernos. Indispensável para entender de onde tudo começou.
- **Relevância:** ⭐⭐⭐⭐⭐

---

### Fonte 2 — A Survey of Large Language Models (Zhao et al., 2023)
- **Tipo:** Survey Acadêmico (PDF)
- **Link:** [https://arxiv.org/abs/2303.18223](https://arxiv.org/abs/2303.18223)
- **Por que escolhi:** Uma das surveys mais completas e citadas sobre LLMs, cobrindo desde a história até técnicas de alinhamento e avaliação.
- **Relevância:** ⭐⭐⭐⭐⭐

---

### Fonte 3 — Prompt Engineering Guide (DAIR.AI)
- **Tipo:** Documentação técnica / Guia web (texto)
- **Link:** [https://www.promptingguide.ai/](https://www.promptingguide.ai/)
- **Por que escolhi:** Guia prático e atualizado com técnicas de prompting (zero-shot, few-shot, chain-of-thought, ReAct, etc.), com exemplos concretos.
- **Relevância:** ⭐⭐⭐⭐⭐

---

### Fonte 4 — Sparks of Artificial General Intelligence: Early Experiments with GPT-4 (Microsoft Research, 2023)
- **Tipo:** Paper Técnico (PDF)
- **Link:** [https://arxiv.org/abs/2303.12712](https://arxiv.org/abs/2303.12712)
- **Por que escolhi:** Documento rico em exemplos práticos das capacidades emergentes dos LLMs, útil para compreender o estado da arte.
- **Relevância:** ⭐⭐⭐⭐

---

### Fonte 5 — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020)
- **Tipo:** Paper Acadêmico (PDF)
- **Link:** [https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
- **Por que escolhi:** Introduz o conceito de RAG (Retrieval-Augmented Generation), técnica essencial para reduzir alucinações e ampliar o conhecimento dos LLMs.
- **Relevância:** ⭐⭐⭐⭐⭐

---

## 🔬 Engenharia de Prompts e Cicatrizes

Esta seção documenta o processo real de exploração do NotebookLM: as perguntas formuladas, variações testadas, respostas obtidas e dificuldades enfrentadas.

---

### 🧪 Sessão 1 — Entendendo a Arquitetura Transformer

#### Prompt v1 (muito amplo — resultado genérico)
```
O que é a arquitetura Transformer?
```
> **Problema:** A resposta foi demasiado genérica e superficial, não referenciando as fontes carregadas de forma específica.

#### Prompt v2 (mais direcionado — melhorou muito)
```
Com base no paper "Attention Is All You Need", explique o mecanismo de self-attention 
e por que ele substituiu as redes recorrentes (RNNs) para tarefas de NLP.
```
> **Resultado:** O NotebookLM trouxe uma explicação densa e bem referenciada, citando as equações de Query, Key e Value do paper original. A resposta mencionou explicitamente as páginas do documento.

#### Prompt v3 (refinamento com analogia — excelente para fixação)
```
Usando uma analogia simples, como funciona o mecanismo de atenção no Transformer? 
Depois, relate esse conceito ao paper do Vaswani et al. carregado nas fontes.
```
> **Resultado:** A analogia de "busca em banco de dados" (Query busca a Key mais relevante e retorna o Value) foi clara e conectada ao paper. **Essa abordagem de pedir analogia + referência à fonte foi a mais eficaz.**

---

### 🧪 Sessão 2 — Técnicas de Prompt Engineering

#### Prompt v1 (genérico — resposta rasa)
```
Quais são as técnicas de prompt engineering?
```
> **Problema:** Listou técnicas sem profundidade. A resposta não se ancorou no guia carregado.

#### Prompt v2 (ancorado na fonte — muito melhor)
```
De acordo com o Prompt Engineering Guide da DAIR.AI, quais são as diferenças entre 
zero-shot prompting, few-shot prompting e chain-of-thought prompting? 
Dê um exemplo prático de cada.
```
> **Resultado:** Resposta estruturada, com exemplos práticos retirados diretamente do guia. O NotebookLM citou os exemplos corretos para cada técnica.

#### Prompt v3 (comparativo — gerou insight novo)
```
Compare chain-of-thought prompting com ReAct prompting. 
Em que cenários cada um seria mais indicado?
```
> **Resultado:** Excelente comparativo. O modelo identificou que Chain-of-Thought é melhor para raciocínio matemático/lógico, enquanto ReAct é superior para tarefas que exigem ação + observação iterativa (como agentes).

> ⚠️ **Cicatriz:** Ao tentar perguntar sobre técnicas que não estavam cobertas pelo guia (ex: "Directional Stimulus Prompting"), o NotebookLM respondeu que não encontrou evidências nas fontes. **Lição: o NotebookLM é honesto sobre os limites das fontes carregadas — isso é uma feature, não um bug.**

---

### 🧪 Sessão 3 — Alucinações e RAG

#### Prompt v1 (direto — bom ponto de partida)
```
O que são alucinações em LLMs e por que elas acontecem?
```
> **Resultado:** Boa introdução. O modelo explicou que alucinações ocorrem quando o LLM gera texto plausível mas factualmente incorreto.

#### Prompt v2 (solução técnica — ótimo)
```
Com base no paper do Lewis et al. sobre RAG, como a técnica de Retrieval-Augmented 
Generation reduz as alucinações dos modelos de linguagem? 
Explique o fluxo técnico de funcionamento.
```
> **Resultado:** Resposta detalhada descrevendo o fluxo: (1) a query é transformada em embedding, (2) documentos relevantes são recuperados do vector store, (3) o LLM usa o contexto recuperado para gerar a resposta fundamentada.

#### Prompt v3 (troubleshooting documentado — cicatriz importante)
```
Quais são as limitações do RAG e quando ele pode falhar?
```
> **Problema encontrado:** O NotebookLM deu uma resposta parcial, pois o paper do Lewis não cobre extensivamente as limitações (foca mais nos benefícios). **Solução:** Complementei a pergunta pedindo que usasse também a survey geral de LLMs (Zhao et al.), o que enriqueceu muito a resposta.

> ✅ **Lição de ouro: quando a resposta parece incompleta, tente referenciar explicitamente uma segunda fonte mais abrangente no prompt.**

---

### 📊 Tabela Resumo — Eficácia dos Prompts

| Sessão | Técnica Usada | Qualidade (1-5) | Principal Aprendizado |
|--------|--------------|-----------------|----------------------|
| 1 — v1 | Pergunta aberta | ⭐⭐ | Muito genérico |
| 1 — v2 | Ancoragem em fonte específica | ⭐⭐⭐⭐ | Boa profundidade |
| 1 — v3 | Analogia + referência | ⭐⭐⭐⭐⭐ | Melhor para fixação |
| 2 — v1 | Pergunta aberta | ⭐⭐ | Rasa |
| 2 — v2 | Ancorado + exemplos | ⭐⭐⭐⭐⭐ | Ideal para técnicas |
| 2 — v3 | Comparativo | ⭐⭐⭐⭐⭐ | Gera insights novos |
| 3 — v1 | Direto | ⭐⭐⭐ | Ponto de partida |
| 3 — v2 | Fluxo técnico | ⭐⭐⭐⭐⭐ | Melhor para arquitetura |
| 3 — v3 | Multi-fonte | ⭐⭐⭐⭐ | Necessário para limitações |

---

## 📖 Miniguia de Estudo — Entrega Final

### Resumos Estruturados

---

#### 🔷 Módulo 1: A Revolução Transformer

A arquitetura **Transformer** (Vaswani et al., 2017) substituiu as redes recorrentes (RNNs e LSTMs) como paradigma dominante em NLP. Sua inovação central é o **mecanismo de self-attention**, que permite ao modelo relacionar qualquer palavra de uma sequência a qualquer outra — independentemente da distância — em paralelo, sem processamento sequencial.

**Componentes principais:**
- **Encoder:** processa a sequência de entrada e gera representações contextuais
- **Decoder:** gera a sequência de saída token a token, consultando o encoder
- **Multi-Head Attention:** múltiplas "cabeças" de atenção capturam diferentes tipos de relação semântica simultaneamente
- **Positional Encoding:** injeta informação de posição nos embeddings, já que o Transformer não tem noção nativa de ordem

**Por que venceu as RNNs?**
- Processa sequências inteiras em paralelo (muito mais rápido para treinar)
- Captura dependências de longo alcance sem o problema do *vanishing gradient*
- Escala melhor com mais dados e mais parâmetros

---

#### 🔷 Módulo 2: Do Transformer aos LLMs Modernos

Os **Large Language Models** são Transformers treinados em escala massiva. O processo envolve duas fases principais:

**1. Pré-treinamento (Pre-training)**
- O modelo aprende a prever o próximo token (language modeling) em trilhões de tokens de texto
- Objetivo: aprender representações ricas de linguagem, conhecimento do mundo e raciocínio implícito
- Exemplos: GPT-4, LLaMA, Gemini, Claude

**2. Alinhamento (Fine-tuning + RLHF)**
- **SFT (Supervised Fine-Tuning):** treino supervisionado em exemplos de instrução-resposta
- **RLHF (Reinforcement Learning from Human Feedback):** o modelo aprende com avaliações humanas de qualidade
- **RLAIF:** variante onde um modelo de IA substitui parte dos avaliadores humanos

**Capacidades emergentes dos LLMs:**
- Raciocínio em múltiplos passos
- Tradução sem treinamento específico
- Geração de código funcional
- Aprendizado com poucos exemplos (few-shot)

---

#### 🔷 Módulo 3: Prompt Engineering — A Arte de Comunicar com LLMs

Prompt engineering é a prática de formular inputs de forma estratégica para extrair o melhor comportamento dos LLMs.

**Técnicas Fundamentais:**

| Técnica | Descrição | Quando usar |
|---------|-----------|-------------|
| **Zero-shot** | Instrução direta sem exemplos | Tarefas simples e bem definidas |
| **Few-shot** | Fornece 2-5 exemplos antes da tarefa | Quando o formato de saída importa muito |
| **Chain-of-Thought (CoT)** | Pede ao modelo para "pensar passo a passo" | Problemas matemáticos, raciocínio lógico |
| **ReAct** | Alterna entre raciocínio e ação (busca, execução) | Agentes com acesso a ferramentas externas |
| **Self-Consistency** | Gera múltiplas respostas e vota na majoritária | Quando precisão é crítica |
| **Role Prompting** | Atribui um papel/persona ao modelo | Quando o contexto de especialidade importa |

**Fórmula do prompt eficaz:**
```
[Contexto/Papel] + [Tarefa clara] + [Formato desejado] + [Restrições/Tom] + [Exemplos (opcional)]
```

---

#### 🔷 Módulo 4: Alucinações, RAG e IA Confiável

**O problema das alucinações:**
LLMs geram texto estatisticamente plausível, não factualmente verificado. Isso produz *alucinações* — informações inventadas apresentadas com confiança.

**Causas principais:**
- Conhecimento desatualizado (cutoff de treinamento)
- Ausência de mecanismo de "não sei"
- Pressão estatística para completar a sequência

**RAG — Retrieval-Augmented Generation:**
Técnica que conecta o LLM a uma base de conhecimento externa em tempo de inferência:

```
[Query do usuário]
       ↓
[Embedding da query]
       ↓
[Busca vetorial no knowledge base]
       ↓
[Contexto relevante recuperado]
       ↓
[LLM gera resposta fundamentada no contexto]
```

**Vantagens do RAG:**
- Respostas fundamentadas em fontes verificáveis
- Conhecimento atualizado sem re-treinamento
- Citação de fontes possível

**Limitações do RAG:**
- Qualidade limitada pela qualidade dos documentos indexados
- Falha quando a informação relevante não está no index
- Latência adicional pela etapa de recuperação

---

### Glossário

| Termo | Definição |
|-------|-----------|
| **Transformer** | Arquitetura de rede neural baseada em mecanismos de atenção, introduzida em 2017, base dos LLMs modernos |
| **Self-Attention** | Mecanismo que permite ao modelo relacionar cada token a todos os outros tokens da sequência simultaneamente |
| **Token** | Unidade mínima de texto processada pelo LLM; pode ser uma palavra, subpalavra ou caractere |
| **Embedding** | Representação vetorial densa de um token ou texto em espaço de alta dimensão |
| **LLM** | Large Language Model — modelo de linguagem treinado em larga escala com bilhões de parâmetros |
| **Fine-tuning** | Processo de ajuste de um modelo pré-treinado para uma tarefa ou domínio específico |
| **RLHF** | Reinforcement Learning from Human Feedback — técnica de alinhamento usando avaliações humanas |
| **Prompt** | Entrada textual fornecida ao LLM para guiar a geração de uma resposta |
| **Zero-shot** | Capacidade do modelo de realizar tarefas sem exemplos prévios no prompt |
| **Few-shot** | Fornecimento de alguns exemplos (shots) no prompt para guiar o comportamento do modelo |
| **Chain-of-Thought** | Técnica de prompting que incentiva o modelo a raciocinar passo a passo antes de responder |
| **Alucinação** | Geração de conteúdo factualmente incorreto ou inventado pelo LLM com aparente confiança |
| **RAG** | Retrieval-Augmented Generation — técnica que combina recuperação de documentos com geração de texto |
| **Vector Store** | Banco de dados especializado em armazenar e buscar embeddings vetoriais por similaridade semântica |
| **Temperatura** | Parâmetro que controla a aleatoriedade/criatividade das respostas do LLM (0 = determinístico, 1+ = criativo) |
| **Context Window** | Número máximo de tokens que o LLM pode processar de uma vez (entrada + saída) |
| **Emergent Abilities** | Capacidades que surgem espontaneamente em LLMs de grande escala, sem treinamento explícito |
| **Grounding** | Prática de ancorar respostas do LLM em fontes factuais verificáveis |
| **ReAct** | Técnica de prompting que combina raciocínio (Reasoning) e ação (Acting) para agentes de IA |
| **Positional Encoding** | Mecanismo que adiciona informação de posição aos embeddings no Transformer |

---

### Prompts Reutilizáveis

Coleção de prompts testados e validados para futuras revisões sobre IA Generativa e LLMs.

---

#### 📌 Categoria 1 — Compreensão de Conceitos

```
Explique o conceito de [CONCEITO] como se eu fosse um desenvolvedor 
com conhecimento intermediário em Python, mas iniciante em IA. 
Use uma analogia do cotidiano e depois conecte com a definição técnica.
```

```
Qual é a diferença fundamental entre [CONCEITO A] e [CONCEITO B]? 
Apresente em formato de tabela comparativa com: definição, quando usar, 
vantagens e limitações de cada um.
```

---

#### 📌 Categoria 2 — Aprofundamento Técnico

```
Descreva o fluxo técnico completo de [PROCESSO/TÉCNICA], 
desde a entrada do usuário até a saída final. 
Use um diagrama em texto (ASCII ou lista numerada de etapas).
```

```
Quais são os 3 principais desafios/limitações de [TÉCNICA/MODELO]? 
Para cada desafio, descreva também a solução ou mitigação mais usada atualmente.
```

---

#### 📌 Categoria 3 — Aplicação Prática

```
Crie 3 exemplos concretos de como [TÉCNICA DE PROMPT] pode ser aplicada 
em um cenário de [ÁREA: desenvolvimento de software / análise de dados / suporte ao cliente]. 
Mostre o prompt antes e depois da técnica aplicada.
```

```
Dado o seguinte problema: [DESCREVA O PROBLEMA], 
qual técnica de prompt engineering seria mais adequada e por quê? 
Escreva o prompt otimizado.
```

---

#### 📌 Categoria 4 — Revisão e Fixação

```
Faça 5 perguntas de múltipla escolha (com gabarito comentado) sobre 
os seguintes tópicos: [TÓPICO 1], [TÓPICO 2], [TÓPICO 3]. 
Nível de dificuldade: intermediário para avançado.
```

```
Resuma os conceitos mais importantes de [TEMA] em no máximo 10 bullet points. 
Para cada bullet, adicione um exemplo prático de aplicação real no mercado.
```

---

#### 📌 Categoria 5 — Exploração com NotebookLM

```
Com base nas fontes carregadas, quais são os pontos de convergência 
entre [FONTE A] e [FONTE B] sobre o tema [ASSUNTO]? 
Há alguma contradição ou perspectiva diferente entre elas?
```

```
A partir de [FONTE ESPECÍFICA], liste as 5 ideias mais importantes 
que eu deveria memorizar. Depois, sugira 3 perguntas reflexivas 
que me ajudem a aprofundar o entendimento.
```

---

## 🚀 Próximos Passos

- [ ] Explorar fine-tuning com LoRA e QLoRA para modelos open-source
- [ ] Estudar arquiteturas de agentes (LangChain, CrewAI, AutoGen)
- [ ] Aprofundar em avaliação de LLMs (benchmarks: MMLU, HumanEval, HELM)
- [ ] Implementar um pipeline RAG simples com LlamaIndex ou LangChain
- [ ] Estudar técnicas de segurança em LLMs (prompt injection, jailbreak defense)

---

## 🙏 Agradecimentos

Projeto desenvolvido como parte do bootcamp da **DIO (Digital Innovation One)**, explorando o NotebookLM como ferramenta de aprendizagem ativa. O processo de curadoria de fontes, engenharia de prompts e síntese do conhecimento foi fundamental para uma compreensão mais sólida e prática da IA Generativa.

---

*Feito com 🤖 + curiosidade humana | DIO — 2025*
