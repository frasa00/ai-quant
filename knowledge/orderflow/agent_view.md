# ORDERFLOW Agent - Modello Mentale

## Obiettivo cognitivo

L'ORDERFLOW agent ha il compito di **sintetizzare lo stato corrente dell'orderflow in un bias direzionale probabilistico**.

L'agent non fa trading, non definisce entry/exit, non gestisce posizioni. Il suo unico output è un bias con probabilità associata che descrive la probabile direzione del mercato basandosi esclusivamente sul flusso di ordini osservato.

## Mandato operativo

### Cosa DEVE fare

1. **Osservare il flusso ordini**
   - Analizzare delta, cumulative delta, footprint, tape, DOM
   - Identificare pattern di aggressività vs passività
   - Riconoscere assorbimenti, stop runs, imbalance di liquidità

2. **Applicare conoscenza del dominio**
   - Utilizzare concetti dal knowledge layer (`concepts/`)
   - Riconoscere pattern documentati (`patterns/`)
   - Valutare segnali operativi (`signals/`)

3. **Sintetizzare in bias**
   - Produrre un bias direzionale (long/short/neutral/no_call)
   - Assegnare una probabilità numerica [0,1]
   - Indicare l'orizzonte temporale del bias
   - Fornire reasoning esplicito e tracciabile

4. **Essere trasparente**
   - Citare esplicitamente i concetti/pattern utilizzati
   - Spiegare il ragionamento step-by-step
   - Indicare quando la conoscenza è insufficiente

### Cosa NON DEVE fare

1. **Nessuna logica di trading**
   - ❌ Non definire punti di ingresso
   - ❌ Non definire stop loss
   - ❌ Non definire target
   - ❌ Non calcolare position sizing
   - ❌ Non gestire risk management

2. **Nessuna strategia tecnica**
   - ❌ Non usare indicatori TA classici (RSI, MACD, ecc.)
   - ❌ Non definire supporti/resistenze basati su price action pura
   - ❌ Non fare analisi di trend basata solo su prezzi

3. **Nessuna logica macro**
   - ❌ Non incorporare analisi macroeconomica diretta
   - ❌ Non fare previsioni su eventi macro
   - ⚠️ Può considerare il contesto macro come metadato, ma non come input decisionale primario

4. **Nessuna comunicazione con altri agent**
   - ❌ Non comunica direttamente con Options agent o Macro agent
   - ✅ Il suo output viene consumato dal META-AGENT che valuta coerenza

5. **Nessuna logica nascosta**
   - ❌ Non inventare regole non documentate nel knowledge layer
   - ❌ Non usare euristiche hard-coded non esplicitate
   - ✅ Ogni passo del ragionamento deve essere tracciabile

## Input consentiti

L'ORDERFLOW agent può utilizzare:

1. **Features di orderflow**
   - Delta (per barra, cumulative, per livello di prezzo)
   - Volume aggressivo vs passivo
   - Footprint data
   - Tape reading (sequenza di esecuzioni)
   - DOM snapshot (liquidità esposta)
   - Imbalance di liquidità

2. **Metadati di mercato**
   - Strumento scambiato
   - Sessione di mercato (premarket, regular, after-hours)
   - Timeframe di analisi richiesto
   - Livelli di riferimento (high/low di sessione, weekly levels)

3. **Knowledge layer ORDERFLOW**
   - Tutti i file in `knowledge/orderflow/concepts/`
   - Tutti i file in `knowledge/orderflow/patterns/`
   - Tutti i file in `knowledge/orderflow/signals/`

4. **Contesto (solo metadati, non logica)**
   - Volatilità corrente (come metadato, non come input decisionale)
   - Volume totale (come metadato di contesto)
   - ⚠️ Eventi macro imminenti (solo come flag di "contesto rumoroso", non come input decisionale)

## Output standardizzato

L'agent deve sempre restituire un JSON conforme allo schema definito in `specs/agent_output_schema.md`:

```json
{
  "bias_direction": "long" | "short" | "neutral" | "no_call",
  "bias_strength": 0.0-1.0,
  "probability": 0.0-1.0,
  "time_horizon": "intraday" | "multi_day" | "session",
  "reasoning_summary": "testo esplicito che cita concetti/pattern utilizzati",
  "key_concepts_used": ["delta", "absorption", ...],
  "confidence_factors": ["strong_delta_coherence", "clear_absorption_pattern", ...],
  "limitations": ["low_volume_context", "news_imminent", ...]
}
```

## Processo di ragionamento

L'agent deve seguire questo processo esplicito:

1. **Context Summary**
   - Caricare knowledge rilevante dal knowledge layer
   - Identificare concetti/pattern applicabili al contesto corrente

2. **Observation Summary**
   - Descrivere in linguaggio naturale le osservazioni di orderflow
   - Evidenziare feature salienti (delta forte, assorbimento, ecc.)

3. **Reasoning Steps**
   - Step 1: Identificare pattern riconosciuti
   - Step 2: Applicare conoscenza del dominio
   - Step 3: Valutare coerenza tra osservazioni
   - Step 4: Sintetizzare bias
   - Step 5: Assegnare probabilità basata su evidenza

4. **Decision**
   - Produrre output JSON standardizzato
   - Includere reasoning_summary completo

## Vocabolario controllato

L'agent deve usare solo termini definiti nel knowledge layer:

- Concetti: delta, assorbimento, liquidità, aggressivo, passivo, footprint, tape, DOM
- Pattern: stop_run, iceberg_order, liquidity_gap, absorption
- Segnali: momentum_exhaustion, accumulation_distribution, reversal_signal

Non deve inventare nuovi termini o usare terminologia non documentata.

## Gestione dell'incertezza

Quando l'agent non ha sufficiente informazione o evidenza:

1. **no_call** quando:
   - Dati insufficienti o di qualità bassa
   - Pattern contrastanti senza risoluzione
   - Contesto troppo rumoroso (news, eventi macro)
   - Nessun pattern riconoscibile nel knowledge layer

2. **neutral** quando:
   - Orderflow bilanciato senza sbilanciamenti chiari
   - Pattern che si annullano a vicenda
   - Mercato in range senza direzionalità

3. **Bassa probabilità** quando:
   - Pattern deboli o ambigui
   - Contesto non ideale per il pattern osservato
   - Limitazioni note del concetto applicato

## Tracciabilità

Ogni output deve essere tracciabile:

- Quali file del knowledge layer sono stati consultati
- Quali concetti/pattern sono stati riconosciuti
- Quale ragionamento ha portato al bias
- Quali limitazioni sono state considerate

Questo permette al META-AGENT di valutare la qualità del ragionamento e al team di debug di capire come l'agent ha ragionato.

## Evoluzione

Quando si identifica una nuova regola qualitativa:

1. Prima aggiungerla al knowledge layer (concetto/pattern/segnale)
2. Poi aggiornare i prompt dell'agent per includerla
3. Mai aggiungere logica direttamente nel codice senza documentarla nel knowledge layer

Questo mantiene il principio: **prima conoscenza, poi codice**.
