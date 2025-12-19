# Lab 11: Building AI Agents

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will create AI agents using Azure OpenAI Assistants API, implement tool calling, and explore multi-agent orchestration patterns.

**Learning Objectives:**
- Create Azure OpenAI Assistants
- Implement function calling / tools
- Use Code Interpreter and File Search
- Understand agent orchestration patterns

**Exam Relevance:** Implement agentic solutions (5-10%)

---

## Scenario

**Contoso AI Assistant** needs agents that can:

1. Answer questions using company documents (File Search)
2. Perform calculations and data analysis (Code Interpreter)
3. Execute business actions via function calling

---

## Steps

### Part A: Create an Assistant with Code Interpreter

```python
import os
from openai import AzureOpenAI
from dotenv import load_dotenv

load_dotenv()

client = AzureOpenAI(
    api_key=os.getenv("AZURE_OPENAI_KEY"),
    api_version="2024-08-01-preview",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
)

# Create assistant with code interpreter
assistant = client.beta.assistants.create(
    name="Data Analyst",
    instructions="""You are a data analyst assistant. 
    Use Code Interpreter to analyze data, create visualizations, and perform calculations.
    Always explain your analysis clearly.""",
    model="gpt-4o",
    tools=[{"type": "code_interpreter"}]
)

print(f"Assistant created: {assistant.id}")

# Create a thread
thread = client.beta.threads.create()

# Add a message
message = client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="Calculate the compound interest on $10,000 at 5% annual rate over 10 years, compounded monthly. Show me the growth curve."
)

# Run the assistant
run = client.beta.threads.runs.create_and_poll(
    thread_id=thread.id,
    assistant_id=assistant.id
)

# Get messages
if run.status == "completed":
    messages = client.beta.threads.messages.list(thread_id=thread.id)
    for msg in messages.data:
        if msg.role == "assistant":
            for content in msg.content:
                if content.type == "text":
                    print(content.text.value)
```

### Part B: Implement Function Calling

```python
import json

# Define tools (functions the assistant can call)
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_customer_info",
            "description": "Get customer information by customer ID",
            "parameters": {
                "type": "object",
                "properties": {
                    "customer_id": {
                        "type": "string",
                        "description": "The unique customer identifier"
                    }
                },
                "required": ["customer_id"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "create_support_ticket",
            "description": "Create a support ticket for a customer issue",
            "parameters": {
                "type": "object",
                "properties": {
                    "customer_id": {"type": "string"},
                    "issue_type": {"type": "string", "enum": ["billing", "technical", "general"]},
                    "description": {"type": "string"},
                    "priority": {"type": "string", "enum": ["low", "medium", "high"]}
                },
                "required": ["customer_id", "issue_type", "description"]
            }
        }
    }
]

# Mock function implementations
def get_customer_info(customer_id):
    customers = {
        "C001": {"name": "John Doe", "email": "john@example.com", "plan": "Premium"},
        "C002": {"name": "Jane Smith", "email": "jane@example.com", "plan": "Basic"}
    }
    return customers.get(customer_id, {"error": "Customer not found"})

def create_support_ticket(customer_id, issue_type, description, priority="medium"):
    ticket_id = f"TKT-{hash(customer_id + description) % 10000:04d}"
    return {"ticket_id": ticket_id, "status": "created", "customer_id": customer_id}

# Create assistant with function calling
assistant = client.beta.assistants.create(
    name="Support Agent",
    instructions="You are a customer support agent. Use the available tools to help customers.",
    model="gpt-4o",
    tools=tools
)

# Handle tool calls
def process_tool_calls(run, thread_id):
    while run.status == "requires_action":
        tool_outputs = []
        
        for tool_call in run.required_action.submit_tool_outputs.tool_calls:
            function_name = tool_call.function.name
            arguments = json.loads(tool_call.function.arguments)
            
            if function_name == "get_customer_info":
                result = get_customer_info(arguments["customer_id"])
            elif function_name == "create_support_ticket":
                result = create_support_ticket(**arguments)
            else:
                result = {"error": "Unknown function"}
            
            tool_outputs.append({
                "tool_call_id": tool_call.id,
                "output": json.dumps(result)
            })
        
        run = client.beta.threads.runs.submit_tool_outputs_and_poll(
            thread_id=thread_id,
            run_id=run.id,
            tool_outputs=tool_outputs
        )
    
    return run

# Test the agent
thread = client.beta.threads.create()
client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="Look up customer C001 and create a high priority billing ticket because they were charged twice."
)

run = client.beta.threads.runs.create_and_poll(
    thread_id=thread.id,
    assistant_id=assistant.id
)

run = process_tool_calls(run, thread.id)

# Get response
messages = client.beta.threads.messages.list(thread_id=thread.id)
for msg in messages.data:
    if msg.role == "assistant":
        print(msg.content[0].text.value)
```

### Part C: File Search Assistant

```python
# Upload a file for the assistant
file = client.files.create(
    file=open("company_policies.pdf", "rb"),
    purpose="assistants"
)

# Create vector store
vector_store = client.beta.vector_stores.create(name="Company Docs")

# Add file to vector store
client.beta.vector_stores.files.create(
    vector_store_id=vector_store.id,
    file_id=file.id
)

# Create assistant with file search
assistant = client.beta.assistants.create(
    name="Policy Expert",
    instructions="Answer questions about company policies using the uploaded documents.",
    model="gpt-4o",
    tools=[{"type": "file_search"}],
    tool_resources={"file_search": {"vector_store_ids": [vector_store.id]}}
)

# Query the assistant
thread = client.beta.threads.create()
client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="What is the vacation policy?"
)

run = client.beta.threads.runs.create_and_poll(
    thread_id=thread.id,
    assistant_id=assistant.id
)

messages = client.beta.threads.messages.list(thread_id=thread.id)
print(messages.data[0].content[0].text.value)
```

---

## Agent Architecture Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Single Agent | One assistant handles all tasks | Simple Q&A |
| Router Agent | Classifies and routes to specialists | Multi-domain support |
| Multi-Agent | Multiple agents collaborate | Complex workflows |
| Human-in-Loop | Agent requests human approval | High-stakes decisions |

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Create agents | ✅ |
| Implement tools/functions | ✅ |
| Use Code Interpreter | ✅ |
| Use File Search | ✅ |
| Agent orchestration | ✅ |

---

## Next Lab

[Lab 12: Custom Vision Models →](lab-12-custom-vision.md)
