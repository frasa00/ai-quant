# META-AGENT Interface - Contratto con gli Agent

## Panoramica

Il META-AGENT è il componente centrale del sistema multi-agent che riceve output da tutti gli agent di dominio (ORDERFLOW, Options, Macro) e valuta la coerenza tra di essi. Se la coerenza è bassa, il sistema si spegne per evitare trading in condizioni di incertezza elevata.

## Principi fondamentali

1. **Coerenza prima di tutto**: Il sistema opera solo quando gli agent sono coerenti tra loro
2. **Trasparenza**: Le metriche di coerenza sono esplicite e tracciabili
3. **Fail-safe**: In caso di dubbio, il sistema si spegne (bias verso la sicurezza)
4. **Nessuna logica nascosta**: Tutte le regole di coerenza sono documentate

## Input del META-AGENT

### Struttura di input

Il META-AGENT riceve un array di output standardizzati da tutti gli agent attivi:

```json
{
  "timestamp": "ISO8601_datetime",
  "agent_outputs": [
    {
      "agent_id": "orderflow",
      "output": { /* output conforme a agent_output_schema.md */ }
    },
    {
      "agent_id": "options",
      "output": { /* output conforme a agent_output_schema.md */ }
    },
    {
      "agent_id": "macro",
      "output": { /* output conforme a agent_output_schema.md */ }
    }
  ],
  "market_context": {
    "instrument": "string",
    "session": "premarket" | "regular" | "after_hours",
    "current_price": 0.0
  }
}
```

### Requisiti

- Tutti gli output devono essere conformi a `specs/agent_output_schema.md`
- Tutti gli output devono avere lo stesso `timestamp` (o timestamp molto vicini, max 1 minuto di differenza)
- Almeno 2 agent devono avere output valido (non `no_call`) per valutare coerenza
- Se tutti gli agent restituiscono `no_call`, il sistema si spegne automaticamente

## Metriche di coerenza

### 1. Allineamento direzionale (Directional Alignment)

**Definizione**: Misura quanto gli agent concordano sulla direzione del bias.

**Calcolo concettuale**:
- Conta quanti agent hanno `bias_direction` uguale
- Se ≥ 2/3 degli agent concordano → allineamento alto
- Se 1/2 degli agent concordano → allineamento moderato
- Se < 1/2 degli agent concordano → allineamento basso

**Pseudocodice**:
```
directions = [agent.bias_direction for agent in agents if agent.bias_direction != "no_call"]
if len(directions) < 2:
    return "insufficient_agents"

long_count = count(directions == "long")
short_count = count(directions == "short")
neutral_count = count(directions == "neutral")

total = len(directions)
max_alignment = max(long_count, short_count, neutral_count) / total

if max_alignment >= 0.67:
    return "high_alignment"
elif max_alignment >= 0.50:
    return "moderate_alignment"
else:
    return "low_alignment"
```

**Soglia di coerenza**: `high_alignment` o `moderate_alignment` → sistema può operare

### 2. Dispersione delle probabilità (Probability Dispersion)

**Definizione**: Misura quanto le probabilità degli agent sono vicine tra loro.

**Calcolo concettuale**:
- Prendi tutte le `probability` degli agent (escludendo `no_call`)
- Calcola deviazione standard delle probabilità
- Bassa dispersione → agent hanno confidenza simile
- Alta dispersione → agent hanno confidenza molto diversa

**Pseudocodice**:
```
probabilities = [agent.probability for agent in agents if agent.bias_direction != "no_call"]
if len(probabilities) < 2:
    return "insufficient_agents"

mean_prob = mean(probabilities)
std_dev = standard_deviation(probabilities)
coefficient_of_variation = std_dev / mean_prob if mean_prob > 0 else 1.0

if coefficient_of_variation <= 0.15:
    return "low_dispersion"  # Coerente
elif coefficient_of_variation <= 0.30:
    return "moderate_dispersion"  # Accettabile
else:
    return "high_dispersion"  # Incoerente
```

**Soglia di coerenza**: `low_dispersion` o `moderate_dispersion` → sistema può operare

### 3. Confidenza aggregata (Aggregate Confidence)

**Definizione**: Misura la confidenza media del sistema.

**Calcolo concettuale**:
- Media pesata delle probabilità degli agent (peso = bias_strength)
- Se confidenza aggregata è troppo bassa → sistema non dovrebbe operare

**Pseudocodice**:
```
valid_agents = [agent for agent in agents if agent.bias_direction != "no_call"]
if len(valid_agents) < 2:
    return "insufficient_agents"

weighted_sum = sum(agent.probability * agent.bias_strength for agent in valid_agents)
total_weight = sum(agent.bias_strength for agent in valid_agents)
aggregate_confidence = weighted_sum / total_weight if total_weight > 0 else 0.0

if aggregate_confidence >= 0.65:
    return "high_confidence"
elif aggregate_confidence >= 0.55:
    return "moderate_confidence"
else:
    return "low_confidence"
```

**Soglia di coerenza**: `high_confidence` o `moderate_confidence` → sistema può operare

### 4. Limitazioni aggregate (Aggregate Limitations)

**Definizione**: Conta quante limitazioni comuni ci sono tra gli agent.

**Calcolo concettuale**:
- Se molti agent hanno le stesse limitazioni → sistema dovrebbe essere più cauto
- Se limitazioni sono critiche (es. "news_imminent" presente in ≥ 2 agent) → sistema si spegne

**Pseudocodice**:
```
all_limitations = []
for agent in agents:
    all_limitations.extend(agent.limitations)

# Conta limitazioni critiche
critical_limitations = ["news_imminent", "macro_event_imminent", "extremely_low_volume"]
critical_count = sum(1 for lim in all_limitations if lim in critical_limitations)

if critical_count >= 2:
    return "critical_limitations"  # Sistema si spegne
elif critical_count == 1:
    return "moderate_limitations"  # Sistema più cauto
else:
    return "low_limitations"  # Sistema può operare normalmente
```

**Soglia di coerenza**: `low_limitations` o `moderate_limitations` → sistema può operare (con cautela se moderate)

## Criterio di "bassa coerenza → sistema spento"

### Regole di shutdown

Il sistema si spegne (non opera) quando:

1. **Insufficienti agent attivi**: < 2 agent hanno output valido (non `no_call`)
2. **Allineamento direzionale basso**: < 50% degli agent concordano sulla direzione
3. **Dispersione probabilità alta**: coefficient_of_variation > 0.30
4. **Confidenza aggregata bassa**: aggregate_confidence < 0.55
5. **Limitazioni critiche**: ≥ 2 agent hanno limitazioni critiche comuni

### Regole di operatività

Il sistema può operare quando:

1. **Almeno 2 agent attivi** con output valido
2. **Allineamento direzionale** ≥ moderato (≥ 50% concordano)
3. **Dispersione probabilità** ≤ moderata (coefficient_of_variation ≤ 0.30)
4. **Confidenza aggregata** ≥ moderata (≥ 0.55)
5. **Limitazioni critiche** < 2

### Regole di alta operatività

Il sistema opera con alta confidenza quando:

1. **Tutti e 3 gli agent attivi** con output valido
2. **Allineamento direzionale alto** (≥ 67% concordano)
3. **Dispersione probabilità bassa** (coefficient_of_variation ≤ 0.15)
4. **Confidenza aggregata alta** (≥ 0.65)
5. **Nessuna limitazione critica**

## Output del META-AGENT

### Struttura di output

```json
{
  "timestamp": "ISO8601_datetime",
  "system_status": "operational" | "standby" | "shutdown",
  "coherence_metrics": {
    "directional_alignment": "high" | "moderate" | "low" | "insufficient_agents",
    "probability_dispersion": "low" | "moderate" | "high" | "insufficient_agents",
    "aggregate_confidence": 0.0-1.0,
    "aggregate_limitations": "low" | "moderate" | "critical"
  },
  "consensus_bias": {
    "direction": "long" | "short" | "neutral" | "no_consensus",
    "strength": 0.0-1.0,
    "probability": 0.0-1.0,
    "time_horizon": "intraday" | "session" | "multi_day" | "weekly"
  },
  "agent_contributions": [
    {
      "agent_id": "orderflow",
      "weight": 0.0-1.0,
      "bias_direction": "long" | "short" | "neutral" | "no_call",
      "probability": 0.0-1.0
    }
  ],
  "reasoning_summary": "string",
  "shutdown_reason": "string" | null
}
```

### Descrizione campi

- **`system_status`**: Stato del sistema (`operational` = può operare, `standby` = attesa, `shutdown` = spento)
- **`coherence_metrics`**: Tutte le metriche di coerenza calcolate
- **`consensus_bias`**: Bias aggregato del sistema (media pesata degli agent)
- **`agent_contributions`**: Contributo di ogni agent al consensus (peso, bias, probabilità)
- **`reasoning_summary`**: Riassunto del ragionamento del META-AGENT
- **`shutdown_reason`**: Motivo dello shutdown se `system_status == "shutdown"`

## Esempio di output

### Esempio 1: Sistema operativo con alta coerenza

```json
{
  "timestamp": "2026-01-27T14:30:00Z",
  "system_status": "operational",
  "coherence_metrics": {
    "directional_alignment": "high",
    "probability_dispersion": "low",
    "aggregate_confidence": 0.72,
    "aggregate_limitations": "low"
  },
  "consensus_bias": {
    "direction": "long",
    "strength": 0.78,
    "probability": 0.72,
    "time_horizon": "session"
  },
  "agent_contributions": [
    {
      "agent_id": "orderflow",
      "weight": 0.35,
      "bias_direction": "long",
      "probability": 0.75
    },
    {
      "agent_id": "options",
      "weight": 0.40,
      "bias_direction": "long",
      "probability": 0.70
    },
    {
      "agent_id": "macro",
      "weight": 0.25,
      "bias_direction": "long",
      "probability": 0.68
    }
  ],
  "reasoning_summary": "Tutti e 3 gli agent concordano su bias long. Allineamento direzionale alto (100%), dispersione probabilità bassa (CV=0.05), confidenza aggregata alta (0.72). Nessuna limitazione critica. Sistema operativo.",
  "shutdown_reason": null
}
```

### Esempio 2: Sistema spento per incoerenza

```json
{
  "timestamp": "2026-01-27T15:00:00Z",
  "system_status": "shutdown",
  "coherence_metrics": {
    "directional_alignment": "low",
    "probability_dispersion": "high",
    "aggregate_confidence": 0.48,
    "aggregate_limitations": "moderate"
  },
  "consensus_bias": {
    "direction": "no_consensus",
    "strength": 0.0,
    "probability": 0.0,
    "time_horizon": "intraday"
  },
  "agent_contributions": [
    {
      "agent_id": "orderflow",
      "weight": 0.33,
      "bias_direction": "long",
      "probability": 0.65
    },
    {
      "agent_id": "options",
      "weight": 0.33,
      "bias_direction": "short",
      "probability": 0.60
    },
    {
      "agent_id": "macro",
      "weight": 0.33,
      "bias_direction": "neutral",
      "probability": 0.55
    }
  ],
  "reasoning_summary": "Agent non allineati: orderflow long, options short, macro neutral. Allineamento direzionale basso (33%), dispersione probabilità alta (CV=0.08), confidenza aggregata bassa (0.48). Limitazioni moderate presenti. Sistema spento per sicurezza.",
  "shutdown_reason": "Low directional alignment (33%) and high probability dispersion (CV=0.08) indicate insufficient coherence between agents."
}
```

## Integrazione con STRATEGY LAYER

Il META-AGENT non comunica direttamente con il STRATEGY LAYER. Il flusso è:

```
ORDERFLOW Agent → META-AGENT → Consensus Output
OPTIONS Agent  → META-AGENT → Consensus Output
MACRO Agent    → META-AGENT → Consensus Output
                                    ↓
                            STRATEGY LAYER (legge consensus output)
```

Il STRATEGY LAYER legge l'output del META-AGENT (`consensus_bias`) solo quando `system_status == "operational"`. Se il sistema è in `standby` o `shutdown`, le strategie non operano.

## Note per l'implementazione

1. **Sincronizzazione**: Gli output degli agent devono essere sincronizzati (stesso timestamp o molto vicini)
2. **Validazione**: Tutti gli output devono essere validati contro `agent_output_schema.md` prima di essere processati
3. **Fallback**: Se un agent non risponde o restituisce errore, il META-AGENT può operare con gli agent disponibili (minimo 2)
4. **Logging**: Tutte le metriche di coerenza devono essere loggate per analisi post-mortem
5. **Configurabilità**: Le soglie di coerenza possono essere configurabili (con valori di default conservativi)
