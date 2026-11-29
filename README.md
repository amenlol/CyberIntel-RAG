# CyberIntel-RAG

**Automated Cybersecurity Vulnerability Intelligence and Alerting Platform**

CyberIntel-RAG is an automated vulnerability intelligence platform that combines Retrieval-Augmented Generation (RAG), vulnerability feed ingestion, vector search, and real-time security notifications.

Built with **n8n, Qdrant, Ollama, and Large Language Models (LLMs)**, the platform collects and processes vulnerability intelligence from the **National Vulnerability Database (NVD)** and the **CISA Known Exploited Vulnerabilities (KEV) Catalog**.

It provides a centralized knowledge base for vulnerability research, evidence-grounded security analysis, cross-source intelligence retrieval, and automated high-priority vulnerability notifications through Telegram and Email.

## Key Features

- **Automated Vulnerability Collection:** Retrieves vulnerability intelligence from NVD and CISA KEV feeds.
- **Structured Data Processing:** Normalizes vulnerability records and preserves their technical metadata.
- **Duplicate Ingestion Prevention:** Uses source-aware composite identifiers to distinguish records from different intelligence feeds.
- **Persistent Vector Storage:** Stores vulnerability documents and embeddings in Qdrant.
- **AI-Powered Security Assistant:** Provides conversational access to indexed vulnerability intelligence.
- **Evidence-Grounded Responses:** Uses retrieved vulnerability records to support generated answers.
- **Cross-Source Intelligence:** Supports correlation of NVD technical details with CISA exploitation information.
- **Automated Security Alerts:** Sends urgent vulnerability notifications through Telegram and Email.
- **Scheduled Execution:** Automates vulnerability collection and monitoring through n8n triggers.

## Architecture Overview

The platform consists of four modular n8n workflows connected through a shared Qdrant vector collection named `cyberintel_nvd`.

```text
                  VULNERABILITY INTELLIGENCE SOURCES
                  ┌────────────────────────────┐
                  │                            │
             ┌────▼─────┐                 ┌────▼─────┐
             │ NVD API  │                 │ CISA KEV │
             └────┬─────┘                 └────┬─────┘
                  │                            │
                  ▼                            ▼
          ┌───────────────┐            ┌────────────────┐
          │ 01 - NVD      │            │ 03 - CISA KEV  │
          │ Collector     │            │ Collector      │
          └───────┬───────┘            └───────┬────────┘
                  │                            │
                  └────────────┬───────────────┘
                               ▼
                  ┌────────────────────────┐
                  │     Qdrant Database   │
                  │    cyberintel_nvd     │
                  │                        │
                  │  Vector Embeddings    │
                  │  Structured Metadata  │
                  └────────────┬───────────┘
                               │
                    ┌──────────┴──────────┐
                    ▼                     ▼
          ┌──────────────────┐   ┌──────────────────┐
          │ 02 - Security    │   │ 04 - Vulnerability│
          │ Assistant        │   │ Alert Monitor     │
          │                  │   │                  │
          │ RAG Retrieval    │   │ Urgency Filtering│
          │ LLM Analysis     │   │ Alert Dedup      │
          │ Analyst Chat     │   │                  │
          └──────────────────┘   └────────┬─────────┘
                                          │
                                  ┌───────┴───────┐
                                  ▼               ▼
                              Telegram          Email
```

## Workflow Components

### 01 — NVD Collector

**Purpose:** Collects vulnerability information from the National Vulnerability Database and stores normalized records in Qdrant.

**Main processing steps:**

1. Fetch vulnerability records through the NVD API.
2. Normalize vulnerability descriptions and technical metadata.
3. Retrieve existing records from Qdrant.
4. Filter duplicate records using a source-aware identifier.
5. Generate document embeddings.
6. Insert new vulnerability documents into the vector collection.

**Deduplication key:**

`cveId::NVD`

This allows NVD records to remain distinct from records collected through other sources.

### 02 — Security Assistant

**Purpose:** Provides an interactive AI-powered cybersecurity assistant for vulnerability research and threat intelligence analysis.

**Main components:**

- n8n Chat Trigger
- Question and Answer Chain / LLM
- Qdrant Vector Store Retriever
- Ollama Embeddings
- Shared vulnerability knowledge base

**Capabilities:**

- Retrieve information about individual CVEs.
- Summarize vulnerability descriptions and technical details.
- Identify whether a vulnerability appears in NVD, CISA KEV, or both.
- Retrieve CISA exploitation information and recommended actions.
- Support multi-record vulnerability analysis and triage.

**Grounding principles:**

The assistant is designed to base its responses on retrieved vulnerability documents rather than inventing technical information.

It distinguishes between information supplied by NVD and CISA KEV. Missing information, such as a CVSS score not supplied in a CISA record, should be identified as unavailable rather than fabricated.

### 03 — CISA KEV Collector

**Purpose:** Collects vulnerabilities identified by CISA as known to have been exploited in the wild.

**Main processing steps:**

1. Retrieve the official CISA KEV JSON feed.
2. Parse and normalize vulnerability records.
3. Extract vendor, product, exploitation, and remediation information.
4. Check existing Qdrant records.
5. Filter duplicate records.
6. Generate embeddings and store new records.

**Important metadata includes:**

- CVE identifier
- Vendor and product
- Date added to the KEV catalog
- Remediation due date
- Known ransomware campaign use
- Required remediation action
- Source reference

**Document processing:**

The workflow uses n8n's Default Data Loader in `Load Specific Data` mode to map the vulnerability summary and associated metadata into the document ingestion process.

**Deduplication key:**

`cveId::CISA_KEV`

This allows the same CVE identifier to be represented independently across NVD and CISA KEV.

### 04 — Vulnerability Alert Monitor

**Purpose:** Monitors the CISA KEV catalog for urgent vulnerabilities and distributes notifications through Telegram and Email.

**Main processing steps:**

1. Execute through a scheduled trigger.
2. Retrieve CISA KEV records.
3. Evaluate vulnerability urgency.
4. Check previously alerted CVE identifiers.
5. Format notification messages.
6. Send alerts through Telegram and Email.

**Alert criteria include:**

- Vulnerabilities recently added to the CISA KEV catalog.
- Vulnerabilities associated with known ransomware campaigns.
- Vulnerabilities requiring urgent remediation.

**Notification channels:**

- Telegram Bot API
- SMTP Email

The workflow uses n8n workflow static data for alert tracking, helping prevent repeated notifications across scheduled executions.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Qdrant | Vector database and similarity search |
| Ollama | Local embedding generation and LLM execution |
| NVD API | Vulnerability intelligence source |
| CISA KEV | Known exploited vulnerability source |
| Groq / LLM Provider | Language model inference |
| Telegram Bot API | Security notifications |
| SMTP | Email notifications |
| JavaScript | Data normalization and workflow logic |

## Data Architecture

All vulnerability documents are stored in the Qdrant collection:

`cyberintel_nvd`

Each document contains a text representation and associated metadata.

| Metadata Field | NVD | CISA KEV | Description |
|---|---|---|---|
| `cveId` | Yes | Yes | Unique vulnerability identifier |
| `source` | `NVD` | `CISA_KEV` | Original intelligence source |
| `severity` | Yes | Not necessarily supplied | Vulnerability severity |
| `cvssScore` | Yes | Not necessarily supplied | Numeric CVSS score |
| `vendorProject` | Optional | Yes | Affected vendor or project |
| `product` | Optional | Yes | Affected product |
| `dateAdded` | — | Yes | CISA KEV catalog addition date |
| `dueDate` | — | Yes | CISA remediation deadline |
| `ransomwareUse` | — | Yes | Known ransomware campaign association |
| `requiredAction` | — | Yes | Recommended remediation action |
| `sourceUrl` | Yes | Yes | Original vulnerability reference |

**Source-aware record identification**

The platform uses composite identifiers to distinguish records from different sources:

```text
CVE-2023-25914::NVD
CVE-2023-25914::CISA_KEV
```

This prevents a record from one intelligence source from incorrectly blocking ingestion of the same CVE from another source.

## Installation and Configuration

### Prerequisites

Before running the workflows, prepare the following services:

- **n8n:** Workflow automation environment.
- **Qdrant:** Vector database with a collection named `cyberintel_nvd`.
- **Ollama:** Local embedding model provider.
- **LLM provider:** Ollama or a compatible cloud inference provider.
- **Telegram:** Bot token and destination chat ID.
- **SMTP:** Email server credentials for notification delivery.

### 1. Start n8n

Run your local n8n installation:

```bash
n8n start
```

Open:

`http://localhost:5678`

### 2. Start Qdrant

Ensure Qdrant is running and accessible at:

`http://localhost:6333`

Create or configure the `cyberintel_nvd` collection with a vector dimension compatible with the selected embedding model.

For example, `nomic-embed-text` commonly produces 768-dimensional embeddings.

Use the same embedding model and vector configuration across both collectors and the Security Assistant.

### 3. Configure Ollama

Ensure Ollama is running and the required models are available.

Example:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2:3b
```

Configure the corresponding Ollama credentials and model settings in n8n.

### 4. Import and Configure Workflows

Import the four n8n workflows:

```text
01 - NVD Collector
02 - Security Assistant
03 - CISA KEV Collector
04 - Vulnerability Alert Monitor
```

Configure the required API endpoints, database connection, model credentials, and notification credentials.

### 5. Configure Notification Credentials

**Telegram**

Configure the Telegram Bot API credentials in n8n and provide the destination chat ID.

Map the message field to the formatted alert output.

**Email**

Configure SMTP credentials and map the subject and message body to the formatted notification fields.

Store API tokens, passwords, and private credentials using n8n Credentials rather than hardcoding secrets in workflow code.

### 6. Activate Scheduled Workflows

Configure and activate the appropriate Schedule Triggers for the collection and monitoring workflows.

Ensure the required workflows are active so scheduled executions and persistent alert tracking can operate as intended.

## Example Analyst Queries

Use the Security Assistant to ask questions about the indexed vulnerability intelligence.

**Individual CVE investigation**

```text
Provide a vulnerability intelligence summary for CVE-2026-120705.
Include its severity, affected product, exploitation status,
and recommended remediation.
```

**Cross-source intelligence correlation**

```text
Analyze CVE-2026-123890 using both NVD and CISA KEV information.
Separate the technical vulnerability details from exploitation
and remediation information.
```

**Vulnerability triage**

```text
Identify vulnerabilities in the available dataset that have
high or critical severity or are listed in the CISA KEV catalog.
Summarize their key details and recommended actions.
```

**Ransomware-related vulnerabilities**

```text
Which vulnerabilities in the available CISA KEV records are
associated with known ransomware campaigns?
List their affected products and required actions.
```

## Security and Reliability Considerations

- Store API keys, bot tokens, and SMTP credentials in n8n's credential management system.
- Use source-aware deduplication to preserve records from different intelligence feeds.
- Validate incoming records before inserting them into the vector database.
- Keep the embedding configuration consistent across ingestion and retrieval.
- Use retry mechanisms for external API and notification failures.
- Track alert delivery separately from vulnerability ingestion.
- Regularly back up the Qdrant collection and n8n workflow configurations.
- Treat AI-generated analysis as decision support and verify critical remediation decisions against the original advisories.

## Future Improvements

Potential extensions include:

- MITRE ATT&CK technique mapping.
- Additional vendor security advisory integrations.
- Automated vulnerability correlation and prioritization.
- A security analyst dashboard.
- Advanced alert severity scoring.
- Historical vulnerability trend analysis.
- Improved notification delivery tracking and monitoring.

## Project Status

CyberIntel-RAG is a modular cybersecurity intelligence automation project integrating vulnerability collection, vector-based retrieval, AI-assisted analysis, and security alerting.

Its architecture is designed to support additional intelligence sources and security analysis capabilities without requiring a redesign of the core ingestion and retrieval components.

---

**CyberIntel-RAG — Turning vulnerability intelligence into actionable security insights.**
