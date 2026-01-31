# Agent Output Schema - Standard Comune

## Panoramica

Questo documento definisce lo schema standardizzato di output per **tutti gli agent** del sistema multi-agent (ORDERFLOW, Options, Macro). Questo standard garantisce che ogni agent produca output compatibile e consumabile dal META-AGENT e dal STRATEGY LAYER.

## Principi

1. **Standardizzazione**: Tutti gli agent devono rispettare questo schema
2. **Trasparenza**: Ogni campo deve essere esplicito e tracciabile
3. **Probabilistico**: L'output è sempre probabilistico, mai deterministico
4. **Nessuna logica nascosta**: Tutto il ragionamento deve essere esplicito

## Schema JSON

```json
{
  "agent_id": "orderflow" | "options" | "macro",
  "timestamp": "ISO8601_datetime",
  "bias_direction": "long" | "short" | "neutral" | "no_call",
  "bias_strength": 0.0-1.0,
  "probability": 0.0-1.0,
  "time_horizon": "intraday" | "session" | "multi_day" | "weekly",
  "reasoning_summary": "string",
  "key_concepts_used": ["string"],
  "confidence_factors": ["string"],
  "limitations": ["string"],
  "metadata": {
    "instrument": "string",
    "session": "premarket" | "regular" | "after_hours",
    "analysis_timeframe": "string"
  }
}
```

## Descrizione dei campi

### `agent_id` (string, required)
Identificatore dell'agent che ha prodotto l'output.
- Valori possibili: `"orderflow"`, `"options"`, `"macro"`
- Usato dal META-AGENT per aggregare output da più agent

### `timestamp` (string, required)
Timestamp ISO8601 dell'analisi.
- Formato: `"2026-01-27T14:30:00Z"`
- Usato per sincronizzare output di agent diversi

### `bias_direction` (enum, required)
Direzione del bias direzionale.

**Valori possibili:**
- `"long"`: bias rialzista, aspettativa di movimento verso l'alto
- `"short"`: bias ribassista, aspettativa di movimento verso il basso
- `"neutral"`: nessun bias direzionale chiaro, mercato bilanciato
- `"no_call"`: agent non può produrre un bias (dati insufficienti, conflitti, contesto non valido)

**Quando usare `no_call` vs `neutral`:**
- `neutral`: agent ha abbastanza dati ma l'analisi mostra equilibrio
- `no_call`: agent non può analizzare (dati mancanti, pattern non riconoscibili, contesto invalido)

### `bias_strength` (float, required)
Forza del bias direzionale, indipendentemente dalla probabilità di correttezza.

**Range**: `0.0` - `1.0`

**Interpretazione:**
- `0.0 - 0.3`: bias debole, segnale poco chiaro
- `0.3 - 0.6`: bias moderato, segnale presente ma non forte
- `0.6 - 0.8`: bias forte, segnale chiaro e coerente
- `0.8 - 1.0`: bias molto forte, segnale estremamente chiaro

**Esempio:**
- Bias `long` con `bias_strength: 0.9` e `probability: 0.6` → segnale molto chiaro ma probabilità moderata
- Bias `long` con `bias_strength: 0.4` e `probability: 0.8` → segnale debole ma molto probabile che sia corretto

### `probability` (float, required)
Probabilità numerica che il bias sia corretto nel contesto attuale.

**Range**: `0.0` - `1.0`

**Interpretazione qualitativa:**
- `0.0 - 0.5`: probabilità bassa, bias poco affidabile
- `0.5 - 0.6`: probabilità moderata-bassa, bias incerto
- `0.6 - 0.7`: probabilità moderata, bias ragionevolmente affidabile
- `0.7 - 0.8`: probabilità alta, bias affidabile
- `0.8 - 0.9`: probabilità molto alta, bias molto affidabile
- `0.9 - 1.0`: probabilità estremamente alta, bias quasi certo (raro)

**Calibrazione per ORDERFLOW agent:**
- `0.6`: pattern riconosciuto ma contesto non ideale o limitazioni note
- `0.7`: pattern chiaro e coerente con struttura di mercato
- `0.8`: pattern molto chiaro, multiple conferme, contesto ideale
- `0.9+`: pattern estremamente chiaro, tutte le condizioni ideali, alta confidenza

**Quando restituire probabilità bassa (< 0.5):**
- Pattern deboli o ambigui
- Contesto non ideale (rumore, bassa liquidità)
- Limitazioni note del concetto applicato
- Conflitti tra pattern diversi senza risoluzione

### `time_horizon` (enum, required)
Orizzonte temporale di validità del bias.

**Valori possibili:**
- `"intraday"`: bias valido per la sessione corrente o poche ore
- `"session"`: bias valido per l'intera sessione di trading corrente
- `"multi_day"`: bias valido per più giorni (tipicamente 2-5 giorni)
- `"weekly"`: bias valido per la settimana corrente

**Nota**: L'orizzonte temporale dipende dal tipo di pattern/concetto osservato. Pattern di orderflow sono tipicamente intraday o session, mentre pattern macro possono essere multi_day o weekly.

### `reasoning_summary` (string, required)
Riassunto esplicito del ragionamento che ha portato al bias.

**Requisiti:**
- Deve citare esplicitamente i concetti/pattern utilizzati
- Deve spiegare perché quel bias è stato scelto
- Deve essere tracciabile (riferimenti al knowledge layer)
- Lunghezza consigliata: 2-5 frasi

**Esempio:**
```
"Osservato forte delta positivo persistente su breakout di massimo settimanale con cumulative delta che continua a salire. Pattern di assorbimento non presente (prezzo estende il range). Applicando concetto 'delta coerente con struttura' dal knowledge layer, bias long con alta confidenza. Nessuna limitazione rilevante nel contesto attuale."
```

### `key_concepts_used` (array[string], required)
Lista dei concetti/pattern del knowledge layer utilizzati nell'analisi.

**Formato**: Array di stringhe che corrispondono a nomi di file nel knowledge layer (senza estensione .md)

**Esempio per ORDERFLOW:**
```json
["delta", "absorption", "liquidity_imbalances"]
```

**Esempio per Options:**
```json
["put_call_ratio", "gamma_exposure", "volatility_smile"]
```

Questo campo permette al META-AGENT di capire su quali basi conoscitive ogni agent ha ragionato.

### `confidence_factors` (array[string], required)
Fattori che aumentano la confidenza nel bias.

**Formato**: Array di stringhe descrittive

**Esempi:**
```json
[
  "strong_delta_coherence_with_price",
  "clear_absorption_pattern_at_resistance",
  "multiple_timeframe_confirmation",
  "high_volume_context",
  "pattern_occurred_at_key_level"
]
```

Questo campo aiuta il META-AGENT a valutare la qualità del ragionamento.

### `limitations` (array[string], required)
Limitazioni, avvertimenti o fattori che riducono la confidenza.

**Formato**: Array di stringhe descrittive

**Esempi:**
```json
[
  "low_volume_context",
  "news_event_imminent",
  "pattern_weak_or_ambiguous",
  "conflicting_signals_present",
  "outside_ideal_market_conditions"
]
```

Questo campo è critico per il META-AGENT: se troppi agent hanno limitazioni simili, può decidere di spegnere il sistema.

### `metadata` (object, required)
Metadati contestuali dell'analisi.

**Campi:**
- `instrument` (string): strumento analizzato (es. "ES", "NQ", "SPY")
- `session` (enum): sessione di mercato (`"premarket"`, `"regular"`, `"after_hours"`)
- `analysis_timeframe` (string): timeframe di analisi (es. "5min", "15min", "1h")

## Esempi di output

### Esempio 1: Bias long forte con alta probabilità

```json
{
  "agent_id": "orderflow",
  "timestamp": "2026-01-27T14:30:00Z",
  "bias_direction": "long",
  "bias_strength": 0.85,
  "probability": 0.75,
  "time_horizon": "session",
  "reasoning_summary": "Cumulative delta fortemente positivo su breakout di massimo settimanale. Footprint mostra buy aggressivi persistenti con poca reazione contraria. Pattern di assorbimento non presente. Applicando concetto 'delta coerente con struttura' e 'breakout con follow-through', bias long con alta confidenza.",
  "key_concepts_used": ["delta", "absorption", "liquidity_imbalances"],
  "confidence_factors": [
    "strong_delta_coherence_with_price",
    "breakout_at_key_level",
    "no_absorption_pattern",
    "high_volume_context"
  ],
  "limitations": [],
  "metadata": {
    "instrument": "ES",
    "session": "regular",
    "analysis_timeframe": "5min"
  }
}
```

### Esempio 2: No call per dati insufficienti

```json
{
  "agent_id": "orderflow",
  "timestamp": "2026-01-27T04:00:00Z",
  "bias_direction": "no_call",
  "bias_strength": 0.0,
  "probability": 0.0,
  "time_horizon": "intraday",
  "reasoning_summary": "Premarket con volume estremamente basso. Pattern di orderflow non riconoscibili. Nessun concetto del knowledge layer applicabile in questo contesto. Impossibile produrre bias affidabile.",
  "key_concepts_used": [],
  "confidence_factors": [],
  "limitations": [
    "extremely_low_volume",
    "premarket_context",
    "no_recognizable_patterns"
  ],
  "metadata": {
    "instrument": "ES",
    "session": "premarket",
    "analysis_timeframe": "5min"
  }
}
```

### Esempio 3: Bias neutral con probabilità moderata

```json
{
  "agent_id": "orderflow",
  "timestamp": "2026-01-27T15:45:00Z",
  "bias_direction": "neutral",
  "bias_strength": 0.3,
  "probability": 0.65,
  "time_horizon": "intraday",
  "reasoning_summary": "Delta bilanciato con rotazioni continue tra buy e sell aggressivi. Nessun pattern di assorbimento o sbilanciamento chiaro. Mercato in range stretto senza direzionalità. Bias neutral con moderata confidenza che il range continui.",
  "key_concepts_used": ["delta", "liquidity_imbalances"],
  "confidence_factors": [
    "balanced_orderflow",
    "consistent_range_behavior"
  ],
  "limitations": [
    "low_directional_clarity",
    "range_bound_market"
  ],
  "metadata": {
    "instrument": "NQ",
    "session": "regular",
    "analysis_timeframe": "15min"
  }
}
```

## Validazione

Ogni agent deve validare il proprio output contro questo schema prima di restituirlo. Il META-AGENT deve rifiutare output non conformi.

## Versionamento

Questo schema è versionato. Quando viene modificato:
1. Aggiornare questo documento
2. Notificare tutti gli agent che devono adeguarsi
3. Aggiornare il META-AGENT per gestire eventuali incompatibilità durante la transizione

**Versione corrente**: `1.0`
