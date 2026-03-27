# Legacy COBOL → Java Modernization Demo

AI-powered modernization of a COBOL claims processing system into Java/Spring Boot on AWS, orchestrated by Amazon Bedrock AgentCore.

## Architecture Overview

A React chat UI sends prompts to a Node.js Bedrock proxy server, which calls Claude Sonnet 4 with all three COBOL source files loaded as context. The LLM analyzes the legacy code and generates data dictionaries, Java domain models, business rules, and architecture diagrams — all viewable through dedicated UI tabs. A live adjudication demo lets users submit synthetic claims and see the payment waterfall in real time.

The production target architecture uses Amazon Bedrock AgentCore (Runtime, Memory, Gateway, Identity) to host the GenAI agent, with MCP server tools for COBOL parsing, code generation, diagram generation, and synthetic data generation. The Claims API runs on Fargate behind API Gateway, backed by Aurora PostgreSQL. The React frontend is served from S3 via CloudFront.

## Quick Start

### Prerequisites
- AWS CLI configured (`aws configure`) with Bedrock access in us-east-1
- Claude Sonnet 4 model enabled in your AWS account
- Node.js 18+

### 1. Start the Bedrock Proxy Server
```bash
cd demo-legacy-modernization/generated-output/chat-ui/server
npm install
node server.js
# → Running at http://localhost:3001
```

### 2. Start the React Chat UI
```bash
cd demo-legacy-modernization/generated-output/chat-ui
npm install
npx vite
# → Running at http://localhost:5173
```

### 3. Open the Demo
Navigate to http://localhost:5173 and follow the [Demo Script](DEMO-SCRIPT.md).

## Demo Script

See [DEMO-SCRIPT.md](DEMO-SCRIPT.md) for a 7-prompt guided walkthrough covering:
1. COBOL analysis → Chat tab
2. Data dictionary generation → Data Dictionary tab
3. Java entity generation → Code View tab
4. Business rule extraction → Rules tab
5. Architecture visualization → Architecture tab
6. HIPAA/PII analysis + live adjudication → Live Demo tab
7. Free-form Q&A with worked examples → Chat tab

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, @xyflow/react |
| Proxy | Node.js, Express, AWS SDK Bedrock Runtime |
| AI Model | Amazon Bedrock — Claude Sonnet 4 (`us.anthropic.claude-sonnet-4-20250514-v1:0`) |
| Backend | Java 21, Spring Boot 3, JPA/Hibernate |
| Agent | Amazon Bedrock AgentCore (Runtime, Memory, Gateway, Identity) |
| Database | Amazon Aurora PostgreSQL Serverless v2 |
| Infra | AWS CDK (TypeScript), Fargate, API Gateway, S3, CloudFront |
| Legacy | COBOL 85 (synthetic claims processing system) |

## File Structure

```
demo-legacy-modernization/
├── README.md                          # This file
├── DEMO-SCRIPT.md                     # Live demo walkthrough
├── PROJECT-SUMMARY.md                 # Detailed project summary
├── legacy-cobol/
│   ├── programs/CLMPROC.cbl           # Claims processing program (8 business rules)
│   └── copybooks/
│       ├── CLAIMREC.cpy               # Claim record (36 fields)
│       └── MEMBEREC.cpy               # Member eligibility (33 fields)
├── generated-output/
│   ├── openapi.yaml                   # OpenAPI 3.0 spec (claims + proxy endpoints)
│   ├── migration-mapping.md           # COBOL → Java → REST → Rule traceability
│   ├── architecture.drawio            # AWS architecture diagram (draw.io)
│   ├── data-dictionary/               # Generated data dictionaries (markdown)
│   ├── chat-ui/                       # React frontend (Vite + TypeScript + Tailwind)
│   │   ├── server/server.js           # Node.js Bedrock proxy server
│   │   └── src/components/            # Chat, DataDict, CodeView, Rules, Architecture, LiveDemo
│   ├── java-framework/                # Spring Boot backend
│   │   └── src/main/java/com/claims/
│   │       ├── model/                 # Claim.java, Member.java (JPA entities)
│   │       ├── service/               # ClaimAdjudicationService, AgentCoreClient
│   │       └── agent/tools/           # MCP tools (CobolParser, CodeGen, Diagram, SyntheticData)
│   └── infra/                         # AWS CDK stack (TypeScript)
└── .kiro/specs/                       # Kiro spec (requirements, design, tasks)
```

## AWS Services

| Service | Role |
|---------|------|
| Amazon Bedrock | Claude Sonnet 4 foundation model for COBOL analysis and code generation |
| AgentCore Runtime | Serverless microVM hosting for the GenAI agent |
| AgentCore Memory | Managed conversation persistence (short-term + long-term) |
| AgentCore Gateway | Unified MCP endpoint for agent tool discovery and invocation |
| AgentCore Identity | Agent-specific identities with IAM integration |
| Amazon API Gateway | REST API front door for Claims API |
| AWS Fargate (ECS) | Serverless containers for Spring Boot Claims API |
| Amazon Aurora PostgreSQL | Relational database for claims and member data |
| Amazon S3 | Static hosting for React frontend + artifact storage |
| Amazon CloudFront | CDN distribution for the React Chat UI |
| AWS CDK | Infrastructure as code for all resources |
