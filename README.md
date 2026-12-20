
<!-- ====================================================== -->
<!--              PROJECT README - GITHUB                   -->
<!-- ====================================================== -->

<div align="center">

  <h1>RAG-Based Email Customer Support Agent</h1>

  <h3>
    Intelligent Email Automation Powered by
    <br>
    Retrieval-Augmented Generation (RAG)
  </h3>

  <p>
    An AI-powered customer support automation system that retrieves
    business knowledge from documents and website content to generate
    context-aware email responses.
  </p>

  <br>

  <a href="https://github.com/yasirarafathctg/rag-based-email-customer-support-agent">
    <img src="https://img.shields.io/badge/GitHub-Repository-0B1B3F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository">
  </a>
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Model-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Supabase-Vector%20Database-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">

  <br><br>

  <b>Built by <a href="https://yasirarafath.com">Yasir Arafath</a></b>

  <br>
  <sub>AI Automation · RAG · Agentic AI · Business Process Automation</sub>

</div>

<br>

---

## 📌 Project Overview

This project is an AI-powered email customer support automation system developed for **Agrima Holidays**.

It combines **n8n, Google Gemini, Supabase Vector Store, Gmail, and Retrieval-Augmented Generation (RAG)** to automate customer email handling using business-specific knowledge.

The system uses two independent n8n workflows:

1. **Knowledge Base Ingestion Workflow** — Collects business information from Google Drive PDF documents and website content, processes it, generates embeddings, and stores it in Supabase.
2. **RAG Email Support Agent Workflow** — Receives customer emails, retrieves relevant information from the shared knowledge base, generates an AI response, and sends the reply through Gmail.

The main goal is to help an AI agent answer customer questions using the company's actual information rather than depending only on the general knowledge of an AI model.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>📚 Knowledge Base</h3>
      Collects and processes PDF documents and website information.
    </td>
    <td width="50%">
      <h3>🔎 Semantic Search</h3>
      Retrieves relevant business information using vector embeddings.
    </td>
  </tr>
  <tr>
    <td>
      <h3>🤖 AI Agent</h3>
      Uses Google Gemini to understand customer enquiries and generate responses.
    </td>
    <td>
      <h3>📧 Email Automation</h3>
      Detects incoming Gmail messages and sends generated replies.
    </td>
  </tr>
  <tr>
    <td>
      <h3>🔗 Website Data Collection</h3>
      Uses HTTP Request nodes to collect additional website information.
    </td>
    <td>
      <h3>🗄️ Shared Vector Database</h3>
      Both workflows use the same Supabase knowledge base.
    </td>
  </tr>
</table>

---

## 🏗️ System Architecture

The project follows a two-workflow architecture with one shared vector database.

```mermaid
flowchart TD

    A["Google Drive PDF Documents"]
    B["Website Content"]
    
    A --> C["Knowledge Base Ingestion Workflow"]
    B --> C

    C --> D["Document Extraction & Processing"]
    D --> E["Default Data Loader"]
    E --> F["Gemini Embeddings"]
    F --> G[("Supabase Vector Store")]

    H["Incoming Customer Email"] --> I["Gmail Trigger"]
    I --> J["Get Message & Edit Fields"]
    J --> K["AI Agent"]

    G <--> K

    L["Google Gemini Chat Model"] --> K

    K --> M["Generate Customer Response"]
    M --> N["Gmail Send"]
    N --> O["Customer Receives Email"]
```

### How the Architecture Works

| Component | Responsibility |
|---|---|
| Google Drive | Provides PDF knowledge documents |
| HTTP Request | Collects website content |
| n8n | Controls both automation workflows |
| Default Data Loader | Loads and processes source content |
| Gemini Embeddings | Converts text into vector embeddings |
| Supabase | Stores documents and vector embeddings |
| Gmail Trigger | Detects incoming customer emails |
| AI Agent | Understands enquiries and coordinates retrieval |
| Gemini Chat Model | Generates natural-language responses |
| Gmail Send | Delivers the generated email response |

**Important:** The ingestion and email support workflows are separate. They communicate through the shared Supabase vector database.

---

## ⚙️ Workflow 01 — Knowledge Base Ingestion

<details open>
<summary><b>View workflow details</b></summary>

<br>

### Purpose

This workflow collects company information from multiple sources, processes the content, generates embeddings, and stores the information in the Supabase vector database.

### Workflow Structure

**Source A — Google Drive PDF**

```text
Manual Trigger
      ↓
Google Drive
      ↓
Download File
      ↓
Extract from File
      ↓
Supabase Vector Store
```

**Source B — Website Content**

```text
Manual Trigger
      ↓
HTTP Request
      ↓
Website Content Processing
      ↓
Supabase Vector Store
```

### Supabase Vector Store Components

| Component | Configuration |
|---|---|
| Vector Store | Supabase |
| Operation | Insert Documents |
| Data Loader | Default Data Loader |
| Embedding Model | Gemini Embedding 001 |
| Embedding Identifier | `models/gemini-embedding-001` |
| Vector Table | `public.agrima_knowledge` |
| Vector Dimensions | 3072 |

### Data Processing

- PDF files are downloaded from Google Drive.
- Document content is extracted for processing.
- Website information is collected using HTTP Request nodes.
- The Default Data Loader processes the incoming content.
- Gemini generates vector embeddings.
- Supabase stores the processed documents and embeddings.

</details>

---

## 🤖 Workflow 02 — RAG Email Customer Support Agent

<details open>
<summary><b>View workflow details</b></summary>

<br>

### Purpose

This workflow automatically processes customer emails and generates responses using the information stored in the Supabase knowledge base.

### Workflow Structure

```text
Gmail Trigger
      ↓
Get a Message
      ↓
Edit Fields
      ↓
AI Agent
      ↓
Gmail Send
```

### AI Agent Components

| Component | Role |
|---|---|
| Gmail Trigger | Detects new customer emails |
| Get a Message | Retrieves email content |
| Edit Fields | Prepares customer email information |
| AI Agent | Coordinates the response process |
| Gemini Chat Model | Generates the response |
| Supabase Vector Store | Retrieves relevant company knowledge |
| Gmail Send | Sends the generated reply |

### RAG Retrieval Configuration

| Setting | Value |
|---|---|
| Vector Store | Supabase |
| Table Name | `agrima_knowledge` |
| Retrieval Mode | Retrieve Documents (As Tool for AI Agent) |
| Query Function | `match_documents` |
| Result Limit | 5 |
| Include Metadata | Enabled |
| Rerank Results | Disabled |
| Embedding Dimensions | 3072 |

### Response Generation

The AI agent is configured to:

1. Understand the customer's email subject and message.
2. Retrieve relevant business information from Supabase.
3. Use the retrieved information to prepare a response.
4. Avoid inventing package details or unsupported information.
5. Generate a professional customer-facing email.
6. Send the response through Gmail.

</details>

---

## 🧠 Retrieval-Augmented Generation (RAG)

RAG allows an AI model to retrieve relevant information from an external knowledge source before generating an answer.

Instead of depending only on the model's pre-trained knowledge, this project connects the AI agent to a business-specific knowledge base.

### RAG Process

```text
Customer Question
       ↓
AI Agent Understands Query
       ↓
Supabase Vector Search
       ↓
Relevant Documents Retrieved
       ↓
Gemini Generates Response
       ↓
Customer Email Delivered
```

### Why RAG?

- Provides access to company-specific information.
- Helps answer questions about packages, prices, and services.
- Reduces dependence on general AI knowledge.
- Makes business information searchable through semantic retrieval.
- Allows the knowledge base to be updated independently of the email workflow.

---

## 🗄️ Database Configuration

The project uses **Supabase with pgvector** for storing and searching document embeddings.

| Database Setting | Configuration |
|---|---|
| Database Platform | Supabase |
| Schema | `public` |
| Table | `agrima_knowledge` |
| Vector Column | `vector` |
| Vector Data Type | `vector(3072)` |
| Embedding Model | Gemini Embedding 001 |
| Query Function | `match_documents` |

### Database Verification

During project testing, the database query returned:

<table>
  <tr>
    <td align="center" width="50%">
      <h2>423</h2>
      <b>Total Records</b>
    </td>
    <td align="center" width="50%">
      <h2>423</h2>
      <b>Non-null Embeddings</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h2>0</h2>
      <b>Empty Embeddings</b>
    </td>
    <td align="center">
      <h2>3072</h2>
      <b>Vector Dimensions</b>
    </td>
  </tr>
</table>

<sub>These figures represent the database verification results recorded during project testing.</sub>

---

## 🧰 Technology Stack

<div align="center">

| Technology | Usage |
|:---:|---|
| <img src="https://cdn.simpleicons.org/n8n/EA4B71" width="25" alt="n8n"> **n8n** | Workflow automation and integration |
| <img src="https://cdn.simpleicons.org/googlegemini/4285F4" width="25" alt="Gemini"> **Google Gemini** | AI response generation |
| <img src="https://cdn.simpleicons.org/googlegemini/4285F4" width="25" alt="Gemini"> **Gemini Embedding 001** | Text embedding generation |
| <img src="https://cdn.simpleicons.org/supabase/3FCF8E" width="25" alt="Supabase"> **Supabase** | Vector database and document storage |
| <img src="https://cdn.simpleicons.org/gmail/EA4335" width="25" alt="Gmail"> **Gmail** | Email receiving and sending |
| <img src="https://cdn.simpleicons.org/googledrive/4285F4" width="25" alt="Google Drive"> **Google Drive** | PDF knowledge source |
| **HTTP Request** | Website content collection |
| **pgvector** | Vector storage and similarity search |

</div>

---

## 🧪 Testing & Results

The project was tested using a customer email enquiry about the **Kashmir Valley Circuit** package.

### Test Email

**Subject:** Enquiry About Kashmir Valley Circuit Package

The customer asked:

1. What is the package duration?
2. What is the starting price per person in USD?
3. Is airfare included?
4. What are the package inclusions and exclusions?

### Actual Retrieved Information

| Customer Question | Retrieved / Generated Result |
|---|---|
| Package duration | 4 Nights / 5 Days |
| Starting price | $240 per person |
| Airfare | Excluded |
| Final price | Depends on travel dates, accommodation, and requirements |
| Inclusions and exclusions | Not fully answered in the tested response |

### Test Outcome

<table>
  <tr>
    <td>Knowledge retrieval</td>
    <td align="right"><b>Successful</b></td>
  </tr>
  <tr>
    <td>Package duration retrieval</td>
    <td align="right"><b>Successful</b></td>
  </tr>
  <tr>
    <td>Package price retrieval</td>
    <td align="right"><b>Successful</b></td>
  </tr>
  <tr>
    <td>AI response generation</td>
    <td align="right"><b>Successful</b></td>
  </tr>
  <tr>
    <td>Gmail response delivery</td>
    <td align="right"><b>Successful</b></td>
  </tr>
  <tr>
    <td>Complete answer to every question</td>
    <td align="right"><b>Needs Improvement</b></td>
  </tr>
</table>

**Testing note:** The generated email was successfully delivered. However, the tested response did not fully answer the inclusions and exclusions question. This is a known limitation and an area for future improvement.

---

## 📸 Project Screenshots

The following screenshots document the actual n8n workflows and AI Agent configuration.

### 01 — Knowledge Base Ingestion Workflow

<div align="center">
  <a href="https://drive.google.com/file/d/1lpxU47d6BhCFw68DMcX8DtIGuIv8KPse/view?usp=drive_link">
    <img src="https://drive.google.com/uc?export=view&id=1lpxU47d6BhCFw68DMcX8DtIGuIv8KPse" width="100%" alt="Knowledge Base Ingestion Workflow">
  </a>
  <br>
  <sub>Knowledge Base Ingestion — n8n workflow screenshot</sub>
</div>

### 02 — RAG Email Support Agent Workflow

<div align="center">
  <a href="https://drive.google.com/file/d/17l98t-fmOnrZKYtKe2tIWk6851ZUeInt/view?usp=drive_link">
    <img src="https://drive.google.com/uc?export=view&id=17l98t-fmOnrZKYtKe2tIWk6851ZUeInt" width="100%" alt="RAG Email Support Workflow">
  </a>
  <br>
  <sub>RAG Email Support Agent — n8n workflow screenshot</sub>
</div>

### 03 — AI Agent Configuration

<div align="center">
  <a href="https://drive.google.com/file/d/1BvVFKw6XdPioLsdGqTwU3r1A-3MPJkQO/view?usp=drive_link">
    <img src="https://drive.google.com/uc?export=view&id=1BvVFKw6XdPioLsdGqTwU3r1A-3MPJkQO" width="100%" alt="AI Agent Configuration">
  </a>
  <br>
  <sub>AI Agent configuration and retrieval setup</sub>
</div>

<sub>If an image does not render, use its View Screenshot link in the Project Resources section below. Google Drive sharing must allow access to anyone with the link.</sub>

---

## 📂 Project Resources

All project deliverables and supporting files are available through the following links.

| No. | Resource | Description |
|:---:|---|---|
| 01 | [Knowledge Base Ingestion Workflow](https://drive.google.com/file/d/1JaSFdEJB2nLfv3Ix2j9a4HYgclBf6o-t/view?usp=drive_link) | n8n workflow JSON |
| 02 | [RAG Email Support Agent Workflow](https://drive.google.com/file/d/1uw4pqu4lpaQv9g-WZ3b1nZPmILBHk9Yt/view?usp=drive_link) | n8n workflow JSON |
| 03 | [Project Documentation](https://docs.google.com/document/d/1Uku140ErVk6V7XuWKbNu4ghz1gJRWN0n/edit?usp=drive_link&ouid=102403798566470178549&rtpof=true&sd=true) | Complete project report |
| 04 | [Knowledge Base Workflow Screenshot](https://drive.google.com/file/d/1lpxU47d6BhCFw68DMcX8DtIGuIv8KPse/view?usp=drive_link) | Workflow evidence |
| 05 | [Email Support Workflow Screenshot](https://drive.google.com/file/d/17l98t-fmOnrZKYtKe2tIWk6851ZUeInt/view?usp=drive_link) | Workflow evidence |
| 06 | [AI Agent Configuration Screenshot](https://drive.google.com/file/d/1BvVFKw6XdPioLsdGqTwU3r1A-3MPJkQO/view?usp=drive_link) | Agent configuration |
| 07 | [Project Demo Video](https://drive.google.com/file/d/17BfqM4bHJejHBVnSQCrsXBxb2xp-Ohwh/view?usp=drive_link) | Project demonstration |

---

## 🚀 Setup & Usage

### Requirements

Before using the workflows, prepare:

- An n8n instance (self-hosted or cloud).
- A Google Gemini API key.
- A Supabase project with pgvector enabled.
- A Gmail account with the required n8n OAuth connection.
- A Google Drive connection for document ingestion.
- The Supabase vector table and `match_documents` function.

### Basic Setup

1. Create the required credentials in n8n.
2. Configure the Supabase project and vector table.
3. Set up the embedding model and retrieval configuration.
4. Import the Knowledge Base Ingestion workflow.
5. Connect Google Drive and configure the PDF source.
6. Configure the website HTTP Request source.
7. Run the ingestion workflow to populate the vector database.
8. Import the RAG Email Support Agent workflow.
9. Connect Gmail, Gemini Chat Model, and the Supabase retrieval tool.
10. Send a test email and verify the generated response.

### Important Configuration

Use the same Supabase project, table, embedding model, and compatible vector dimensions in both workflows.

**Note:** The workflow JSON files may require credential configuration and environment-specific updates before execution.

---

## 🔐 Security & Reliability

Security is important when working with customer emails and business information.

- Never publish API keys or access tokens.
- Do not commit Gmail OAuth credentials.
- Keep Supabase service-role keys private.
- Review workflow JSON files before publishing.
- Use appropriate access permissions for Google Drive files.
- Avoid exposing private customer email information.
- Configure credentials securely inside n8n.

---

## 🔭 Future Improvements

The following improvements can make the system more reliable and capable:

- Improve retrieval quality for package inclusions and exclusions.
- Improve response accuracy for complex customer enquiries.
- Add more comprehensive knowledge sources.
- Improve document organization and metadata filtering.
- Add human review for sensitive or uncertain responses.
- Introduce more advanced evaluation and monitoring.
- Expand support for additional customer enquiry types.

<sub>These are proposed improvements, not features claimed as already implemented.</sub>

---

## 📚 What This Project Demonstrates

This project demonstrates practical experience with:

- AI Agent development using n8n.
- Retrieval-Augmented Generation (RAG).
- Vector embeddings and semantic search.
- Supabase and pgvector.
- Google Gemini model integration.
- Document loading and text processing.
- API and HTTP Request integration.
- Gmail automation.
- Multi-workflow architecture.
- Business knowledge integration.

---

## 👨‍💻 About the Developer

<div align="center">

  <h2>Yasir Arafath</h2>

  <p>
    AI Automation & Agentic AI Learner
  </p>

  <p>
    I explore practical business solutions using AI automation,
    AI agents, workflow integrations, and no-code tools.
  </p>

  <br>

  <a href="https://yasirarafath.com">
    <img src="https://img.shields.io/badge/Website-yasirarafath.com-0B1B3F?style=for-the-badge" alt="Website">
  </a>
  <a href="https://www.linkedin.com/in/yasirarafathctg/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://github.com/yasirarafathctg">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="mailto:hello@yasirarafath.com">
    <img src="https://img.shields.io/badge/Email-Contact-FF6B00?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>

</div>

---

<div align="center">

  <h3>Building Practical Solutions with AI.</h3>

  <p>
    <b>Thanks for visiting this project!</b>
  </p>

  <sub>
    Designed and documented by Yasir Arafath
    <br>
    © 2026 All rights reserved.
  </sub>

</div>
