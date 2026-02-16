# Nova Operator

Nova Operator is an autonomous planning agent powered by Amazon Nova that converts a single user goal into an actionable weekly plan.

Instead of generating suggestions, the system produces structured outputs that can be followed immediately.

---

## What It Does

1. Understands a user goal
2. Asks one clarifying question
3. Generates a structured weekly plan
4. Produces concrete outputs:
   - schedule
   - outreach message
   - resource list
5. Adapts to user preferences

The goal is reducing decision fatigue, not increasing information.

---

## Architecture

User → Amazon Nova → Structured JSON → Tool Executor → Outputs

The model acts as a planning engine while the application handles execution.

---

## Example Output

```json
{
  "question": "What time do you prefer to start your day?",
  "tasks": [
    {"type":"schedule","title":"Deep work block"},
    {"type":"communication","title":"Send outreach message"},
    {"type":"resources","title":"Prepare weekly groceries"}
  ]
}
```
## Built With
- Python
- FastAPI
- Amazon Bedrock
- Amazon Nova Lite

---

## Status
Pending Bedrock activation — implementation begins once model invocation is enabled.
