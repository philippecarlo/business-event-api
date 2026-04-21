# **Rationale**

The proposed event model introduces a **generic, event-driven representation of business processes**, centered around the lifecycle of a *service instance*. Instead of defining bespoke message structures per logistics flow, the model standardizes a minimal set of interaction patterns:

* **Pre-execution phase**

  * Quotation Request
  * Quotation

* **Execution initiation**

  * Service Request
  * Service Confirmation (creation of service instance)

* **Execution lifecycle**

  * Service Updates (state transitions)

* **Termination**

  * Service Cancellation

This approach enables modeling of a **complete business process lifecycle** using a small, reusable set of event types. Each event carries:

* a **semantic action** (`eventName`)
* a **resulting state** (`serviceInstanceState`)
* a **parameter set** (contextual business data)

The model is intentionally **domain-agnostic at its core**, while allowing domain-specific semantics to be layered on top.

---

## **Extensibility across logistics and beyond**

The same interaction pattern applies to a wide range of services:

* Container transport

  * Ocean export
  * Ocean import
  * Inland transport

* Regulatory and ancillary services

  * Customs declarations
  * Weighing (VGM)
  * Fumigation

* Arbitrary workflows

  * Multi-step collaborative processes
  * Platform-independent orchestration

Extensibility is achieved by:

* defining **service definitions** (e.g. `oceanExportContainerTransport`)
* specifying **parameters** per service
* constraining behavior via **policies and state transitions**

👉 The model separates:

* *process mechanics* (generic, reusable)
* *domain semantics* (extensible, pluggable)

---

## **Use of open standards**

The design explicitly aligns with open standards to avoid fragmentation and lock-in:

* **JSON / JSON-LD** → interoperable message format
* **RDF / ontologies** → semantic extensibility
* **DIDs (Decentralized Identifiers)** → actor identity
* **Verifiable Credentials (future)** → trust & attestations
* **ODRL (optional)** → policy and usage control

This ensures that:

* no central platform is required
* interoperability is structurally enabled
* adoption can be incremental

---

# **2. Business-level documentation**

## **2.1 Why a generic model**

Traditional integrations in logistics are:

* flow-specific (e.g. “container transport API”)
* tightly coupled
* costly to maintain and extend

This model introduces a **generic interaction contract**:

👉 Instead of integrating per use case, parties integrate **once** and reuse across processes.

### Business impact

* Reduced integration cost
* Faster onboarding of new partners
* Easier introduction of new services
* Improved interoperability across ecosystems

---

## **2.2 Flexibility through extensibility**

The model allows each actor to:

* define their own **service offerings**
* extend parameters as needed
* introduce new event types (within governance)

Without breaking interoperability.

This creates:

* **local autonomy** (each actor controls their data and processes)
* **global compatibility** (shared interaction pattern)

---

## **2.3 No platform, no lock-in**

The architecture is:

* **peer-to-peer**
* **standard-based**
* **federated**

There is:

* no central broker required
* no mandatory platform
* no proprietary API dependency

👉 This directly addresses a key industry barrier:
**reluctance to share data due to loss of control**

---

## **2.4 Simplicity and implementability**

Despite its flexibility, the model remains:

* structurally simple (event + items + parameters)
* easy to serialize (pure JSON)
* compatible with existing systems (TMS, WMS, ERP)

👉 A minimal implementation can:

* send/receive events
* store service instances
* apply state transitions

Advanced features (semantics, policies, credentials) are **optional extensions**, not prerequisites.

---

# **3. Technical documentation**

## **3.1 Extensibility via RDF and ontologies**

The `parameters` structure is intentionally flexible and can be:

* interpreted as plain JSON
* or enriched with **semantic meaning via RDF / JSON-LD**

Example evolution path:

* Today:

  ```json
  { "cargo": { "generalDescription": "FROZEN POTATO PRODUCTS" } }
  ```
* Tomorrow (JSON-LD):

  ```json
  {
    "@context": "...",
    "cargo": {
      "@type": "logistics:Cargo",
      "description": "FROZEN POTATO PRODUCTS"
    }
  }
  ```

This enables:

* semantic validation
* interoperability across vocabularies
* machine reasoning

---

## **3.2 Compatibility with JSON-LD**

The model is **JSON-native but JSON-LD-ready**:

* no structural changes required
* only context enrichment needed

👉 This allows gradual adoption:

* start simple
* evolve to semantic interoperability when needed

---

## **3.3 Decentralized identities (DIDs)**

Actors are identified using:

```text
did:web:...
```

This enables:

* globally unique identification
* no central registry dependency
* alignment with EU eIDAS2 and SSI frameworks

Future extensions:

* binding roles (shipper, carrier, etc.) to identities
* authentication and signing of events

---

## **3.4 Event-driven architecture**

Each event is:

* immutable
* timestamped
* linked to a service instance

This supports observability:

* event sourcing
* auditability
* replayability
* distributed state synchronization

---

## **3.5 State transitions and validation**

The lifecycle is controlled via:

* `eventName` → what happened
* `serviceInstanceState` → resulting state

Validation can be enforced via:

* service definitions
* policy frameworks (e.g. ODRL)

Example:

* `completeLoading`

  * allowed only from `REQUESTED`
  * results in `LOADED`

---

## **3.6 Payload vs parameters (future extension)**

The model supports separation between:

* **parameters** → structured, queryable data
* **payload** → raw documents (PDF, XML, etc.)

Example:

* VGM certificate
* eCMR
* customs declaration

This allows:

* traceability
* compliance
* document-driven workflows

---

