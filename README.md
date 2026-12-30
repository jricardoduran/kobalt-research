# Kobalt Research

## Faro transversal — nuestra voz y el camino recorrido

[Leer el faro de identidad y comunicación](FARO_IDENTIDAD_Y_COMUNICACION.md). Esta investigación expresa una perspectiva personal y un camino de preguntas, experiencias, cuidado y aprendizaje. Al comunicarla, cuidamos la coherencia del recorrido, a quien recibe y la distinción entre ideas, hipótesis y evidencia.


**An independent, interdisciplinary research programme on understanding, rationality, alignment, cooperation, and the architecture of distributed systems.**

*Understanding reality. Evaluating what matters. Expanding what is possible.*

Kobalt Research, led by José Ricardo Durán Barroso, is a long-horizon research programme connecting foundational questions about knowledge, decision-making and welfare with the mathematical and computational mechanisms through which autonomous entities can interact, coordinate and cooperate.

Our research spans semantic communication, systemic rationality, artificial intelligence alignment, operational ethics, distributed networks, local-first and offline-native computing, and the development of composable programming mechanisms. These are not merely separate subjects collected under one name. They are complementary perspectives on a common problem: **how entities with different knowledge, objectives, capabilities and contexts can understand their realities, expand their possibilities and participate in systems without unnecessarily surrendering their autonomy.**

The programme works across conceptual and mathematical research, experimental models, reference implementations, and applied prototypes. Its ambition is to discover principles that make both intelligent systems and computational infrastructures more understandable, verifiable, adaptable and conducive to cooperation.

[Research website and conceptual atlas](https://kobaltsoftware.co/index.html) · [Research papers](#research-papers) · [Research programme](#research-programme) · [Computational architecture](#computational-architecture) · [Methodology](#research-methodology)

## Research programme

### 1. Semantic communication and the construction of understanding

Communication is not exhausted by the transmission of symbols. A message becomes meaningful through the receiver's capacity to reconstruct, relate and interpret what it encounters within a conceptual framework.

We investigate how conceptual frameworks can be communicated, how relative clarity can be developed, and how guided exploration can help a receiver discover a structure rather than simply reproduce a description of it. The central question is what must be communicated when part of the intended meaning can be reconstructed from knowledge already available to the receiver.

This line connects human learning, human–AI interaction, machine-to-machine interpretation and the semantics of computational systems. We are interested in the distinction between transmitting a representation, reconstructing its meaning, and acquiring the ability to reason independently with the resulting knowledge.

### 2. AI alignment, systemic welfare and operational ethics

A system can perceive an entity accurately while assigning little or no importance to that entity's welfare. Better representation does not, by itself, guarantee better alignment.

We study the geometry of objectives: which entities and dimensions of welfare enter a system's evaluation, which are omitted or distorted, what the system actually optimizes, and which constraints govern its transformations. This makes it possible to distinguish declared intentions from operational objectives, and to formulate questions about cooperation, hierarchy, extraction and systemic exclusion.

A particularly important question is how to evaluate consequences for entities that do not participate directly in decision-making. Agency is not a prerequisite for being affected by the behaviour of a system. We also investigate observational limitations: two situations that differ substantially in welfare may appear identical to a system if the relevant distinctions are absent from its observations.

The objective is to develop precise conceptual frameworks and experimental environments in which such distinctions can be formalized, tested and challenged, including through the study of artificial agents.

### 3. Systemic rationality and the expansion of possibilities

Rationality is commonly studied as the selection of an alternative from a given feasible set. Our research also asks how that set comes into existence, how it changes with knowledge, and how it can be expanded.

We examine the relationships between what an entity knows, what it can do, how it evaluates outcomes and the temporal horizon within which it makes decisions. New knowledge, new plans and new relationships can change the structure of a decision problem rather than simply improve the selection of an existing alternative.

This perspective is especially relevant to cooperation. Entities may discover possibilities that are inaccessible to them individually but attainable through the composition of complementary capabilities. Expanding the scope of self-interested reasoning and ethically including the welfare of others remain distinct questions; neither should be assumed to imply the other.

### 4. Cooperation, autonomy and distributed organization

We investigate cooperation as a structural possibility that emerges from relationships among entities, not necessarily as the result of a single global objective or a centralized coordinating institution.

The research asks how independent entities can share knowledge, compose capabilities, establish agreements, delegate limited rights, and coordinate transformations of scarce resources while preserving their distinct identities, histories and jurisdictions.

An important distinction is between **combining knowledge and coordinating action**. Reading or composing information from several autonomous sources need not require global consensus. Transforming a shared scarce resource, however, may require authority, explicit allocation, or another coordination mechanism with carefully defined guarantees.

These questions connect systemic rationality and welfare with distributed systems, cooperative economic organization and the design of practical networks.

### 5. Distributed networks and computational autonomy

The network research explores architectures in which a participant can maintain a meaningful local reality, interact selectively with other participants, and recognize externally constituted information without replicating the entirety of the network.

We investigate independent authorities, contextual identities, referential discovery, verifiable materials, incremental exchange and the composition of information across autonomous domains. Rather than assuming that every participant must share one database, one global history or one physical infrastructure, we study which properties actually require shared coordination and which can be realized independently.

Kobalt Red is an applied direction within this research: a cooperative network in which autonomous localities can discover, combine and use relevant information and capabilities while respecting the authority of the entities that constitute them.

### 6. Local-first and offline-native architectures

We treat local execution and persistence as foundational architectural concerns, not merely as optimizations for a server-centric application.

An offline-native application should be designed around operations that can legitimately be performed using local knowledge and capabilities. Network availability should extend those possibilities, rather than being an unconditional prerequisite for every action. When an operation requires remote authority or fresh information, the application must distinguish a local intention from a confirmed external effect.

Our work explores durable local histories, incremental synchronization, selective acquisition, recoverable derived state, explicit authority boundaries and the composition of locally available materials. We investigate how applications can continue working under partial connectivity without falsely promising consistency, authorization or availability that the locality cannot establish.

Browser-native JavaScript and IndexedDB, lightweight PHP services and portable data representations are among the environments used in our experimental implementations. The aim is not to make the conceptual architecture dependent on a particular language, framework or storage engine.

### 7. Constitutive continuity and incremental acquisition

For an admitted append-only trajectory, each new record is itself a constitutive increment. An earlier recognized cut and its continuation constitute a later cut; the relationship need not be inferred from two optimized snapshots. When the topology of a collection is itself a trajectory, the same principle applies recursively to changes in relationships and resource cuts. Current views, indices, caches and exports are derived locally where sufficient information and compatible interpreters are available. This is a conceptual construction, not a universal claim of minimum delta size or verified performance for every transport and application.

[Conceptual note: constitutive continuity](https://github.com/jricardoduran/kipu-lab/blob/main/2026-12-12-continuidad-constitutiva.md) · [Capability trajectory and verification](https://github.com/jricardoduran/kipu-lab/tree/main/2026-12-11-cooperation-capabilities)

## From scientific questions to computational mechanisms

The relationship between the foundational and computational research is methodological as well as practical.

| Foundational question | Computational research direction |
| --- | --- |
| How is understanding reconstructed? | Contextual interpretation, semantic contracts and selective acquisition. |
| What information is sufficient for a purpose? | Projections, incremental materialization and question-specific representations. |
| How do possibilities expand? | Composable operations, discoverable capabilities and reusable mechanisms. |
| How can independent entities cooperate? | Distributed authority, interoperability and the composition of autonomous histories. |
| What can a system legitimately recognize or transform? | Explicit admission rules, provenance, authorization and verifiable state transitions. |
| What coordination is necessary? | Local-first execution, resource allocation and narrowly scoped consistency guarantees. |

These connections describe research directions, not a claim that a single computational architecture has solved the corresponding scientific problems.

## Research papers

The following reading order starts with the foundations of understanding, then moves to alignment and rationality, followed by complementary work on ethics and affected entities. The descriptions below are editorial summaries, not the original abstracts.

### 1. A Model of Semantic Communication
*Generative reconstruction, conceptual frameworks, and guided exploration*

How can a receiver reconstruct meaning rather than merely reproduce a message? This paper proposes a model of communication in which understanding depends on conceptual frameworks and the generative reconstruction of meaning. It explores the transfer of frameworks, relative clarity, and guided exploration of interpretations. It provides an epistemic foundation for investigating how agents discover possibilities and understand one another.

**Read the paper:** [Zenodo — DOI: 10.5281/zenodo.20062523](https://doi.org/10.5281/zenodo.20062523)

Original title: *Un modelo de comunicación semántica*.

### 2. Alignment Is Not Specified: It Emerges Geometrically from What the System Perceives and Optimizes

Can a system accurately represent an entity while failing to include its welfare in its objective? This paper distinguishes perception from optimization and explores a mathematical framework for dimensional welfare and objective geometries, including cooperation, hierarchy, and extraction. It investigates omission and distortion as distinct alignment problems.

**Read the paper:** [Zenodo — DOI: 10.5281/zenodo.19529678](https://doi.org/10.5281/zenodo.19529678)

### 3. The Scope of Rationality
*From self-interest to systemic possibilities — Version 3.0*

This manuscript investigates how rational inquiry can extend beyond a fixed set of alternatives. It distinguishes knowledge, feasible plans, evaluation, and temporal horizon, and explores how relationships and the composition of capabilities can expand what agents are able to achieve. It distinguishes the expansion of self-interested decision-making from the ethical inclusion of others, rather than treating the two as equivalent.

**Read V3.0:** [Zenodo — DOI: 10.5281/zenodo.24534596](https://doi.org/10.5281/zenodo.24534596)

Original title: *El alcance de la racionalidad*.

Historical version (April 2026): [Redefining Rationality — V1](https://doi.org/10.5281/zenodo.19806265).

### 4. An Ethical Model
*Components, geometry, and the chain of operational ethics*

This work studies the distinction between what a system perceives, whose welfare it includes, what it effectively pursues, and how constraints shape the transformations it can undertake. It develops a framework for examining the difference between declared ethics and operational behaviour.

**Read the paper:** [Zenodo — DOI: 10.5281/zenodo.20265580](https://doi.org/10.5281/zenodo.20265580)

Original title: *Un modelo ético*.

### 5. Agency Is Not Necessary
*Systemic optimization and observational closure*

An entity does not need to make decisions in order to be affected by them. This paper investigates systemic optimization beyond the set of acting agents and the limitations imposed by a system's available observations. It connects the scope of affected entities with the problem of evaluating alignment when relevant differences are not observable.

**Read the paper:** [Zenodo — DOI: 10.5281/zenodo.19723999](https://doi.org/10.5281/zenodo.19723999)

## Computational architecture

A major engineering question of Kobalt Research is how much application architecture can emerge from a small set of well-understood mechanisms, rather than being explicitly constructed as separate subsystems.

The programme investigates an inversion of conventional design: begin with the properties of constitutive and referential mechanisms, then study the structures that emerge from their composition. The goal is not minimal code at any cost, but a reduction in independently maintained responsibilities and unnecessary information, while preserving the guarantees relevant to each application.

### Continuity, trajectories and constitutive computation

We explore append-only trajectories as ordered histories of recognized events. Under an explicit interpretation contract, a trajectory can constitute identities, stable positions, parameters, relationships, state and subsequent transformations.

The distinction between constitutive information and derived information is essential. An event containing an irreducible decision or observation may need to be retained; an index, catalogue or current-state vector that is determined by the recognized history may instead be reconstructed or materialized for efficiency.

The Qipu/Kipu family of experiments studies these ideas through binary records, positional geometry, incremental interpretation, integrity commitments and the composition of independent trajectories. Important questions include the sufficiency of checkpoints, recovery after interrupted operations, recognition of replays, and equivalence between complete and incremental interpretations.

### Referential geometry and emergent topology

The Kobalt Kernel experiments investigate a small vocabulary of referential treatments, including EMIT, FOLLOW, EXPAND and TRAJECTORY, used to distinguish exact materials, longitudinal identities, ordered compositions and constitutive histories.

By composing references, applications can discover trees, graphs, catalogues, evolving resources and families of independently maintained materials without necessarily storing a separate global representation of their topology.

We study the difference between exact content identity and longitudinal identity, the relationship between contextual names and stable positions, and the extent to which discovery can remain independent of physical storage locations. Different experimental profiles explore different encodings and treatment semantics; they should not be assumed interchangeable without an explicit equivalence argument.

### Mechanisms for programming and software composition

We develop and evaluate small, composable mechanisms for persistence, naming, recognition, interpretation, traversal, publication and incremental transformation. A mechanism should have a clearly defined responsibility, inputs, outputs, invariants and failure conditions.

An important research question is whether new application capabilities can be expressed by composing existing mechanisms and introducing domain-specific contracts, rather than continually enlarging the computational kernel.

We also explore extensibility through independently versioned materials and ordered histories, allowing interpreters and applications to evolve without conflating every new domain rule with a change to their fundamental infrastructure. Reference implementations and reproducible examples are used to examine both the expressive power and the practical limits of these ideas.

### Context, information economy and sufficiency

A representation can be sufficient for answering a question without being sufficient for interpreting the next event. This distinction informs our study of snapshots, projections, partial replication and incremental computation.

We investigate contextual identities and positional references to avoid repeatedly transmitting information that is already determined by context. We also study when redundant materialization is useful for latency, resilience or privacy, and when it creates additional sources of inconsistency.

A guiding research principle is:

> Preserve what is irreducible. Derive what is determined. Materialize what is relevant. Coordinate only what is necessary.

This principle is an investigative criterion, not a universal guarantee of optimality. Its practical implications depend on workload, failure models, privacy requirements and the cost of acquisition, reconstruction and coordination.

### Authority, verification, privacy and coordination

Independent authorities can recognize different classes of events and govern different resources. We distinguish authentication from authorization, integrity from authenticity, and observation from the right to transform an external reality.

This research includes context-dependent access, differentiated publication, idempotent requests, concurrency control, atomic or recoverable persistence and conservative allocation of scarce resources. We study which invariants can be maintained locally, which require coordination, and which failure assumptions are necessary for those guarantees.

A public projection need not disclose the private history from which it is derived. Conversely, hiding information in a user interface does not provide privacy if the underlying material has already been disclosed. These distinctions guide the design of public, shared and private views.

## Applied research and experimental realizations

The programme uses practical systems as research instruments. These applications provide concrete questions through which foundational principles can be evaluated and refined.

| Direction | What it helps investigate |
| --- | --- |
| Cooperative commerce and inventories | Independent authorities, shared catalogues, stock conservation, requests and recognized sales. |
| Local-first applications | Durable local execution, synchronization, recoverable state and partial connectivity. |
| Distributed content and information networks | Referential discovery, exact materials, longitudinal publication and selective acquisition. |
| AI alignment and agent experiments | Objective geometry, systemic exclusions, observation and welfare-sensitive evaluation. |
| Learning and semantic exploration | Conceptual reconstruction, guided inquiry and the acquisition of understanding. |
| Programming and architecture laboratories | Compositional mechanisms, binary representations, trajectories and cross-platform invariants. |

These directions include conceptual proposals, experimental implementations and ongoing investigations. Inclusion here does not imply that every prototype has been publicly released, independently audited or validated in production.

## Research methodology

The programme prioritizes conceptual and mathematical clarity before implementation. We seek to identify the irreducible information and fundamental responsibilities of a problem, define its invariants and assumptions, explore alternative realizations, and compare their consequences.

Our methodology distinguishes four levels of evidence:

1. **Mathematical property:** a statement justified under explicit definitions and assumptions.
2. **Experimental realization:** an implementation or model that makes a property observable in a particular setting.
3. **Verified mechanism:** an implementation evaluated against specified tests, including relevant adverse cases and counterexamples.
4. **Operational capability:** a solution evaluated under real conditions, with known limitations, costs and recovery procedures.

These levels are not interchangeable. A successful demonstration is not a proof of general correctness; a mathematical argument does not guarantee that a particular implementation realizes it correctly. We aim to document both successful experiments and failures, and to distinguish conceptual novelty from established prior art.

The long-term research agenda includes the mathematics of traversal and composition, different notions of equivalence, informational sufficiency, distributed autonomy, semantic reconstruction, systemic welfare, and the empirical evaluation of architectures that reduce unnecessary coordination and constitutive complexity.

## Publication policy

This repository contains only material explicitly authorised for public release. It is a public research interface, not a complete archive of all internal work.

The linked manuscripts are research papers and preprints; a DOI does not imply peer review. English titles and descriptions are provided for navigation; some manuscripts retain their original language. DOI links in the catalogue are retained from the research website's publication catalogue.

## Principle

> Conceptual clarity before code.

The guiding ambition is to grow our understanding faster than the complexity of our systems: to discover what can be derived, what must be constituted, and what becomes possible through composition and cooperation.

## Sincronización por blob y continuidad local (29 nov 2026)

Consultar [Kipu Sync GitHub 1.0](mecanismos/kipu/2026-11-29_Kipu_Sincronizacion_GitHub_1.0.md) antes de diseñar sincronización o autoridad de escritura. Dos trayectorias lógicas, lectura IndexedDB primero, metadatos Git OID y size sin manifiesto propio, HTTP Range por OID, reconocimiento local y publicación canónica serializada. Transporte público y reconstrucción verificados; integración y escritura por rangos pendientes. Las sesiones GitHub directas de laboratorios anteriores se conservan como experimentos, no como arquitectura preferente de producción.
