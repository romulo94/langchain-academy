# LangGraph Framework - Guia Completo

## Visão Geral

LangGraph é um framework para construir aplicações **stateful** e **multi-actor** com LLMs. Ele permite criar fluxos complexos com ciclos, condicionais, paralelização e memória, indo além das simples chains lineares.

---

## 🎯 Princípios Fundamentais

### 1. Grafos como Arquitetura

**Conceito**: Aplicações são modeladas como grafos direcionados onde:
- **Nós (Nodes)** = Funções que executam lógica (LLM calls, tools, processamento)
- **Arestas (Edges)** = Fluxo de controle entre nós (normais ou condicionais)
- **Estado (State)** = Dados compartilhados que fluem pelo grafo

**Quando usar grafos**:
- ✅ Fluxos com decisões e loops (ex: agents que decidem próximos passos)
- ✅ Múltiplas interações com usuário ou ferramentas
- ✅ Workflows complexos com ramificações
- ❌ Pipelines simples e lineares (use chains do LangChain)

### 2. State Management

**Estado é o coração do LangGraph**. Todo nó lê e atualiza o estado compartilhado.

**Esquemas de Estado**:
```
TypedDict     → Simples, flexível
Dataclass     → Python nativo, type hints
Pydantic      → Validação runtime, schemas complexos
```

**Reducers**: Controlam como updates são mesclados ao estado
- `add_messages` → Acumula mensagens (append)
- `operator.add` → Concatena listas
- Custom → Lógica de merge personalizada

**Quando usar cada abordagem**:
- **Estado único global**: Grafos simples com poucos nós
- **Múltiplos schemas (Input/Output/Private)**: Quando nós precisam de dados internos
- **Sub-graphs com estados separados**: Multi-agent teams

### 3. Padrões de Controle de Fluxo

**Edges Normais** (sequenciais):
```
A → B → C
```

**Conditional Edges** (decisões):
```
        ┌→ Tool 1
A → Router ├→ Tool 2
        └→ End
```

**Parallelization** (fan-out/fan-in):
```
    ┌→ Node A ┐
Start ├→ Node B ├→ Aggregate → End
    └→ Node C ┘
```

**Loops** (ciclos controlados):
```
A → B → Condition?
    ↑      ├→ Continue (volta ao B)
    └──────┴→ End
```

---

## 🏗️ Arquiteturas de Referência

### Agent (ReAct Pattern)

**Estrutura**:
```
Call LLM → Tool call?
           ├→ SIM: Execute Tool → (volta ao LLM)
           └→ NÃO: Resposta Final
```

**Componentes essenciais**:
- State com histórico de mensagens (`MessagesState`)
- Nó LLM com tools bindados
- Nó de execução de tools (`ToolNode`)
- Conditional edge com `tools_condition`
- Loop automático até resposta final

**Use quando**: Precisa de raciocínio + múltiplas ações com ferramentas

### Router

**Estrutura**:
```
Classifier → Route?
             ├→ Opção A
             ├→ Opção B
             └→ Opção C → End
```

**Componentes essenciais**:
- Nó classificador (LLM ou lógica)
- Conditional edge com múltiplos destinos
- Nós especializados para cada rota

**Use quando**: Diferentes tipos de input requerem processamento diferente

### Map-Reduce

**Estrutura**:
```
Input → Map (paralelo em N items) → Reduce → Output
```

**Componentes essenciais**:
- Send API para distribuir trabalho
- Reducer para agregar resultados parciais
- Estado com lista para acumular outputs

**Use quando**: Processar múltiplos itens independentemente e agregar

### Multi-Agent (Sub-graphs)

**Estrutura**:
```
Supervisor → Delega?
             ├→ Agent A (sub-grafo)
             ├→ Agent B (sub-grafo)
             └→ Finalizar
```

**Componentes essenciais**:
- Grafo principal (supervisor)
- Sub-grafos com estados próprios
- Comunicação via overlapping keys
- Output schemas nos sub-grafos

**Use quando**: Diferentes agentes especializados colaboram

---

## 💾 Memória e Persistência

### Níveis de Memória

**1. Memória de Curto Prazo (Within-Thread)**
- **Mecanismo**: Checkpointers (MemorySaver, Postgres)
- **Escopo**: Uma conversa/thread
- **Uso**: Manter contexto de conversa, state entre steps
- **Implementação**: `graph.compile(checkpointer=memory)`

**2. Memória de Longo Prazo (Cross-Thread)**
- **Mecanismo**: Memory Store (BaseStore, InMemoryStore)
- **Escopo**: Múltiplas conversas, usuários, sessões
- **Uso**: Preferências de usuário, fatos aprendidos, histórico
- **Implementação**: Store com namespaces e search semântico

**3. Estratégias de Gerenciamento**
- **Trimming**: Limitar tamanho do histórico (janela deslizante)
- **Summarization**: Resumir conversas antigas
- **Filtering**: Remover mensagens irrelevantes
- **External Memory**: Buscar informações sob demanda

**Escolha baseada no use case**:
- Chatbot simples → Checkpointer + trimming
- Assistente personalizado → Store com user profiles
- Knowledge worker → Store com collections de documentos

---

## 🔄 Human-in-the-Loop

### Padrões de Interação

**1. Breakpoints (Aprovação)**
```
Fluxo normal → PAUSA (interrupt_before) → Aguarda aprovação → Continua
```
- **Use**: Workflows críticos que requerem aprovação humana
- **Implementação**: `interrupt_before=["node_name"]`

**2. Dynamic Breakpoints (Condicional)**
```
Nó → Condição?
     ├→ SIM: raise NodeInterrupt
     └→ NÃO: Continua
```
- **Use**: Interrupção baseada em lógica runtime (ex: threshold de confiança)

**3. State Editing**
- **Uso**: Corrigir erros, ajustar inputs, redirecionar fluxo
- **Implementação**: `update_state()` em checkpoint pausado

**4. Time Travel**
- **Uso**: Debugging, explorar alternativas, rollback de erros
- **Implementação**: Navegar histórico de checkpoints, fork de estados passados

---

## ⚡ Otimizações e Escalabilidade

### Paralelização

**Quando paralelizar**:
- ✅ Buscas independentes (web search em múltiplas queries)
- ✅ Processamento de batch (múltiplos documentos)
- ✅ Agents especializados trabalhando simultaneamente
- ❌ Operações com dependências entre si

**Requisitos**:
- Estado com **reducers** para merge de writes concorrentes
- Nós sem side effects compartilhados
- Fan-in explícito para agregação

### Streaming

**Modos de streaming**:
- `values` → Estado completo após cada step
- `updates` → Apenas deltas de cada step
- `messages` → Tokens do LLM em tempo real

**Use streaming para**:
- UX responsiva (mostrar progresso)
- Interrupção antecipada
- Debugging de fluxos longos

---

## 🚀 Deployment e Produção

### LangGraph Studio (Desenvolvimento)
- Visualização de grafos
- Debugging interativo
- Teste de fluxos

### LangGraph Platform (Produção)

**Componentes**:
- **Docker**: Containerização do grafo
- **API Server**: Endpoints HTTP
- **Postgres**: Checkpoints e store persistente
- **Redis**: Streaming e pub/sub

**Assistants**:
- Configurações versionadas do grafo
- Múltiplos assistants para diferentes contextos
- Gerenciamento via SDK

**Double-Texting (Concorrência)**:
- `reject` → Bloqueia novas requests
- `enqueue` → Enfileira requests
- `interrupt` → Interrompe run atual
- `rollback` → Substitui run atual

**Escolha baseada em UX**:
- Chatbot síncrono → `reject` ou `enqueue`
- Assistente de pesquisa → `interrupt` (prioriza input mais recente)

---

## 🎨 Desenho de Grafos - Melhores Práticas

### 1. Evite Over-Engineering

**❌ Evite**:
- Grafos com >10 nós para fluxos simples
- Condicionais excessivos (use classificadores)
- Sub-grafos quando um grafo único basta
- Paralelização sem benefício claro

**✅ Prefira**:
- Grafos simples e legíveis
- Nós com responsabilidades claras
- Loops intencionais (não infinitos)
- Composição gradual (comece simples, expanda)

### 2. Design de Loops

**Loop de Agent**:
```
Condição de saída CLARA → Máximo de iterações → Fallback se exceder
```

**Anti-patterns**:
- Loop sem condição de término
- Condição de saída muito complexa
- Estado que não converge

### 3. Estado Mínimo Necessário

**Inclua no estado**:
- ✅ Dados necessários para decisões
- ✅ Histórico essencial (mensagens)
- ✅ Flags de controle de fluxo

**Evite no estado**:
- ❌ Dados intermediários temporários
- ❌ Objetos não-serializáveis
- ❌ Informações redundantes

### 4. Modularidade

**Princípios**:
- Nós devem ser testáveis isoladamente
- Sub-grafos para lógica reutilizável
- Separation of concerns (LLM call vs. tool execution)

---

## 🧭 Fluxograma de Decisão

```
Precisa de múltiplas interações ou decisões?
├→ NÃO: Use Chain (LangChain)
└→ SIM: LangGraph
    │
    Precisa de ferramentas dinâmicas?
    ├→ SIM: Agent Pattern
    └→ NÃO: ↓
        │
        Precisa de processamento paralelo?
        ├→ SIM: Map-Reduce ou Parallelization
        └→ NÃO: ↓
            │
            Precisa de múltiplos agentes especializados?
            ├→ SIM: Multi-Agent (Sub-graphs)
            └→ NÃO: Router ou Grafo Simples

Precisa de aprovação humana?
└→ SIM: Adicione Breakpoints

Precisa de memória entre sessões?
└→ SIM: Adicione Memory Store

Vai para produção?
└→ SIM: Configure LangGraph Platform
```

---

## 📋 Checklist de Implementação

**Antes de começar**:
- [ ] Use case está claro (entrada, saída, decisões)
- [ ] Identificadas ferramentas/integrações necessárias
- [ ] Definido escopo do estado

**Durante implementação**:
- [ ] Estado com schema apropriado (TypedDict/Pydantic)
- [ ] Reducers configurados para updates concorrentes
- [ ] Conditional edges com lógica clara
- [ ] Loops com condição de término
- [ ] Checkpointer adicionado (se precisa de memória)

**Antes de produção**:
- [ ] Grafo visualizado e validado
- [ ] Casos de edge testados
- [ ] Streaming configurado (se necessário)
- [ ] Human-in-the-loop implementado (se crítico)
- [ ] Double-texting strategy definida
- [ ] Deployment configurado (Docker, Postgres, Redis)

---

## 🎓 Recursos Adicionais

**Guias específicos**:
- `01.INTRO_LANGGRAPH.md` → Fundamentos e primeiros grafos
- `02.GUIDE_LANGGRAPH.md` → State management e human-in-the-loop
- `03.ADVANCED_GUIDE_LANGGRAPH.md` → Multi-agent, memória longa, deployment

**Módulos do Academy**:
- Módulo 0-1: Basics e introdução
- Módulo 2: State e memória
- Módulo 3: Human-in-the-loop
- Módulo 4: Parallelization e multi-agent
- Módulo 5: Long-term memory
- Módulo 6: Deployment

---

## 💡 Conceitos-Chave para Lembrar

1. **Estado é compartilhado**: Todo nó lê e escreve no mesmo state object
2. **Reducers controlam merges**: Essenciais para paralelização e acumulação
3. **Checkpointers ≠ Store**: Curto prazo vs. longo prazo
4. **Loops precisam de saída**: Sempre defina condições de término claras
5. **Simplicidade primeiro**: Comece com grafo simples, adicione complexidade conforme necessário
6. **Visualize sempre**: Use LangGraph Studio para ver o fluxo
7. **Teste incrementalmente**: Valide cada nó isoladamente antes de conectar
8. **Pense em grafos**: Desenhe o fluxo antes de codificar

---

**Este guia fornece uma visão completa do LangGraph. Para detalhes de implementação, consulte os guias específicos (01-03) e os notebooks do Academy.**
