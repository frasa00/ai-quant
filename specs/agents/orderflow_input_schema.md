# ORDERFLOW Agent - Input Schema

## Panoramica

Questo documento definisce lo schema logico di input per l'ORDERFLOW agent. Lo schema è indipendente dalla tecnologia di implementazione (Python, TypeScript, ecc.) e descrive la struttura dati concettuale che l'agent si aspetta.

## Schema JSON completo

```json
{
  "orderflow_features": {
    "delta_profile": {
      "current_delta": 0.0,
      "cumulative_delta": 0.0,
      "delta_by_price_level": [
        {
          "price": 0.0,
          "delta": 0.0
        }
      ],
      "delta_trend": "increasing" | "decreasing" | "stable"
    },
    "volume_profile": {
      "aggressive_buy_volume": 0.0,
      "aggressive_sell_volume": 0.0,
      "passive_buy_volume": 0.0,
      "passive_sell_volume": 0.0,
      "total_volume": 0.0
    },
    "footprint_data": [
      {
        "price_level": 0.0,
        "buy_volume": 0.0,
        "sell_volume": 0.0,
        "delta": 0.0
      }
    ],
    "tape_observations": {
      "aggressive_buy_sequences": 0,
      "aggressive_sell_sequences": 0,
      "largest_buy_size": 0.0,
      "largest_sell_size": 0.0,
      "tape_speed": "fast" | "moderate" | "slow"
    },
    "dom_snapshot": {
      "bid_size": 0.0,
      "ask_size": 0.0,
      "imbalance_ratio": 0.0,
      "liquidity_concentration": [
        {
          "price": 0.0,
          "size": 0.0
        }
      ]
    },
    "liquidity_imbalances": [
      {
        "price_level": 0.0,
        "imbalance_type": "bid_heavy" | "ask_heavy",
        "magnitude": 0.0
      }
    ]
  },
  "market_metadata": {
    "instrument": "string",
    "session": "premarket" | "regular" | "after_hours",
    "current_price": 0.0,
    "session_high": 0.0,
    "session_low": 0.0,
    "weekly_high": 0.0,
    "weekly_low": 0.0,
    "analysis_timeframe": "string"
  },
  "context_flags": {
    "volatility_regime": "low" | "normal" | "high" | "extreme",
    "volume_regime": "low" | "normal" | "high",
    "news_imminent": false,
    "macro_event_imminent": false
  },
  "knowledge_layer_references": {
    "applicable_concepts": ["string"],
    "applicable_patterns": ["string"],
    "applicable_signals": ["string"]
  }
}
```

## Descrizione dettagliata

### `orderflow_features` (object, required)

Contiene tutte le feature numeriche di orderflow osservate.

#### `delta_profile` (object, required)

Profilo del delta (differenza tra volume aggressivo buy e sell).

- **`current_delta`** (float): delta dell'ultima barra/periodo
- **`cumulative_delta`** (float): somma cumulata del delta dalla sessione corrente
- **`delta_by_price_level`** (array): array di oggetti `{price, delta}` che rappresenta la distribuzione del delta per livello di prezzo
- **`delta_trend`** (enum): trend del delta (`"increasing"`, `"decreasing"`, `"stable"`)

#### `volume_profile` (object, required)

Breakdown del volume tra aggressivo/passivo e buy/sell.

- **`aggressive_buy_volume`** (float): volume totale di buy aggressivi (market orders che colpiscono ask)
- **`aggressive_sell_volume`** (float): volume totale di sell aggressivi (market orders che colpiscono bid)
- **`passive_buy_volume`** (float): volume totale di buy passivi (limit orders sul bid)
- **`passive_sell_volume`** (float): volume totale di sell passivi (limit orders sull'ask)
- **`total_volume`** (float): volume totale scambiato

#### `footprint_data` (array, required)

Dati del footprint chart: volume per livello di prezzo.

Ogni elemento dell'array rappresenta un livello di prezzo:
- **`price_level`** (float): livello di prezzo
- **`buy_volume`** (float): volume di buy a quel livello
- **`sell_volume`** (float): volume di sell a quel livello
- **`delta`** (float): delta a quel livello (buy_volume - sell_volume)

#### `tape_observations` (object, required)

Osservazioni dal tape reading (sequenza temporale di esecuzioni).

- **`aggressive_buy_sequences`** (int): numero di sequenze consecutive di buy aggressivi
- **`aggressive_sell_sequences`** (int): numero di sequenze consecutive di sell aggressivi
- **`largest_buy_size`** (float): size più grande di un singolo buy aggressivo osservato
- **`largest_sell_size`** (float): size più grande di un singolo sell aggressivo osservato
- **`tape_speed`** (enum): velocità del tape (`"fast"`, `"moderate"`, `"slow"`)

#### `dom_snapshot` (object, required)

Snapshot del Depth of Market (libro ordini).

- **`bid_size`** (float): size totale sul bid (somma di tutti i limit orders sul bid)
- **`ask_size`** (float): size totale sull'ask (somma di tutti i limit orders sull'ask)
- **`imbalance_ratio`** (float): rapporto tra bid_size e ask_size (bid_size / ask_size)
- **`liquidity_concentration`** (array): array di oggetti `{price, size}` che rappresenta la concentrazione di liquidità per livello di prezzo

#### `liquidity_imbalances` (array, required)

Sbilanciamenti di liquidità identificati.

Ogni elemento rappresenta uno sbilanciamento:
- **`price_level`** (float): livello di prezzo dove si verifica lo sbilanciamento
- **`imbalance_type`** (enum): tipo di sbilanciamento (`"bid_heavy"` o `"ask_heavy"`)
- **`magnitude`** (float): magnitudine dello sbilanciamento (normalizzata 0.0-1.0)

### `market_metadata` (object, required)

Metadati di mercato necessari per contestualizzare l'analisi.

- **`instrument`** (string): strumento scambiato (es. "ES", "NQ", "SPY", "AAPL")
- **`session`** (enum): sessione corrente (`"premarket"`, `"regular"`, `"after_hours"`)
- **`current_price`** (float): prezzo corrente
- **`session_high`** (float): massimo della sessione corrente
- **`session_low`** (float): minimo della sessione corrente
- **`weekly_high`** (float): massimo della settimana corrente
- **`weekly_low`** (float): minimo della settimana corrente
- **`analysis_timeframe`** (string): timeframe richiesto per l'analisi (es. "5min", "15min", "1h")

### `context_flags` (object, required)

Flag di contesto che influenzano l'interpretazione ma non sono input decisionale diretto.

- **`volatility_regime`** (enum): regime di volatilità corrente (`"low"`, `"normal"`, `"high"`, `"extreme"`)
- **`volume_regime`** (enum): regime di volume corrente (`"low"`, `"normal"`, `"high"`)
- **`news_imminent`** (boolean): flag se ci sono news imminenti che potrebbero distorcere orderflow
- **`macro_event_imminent`** (boolean): flag se ci sono eventi macro imminenti

### `knowledge_layer_references` (object, required)

Puntatori ai concetti/pattern/signali del knowledge layer che potrebbero essere applicabili al contesto corrente.

- **`applicable_concepts`** (array[string]): lista di nomi di file (senza .md) da `knowledge/orderflow/concepts/` che potrebbero essere rilevanti
- **`applicable_patterns`** (array[string]): lista di nomi di file (senza .md) da `knowledge/orderflow/patterns/` che potrebbero essere rilevanti
- **`applicable_signals`** (array[string]): lista di nomi di file (senza .md) da `knowledge/orderflow/signals/` che potrebbero essere rilevanti

**Nota**: Questo campo aiuta l'agent a caricare solo la conoscenza rilevante dal knowledge layer, migliorando efficienza e focus.

## Esempio completo

```json
{
  "orderflow_features": {
    "delta_profile": {
      "current_delta": 1250,
      "cumulative_delta": 15200,
      "delta_by_price_level": [
        { "price": 4500.0, "delta": 500 },
        { "price": 4501.0, "delta": 750 },
        { "price": 4502.0, "delta": 1000 }
      ],
      "delta_trend": "increasing"
    },
    "volume_profile": {
      "aggressive_buy_volume": 50000,
      "aggressive_sell_volume": 35000,
      "passive_buy_volume": 30000,
      "passive_sell_volume": 45000,
      "total_volume": 160000
    },
    "footprint_data": [
      {
        "price_level": 4500.0,
        "buy_volume": 10000,
        "sell_volume": 5000,
        "delta": 5000
      },
      {
        "price_level": 4501.0,
        "buy_volume": 15000,
        "sell_volume": 7500,
        "delta": 7500
      }
    ],
    "tape_observations": {
      "aggressive_buy_sequences": 8,
      "aggressive_sell_sequences": 3,
      "largest_buy_size": 500,
      "largest_sell_size": 300,
      "tape_speed": "fast"
    },
    "dom_snapshot": {
      "bid_size": 2000,
      "ask_size": 1500,
      "imbalance_ratio": 1.33,
      "liquidity_concentration": [
        { "price": 4500.0, "size": 800 },
        { "price": 4501.0, "size": 600 }
      ]
    },
    "liquidity_imbalances": [
      {
        "price_level": 4502.0,
        "imbalance_type": "ask_heavy",
        "magnitude": 0.75
      }
    ]
  },
  "market_metadata": {
    "instrument": "ES",
    "session": "regular",
    "current_price": 4501.5,
    "session_high": 4505.0,
    "session_low": 4495.0,
    "weekly_high": 4510.0,
    "weekly_low": 4480.0,
    "analysis_timeframe": "5min"
  },
  "context_flags": {
    "volatility_regime": "normal",
    "volume_regime": "high",
    "news_imminent": false,
    "macro_event_imminent": false
  },
  "knowledge_layer_references": {
    "applicable_concepts": ["delta", "absorption", "liquidity_imbalances"],
    "applicable_patterns": ["stop_run", "iceberg_order"],
    "applicable_signals": ["momentum_exhaustion"]
  }
}
```

## Note per l'implementazione

1. **Validazione**: L'input deve essere validato prima di essere passato all'agent
2. **Normalizzazione**: Alcuni valori possono essere normalizzati (es. `magnitude` in `liquidity_imbalances` è 0.0-1.0)
3. **Array vuoti**: Gli array possono essere vuoti se non ci sono dati disponibili
4. **Default values**: Se un campo opzionale non è disponibile, può essere omesso o impostato a un valore di default appropriato
5. **Timestamp**: Il timestamp dell'analisi non è nell'input ma viene aggiunto dall'agent nell'output

## Evoluzione futura

Questo schema può essere esteso con nuove feature di orderflow man mano che vengono identificate. Quando si aggiunge un nuovo campo:
1. Documentarlo qui
2. Aggiornare il prompt dell'agent per gestirlo
3. Aggiornare la validazione dell'input
