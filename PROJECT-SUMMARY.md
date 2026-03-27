# Project Summary: Legacy COBOL → Java Modernization Demo

## Objective
Demonstrate Kiro's ability to accelerate legacy mainframe modernization by:
- Parsing and understanding COBOL programs and copybooks
- Generating structured data dictionaries with HIPAA/PII classification
- Producing modern Java/Spring Boot domain models and services
- Extracting and preserving business rules with full traceability
- Creating REST APIs with OpenAPI documentation
- Providing a React chat interface with LLM-powered tabs for interactive exploration
- Orchestrating analysis via a Node.js Bedrock proxy calling Claude Sonnet 4
- Integrating with Amazon Bedrock AgentCore for production-grade agent hosting

## Architecture Overview

```
React Chat UI (Vite + TS + Tailwind) → Node.js Bedrock Proxy (localhost:3001)
                                         ↓
                                    Amazon Bedrock (Claude Sonnet 4)
                                    us.anthropic.claude-sonnet-4-20250514-v1:0

Chat UI tabs: Chat │ Data Dictionary │ Code View │ Rules │ Architecture │ Live Demo
  └─ Chat tab calls Bedrock via proxy
  └─ LLM responses populate Data Dictionary, Code View, and Rules tabs (single source of truth)
  └─ Architecture tab: interactive react-flow diagram with clickable AWS service nodes
  └─ Live Demo tab: adjudication calculator with payment waterfall
```

## What Exists Today

### Legacy COBOL Layer
- `CLMPROC.cbl` — Claims adjudication batch program (~250 lines, 8 business rules)
- `CLAIMREC.cpy` — Claim record copybook (36 fields, 5 groups)
- `MEMBEREC.cpy` — Member eligibility copybook (33 fields, 5 groups)

### Node.js Bedrock Proxy Server
- `chat-ui/server/server.js` — Express server at localhost:3001
- Loads all 3 COBOL files as context for the LLM system prompt
- Calls Claude Sonnet 4 via `us.anthropic.claude-sonnet-4-20250514-v1:0`
- Endpoints: `POST /api/chat` (prompt + sessionId), `GET /api/health`
- In-memory session management (last 20 messages per session)

### React Chat UI (Vite + TypeScript + Tailwind)
- `ChatPanel.tsx` — Chat interface calling Bedrock proxy, markdown rendering
- `DataDictViewer.tsx` — Searchable data dictionary with PII/PHI badges
- `CodeCompare.tsx` / `CodeBlock.tsx` — Side-by-side COBOL/Java viewer
- `RulesPanel.tsx` — Business rules cards with COBOL→Java mapping
- `ArchitectureTab.tsx` — Interactive react-flow diagram with clickable AWS nodes
- `AdjudicationDemoPanel.tsx` — Live adjudication calculator with payment waterfall
- Tabbed navigation: Chat, Data Dictionary, Code View, Rules, Architecture, Live Demo
- Professional dark theme

### Java Backend (Spring Boot)
- `Claim.java`, `Member.java` — JPA entities mapped from COBOL copybooks
- `ClaimAdjudicationService.java` — 8 business rules engine (paragraphs 3000–7000)
- `AgentCoreClient.java` — SDK wrapper for AgentCore Runtime integration
- `ClaimController.java`, `AgentController.java` — REST endpoints
- `ClaimRepository.java`, `MemberRepository.java` — Spring Data JPA

### MCP Server Tools (AgentCore Gateway)
- `CobolParserTool` — Reads/interprets COBOL source, produces plain-English explanations
- `CodeGeneratorTool` — Produces Java source and CDK stacks from COBOL analysis
- `DiagramGeneratorTool` — Constructs draw.io XML with AWS architecture icons
- `SyntheticDataGeneratorTool` — Generates realistic claim/member test data

### Generated Artifacts
- Data dictionaries for CLAIMREC and MEMBEREC (markdown)
- OpenAPI 3.0 specification with Bedrock proxy and claims endpoints
- Migration traceability matrix (COBOL → Java → REST → Rule → MCP Tool)
- AWS architecture diagram (draw.io XML with AWS4 icons)
- CDK infrastructure stack (VPC, Aurora, Fargate, API Gateway, S3/CloudFront, AgentCore)

### Documentation
- `DEMO-SCRIPT.md` — 7-prompt live demo script with setup instructions
- `README.md` — Quick start guide and project overview

## Tech Stack
- **Legacy:** COBOL 85, VSAM, CICS (synthetic)
- **Target:** Java 21, Spring Boot 3, JPA/Hibernate
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, @xyflow/react
- **Proxy:** Node.js, Express, AWS SDK for Bedrock Runtime
- **AI/ML:** Amazon Bedrock (Claude Sonnet 4 — `us.anthropic.claude-sonnet-4-20250514-v1:0`)
- **Agent:** Amazon Bedrock AgentCore (Runtime, Memory, Gateway, Identity)
- **Infra:** AWS CDK (TypeScript), Fargate, Aurora PostgreSQL, API Gateway, S3, CloudFront
- **Tooling:** Kiro (specs, steering, hooks)

## Key Business Rules Preserved
| ID | Rule | Source |
|----|------|--------|
| BR-001 | Timely filing: 365 days from service date | CLMPROC para 3000 |
| BR-002 | In-network discount: 40% of billed amount | CLMPROC para 5000 |
| BR-003 | OON allowed: 80% of billed (UCR schedule) | CLMPROC para 5000 |
| BR-004 | OON claims > $500 require prior auth | CLMPROC para 5000 |
| BR-005 | Deductible applied before coinsurance | CLMPROC para 6000 |
| BR-006 | Copay only for office visits (POS=11) | CLMPROC para 6000 |
| BR-007 | Member responsibility capped at OOP max | CLMPROC para 6000 |
| BR-008 | PCP copay ≠ specialist copay | CLMPROC para 6000 |

## AWS Services Used
| Service | Purpose |
|---------|---------|
| Amazon Bedrock | Foundation model access (Claude Sonnet 4) |
| AgentCore Runtime | Serverless microVM hosting for GenAI agent |
| AgentCore Memory | Short-term + long-term conversation persistence |
| AgentCore Gateway | MCP endpoint for tool discovery and invocation |
| AgentCore Identity | Agent identities + IAM integration |
| Amazon API Gateway | REST API front door |
| AWS Fargate (ECS) | Serverless compute for Claims API + Bedrock proxy |
| Amazon Aurora PostgreSQL | Claims and member data persistence |
| Amazon S3 | Static frontend assets + generated artifacts |
| Amazon CloudFront | CDN for React Chat UI |
| AWS CDK | Infrastructure as code |
