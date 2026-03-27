# Live Demo Script: Legacy COBOL → Java Modernization

> Type these prompts into the Chat tab at http://localhost:5173/
> After each response, switch to the tab indicated.

---

## Setup
1. Start proxy: `cd chat-ui/server && node server.js`
2. Start UI: `cd chat-ui && npx vite`
3. Open http://localhost:5173/

---

## Prompt 1 → Stay on Chat tab
```
Analyze CLMPROC.cbl and explain the claim adjudication flow with all business rules
```

## Prompt 2 → Switch to Data Dictionary tab
```
Generate a data dictionary from CLAIMREC.cpy and MEMBEREC.cpy with PIC clauses, Java types, and PII classification
```

## Prompt 3 → Switch to Code View tab
```
Generate Spring Boot JPA entities from the COBOL copybooks targeting Aurora PostgreSQL
```

## Prompt 4 → Switch to Rules tab
```
Extract all 8 business rules from CLMPROC.cbl and show the COBOL to Java method mapping
```

## Prompt 5 → Switch to Architecture tab
```
Show the AWS solution architecture with AgentCore, Bedrock, Fargate, and Aurora
```

## Prompt 6 → Switch to Live Demo tab
```
Walk me through how a $1,500 in-network PCP office visit gets adjudicated for a PPO member with $500 remaining deductible, $30 copay, and 20% coinsurance
```
Then switch to Live Demo tab — the form is pre-populated with similar values. Click "Adjudicate Claim" to see the payment waterfall. Try changing network status to "Out-of-Network" and adjudicate again to compare.

---

## Closing
| What the Agent Did | Traditional Approach | Time |
|---|---|---|
| Code analysis | 2-3 weeks with SMEs | Seconds |
| Data dictionary + HIPAA | 1-2 weeks | Seconds |
| Java domain model | 1-2 sprints | Seconds |
| Business rule extraction | 3-4 weeks | Seconds |
| Architecture + CDK | 3-4 sprints | Seconds |

> "Every artifact is a starting point your team reviews and owns. The AI agent runs on AgentCore — managed, observable, production-ready."
