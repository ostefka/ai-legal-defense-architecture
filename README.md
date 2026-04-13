# AI Legal Defense Assistant — Architecture

> AI-powered legal defense document generation for banking institutions.  
> Automated analysis of plaintiff claims against a knowledge base of historical court decisions and extracted clause precedents.

---

## Architecture Overview

The system uses Azure Container Apps with a React frontend, FastAPI backend, PostgreSQL with pgvector for semantic search, and Azure OpenAI for the AI pipeline.

```mermaid
graph TB
    subgraph "Client"
        U["👩‍⚖️ Lawyer<br/><i>Browser</i>"]
    end

    subgraph "Azure"
        subgraph "Container Apps Environment"
            FE["🖥️ Frontend<br/><i>React SPA</i>"]
            BE["⚙️ Backend API<br/><i>FastAPI · Python</i><br/>WebSocket + REST"]
        end

        subgraph "Data Layer"
            PG["🐘 PostgreSQL<br/>Flexible Server<br/><i>pgvector · 3072-dim</i>"]
        end

        subgraph "AI Services"
            OAI["🧠 Azure OpenAI<br/><i>GPT-4 class · Embeddings</i>"]
            DI["📄 Document Intelligence<br/><i>OCR · Layout Analysis</i>"]
        end

        ACR["📦 Container Registry"]
    end

    U -->|"HTTPS"| FE
    FE -->|"REST + WebSocket"| BE
    BE -->|"asyncpg + SSL"| PG
    BE -->|"Managed Identity"| OAI
    BE -->|"Managed Identity"| DI
    ACR -.->|"Image Pull"| FE
    ACR -.->|"Image Pull"| BE

    style FE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style BE fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style PG fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OAI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style DI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style U fill:#FFEBEE,stroke:#C62828,stroke-width:2px
```

### 5-Step AI Pipeline

```mermaid
graph LR
    subgraph "Pipeline"
        S1["1️⃣ Classification<br/><i>Domain routing</i>"]
        S2["2️⃣ Historical Matching<br/><i>Vector similarity</i>"]
        S3["3️⃣ Risk Assessment<br/><i>Win probability</i>"]
        S4["4️⃣ Argument Synthesis<br/><i>Legal reasoning</i>"]
        S5["5️⃣ Defense Drafting<br/><i>DOCX generation</i>"]
    end

    PDF["📄 Plaintiff Claim<br/><i>PDF / DOCX</i>"] --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> DOC["📋 Defense Document<br/><i>Downloadable DOCX</i>"]

    style S1 fill:#E3F2FD,stroke:#1565C0
    style S2 fill:#E8F5E9,stroke:#2E7D32
    style S3 fill:#FFF3E0,stroke:#E65100
    style S4 fill:#F3E5F5,stroke:#7B1FA2
    style S5 fill:#FFEBEE,stroke:#C62828
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React · TypeScript · Vite | SPA with real-time WebSocket updates |
| Backend | FastAPI · Python · uvicorn | REST API + WebSocket pipeline orchestration |
| Database | PostgreSQL · pgvector | Document storage + 3072-dim vector similarity search |
| AI – Chat | Azure OpenAI (GPT-4 class) | Classification, analysis, synthesis, drafting |
| AI – Embeddings | text-embedding-3-large | Clause matching (cosine similarity) |
| AI – OCR | Azure Document Intelligence | PDF/DOCX text extraction with layout analysis |
| Auth | Entra ID (mandatory) — OAuth2/OIDC + MFA | User authentication & audit trail |
| Containers | Azure Container Apps | Serverless container hosting with auto-scale |
| CI/CD | Azure Container Registry | Image build and storage |

---

## Production Deployment Options

> **Entra ID authentication is mandatory in all options.** Every request is authenticated against the customer's Entra ID tenant. The system tracks which lawyer generated each defense document, when, and for which case — providing a full audit trail.

### Option 1 — Fully Private Network (VPN / ExpressRoute)

> **Best for:** Maximum security. All traffic stays on private networks. Zero public endpoints.  
> **Required:** Customer VPN gateway or ExpressRoute circuit to Azure.

```mermaid
graph TB
    subgraph "Customer · On-Premises"
        U["👩‍⚖️ Lawyer<br/><i>Corporate Network</i>"]
        AD["🔐 Active Directory<br/><i>On-prem / Hybrid</i>"]
    end

    subgraph "Connectivity"
        VPN["🔒 ExpressRoute<br/>or Site-to-Site VPN"]
    end

    subgraph "Azure · Private Network"
        EID["🔐 Entra ID<br/><i>SSO · MFA · Conditional Access</i><br/>User Identity & Audit Trail"]

        subgraph "Virtual Network"
            subgraph "App Subnet (VNet Integrated)"
                FE["🖥️ Frontend<br/><i>Container App</i><br/>Internal Ingress Only"]
                BE["⚙️ Backend API<br/><i>Container App</i><br/>JWT Validation · RBAC"]
            end
            subgraph "Data Subnet (Private Endpoints)"
                PG["🐘 PostgreSQL<br/><i>Private Endpoint</i>"]
                KV2["🔑 Key Vault<br/><i>Private Endpoint</i>"]
            end
            subgraph "AI Subnet (Private Endpoints)"
                OAI["🧠 Azure OpenAI<br/><i>Private Endpoint</i>"]
                DI["📄 Doc Intelligence<br/><i>Private Endpoint</i>"]
            end
        end

        DNS["🌐 Private DNS Zones"]
        KV["🔑 Key Vault"]
        LOG["📊 Log Analytics<br/><i>Usage Audit · Per-User Tracking</i>"]
    end

    U -->|"Corporate Network"| VPN
    VPN -->|"Private Peering"| FE
    U -.->|"SSO Login"| EID
    AD -.->|"Hybrid Identity Sync"| EID
    EID -.->|"JWT Token"| BE
    FE -->|"Private"| BE
    BE -->|"Private Endpoint"| PG
    BE -->|"Private Endpoint"| OAI
    BE -->|"Private Endpoint"| DI
    BE -.-> KV
    BE -.-> LOG
    DNS -.-> PG
    DNS -.-> OAI

    style VPN fill:#E8EAF6,stroke:#283593,stroke-width:3px
    style EID fill:#FFEBEE,stroke:#C62828,stroke-width:3px
    style FE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style BE fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style PG fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OAI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style DI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

**Key characteristics:**

| Aspect | Detail |
|--------|--------|
| **Network** | Container Apps VNet-integrated (internal ingress). PostgreSQL, OpenAI, Doc Intelligence, Key Vault via Private Endpoints. No public IPs. |
| **Access** | ExpressRoute (dedicated, 1–10 Gbps) or Site-to-Site VPN (encrypted IPsec tunnel) |
| **Authentication** | Entra ID with Conditional Access — MFA, device compliance, location-based policies |
| **User Tracking** | Every action logged with Entra ID user principal (name, email, department) |
| **DNS** | Azure Private DNS Zones for all service endpoints |
| **Data Residency** | All data stays in customer-selected Azure region (EU recommended) |
| **Compliance** | Designed for banking regulatory requirements (GDPR, NIS2, DORA) |
| **Cost Impact** | +$200–400/month (VNet integration, Private Endpoints; ExpressRoute port fees billed separately) |

---

### Option 2 — Internet Access via Azure Front Door + APIM + Entra ID

> **Best for:** Controlled internet access with enterprise-grade security. No VPN required.  
> **Lawyers access from any network** — corporate, home, mobile — authenticated via Entra ID with MFA.  
> **APIM provides** API governance, rate limiting, and a developer portal for future system integrations.

```mermaid
graph TB
    subgraph "Customer"
        U["👩‍⚖️ Lawyer<br/><i>Any Network · Any Device</i>"]
    end

    subgraph "Azure · Identity (Mandatory)"
        EID["🔐 Entra ID<br/><i>OAuth2 / OIDC · MFA</i><br/>Conditional Access<br/>User Identity & Audit Trail"]
    end

    subgraph "Azure · Security Edge"
        AFD["🛡️ Azure Front Door<br/><i>WAF · DDoS Protection · CDN</i><br/>Custom Domain + TLS 1.3"]
        APIM["🔀 API Management<br/><i>validate-jwt Policy</i><br/>Rate Limiting · Usage Analytics<br/>API Versioning · Developer Portal"]
    end

    subgraph "Azure · Private Backend (VNet Integrated)"
        FE["🖥️ Frontend<br/><i>React SPA · Container App</i>"]
        BE["⚙️ Backend API<br/><i>FastAPI · Container App</i>"]
    end

    subgraph "Azure · Data & AI (Private Endpoints)"
        PG["🐘 PostgreSQL + pgvector"]
        OAI["🧠 Azure OpenAI<br/><i>GPT-4 class · Embeddings</i>"]
        DI["📄 Document Intelligence<br/><i>OCR · Layout</i>"]
    end

    subgraph "Operations"
        KV["🔑 Key Vault"]
        LOG["📊 Log Analytics<br/><i>Usage Audit · Per-User</i>"]
    end

    U -->|"HTTPS"| AFD
    U -.->|"SSO Login + MFA"| EID
    AFD -->|"Static Assets"| FE
    AFD -->|"WAF Filtered"| APIM
    APIM -->|"VNet Integrated"| BE
    EID -.->|"JWT Token"| APIM
    APIM -.->|"validate-jwt<br/>issuer + audience + signature"| EID
    FE --> BE
    BE -->|"Private"| PG
    BE -->|"Private"| OAI
    BE -->|"Private"| DI
    BE -.-> KV
    APIM -.-> LOG
    BE -.-> LOG

    style EID fill:#FFEBEE,stroke:#C62828,stroke-width:3px
    style AFD fill:#E8EAF6,stroke:#283593,stroke-width:3px
    style APIM fill:#E8EAF6,stroke:#283593,stroke-width:2px
    style FE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style BE fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style PG fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OAI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style DI fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

**Key characteristics:**

| Aspect | Detail |
|--------|--------|
| **Network** | Public entry via Azure Front Door → APIM. Container Apps VNet-integrated. Data & AI services via Private Endpoints. |
| **Access** | Browser over internet — no VPN required. Protected by WAF + Entra ID SSO + MFA. |
| **Authentication** | Entra ID OAuth2/OIDC — lawyers sign in with corporate credentials |
| **JWT Validation** | APIM `validate-jwt` inbound policy checks issuer, audience, and signature against Entra ID JWKS endpoint. Rejects invalid/expired tokens before they reach the backend. |
| **User Tracking** | Every API call logged with user identity, timestamp, case ID, action |
| **API Governance** | APIM provides rate limiting, request/response logging, usage analytics, API versioning |
| **DDoS / WAF** | Azure Front Door with WAF (OWASP 3.2 ruleset), DDoS L3/L4 protection |
| **Future Integrations** | APIM Developer Portal for case management system APIs, third-party consumers |
| **Data Residency** | All data in customer-selected Azure region. No data leaves designated regions. |
| **Compliance** | GDPR, NIS2 compliant. WAF + audit trail support DORA requirements. |
| **Cost Impact** | +$200–400/month (Front Door ~$35, WAF ~$100, APIM Developer ~$50, Private Endpoints) |

---

## Comparison Matrix

| Criteria | Option 1<br/>Fully Private | Option 2<br/>Front Door + APIM |
|----------|:-:|:-:|
| **Entra ID + MFA** | ✅ Mandatory | ✅ Mandatory |
| **User Audit Trail** | ✅ Full | ✅ Full |
| **Security Level** | ⬛⬛⬛⬛⬛ | ⬛⬛⬛⬛◻ |
| **No VPN Required** | ❌ | ✅ |
| **Work From Anywhere** | ❌ Corporate only | ✅ Any network |
| **Setup Complexity** | High | Medium |
| **Time to Production** | 2–4 weeks | 1–2 weeks |
| **Monthly Cost Delta** | +$200–400 (+ER fees) | +$200–400 |
| **WAF / DDoS Protection** | N/A (private) | ✅ Azure Front Door |
| **API Governance** | ❌ | ✅ APIM |
| **Future API Integrations** | Manual | ✅ Developer Portal |
| **Regulatory Compliance** | ⬛⬛⬛⬛⬛ | ⬛⬛⬛⬛◻ |
| **Remote Lawyer Access** | ❌ VPN only | ✅ Browser + SSO |
| **Best For** | Strict regulatory / air-gapped | Modern workforce / hybrid work |

---

## Data Flow — Defense Document Generation

```mermaid
sequenceDiagram
    participant L as 👩‍⚖️ Lawyer
    participant F as Frontend
    participant B as Backend API
    participant DI as Doc Intelligence
    participant AI as Azure OpenAI
    participant DB as PostgreSQL + pgvector

    L->>F: Upload plaintiff claim (PDF)
    F->>B: POST /defense (multipart)
    B->>DI: OCR + Layout extraction
    DI-->>B: Extracted text

    Note over B: Step 1 — Classification
    B->>AI: Classify domain & challenged clauses
    AI-->>B: Domain, routing, clause list

    Note over B: Step 2 — Historical Matching
    B->>AI: Generate embeddings for each clause
    AI-->>B: 3072-dim vectors
    B->>DB: Vector similarity search (cosine)
    DB-->>B: Top favorable + unfavorable + EU precedents

    Note over B: Step 3 — Risk Assessment
    B->>AI: Assess win probability per clause
    AI-->>B: Risk scores + uncertainty analysis

    Note over B: Step 4 — Argument Synthesis
    B->>AI: Synthesize legal arguments from precedents
    AI-->>B: Per-clause defense arguments

    Note over B: Step 5 — Defense Drafting
    B->>AI: Generate structured defense document
    AI-->>B: Full defense text
    B->>B: Generate DOCX

    B-->>F: Pipeline complete (WebSocket)
    F-->>L: Download defense DOCX
```

---

## Knowledge Base (Example Scale)

| Metric | Value |
|--------|-------|
| Total documents | ~400 |
| Domestic court decisions | ~200 |
| EU case law (CJEU) | ~175 |
| Extracted clause precedents | ~1,200 |
| Embedding dimensions | 3,072 |
| Clause types covered | Various banking contract clauses (fees, currency risk, early repayment, insurance, interest rates, etc.) |
| Court levels | First instance, Court of Appeal, Supreme Court, CJEU |

---

## Security Considerations (Both Options)

| Control | Implementation |
|---------|---------------|
| **Authentication** | **Entra ID (mandatory)** — OAuth2/OIDC with MFA. Every user identified. |
| **User Audit Trail** | Every action logged: who, when, which case, which step. Entra ID UPN + timestamp. |
| **Authorization** | RBAC — role-based access per lawyer/team/department |
| **Conditional Access** | MFA, device compliance, location-based, risk-based sign-in policies |
| **Encryption at rest** | Azure-managed keys (AES-256) for PostgreSQL, Storage |
| **Encryption in transit** | TLS 1.2+ for all connections |
| **Managed Identity** | Service-to-service auth (no stored credentials) |
| **Data residency** | Customer-selected Azure region (EU recommended for GDPR) |
| **Audit logging** | Azure Monitor + Log Analytics — per-user activity reports |
| **Network isolation** | Private Endpoints for all data services |
| **Secret management** | Azure Key Vault (no hardcoded secrets) |
| **GDPR compliance** | No PII in training data; case data retained per customer policy |

---

<sub>Document version 1.0 · Reference Architecture</sub>
