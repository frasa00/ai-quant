# System Architecture - Diagramma e Flusso End-to-End

## Panoramica architetturale

Il sistema multi-agent per trading quantitativo segue un'architettura a piramide con separazione netta delle responsabilità:

```
KNOWLEDGE LAYER (base)
    ↓
AI AGENT LAYER (ORDERFLOW, Options, Macro)
    ↓
META-AGENT (valutazione coerenza)
    ↓
STRATEGY LAYER (strategie tecniche pure)
    ↓
PROFIT ENGINE (evoluzione strategie, non trading live)
```

## Diagramma di flusso completo

```mermaid
flowchart TD
    subgraph knowledge["KNOWLEDGE LAYER"]
        k_orderflow[Orderflow Knowledge<br/>concepts/patterns/signals]
        k_options[Options Knowledge<br/>concepts/patterns/signals]
        k_macro[Macro Knowledge<br/>concepts/patterns/signals]
    end
    
    subgraph data["DATA SOURCES"]
        of_data[Orderflow Data<br/>Delta/Footprint/Tape/DOM]
        opt_data[Options Data<br/>Greeks/Flow/Volatility]
        macro_data[Macro Data<br/>Economic Indicators/Events]
    end
    
    subgraph agents["AI AGENT LAYER"]
        of_agent[ORDERFLOW Agent<br/>Sintetizza orderflow in bias]
        opt_agent[Options Agent<br/>Sintetizza options flow in bias]
        macro_agent[Macro Agent<br/>Sintetizza macro in bias]
    end
    
    subgraph meta["META-AGENT"]
        coherence[Valuta Coerenza<br/>Allineamento/Dispersione/Confidenza]
        consensus[Produce Consensus Bias<br/>Media pesata agent outputs]
    end
    
    subgraph strategy["STRATEGY LAYER"]
        strat1[Breakout Strategy<br/>Tecnica pura + bias filter]
        strat2[Mean Reversion Strategy<br/>Tecnica pura + bias strength]
        strat3[Trend Following Strategy<br/>Tecnica pura + time horizon]
    end
    
    subgraph profit["PROFIT ENGINE"]
        evolution[Evoluzione Strategie<br/>Backtesting/Optimization]
    end
    
    data --> agents
    knowledge --> agents
    agents --> meta
    meta --> strategy
    strategy --> profit
    
    style knowledge fill:#e1f5ff
    style agents fill:#fff4e1
    style meta fill:#ffe1f5
    style strategy fill:#e1ffe1
    style profit fill:#f5e1ff
```

## Flusso dati dettagliato

### 1. Knowledge Layer → Agent Layer

```mermaid
sequenceDiagram
    participant KL as Knowledge Layer
    participant Loader as Knowledge Loader
    participant Agent as ORDERFLOW Agent
    
    Note over KL: File markdown<br/>concepts/patterns/signals
    KL->>Loader: Carica knowledge<br/>basato su references
    Loader->>Agent: Fornisce knowledge<br/>context per prompt
```

**Dettagli**:
- Knowledge layer contiene file markdown in linguaggio naturale
- Knowledge loader legge file basandosi su `knowledge_layer_references` nell'input
- Agent usa knowledge per costruire prompt strutturato

### 2. Data Sources → Agent Layer

```mermaid
sequenceDiagram
    participant DS as Data Sources
    participant Features as Feature Extraction
    participant Agent as ORDERFLOW Agent
    
    DS->>Features: Raw orderflow data<br/>Delta/Footprint/Tape/DOM
    Features->>Agent: Structured features<br/>OrderflowAgentInput
    Agent->>Agent: Formatta in<br/>linguaggio naturale
```

**Dettagli**:
- Data sources forniscono dati raw di orderflow
- Feature extraction struttura i dati in `OrderflowAgentInput`
- Agent converte features numeriche in descrizione naturale per il prompt

### 3. Agent Layer → META-AGENT

```mermaid
sequenceDiagram
    participant OF as ORDERFLOW Agent
    participant OPT as Options Agent
    participant MAC as Macro Agent
    participant META as META-AGENT
    
    OF->>META: AgentOutput<br/>bias: long, prob: 0.75
    OPT->>META: AgentOutput<br/>bias: long, prob: 0.70
    MAC->>META: AgentOutput<br/>bias: long, prob: 0.68
    
    META->>META: Calcola coerenza<br/>Allineamento/Dispersione/Confidenza
    
    alt Coerenza alta
        META->>META: system_status: operational<br/>consensus_bias: long
    else Coerenza bassa
        META->>META: system_status: shutdown<br/>shutdown_reason: ...
    end
```

**Dettagli**:
- Ogni agent produce `AgentOutput` standardizzato
- META-AGENT riceve tutti gli output simultaneamente (o quasi)
- META-AGENT calcola metriche di coerenza
- Se coerenza bassa → sistema si spegne

### 4. META-AGENT → STRATEGY LAYER

```mermaid
sequenceDiagram
    participant META as META-AGENT
    participant Strategy as Strategy Layer
    
    alt System Operational
        META->>Strategy: Consensus Bias<br/>direction: long, strength: 0.78<br/>probability: 0.72
        Strategy->>Strategy: Combina con<br/>analisi tecnica pura
        Strategy->>Strategy: Genera segnali<br/>entry/exit
    else System Shutdown
        META->>Strategy: system_status: shutdown
        Strategy->>Strategy: Nessun segnale<br/>generato
    end
```

**Dettagli**:
- STRATEGY LAYER legge solo `consensus_bias` quando `system_status == "operational"`
- Strategie combinano consensus bias con analisi tecnica pura
- Nessuna logica di dominio nelle strategie

## Esempio concreto end-to-end

### Scenario: Breakout con forte orderflow

**Step 1: Data Collection**
```
Orderflow Data:
- Cumulative delta: +15,200 contratti
- Footprint: buy aggressivi persistenti su breakout 4505.0
- Tape: sequenze continue di buy aggressivi
- DOM: ask size diminuisce, bid size stabile
```

**Step 2: ORDERFLOW Agent Analysis**
```
Input: OrderflowAgentInput con features sopra
Knowledge: Carica delta.md, absorption.md, liquidity_imbalances.md
Prompt: Costruisce prompt con knowledge + osservazioni
LLM: Analizza e produce output

Output:
{
  "bias_direction": "long",
  "bias_strength": 0.85,
  "probability": 0.75,
  "reasoning_summary": "Cumulative delta fortemente positivo su breakout..."
}
```

**Step 3: META-AGENT Coherence Evaluation**
```
Input: [OrderflowOutput, OptionsOutput, MacroOutput]

Coherence Metrics:
- Directional alignment: high (100% concordano su long)
- Probability dispersion: low (CV=0.05)
- Aggregate confidence: 0.72

Decision: system_status = "operational"
Consensus: bias long, strength 0.78, probability 0.72
```

**Step 4: STRATEGY LAYER Signal Generation**
```
Input: Consensus bias (long, strength 0.78, prob 0.72)

Breakout Strategy:
- IF price breaks above 4505.0 (resistance)
- AND consensus_bias.direction == "long"
- AND consensus_bias.probability > 0.6
- AND volume > average * 1.5
- THEN ENTER LONG
- SET stop_loss = 4505.0 - ATR * 2
- SET take_profit = 4505.0 + ATR * 3
```

## Separazione delle responsabilità

| Layer | Responsabilità | NON fa |
|-------|---------------|--------|
| **KNOWLEDGE LAYER** | Documenta conoscenza di dominio in linguaggio naturale | Non contiene codice, non fa analisi |
| **AI AGENT LAYER** | Sintetizza dominio in bias + probabilità | Non definisce entry/exit, non fa trading |
| **META-AGENT** | Valuta coerenza, produce consensus | Non analizza domini, non definisce strategie |
| **STRATEGY LAYER** | Combina consensus con TA, genera segnali | Non analizza orderflow/options/macro direttamente |
| **PROFIT ENGINE** | Evolve strategie, backtesting | Non fa trading live |

## Principi architetturali

1. **Modularità**: Ogni layer è isolato e riutilizzabile
2. **Standardizzazione**: Output sempre conforme a schemi definiti
3. **Trasparenza**: Nessuna logica nascosta, tutto tracciabile
4. **Knowledge-first**: Conoscenza guida comportamento, non codice
5. **Fail-safe**: Sistema si spegne se coerenza bassa

## Estendibilità

Per aggiungere un nuovo dominio (es. Sentiment):

1. **Knowledge Layer**: Crea `knowledge/sentiment/concepts/`, `patterns/`, `signals/`
2. **Agent**: Crea `SentimentAgent` che eredita da `BaseAgent`
3. **META-AGENT**: Nessuna modifica (gestisce automaticamente nuovo agent)
4. **STRATEGY LAYER**: Nessuna modifica (usa solo consensus bias)

Il sistema è progettato per essere estendibile senza modificare componenti esistenti.
