# Delta

## Definizione operativa

Per noi il delta è la differenza netta tra volume aggressivo a mercato in acquisto e in vendita su un certo intervallo di prezzo e tempo. Non interessa il valore assoluto preciso, ma:

- il segno (chi sta aggredendo),
- la persistenza (continuità o spike isolati),
- la posizione rispetto alla struttura del mercato.

Il delta misura la pressione aggressiva visibile.
Indica chi sta attaccando (buy o sell aggressivi), ma non garantisce che quel lato stia realmente controllando il prezzo.

## Contesto di mercato

Il delta è più informativo quando:

- Il mercato è in fase direzionale con liquidità relativamente "pulita".
- Siamo vicino a livelli chiave (high/low di sessione, livelli weekly, zone di volume importanti).
- C'è espansione di range e partecipazione diffusa.

È meno informativo quando:

- Il mercato è in range molto stretto con rotazioni veloci e churn.
- C'è news flow forte che distorce il comportamento degli aggressivi.
- La microstruttura è dominata da rumore e rotazioni continue senza direzionalità.

## Come si osserva nel flusso ordini

Il delta viene osservato tramite:

- **Footprint chart**: distribuzione del delta per price level e per barra.
- **Cumulative delta**: andamento del delta nel tempo rispetto al prezzo.
- **Tape**: sequenza di aggressivi ripetuti sempre dalla stessa parte in zone precise.

Il delta non va letto come numero isolato di barra, ma come sequenza nel tempo: ciò che conta è la continuità dell'aggressione o la sua improvvisa interruzione.

## Interpretazione del delta

### Segnali coerenti con pressione reale

- Delta positivo persistente con espansione di range e poca reazione contraria → reale pressione buy.
- Delta fortemente negativo su rottura di un range con follow-through nel prezzo → vendita aggressiva che controlla la direzione.
- Delta sostenuto su più swing consecutivi nella stessa direzione.

### Segnali potenzialmente fuorvianti

- Delta positivo e persistente vicino a massimi che non rompono → possibile assorbimento di buy aggressivi.
- Delta forte ma prezzo non avanza → aggressivi in trappola contro liquidità passiva.
- Spike isolati di delta senza continuazione nel prezzo.

Il delta, da solo, non definisce punti di ingresso, ma indica chi sta dominando lo scambio in quel momento e se tale dominio è coerente con il movimento del prezzo.

## Relazione con altri concetti di orderflow

| Combinazione | Implicazione |
|--------------|--------------|
| Delta positivo + prezzo bloccato ai massimi | Probabile assorbimento |
| Delta forte + breakout + volume | Continuazione probabile |
| Delta cambia segno in zone di liquidità evidente | Possibile turning point locale |
| Delta divergente dalla struttura | Debolezza del lato aggressivo |

## Implicazioni sul bias

Il delta contribuisce al bias in modo probabilistico:

- Delta coerente con direzione del prezzo e struttura → aumenta la confidenza in un bias nella stessa direzione.
- Delta molto contrastante con il movimento del prezzo → possibile reversal o prudenza sul continuation.
- Delta debole o misto → nessun bias affidabile.

Il delta contribuisce al bias direzionale ma non definisce entry, stop o target, che restano responsabilità delle strategie tecniche nel layer successivo.

## Limitazioni e failure modes

Il delta può risultare ingannevole quando:

- Grandi operatori assorbono tramite liquidità passiva.
- HFT generano rumore senza reale intent direzionale.
- Il delta aggregato nasconde scambi chiave su pochi livelli.
- Durante news il delta può esplodere in entrambe le direzioni senza segnale utilizzabile.

Il delta misura aggressività visibile, non intenzione nascosta.

## Esempi narrativi

### Caso 1 – Delta ingannevole

Sessione USA: rottura del massimo premarket con cumulative delta fortemente positivo, footprint mostra buy aggressivi ma il range non si estende e il prezzo rientra nel range → assorbimento di aggressivi.

### Caso 2 – Delta coerente

Giorno di trend pulito: cumulative delta sale costantemente, i pullback mostrano delta meno negativo rispetto al leg precedente, i minimi sono difesi con aggressivi buy → delta conferma un bias long strutturale per la sessione.