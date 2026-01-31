# STRATEGY LAYER Interface - Contratto con META-AGENT

## Panoramica

Il STRATEGY LAYER contiene strategie tecniche pure che utilizzano l'output del META-AGENT (consensus bias) per generare segnali di trading. Le strategie sono completamente separate dalla logica di dominio (ORDERFLOW, Options, Macro) e operano solo su bias standardizzati.

## Principi fondamentali

1. **Separazione di responsabilità**: Le strategie non contengono logica di dominio (orderflow, options, macro)
2. **Input standardizzato**: Le strategie ricevono solo bias + probabilità dal META-AGENT
3. **Strategie tecniche pure**: Logica basata su price action, indicatori TA, pattern tecnici
4. **Nessuna informazione nascosta**: Tutto ciò che le strategie usano è esplicito nell'output del META-AGENT

## Input del STRATEGY LAYER

### Struttura di input

Le strategie leggono l'output del META-AGENT quando `system_status == "operational"`:

```json
{
  "timestamp": "ISO8601_datetime",
  "system_status": "operational",
  "consensus_bias": {
    "direction": "long" | "short" | "neutral",
    "strength": 0.0-1.0,
    "probability": 0.0-1.0,
    "time_horizon": "intraday" | "session" | "multi_day" | "weekly"
  },
  "coherence_metrics": {
    "directional_alignment": "high" | "moderate" | "low",
    "probability_dispersion": "low" | "moderate" | "high",
    "aggregate_confidence": 0.0-1.0
  }
}
```

**Nota**: Le strategie NON ricevono:
- Output individuali degli agent (ORDERFLOW, Options, Macro)
- Reasoning dettagliato degli agent
- Knowledge layer dei domini
- Features raw di orderflow/options/macro

Le strategie operano solo sul **consensus bias** aggregato.

## Cosa le strategie POSSONO fare

### 1. Utilizzare il consensus bias

Le strategie possono usare:
- **`consensus_bias.direction`**: per filtrare segnali (es. solo long se bias è long)
- **`consensus_bias.strength`**: per modulare la dimensione della posizione o la confidenza
- **`consensus_bias.probability`**: per filtrare segnali (es. solo se probability > 0.6)
- **`consensus_bias.time_horizon`**: per selezionare timeframe appropriati

### 2. Combinare con analisi tecnica pura

Le strategie possono combinare il consensus bias con:
- **Price action**: supporti/resistenze, trend lines, pattern chart
- **Indicatori TA**: RSI, MACD, Bollinger Bands, Moving Averages, ecc.
- **Volume analysis**: volume profile, volume trends (ma NON orderflow delta)
- **Pattern tecnici**: head & shoulders, triangles, flags, ecc.

### 3. Definire entry/exit rules

Le strategie definiscono:
- **Entry conditions**: quando entrare (es. breakout + bias long + RSI > 50)
- **Exit conditions**: quando uscire (es. target raggiunto, stop loss, trailing stop)
- **Position sizing**: dimensione della posizione basata su risk management
- **Risk management**: stop loss, take profit, trailing stops

## Cosa le strategie NON possono fare

### 1. Nessuna logica di dominio

- ❌ Non possono accedere direttamente a features di orderflow (delta, footprint, tape)
- ❌ Non possono accedere a features di options (greeks, flow, volatility)
- ❌ Non possono accedere a features macro (indicatori economici, eventi)
- ❌ Non possono interpretare pattern di dominio (assorbimento, stop runs, ecc.)

### 2. Nessuna logica nascosta

- ❌ Non possono avere euristiche hard-coded non documentate
- ❌ Non possono fare assunzioni implicite sul consensus bias
- ✅ Tutte le regole devono essere esplicite e documentate

## Esempi di strategie

### Esempio 1: Breakout Strategy con Bias Filter

**Descrizione**: Strategia che entra su breakout solo se il consensus bias è allineato.

**Input utilizzato**:
- `consensus_bias.direction`: filtra direzione del breakout
- `consensus_bias.probability`: filtra solo se > 0.6
- Price action: livello di resistenza/supporto
- Volume: aumento di volume sul breakout

**Logica**:
```
IF consensus_bias.direction == "long" AND consensus_bias.probability > 0.6:
    IF price breaks above resistance_level:
        IF volume > average_volume * 1.5:
            ENTER LONG
            SET stop_loss = resistance_level - ATR * 2
            SET take_profit = resistance_level + ATR * 3
```

**Nota**: La strategia usa solo `consensus_bias` + analisi tecnica pura. Non sa nulla di orderflow, options o macro.

### Esempio 2: Mean Reversion Strategy con Bias Strength

**Descrizione**: Strategia di mean reversion che modula la dimensione della posizione basata su `bias_strength`.

**Input utilizzato**:
- `consensus_bias.direction`: direzione del bias
- `consensus_bias.strength`: modula position sizing
- RSI: per identificare condizioni di ipercomprato/ipervenduto
- Bollinger Bands: per identificare deviazioni estreme

**Logica**:
```
IF consensus_bias.direction == "long":
    IF RSI < 30 AND price < lower_bollinger_band:
        base_position_size = calculate_base_size()
        position_size = base_position_size * consensus_bias.strength
        ENTER LONG with position_size
        SET stop_loss = lower_bollinger_band - ATR
        SET take_profit = middle_bollinger_band
```

**Nota**: `bias_strength` modula la dimensione ma la strategia non sa perché il bias è forte (potrebbe essere orderflow, options o macro).

### Esempio 3: Trend Following Strategy con Time Horizon

**Descrizione**: Strategia di trend following che seleziona timeframe basato su `time_horizon`.

**Input utilizzato**:
- `consensus_bias.direction`: direzione del trend da seguire
- `consensus_bias.time_horizon`: seleziona timeframe di analisi
- Moving Averages: per identificare trend
- ADX: per misurare forza del trend

**Logica**:
```
IF consensus_bias.direction == "long":
    IF consensus_bias.time_horizon == "session":
        timeframe = "15min"
    ELIF consensus_bias.time_horizon == "multi_day":
        timeframe = "1h"
    
    IF price > MA_20 AND price > MA_50 AND ADX > 25:
        ENTER LONG
        SET trailing_stop = ATR * 2
```

**Nota**: La strategia adatta il timeframe basato su `time_horizon` ma non sa da dove viene quel time_horizon.

## Separazione di responsabilità

### ORDERFLOW/Options/Macro Agents
- Analizzano il loro dominio
- Producono bias + probabilità
- **NON** definiscono entry/exit

### META-AGENT
- Valuta coerenza tra agent
- Produce consensus bias
- **NON** definisce entry/exit

### STRATEGY LAYER
- Riceve solo consensus bias
- Combina con analisi tecnica pura
- **DEFINISCE** entry/exit rules

Questa separazione garantisce:
- **Modularità**: Si può cambiare una strategia senza toccare gli agent
- **Trasparenza**: Ogni componente ha responsabilità chiare
- **Testabilità**: Si può testare ogni componente in isolamento

## Output delle strategie

Le strategie producono segnali di trading:

```json
{
  "strategy_id": "breakout_strategy_v1",
  "timestamp": "ISO8601_datetime",
  "signal": {
    "direction": "long" | "short",
    "entry_price": 0.0,
    "stop_loss": 0.0,
    "take_profit": 0.0,
    "position_size": 0.0,
    "confidence": 0.0-1.0
  },
  "reasoning": {
    "consensus_bias_used": {
      "direction": "long",
      "strength": 0.75,
      "probability": 0.68
    },
    "technical_analysis": {
      "pattern": "breakout_above_resistance",
      "indicators": ["RSI: 55", "Volume: 1.5x average"]
    }
  }
}
```

## Gestione del sistema spento

Quando `system_status != "operational"`:
- Le strategie **NON** producono segnali
- Le strategie possono essere in modalità "standby" o "monitoring"
- Nessuna nuova posizione viene aperta
- Posizioni esistenti possono essere gestite secondo regole di risk management

## Note per l'implementazione

1. **Validazione input**: Le strategie devono validare che `system_status == "operational"` prima di operare
2. **Fallback**: Se il META-AGENT non è disponibile, le strategie non operano
3. **Logging**: Tutti i segnali devono essere loggati con reasoning completo
4. **Backtesting**: Le strategie devono essere backtestabili usando solo consensus bias storico (non features raw di dominio)
5. **Configurabilità**: Le strategie possono avere parametri configurabili (es. soglie di probability, position sizing)

## Evoluzione futura

Quando si aggiunge una nuova strategia:
1. Documentare quali campi del consensus bias usa
2. Documentare quali indicatori TA usa
3. Documentare le regole di entry/exit
4. Assicurarsi che non ci sia logica di dominio nascosta
5. Testare in isolamento (mock del consensus bias)
