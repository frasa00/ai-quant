# ORDERFLOW Agent – Logica Operativa

## Panoramica

Questo documento descrive la logica operativa concettuale dell'ORDERFLOW agent: come interpreta le osservazioni di mercato alla luce del knowledge layer, come sintetizza i pattern rilevanti e come produce un bias direzionale con probabilità associata.

L'agent non è un sistema di regole rigide, ma un sintetizzatore cognitivo che:

- interpreta pressione aggressiva (delta),
- rileva intenzione nascosta (absorption),
- valuta risposta della struttura del prezzo,
- integra il tutto in una stima probabilistica.

## Flusso di elaborazione principale


## 1. Validazione contesto e qualità dati

L'agent verifica che:

- Esista almeno una misura significativa di pressione aggressiva (delta o cumulative delta).
- Esistano osservazioni qualitative (footprint, tape o DOM).
- Il contesto non sia palesemente non analizzabile (volume estremamente basso, news imminente ad altissimo impatto).

Se i dati sono insufficienti o il contesto è troppo distorto:

→ `bias_direction = "no_call"`.

## 2. Caricamento knowledge rilevante

L'agent utilizza il knowledge layer come riferimento cognitivo.

**Sempre caricati:**

- `delta.md`
- `absorption.md`

**Condizionalmente caricati:**

- pattern (es. exhaustion, stop_run) in base al contesto
- segnali qualitativi se già identificati da moduli superiori

Il knowledge non è usato come "if/else", ma come base interpretativa.

## 3. Traduzione osservazioni → linguaggio naturale

Le feature numeriche vengono trasformate in descrizioni qualitative, ad esempio:

- "Cumulative delta fortemente positivo con trend crescente"
- "Prezzo vicino al massimo di sessione senza estensione del range"
- "Tape dominato da buy aggressivi su pochi livelli"

Questa rappresentazione è ciò che viene confrontato con i concetti nel knowledge layer.

## 4. Identificazione configurazioni plausibili

L'agent cerca configurazioni coerenti con il knowledge.

| Configurazione osservata | Pattern plausibile |
|--------------------------|-------------------|
| Delta forte + prezzo non estende | Absorption |
| Delta coerente + espansione range | Iniziativa reale |
| Breakout + ritorno veloce nel range | Stop run |

Questa fase produce ipotesi, non verità certe.

## 5. Applicazione conoscenza di dominio

Per ogni pattern plausibile, l'agent:

- legge le implicazioni dal knowledge layer,
- valuta il contesto (livelli chiave, liquidità, sessione),
- assegna un contributo al bias (long / short / neutral).

Pattern su livelli chiave e con forte coerenza strutturale hanno peso maggiore.

## 6. Valutazione coerenza e conflitti

L'agent verifica:

- Delta e prezzo sono coerenti?
- Tape e footprint raccontano la stessa storia?
- Ci sono segnali di absorption che smentiscono la pressione?

Se emergono conflitti forti non risolvibili:

→ bias ridotto o `no_call`.

## 7. Sintesi bias direzionale

L'agent combina:

- pattern identificati,
- forza del delta,
- presenza/assenza di absorption,
- risposta della struttura.

Il bias non è deterministico ma ponderato.

## 8. Stima bias_strength

Bias_strength riflette quanto il quadro è chiaro:

- Pattern forti + coerenza alta → strength alta
- Pattern deboli o confliggenti → strength bassa

**Range qualitativo:**

| Valore | Significato |
|--------|-------------|
| 0–0.3 | Segnale debole |
| 0.3–0.6 | Segnale moderato |
| 0.6–0.8 | Segnale forte |
| 0.8–1.0 | Segnale estremamente chiaro |

## 9. Stima probability

La probability rappresenta quanto è probabile che il bias sia corretto nel contesto attuale.

**Aumenta con:**

- coerenza tra delta e struttura,
- pattern su livelli chiave,
- contesto liquido e ordinato.

**Diminuisce con:**

- news imminenti,
- volume basso,
- conflitti tra pattern.

## 10. Determinazione time_horizon

Dipende dalla scala del pattern:

| Pattern | Horizon |
|---------|---------|
| Assorbimento su livello di sessione | session |
| Pattern generici di flusso | intraday |
| Pattern su livelli settimanali | multi_day |

## 11. Costruzione reasoning_summary

Il reasoning_summary:

- descrive osservazioni principali,
- cita i concetti/pattern utilizzati,
- spiega il bias risultante,
- menziona limitazioni.

È la traccia completa del ragionamento.

## Edge cases

| Situazione | Azione |
|------------|--------|
| Dati insufficienti | no_call |
| Pattern contrastanti | bias ridotto o neutral |
| Contesto rumoroso (news, volatilità estrema) | probability ridotta |
| Nessun pattern riconoscibile | valutare solo delta, altrimenti neutral |

## Filosofia chiave

L'Orderflow Agent:

- non è un indicatore,
- non esegue trade,
- non usa regole hard-coded come decisione finale,
- ma applica concetti di microstruttura per produrre una stima probabilistica del bias.00000