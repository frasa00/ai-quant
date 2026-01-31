# Python/LangChain Architecture - Design Concettuale

## Panoramica

Questo documento propone una mappatura architetturale del sistema multi-agent in Python utilizzando LangChain (o framework simili). Il design è modulare, estendibile e rispetta i principi: prima conoscenza poi codice, modularità, output standardizzato, nessuna logica nascosta.

## Principi architetturali

1. **Modularità**: Ogni componente è isolato e riutilizzabile
2. **Estendibilità**: Facile aggiungere nuovi agent (Options, Macro) cambiando solo knowledge + configurazione
3. **Trasparenza**: Tutta la logica è esplicita, nessuna euristica nascosta
4. **Knowledge-first**: Il knowledge layer guida il comportamento degli agent, non il codice

## Struttura modulare proposta

```
src/
├── knowledge/
│   ├── loader.py              # Carica knowledge layer da file system
│   └── orderflow/
│       └── loader.py          # Loader specifico per ORDERFLOW
├── agents/
│   ├── base_agent.py          # Classe base astratta per tutti gli agent
│   ├── orderflow_agent.py     # Implementazione ORDERFLOW agent
│   ├── options_agent.py       # Implementazione Options agent (futuro)
│   └── macro_agent.py        # Implementazione Macro agent (futuro)
├── meta_agent/
│   └── meta_agent.py          # META-AGENT per valutare coerenza
├── schemas/
│   ├── agent_input.py         # Pydantic models per input agent
│   ├── agent_output.py        # Pydantic models per output agent
│   └── meta_output.py         # Pydantic models per output META-AGENT
├── prompts/
│   ├── base_prompt.py         # Template base riutilizzabile
│   └── orderflow_prompt.py    # Template specifico ORDERFLOW
└── utils/
    ├── validators.py          # Validatori per input/output
    └── formatters.py          # Formattatori per prompt/output
```

## Moduli principali

### 1. `knowledge/loader.py`

**Responsabilità**: Caricare file markdown dal knowledge layer e convertirli in formato utilizzabile dagli agent.

**Design concettuale**:
```python
class KnowledgeLoader:
    """Loader base per knowledge layer."""
    
    def load_concept(self, domain: str, concept_name: str) -> str:
        """Carica un file di concetto dal knowledge layer."""
        # Legge knowledge/{domain}/concepts/{concept_name}.md
        # Ritorna contenuto markdown
        
    def load_pattern(self, domain: str, pattern_name: str) -> str:
        """Carica un file di pattern dal knowledge layer."""
        # Legge knowledge/{domain}/patterns/{pattern_name}.md
        
    def load_signal(self, domain: str, signal_name: str) -> str:
        """Carica un file di segnale dal knowledge layer."""
        # Legge knowledge/{domain}/signals/{signal_name}.md
        
    def load_all_applicable(self, domain: str, references: List[str]) -> Dict[str, str]:
        """Carica tutti i file referenziati in knowledge_layer_references."""
        # Ritorna dict {concept_name: content, pattern_name: content, ...}
```

**Note**:
- Non fa parsing complesso, solo lettura file
- Ritorna contenuto markdown raw (il LLM lo interpreta)
- Riusabile per tutti i domini (ORDERFLOW, Options, Macro)

### 2. `agents/base_agent.py`

**Responsabilità**: Classe base astratta che definisce l'interfaccia comune per tutti gli agent.

**Design concettuale**:
```python
from abc import ABC, abstractmethod
from schemas.agent_input import AgentInput
from schemas.agent_output import AgentOutput

class BaseAgent(ABC):
    """Classe base per tutti gli agent di dominio."""
    
    def __init__(self, agent_id: str, knowledge_loader: KnowledgeLoader):
        self.agent_id = agent_id
        self.knowledge_loader = knowledge_loader
        self.llm = self._initialize_llm()  # LangChain LLM
        
    @abstractmethod
    def build_prompt(self, input_data: AgentInput) -> str:
        """Costruisce il prompt per l'agent."""
        # Template specifico per dominio
        
    @abstractmethod
    def parse_output(self, llm_response: str) -> AgentOutput:
        """Parsa la risposta del LLM in AgentOutput."""
        # Estrae JSON e valida contro schema
        
    def analyze(self, input_data: AgentInput) -> AgentOutput:
        """Metodo principale: analizza input e produce output."""
        # 1. Carica knowledge rilevante
        # 2. Costruisce prompt
        # 3. Chiama LLM
        # 4. Parsa e valida output
        # 5. Ritorna AgentOutput
```

**Note**:
- Tutti gli agent ereditano da questa classe
- Metodo `analyze()` è comune, solo `build_prompt()` e `parse_output()` sono specifici
- Facilita estensione a nuovi agent (Options, Macro)

### 3. `agents/orderflow_agent.py`

**Responsabilità**: Implementazione specifica dell'ORDERFLOW agent.

**Design concettuale**:
```python
from agents.base_agent import BaseAgent
from schemas.agent_input import OrderflowAgentInput
from schemas.agent_output import AgentOutput
from prompts.orderflow_prompt import OrderflowPromptBuilder

class OrderflowAgent(BaseAgent):
    """ORDERFLOW agent: sintetizza orderflow in bias direzionale."""
    
    def __init__(self):
        super().__init__(
            agent_id="orderflow",
            knowledge_loader=OrderflowKnowledgeLoader()
        )
        self.prompt_builder = OrderflowPromptBuilder()
        
    def build_prompt(self, input_data: OrderflowAgentInput) -> str:
        """Costruisce prompt ORDERFLOW seguendo struttura definita."""
        # 1. Carica knowledge rilevante da knowledge_layer_references
        knowledge = self.knowledge_loader.load_all_applicable(
            domain="orderflow",
            references=input_data.knowledge_layer_references
        )
        
        # 2. Formatta osservazioni di orderflow in linguaggio naturale
        observations = self._format_observations(input_data.orderflow_features)
        
        # 3. Costruisce prompt usando template
        prompt = self.prompt_builder.build(
            knowledge_context=knowledge,
            observations=observations,
            market_context=input_data.market_metadata,
            context_flags=input_data.context_flags
        )
        
        return prompt
        
    def parse_output(self, llm_response: str) -> AgentOutput:
        """Parsa risposta LLM e valida contro schema."""
        # 1. Estrae JSON dalla risposta
        # 2. Valida contro AgentOutput schema (Pydantic)
        # 3. Ritorna AgentOutput validato
        
    def _format_observations(self, features: OrderflowFeatures) -> str:
        """Converte features numeriche in descrizione naturale."""
        # Esempio: "Cumulative delta fortemente positivo (+15,000 contratti)..."
        # Nessuna logica nascosta: solo formattazione esplicita
```

**Note**:
- Usa `OrderflowKnowledgeLoader` specifico (eredita da `KnowledgeLoader`)
- Prompt builder separato per modularità
- Formattazione osservazioni è esplicita e tracciabile

### 4. `schemas/agent_input.py` e `schemas/agent_output.py`

**Responsabilità**: Definire modelli Pydantic per input/output, garantendo validazione e type safety.

**Design concettuale**:
```python
from pydantic import BaseModel, Field, validator
from typing import List, Literal, Optional

class OrderflowFeatures(BaseModel):
    """Features di orderflow."""
    delta_profile: DeltaProfile
    volume_profile: VolumeProfile
    footprint_data: List[FootprintBar]
    tape_observations: TapeObservations
    dom_snapshot: DOMSnapshot
    liquidity_imbalances: List[LiquidityImbalance]

class OrderflowAgentInput(BaseModel):
    """Input per ORDERFLOW agent."""
    orderflow_features: OrderflowFeatures
    market_metadata: MarketMetadata
    context_flags: ContextFlags
    knowledge_layer_references: KnowledgeLayerReferences
    
    @validator('orderflow_features')
    def validate_features(cls, v):
        # Validazione esplicita
        return v

class AgentOutput(BaseModel):
    """Output standardizzato per tutti gli agent."""
    agent_id: Literal["orderflow", "options", "macro"]
    timestamp: str  # ISO8601
    bias_direction: Literal["long", "short", "neutral", "no_call"]
    bias_strength: float = Field(ge=0.0, le=1.0)
    probability: float = Field(ge=0.0, le=1.0)
    time_horizon: Literal["intraday", "session", "multi_day", "weekly"]
    reasoning_summary: str
    key_concepts_used: List[str]
    confidence_factors: List[str]
    limitations: List[str]
    metadata: AgentMetadata
    
    @validator('reasoning_summary')
    def validate_reasoning(cls, v):
        # Deve citare esplicitamente concetti utilizzati
        return v
```

**Note**:
- Pydantic garantisce validazione automatica
- Type hints chiari per IDE support
- Validatori espliciti per business rules

### 5. `prompts/orderflow_prompt.py`

**Responsabilità**: Costruire prompt strutturati per ORDERFLOW agent seguendo la struttura definita in `specs/agents/orderflow_agent.md`.

**Design concettuale**:
```python
class OrderflowPromptBuilder:
    """Builder per prompt ORDERFLOW agent."""
    
    ROLE_DEFINITION = """
    Sei l'ORDERFLOW agent, un componente di un sistema multi-agent per trading quantitativo.
    [Definizione ruolo completa...]
    """
    
    REASONING_INSTRUCTIONS = """
    Segui questi step espliciti:
    STEP 1: Identifica pattern riconosciuti
    [Istruzioni complete...]
    """
    
    OUTPUT_FORMAT = """
    Devi restituire SOLO un JSON valido conforme allo schema...
    """
    
    def build(
        self,
        knowledge_context: Dict[str, str],
        observations: str,
        market_context: MarketMetadata,
        context_flags: ContextFlags
    ) -> str:
        """Costruisce prompt completo."""
        prompt = f"""
        {self.ROLE_DEFINITION}
        
        ## KNOWLEDGE LAYER - ORDERFLOW
        
        {self._format_knowledge(knowledge_context)}
        
        ## OSSERVAZIONI CORRENTI DI ORDERFLOW
        
        {observations}
        
        ## CONTESTO DI MERCATO
        
        {self._format_market_context(market_context)}
        
        ## FLAG DI CONTESTO
        
        {self._format_context_flags(context_flags)}
        
        ## ISTRUZIONI PER IL RAGIONAMENTO
        
        {self.REASONING_INSTRUCTIONS}
        
        ## FORMATO OUTPUT
        
        {self.OUTPUT_FORMAT}
        """
        return prompt
        
    def _format_knowledge(self, knowledge: Dict[str, str]) -> str:
        """Formatta knowledge context."""
        # Concatena contenuti dei file knowledge
        # Nessuna logica nascosta: solo formattazione
```

**Note**:
- Template espliciti e documentati
- Nessuna logica nascosta nel prompt building
- Facilmente estendibile per altri agent (cambia solo knowledge context)

### 6. `meta_agent/meta_agent.py`

**Responsabilità**: Valutare coerenza tra output degli agent e produrre consensus bias.

**Design concettuale**:
```python
from schemas.agent_output import AgentOutput
from schemas.meta_output import MetaAgentOutput

class MetaAgent:
    """META-AGENT: valuta coerenza tra agent e produce consensus."""
    
    def evaluate_coherence(self, agent_outputs: List[AgentOutput]) -> MetaAgentOutput:
        """Valuta coerenza e produce consensus."""
        # 1. Valida che tutti gli output siano conformi
        # 2. Calcola metriche di coerenza (allineamento, dispersione, confidenza)
        # 3. Determina system_status (operational/standby/shutdown)
        # 4. Calcola consensus_bias (media pesata)
        # 5. Ritorna MetaAgentOutput
        
    def _calculate_directional_alignment(self, outputs: List[AgentOutput]) -> str:
        """Calcola allineamento direzionale."""
        # Implementa logica da specs/meta_agent_interface.md
        # "high" | "moderate" | "low" | "insufficient_agents"
        
    def _calculate_probability_dispersion(self, outputs: List[AgentOutput]) -> str:
        """Calcola dispersione probabilità."""
        # Implementa logica da specs/meta_agent_interface.md
        
    def _calculate_aggregate_confidence(self, outputs: List[AgentOutput]) -> float:
        """Calcola confidenza aggregata."""
        # Media pesata delle probabilità
        
    def _should_shutdown(self, metrics: CoherenceMetrics) -> bool:
        """Determina se sistema deve spegnersi."""
        # Implementa regole da specs/meta_agent_interface.md
```

**Note**:
- Logica esplicita e tracciabile (da specs)
- Nessuna euristica nascosta
- Facilmente testabile con mock outputs

## Estendibilità per altri agent

Per aggiungere un nuovo agent (es. Options):

1. **Crea knowledge layer**: `knowledge/options/concepts/`, `patterns/`, `signals/`
2. **Crea loader**: `knowledge/options/loader.py` (eredita da `KnowledgeLoader`)
3. **Crea agent**: `agents/options_agent.py` (eredita da `BaseAgent`)
4. **Crea prompt builder**: `prompts/options_prompt.py` (usa stesso template base)
5. **Estendi schemas**: Aggiungi `OptionsAgentInput` in `schemas/agent_input.py`

**Nessun altro codice deve cambiare**: META-AGENT, validatori, formatters rimangono identici.

## Standard per evitare logica nascosta

### 1. Documentazione esplicita

Ogni funzione/modulo deve avere:
- Docstring che spiega cosa fa e perché
- Commenti per logica non ovvia
- Riferimenti a specs quando applicabile

### 2. Validazione esplicita

Tutti gli input/output devono essere validati:
- Pydantic models per type safety
- Validatori espliciti per business rules
- Error messages chiari

### 3. Logging tracciabile

Ogni passo critico deve essere loggato:
- Input ricevuti
- Knowledge caricato
- Prompt costruito (opzionale, può essere verbose)
- Output prodotto
- Metriche di coerenza calcolate

### 4. Testabilità

Ogni componente deve essere testabile in isolamento:
- Mock del knowledge loader
- Mock del LLM
- Mock degli agent outputs per META-AGENT
- Unit tests per ogni funzione

### 5. Evoluzione knowledge-first

Quando si identifica una nuova regola:
1. **Prima**: Aggiungi al knowledge layer (`knowledge/orderflow/concepts/nuovo_concepto.md`)
2. **Poi**: Aggiorna prompt builder per includerlo
3. **Mai**: Aggiungi logica direttamente nel codice senza documentarla nel knowledge layer

## Esempio di flusso end-to-end

```python
# 1. Inizializza agent
orderflow_agent = OrderflowAgent()

# 2. Prepara input
input_data = OrderflowAgentInput(
    orderflow_features=...,
    market_metadata=...,
    context_flags=...,
    knowledge_layer_references=...
)

# 3. Analizza
output = orderflow_agent.analyze(input_data)
# output è AgentOutput validato

# 4. META-AGENT valuta coerenza
meta_agent = MetaAgent()
consensus = meta_agent.evaluate_coherence([output_orderflow, output_options, output_macro])

# 5. STRATEGY LAYER usa consensus (se system_status == "operational")
if consensus.system_status == "operational":
    strategy.execute(consensus.consensus_bias)
```

## Dipendenze proposte

```txt
pydantic>=2.0          # Validazione e type safety
langchain>=0.1.0       # Framework LLM
openai>=1.0.0          # LLM provider (o altro)
python-dotenv>=1.0.0   # Gestione environment variables
```

## Note per l'implementazione

1. **Configurazione**: Usa file di configurazione (YAML/JSON) per parametri (soglie, LLM settings)
2. **Error handling**: Gestisci gracefully errori LLM, file mancanti, validazione fallita
3. **Caching**: Considera caching del knowledge layer (non cambia spesso)
4. **Async**: Considera async/await per chiamate LLM parallele (se multiple)
5. **Monitoring**: Aggiungi monitoring/metriche (latency, error rate, coherence trends)

## Evoluzione futura

Quando si passa all'implementazione:
1. Inizia con ORDERFLOW agent solo
2. Testa end-to-end con mock LLM
3. Aggiungi META-AGENT
4. Estendi a Options/Macro agent quando knowledge layer è pronto
5. Aggiungi STRATEGY LAYER solo dopo che META-AGENT è stabile
