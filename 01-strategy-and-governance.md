# 1. Strategy & Governance

## 1.1 Design-First Mandate
All API development within the Financial Team MUST follow a **contract-first** approach. This means the API interface (schema) is defined, reviewed, and approved *before* a single line of implementation code is written.

### Approved Contract Formats
- **REST:** OpenAPI 3.1+ (YAML preferred)
- **gRPC:** Protobuf v3 (`.proto` files)
- **data:** JSON Schema or Avro (for Event Payloads)

> [!IMPORTANT]
> Code-first generation of API specs is **strictly prohibited**. The contract is the source of truth, not the code.

---

## 1.2 Decision Matrix: REST vs. gRPC vs. GraphQL vs. Events
Use this matrix to determine the correct architectural style for your service integration. This is a robust framework to align technical implementation with business requirements.

### Quick Decision Flowchart

```mermaid
flowchart TD
    Start([Select Architecture Style]) --> Q1{Asynchronous<br/>notification?}

    Q1 -->|YES| Events[Events - Kafka<br/>Decoupled, eventual consistency]
    Q1 -->|NO| Q2{Low-latency<br/>server-to-server<br/>internal comms?}

    Q2 -->|YES| gRPC[gRPC<br/>High performance, streaming]
    Q2 -->|NO| Q3{Complex frontend UI<br/>requiring flexible<br/>data fetching?}

    Q3 -->|YES| GraphQL[GraphQL<br/>BFF pattern, aggregate views]
    Q3 -->|NO| REST[REST - BIAN<br/>General purpose, external APIs]

    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Events fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style gRPC fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style GraphQL fill:#f8bbd0,stroke:#c2185b,stroke-width:3px
    style REST fill:#c8e6c9,stroke:#1b5e20,stroke-width:3px
    style Q1 fill:#e1f5fe,stroke:#0277bd
    style Q2 fill:#e1f5fe,stroke:#0277bd
    style Q3 fill:#e1f5fe,stroke:#0277bd
```

### Detailed Decision Matrix

| Feature | **REST (BIAN)** | **gRPC** | **GraphQL** | **Events (Async)** |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Use Case** | **The Default.** General purpose, domain-driven APIs, external partners. | **Internal High Performance.** Microservice-to-microservice, strict latency requirements. | **Backend for Frontend (BFF).** Complex UIs, mobile apps, aggregate views. | **Decoupled Architecture.** Notifications, state changes, eventual consistency. |
| **Data Format** | JSON (Human readable) | Protobuf (Binary, efficient) | JSON (Flexible shape) | Avro/Protobuf (Schema registry) |
| **Protocol** | HTTP/1.1 or HTTP/2 | HTTP/2 (required) | HTTP/1.1 or HTTP/2 | TCP (Kafka/Queue) |
| **Contract** | OpenAPI 3.1 | Protobuf (`.proto`) | GraphQL Schema (`.graphql`) | AsyncAPI / Avro Schema |
| **Caching** | Excellent (Standard HTTP RFCs) | Poor (Requires custom logic) | Complex (Client-side, normalised cache) | N/A |
| **Discoverability** | High (HATEAOS, Resource-based) | Low (Needs IDL sharing) | High (Introspection) | Moderate (Catalogue required) |
| **Browser Support** | Native | Requires gRPC-Web Proxy | Excellent (via libraries like Apollo) | No (Requires WebSocket gateway) |
| **Coupling** | Loose (Uniform Interface) | Tight (Shared stubs) | Medium (Schema dependency) | Loose (Producer/Consumer unaware) |

### When to make an EXCEPTION
- **Streaming Data:** Use gRPC streams or WebSocket over REST polling.
- **Batch Processing:** Use Async Events or dedicated Bulk REST endpoints; do not loop over single REST calls.
- **Mobile Battery/Data:** GraphQL may be preferred if REST payload sizes are significantly impacting mobile performance.

---

## 1.3 Maturity Levels
Our API ecosystem aims for **Maturity Level 3** (Hypermedia) where practical, but mandate **Level 2** (Resources & Verbs) as the baseline.

| Level | Description | Status |
| :--- | :--- | :--- |
| **Level 0** | The Swamp of POX (Plain Old XML/JSON). Single endpoint, method tunneling. | **FORBIDDEN** |
| **Level 1** | Resources. Unique URIs for assets, but inconsistent verbs (POST everything). | **DEPRECATED** |
| **Level 2** | HTTP Verbs. Correct use of GET, POST, PUT, DELETE, PATCH. | **MANDATORY BASELINE** |
| **Level 3** | Hypermedia Controls (HATEOAS). Links to next actions (e.g., approve payment). | **TARGET STATE** |

---

## 1.4 BIAN Service Landscape Overview
We align our capabilities with the **Banking Industry Architecture Network (BIAN)**.

### Lookup Process

```mermaid
flowchart LR
    Step1[1. Identify<br/>Business Scenario<br/>e.g., Customer opens account]
    Step2[2. Locate<br/>Service Domain<br/>e.g., Customer Offer,<br/>Current Account]
    Step3[3. Identify<br/>Control Record<br/>The asset being managed]
    Step4[4. Select<br/>Service Operation<br/>The action performed]

    Step1 --> Step2 --> Step3 --> Step4

    style Step1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Step2 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Step3 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Step4 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

> [!TIP]
> Always check the [BIAN Service Landscape Browser](#) before naming your API resources.
