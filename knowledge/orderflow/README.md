# Knowledge Layer - ORDERFLOW

## Panoramica del dominio

Il dominio ORDERFLOW rappresenta la conoscenza operativa su come interpretare il flusso di ordini nel mercato per derivare bias direzionali. Questo knowledge layer contiene il modello mentale che l'ORDERFLOW agent utilizza per sintetizzare osservazioni di orderflow in segnali di bias.

## Principi fondamentali

1. **Prima conoscenza, poi codice**: Tutta la logica qualitativa deve essere documentata qui prima di essere implementata negli agent.
2. **Nessuna logica nascosta**: Ogni concetto, pattern o segnale deve essere esplicitato in linguaggio naturale.
3. **Separazione di responsabilità**: Il knowledge layer descrive *cosa* osservare e *come* interpretarlo per il bias, non *quando* entrare/uscite (responsabilità del Strategy Layer).

## Struttura delle cartelle

### `concepts/`
Concetti atomici e fondamentali dell'orderflow. Ogni file descrive un singolo concetto operativo.

**Esempi**: `delta.md`, `liquidity_pools.md`, `market_microstructure.md`, `auction_process.md`

### `patterns/`
Pattern osservabili nel flusso ordini che combinano più concetti. Pattern sono sequenze o configurazioni riconoscibili che hanno implicazioni direzionali.

**Esempi**: `stop_runs.md`, `iceberg_orders.md`, `absorption.md`, `liquidity_gaps.md`

### `signals/`
Segnali operativi derivabili dall'orderflow. I segnali sono combinazioni di pattern e concetti che producono un bias utilizzabile.

**Esempi**: `momentum_exhaustion.md`, `accumulation_distribution.md`, `reversal_signals.md`

## Convenzioni di scrittura

### Schema standard per file `concepts/`

Ogni file di concetto deve seguire questa struttura:

1. **Definizione operativa**
   - Definizione chiara e operativa del concetto
   - Cosa misura/rappresenta
   - Cosa NON è (per evitare confusione)

2. **Contesto di mercato**
   - Quando il concetto è più informativo
   - Quando è meno affidabile o fuorviante
   - Condizioni di mercato che influenzano la validità

3. **Come si osserva nel flusso ordini**
   - Strumenti di osservazione (footprint, tape, DOM, cumulative delta, ecc.)
   - Come riconoscerlo praticamente
   - Metriche o indicatori visivi associati

4. **Interpretazione**
   - Come interpretare diverse configurazioni del concetto
   - Segnali coerenti vs potenzialmente fuorvianti
   - Relazione con il movimento del prezzo

5. **Relazione con altri concetti di orderflow**
   - Come si combina con altri concetti
   - Pattern che emergono dalla combinazione
   - Sinergie o conflitti con altri indicatori

6. **Implicazioni sul bias**
   - Come il concetto contribuisce al bias direzionale
   - Quando aumenta/diminuisce la confidenza
   - Limitazioni: cosa NON dice (es. non dice entry/exit)

7. **Limitazioni e failure modes**
   - Quando il concetto può essere ingannevole
   - Situazioni in cui fallisce
   - Avvertimenti operativi

8. **Esempi narrativi**
   - 1-2 esempi concreti di sessioni di mercato
   - Descrizione step-by-step di come si manifesta
   - Interpretazione corretta vs errata

### Schema standard per file `patterns/`

I pattern seguono lo stesso schema dei concetti, con aggiunte:

- **Condizioni necessarie**: prerequisiti perché il pattern sia valido
- **Condizioni di conferma**: elementi che rafforzano il pattern
- **Varianti**: diverse manifestazioni dello stesso pattern

### Schema standard per file `signals/`

I segnali seguono lo schema dei pattern, con focus su:

- **Composizione**: quali concetti/pattern compongono il segnale
- **Bias output**: quale bias produce (long/short/neutral)
- **Confidenza**: quando il segnale è più/meno affidabile
- **Time horizon**: su quale orizzonte temporale è valido

## Vocabolario controllato

Termini chiave usati nel knowledge layer:

- **Aggressivo**: ordine che prende liquidità (market order, limit che colpisce ask/bid)
- **Passivo**: ordine che fornisce liquidità (limit order sul book)
- **Delta**: differenza netta tra volume aggressivo buy e sell
- **Cumulative delta**: somma cumulata del delta nel tempo
- **Footprint**: rappresentazione del volume per livello di prezzo
- **Tape**: sequenza temporale delle esecuzioni
- **DOM**: Depth of Market, libro degli ordini
- **HVN/LVN**: High Volume Node / Low Volume Node
- **Bias**: inclinazione direzionale probabile (non entry/exit)
- **Assorbimento**: situazione in cui aggressivi vengono "mangiati" da passivi senza movimento del prezzo
- **Stop run**: movimento che caccia stop orders prima di invertire

## Relazione con altri domini

Il knowledge layer ORDERFLOW può fare riferimento a:
- **Options**: per contesto su flow di opzioni che influenza orderflow
- **Macro**: per contesto su eventi macro che distorcono orderflow

Tuttavia, NON contiene logica di trading tecnico puro (supporti/resistenze, indicatori TA) né logica macroeconomica diretta.

## Come aggiungere nuova conoscenza

1. Identifica se è un **concetto**, **pattern** o **segnale**
2. Crea il file nella cartella appropriata
3. Segui lo schema standard
4. Aggiungi riferimenti incrociati con altri file esistenti
5. Includi esempi narrativi concreti
6. Documenta limitazioni e failure modes

## Note per l'ORDERFLOW agent

L'ORDERFLOW agent deve:
- Leggere questo knowledge layer per costruire il proprio ragionamento
- Citare esplicitamente concetti/pattern utilizzati nel reasoning
- Non inventare logica non presente nel knowledge layer
- Restituire solo bias + probabilità, non entry/exit rules
