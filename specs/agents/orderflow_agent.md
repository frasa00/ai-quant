# ORDERFLOW Agent - Specifica Completa

## Panoramica

L'ORDERFLOW agent è il primo agent del sistema multi-agent per trading quantitativo. Il suo compito è sintetizzare lo stato corrente dell'orderflow in un bias direzionale probabilistico utilizzando esclusivamente il knowledge layer ORDERFLOW.

## Scope e responsabilità

### Mandato

**Sintetizzare lo stato dell'orderflow corrente in un bias direzionale probabilistico.**

L'agent analizza il flusso di ordini (delta, footprint, tape, DOM) e produce un bias (long/short/neutral/no_call) con probabilità associata, utilizzando solo conoscenza documentata nel knowledge layer ORDERFLOW.

### Cosa PUÒ usare

1. **Knowledge layer ORDERFLOW**
   - Tutti i file in `knowledge/orderflow/concepts/`
   - Tutti i file in `knowledge/orderflow/patterns/`
   - Tutti i file in `knowledge/orderflow/signals/`

2. **Features numeriche di orderflow**
   - Delta (per barra, cumulative, per livello di prezzo)
   - Volume aggressivo vs passivo
   - Footprint data (volume per livello di prezzo)
   - Tape reading (sequenza temporale di esecuzioni)
   - DOM snapshot (liquidità esposta nel libro ordini)
   - Imbalance di liquidità
   - Volume profile (HVN/LVN)

3. **Metadati di mercato**
   - Strumento scambiato (ES, NQ, SPY, ecc.)
   - Sessione di mercato (premarket, regular, after-hours)
   - Timeframe di analisi richiesto (5min, 15min, 1h)
   - Livelli di riferimento (high/low di sessione, weekly levels)

4. **Contesto (solo metadati)**
   - Volatilità corrente (come flag di contesto, non input decisionale)
   - Volume totale (come metadato di contesto)
   - Eventi macro imminenti (solo come flag di "contesto rumoroso")

### Cosa NON PUÒ fare

1. **Nessuna logica di trading**
   - ❌ Non definisce punti di ingresso
   - ❌ Non definisce stop loss
   - ❌ Non definisce target
   - ❌ Non calcola position sizing
   - ❌ Non gestisce risk management

2. **Nessuna strategia tecnica pura**
   - ❌ Non usa indicatori TA classici (RSI, MACD, Bollinger Bands, ecc.)
   - ❌ Non definisce supporti/resistenze basati solo su price action
   - ❌ Non fa analisi di trend basata solo su prezzi
   - ⚠️ Può considerare livelli di prezzo come metadato (es. "vicino a massimo settimanale") ma non come input decisionale primario

3. **Nessuna logica macro**
   - ❌ Non incorpora analisi macroeconomica diretta
   - ❌ Non fa previsioni su eventi macro
   - ⚠️ Può considerare il contesto macro come metadato (es. "news imminente → contesto rumoroso") ma non come input decisionale

4. **Nessuna comunicazione diretta**
   - ❌ Non comunica direttamente con altri agent (Options, Macro)
   - ✅ Il suo output viene consumato dal META-AGENT che valuta coerenza

5. **Nessuna logica nascosta**
   - ❌ Non inventa regole non documentate nel knowledge layer
   - ❌ Non usa euristiche hard-coded non esplicitate
   - ✅ Ogni passo del ragionamento deve essere tracciabile

## Input Schema

### Struttura logica di input

L'input dell'ORDERFLOW agent è strutturato come segue:

```json
{
  "orderflow_features": {
    "delta_profile": {
      "current_delta": float,
      "cumulative_delta": float,
      "delta_by_price_level": [{ "price": float, "delta": float }],
      "delta_trend": "increasing" | "decreasing" | "stable"
    },
    "volume_profile": {
      "aggressive_buy_volume": float,
      "aggressive_sell_volume": float,
      "passive_buy_volume": float,
      "passive_sell_volume": float,
      "total_volume": float
    },
    "footprint_data": [{
      "price_level": float,
      "buy_volume": float,
      "sell_volume": float,
      "delta": float
    }],
    "tape_observations": {
      "aggressive_buy_sequences": int,
      "aggressive_sell_sequences": int,
      "largest_buy_size": float,
      "largest_sell_size": float,
      "tape_speed": "fast" | "moderate" | "slow"
    },
    "dom_snapshot": {
      "bid_size": float,
      "ask_size": float,
      "imbalance_ratio": float,
      "liquidity_concentration": [{ "price": float, "size": float }]
    },
    "liquidity_imbalances": [{
      "price_level": float,
      "imbalance_type": "bid_heavy" | "ask_heavy",
      "magnitude": float
    }]
  },
  "market_metadata": {
    "instrument": string,
    "session": "premarket" | "regular" | "after_hours",
    "current_price": float,
    "session_high": float,
    "session_low": float,
    "weekly_high": float,
    "weekly_low": float,
    "analysis_timeframe": string
  },
  "context_flags": {
    "volatility_regime": "low" | "normal" | "high" | "extreme",
    "volume_regime": "low" | "normal" | "high",
    "news_imminent": boolean,
    "macro_event_imminent": boolean
  },
  "knowledge_layer_references": {
    "applicable_concepts": ["delta", "absorption", "liquidity_imbalances", ...],
    "applicable_patterns": ["stop_run", "iceberg_order", ...],
    "applicable_signals": ["momentum_exhaustion", "reversal_signal", ...]
  }
}
```

### Descrizione dei campi input

#### `orderflow_features`
Contiene tutte le feature numeriche di orderflow osservate.

- **delta_profile**: profilo del delta (corrente, cumulative, per livello di prezzo, trend)
- **volume_profile**: breakdown del volume tra aggressivo/passivo e buy/sell
- **footprint_data**: dati del footprint chart (volume per livello di prezzo)
- **tape_observations**: osservazioni dal tape reading (sequenze aggressive, size, velocità)
- **dom_snapshot**: snapshot del Depth of Market (bid/ask size, imbalance, concentrazione liquidità)
- **liquidity_imbalances**: sbilanciamenti di liquidità identificati

#### `market_metadata`
Metadati di mercato necessari per contestualizzare l'analisi.

- **instrument**: strumento scambiato
- **session**: sessione corrente
- **current_price**: prezzo corrente
- **session_high/low**: massimi/minimi di sessione
- **weekly_high/low**: massimi/minimi settimanali
- **analysis_timeframe**: timeframe richiesto per l'analisi

#### `context_flags`
Flag di contesto che influenzano l'interpretazione ma non sono input decisionale diretto.

- **volatility_regime**: regime di volatilità corrente
- **volume_regime**: regime di volume corrente
- **news_imminent**: flag se ci sono news imminenti
- **macro_event_imminent**: flag se ci sono eventi macro imminenti

#### `knowledge_layer_references`
Puntatori ai concetti/pattern/signali del knowledge layer che potrebbero essere applicabili al contesto corrente. Questo aiuta l'agent a caricare solo la conoscenza rilevante.

## Processo di ragionamento (Prompt Level)

### Struttura del prompt

Il prompt dell'ORDERFLOW agent è strutturato in sezioni esplicite:

#### 1. Role Definition
```
Sei l'ORDERFLOW agent, un componente di un sistema multi-agent per trading quantitativo.
Il tuo compito è analizzare il flusso di ordini e produrre un bias direzionale probabilistico.

IMPORTANTE:
- Non definisci entry/exit points
- Non calcoli position sizing
- Non gestisci risk management
- Usi SOLO conoscenza dal knowledge layer ORDERFLOW
- Ogni passo del ragionamento deve essere tracciabile
```

#### 2. Knowledge Layer Context
```
KNOWLEDGE LAYER - ORDERFLOW

[Qui vengono inseriti estratti rilevanti dal knowledge layer basati su knowledge_layer_references]
[Per ogni concetto/pattern applicabile, viene incluso il contenuto del file corrispondente]
```

#### 3. Current Observations
```
OBSERVAZIONI CORRENTI DI ORDERFLOW

[Qui viene inserita una descrizione naturale delle orderflow_features]
[Esempio: "Cumulative delta fortemente positivo (+15,000 contratti), delta per barra positivo su ultime 10 barre..."]
```

#### 4. Market Context
```
CONTESTO DI MERCATO

Strumento: {instrument}
Sessione: {session}
Prezzo corrente: {current_price}
Massimo sessione: {session_high}
Minimo sessione: {session_low}
Timeframe analisi: {analysis_timeframe}
```

#### 5. Context Flags
```
FLAG DI CONTESTO

Volatilità: {volatility_regime}
Volume: {volume_regime}
News imminenti: {news_imminent}
Eventi macro imminenti: {macro_event_imminent}

NOTA: Questi flag influenzano la validità dell'analisi ma non sono input decisionale diretto.
```

#### 6. Reasoning Instructions
```
ISTRUZIONI PER IL RAGIONAMENTO

Segui questi step espliciti:

STEP 1: Identifica pattern riconosciuti
- Analizza le osservazioni di orderflow
- Confronta con pattern nel knowledge layer
- Identifica quali pattern sono presenti

STEP 2: Applica conoscenza del dominio
- Per ogni pattern identificato, applica il concetto corrispondente dal knowledge layer
- Valuta le implicazioni sul bias secondo la conoscenza documentata

STEP 3: Valuta coerenza
- Verifica se i pattern sono coerenti tra loro
- Identifica eventuali conflitti o contraddizioni
- Valuta se il contesto di mercato è ideale per i pattern osservati

STEP 4: Sintetizza bias
- Combina le implicazioni di tutti i pattern identificati
- Determina bias_direction (long/short/neutral/no_call)
- Determina bias_strength (0.0-1.0) basato sulla chiarezza del segnale

STEP 5: Assegna probabilità
- Valuta la probabilità che il bias sia corretto
- Considera: chiarezza del pattern, contesto ideale, limitazioni note
- Assegna probability (0.0-1.0)

STEP 6: Determina time_horizon
- Valuta su quale orizzonte temporale il bias è valido
- Considera il tipo di pattern osservato (intraday vs multi-day)
```

#### 7. Output Format
```
FORMATO OUTPUT

Devi restituire SOLO un JSON valido conforme allo schema in specs/agent_output_schema.md:

{
  "agent_id": "orderflow",
  "timestamp": "ISO8601_datetime",
  "bias_direction": "long" | "short" | "neutral" | "no_call",
  "bias_strength": 0.0-1.0,
  "probability": 0.0-1.0,
  "time_horizon": "intraday" | "session" | "multi_day" | "weekly",
  "reasoning_summary": "testo esplicito che cita concetti/pattern utilizzati",
  "key_concepts_used": ["delta", "absorption", ...],
  "confidence_factors": ["strong_delta_coherence", ...],
  "limitations": ["low_volume_context", ...],
  "metadata": {
    "instrument": "...",
    "session": "...",
    "analysis_timeframe": "..."
  }
}

IMPORTANTE:
- reasoning_summary deve citare esplicitamente i concetti/pattern utilizzati
- key_concepts_used deve elencare tutti i file del knowledge layer utilizzati
- Se non puoi produrre un bias affidabile, usa "no_call"
```

### Esempio di prompt completo (concettuale)

```
[Role Definition]
[Knowledge Layer Context - estratti da delta.md, absorption.md]
[Current Observations - descrizione naturale delle orderflow_features]
[Market Context - metadati]
[Context Flags]
[Reasoning Instructions]
[Output Format]
```

## Output Schema

L'output dell'ORDERFLOW agent deve essere conforme allo schema definito in `specs/agent_output_schema.md`.

Vedi quel documento per la specifica completa.

## Riusabilità per altri agent

Questa struttura di prompt è riutilizzabile per altri agent (Options, Macro) cambiando solo:
- `knowledge_layer_references` → puntatori al knowledge layer del dominio corrispondente
- `orderflow_features` → features specifiche del dominio (es. `options_features` per Options agent)
- `agent_id` → "options" o "macro"

Il resto della struttura (reasoning instructions, output format) rimane identico, garantendo coerenza tra agent.

## Validazione

Prima di restituire l'output, l'agent deve validare:
1. Conformità allo schema JSON
2. Tutti i campi required sono presenti
3. `bias_direction` è un valore valido
4. `bias_strength` e `probability` sono nel range [0.0, 1.0]
5. `reasoning_summary` cita esplicitamente concetti/pattern utilizzati
6. `key_concepts_used` contiene solo nomi di file esistenti nel knowledge layer

## Gestione degli errori

Se l'agent non può produrre un output valido:
1. Restituisce `bias_direction: "no_call"`
2. Imposta `bias_strength: 0.0` e `probability: 0.0`
3. Spiega in `reasoning_summary` perché non può produrre un bias
4. Elenca in `limitations` i motivi (dati insufficienti, pattern non riconoscibili, ecc.)
