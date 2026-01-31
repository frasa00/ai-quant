# Assorbimento

## Definizione operativa

Per noi l'assorbimento è la situazione in cui un lato del mercato, tipicamente la liquidità passiva, accetta e "mangia" in modo sistematico il flusso di ordini aggressivi opposti, impedendo al prezzo di proseguire nella direzione intuitiva degli aggressivi.

Non è semplicemente "tanto volume" su un livello, ma una combinazione di:

- ripetuta esecuzione di aggressivi sempre dallo stesso lato,
- controparte che continua a riempire senza lasciare passare il prezzo,
- incapacità del mercato di estendere il range nonostante la pressione.

L'assorbimento rappresenta un conflitto tra aggressivi visibili e intenzione nascosta della liquidità passiva.

## Contesto di mercato

L'assorbimento è più significativo quando:

- avviene su livelli di riferimento importanti (massimi/minimi di sessione, livelli weekly, HVN/LVN rilevanti);
- il movimento precedente è stato direzionale e pulito;
- c'è partecipazione sufficiente sul tape da rendere statisticamente rilevante il contrasto tra aggressivi e price action.

È meno affidabile quando:

- il mercato è molto rumoroso, con continui falsi break;
- c'è bassa liquidità strutturale (orari sottili, strumenti poco scambiati);
- il prezzo è nel mezzo di un range ampio senza chiari punti di decisione.

## Come si osserva nel flusso ordini

L'assorbimento è un comportamento, non un singolo indicatore.

**Segnali tipici:**

- **Footprint**: barre con delta fortemente positivo vicino a un massimo (o fortemente negativo vicino a un minimo) ma con poca estensione del range.
- **Cumulative delta**: continua a salire o scendere mentre il prezzo smette di confermare il movimento o inizia a divergere.
- **Tape**: flusso ripetuto di aggressivi sempre dallo stesso lato su uno o pochi livelli, senza che il prezzo "passi oltre".
- **DOM**: livelli che continuano a ricaricarsi o dove la size esposta diminuisce lentamente pur avendo riempito molto volume.

**Elemento chiave:** molti aggressivi, poca progressione del prezzo, persistenza del fenomeno.

## Interpretazione dell'assorbimento

### Assorbimento di buy vicino ai massimi

- molti buy aggressivi colpiscono l'ask,
- il prezzo non riesce a rompere o estendere il massimo,
- la liquidità passiva in vendita continua a riempire.

→ Probabile presenza di venditori forti che distribuiscono contro la massa aggressiva.

### Assorbimento di sell vicino ai minimi

- molti sell aggressivi colpiscono il bid,
- il prezzo non estende il minimo o rimbalza,
- la liquidità passiva in acquisto continua a riempire.

→ Probabile presenza di compratori forti che accumulano su debolezza visibile.

L'assorbimento non garantisce un reversal immediato, ma segnala che il lato aggressivo visibile potrebbe essere il lato sbagliato.

## Relazione con altri concetti di orderflow

| Combinazione | Implicazione |
|--------------|--------------|
| Delta fortemente positivo + prezzo bloccato ai massimi | Possibile assorbimento di buy |
| Delta fortemente negativo + prezzo bloccato ai minimi | Possibile assorbimento di sell |
| Assorbimento + livello chiave | Livello difeso da operatori forti |
| Assorbimento in zona di breakout | Possibile stop run / trap |

L'assorbimento è spesso la spiegazione della divergenza tra delta e struttura del prezzo.

## Implicazioni sul bias

L'assorbimento modula il bias, non lo genera in modo automatico.

**Assorbimento di buy in prossimità di resistenze chiave:**

- riduce la confidenza in un bias long di continuazione,
- aumenta la probabilità di esaurimento del movimento rialzista o rotazione.

**Assorbimento di sell in prossimità di supporti chiave:**

- riduce la confidenza in un bias short di continuazione,
- aumenta la probabilità di esaurimento del movimento ribassista o rimbalzo.

L'assorbimento indica che la direzione guidata dagli aggressivi è contrastata da mani forti nascoste.

## Limitazioni e failure modes

L'assorbimento può essere interpretato male quando:

- confondiamo normale rotazione di liquidità con vera intenzione di accumulo/distribuzione;
- lo osserviamo su volumi troppo bassi o in orari sottili;
- ignoriamo il contesto macro/volatilità e vediamo assorbimento dove c'è solo indecisione.

Inoltre:

- ciò che inizialmente appare come assorbimento può trasformarsi in continuazione se entrano nuovi flussi;
- l'assorbimento su timeframe molto piccoli può essere irrilevante rispetto al quadro più ampio.

## Esempi narrativi

### Caso 1 – Assorbimento di buy in breakout fallito

Dopo una salita prolungata, il prezzo testa un massimo di sessione.
Footprint con forte delta positivo, tape pieno di buy aggressivi.
Il massimo non viene esteso e il prezzo rientra nel range.
Interpretazione: venditori passivi hanno assorbito il flusso di buy, distribuendo su forza visibile.

### Caso 2 – Assorbimento di sell su minimo esteso

Dopo una discesa forte, il prezzo buca un minimo importante.
Footprint con forte delta negativo, molti sell aggressivi sul bid.
Il prezzo smette di scendere, cumulative delta continua negativo ma il prezzo stabilizza e rimbalza.
Interpretazione: compratori passivi hanno assorbito il panico di chi vende tardi.