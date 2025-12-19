# Lab 10: Azure AI Foundry & Prompt Flow

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will work with Azure AI Foundry (formerly Azure AI Studio) to create projects, build prompt flows, evaluate models, and deploy AI solutions.

**Learning Objectives:**
- Create AI Foundry hub and projects
- Build and test prompt flows
- Evaluate model performance
- Deploy flows as endpoints
- Use the AI Foundry SDK

**Exam Relevance:** Build generative AI solutions with Azure AI Foundry (15-20%)

---

## Scenario

**Contoso AI Team** is building a customer support assistant:

1. Create a reusable prompt flow for intent classification
2. Add a RAG component for knowledge retrieval
3. Evaluate response quality
4. Deploy as a managed endpoint

---

## Steps

### Part A: Create AI Foundry Resources

#### Via Azure Portal

1. Navigate to [Azure AI Foundry](https://ai.azure.com)
2. Click **"Create project"**
3. Configure:
   - **Project name:** `contoso-support-project`
   - **Hub:** Create new or select existing
   - **Region:** East US
4. Click **Create**

#### Via CLI

```bash
# Create AI Foundry hub (requires existing resource group)
az ml workspace create \
    --name "ai-foundry-hub" \
    --resource-group "rg-ai102-labs" \
    --kind hub \
    --location eastus

# Create project under hub
az ml workspace create \
    --name "contoso-support-project" \
    --resource-group "rg-ai102-labs" \
    --kind project \
    --hub-id "/subscriptions/{sub}/resourceGroups/rg-ai102-labs/providers/Microsoft.MachineLearningServices/workspaces/ai-foundry-hub"
```

### Part B: Deploy a Model

1. In AI Foundry, go to **Model catalog**
2. Select **gpt-4o**
3. Click **Deploy**
4. Configure:
   - **Deployment name:** `gpt-4o-deployment`
   - **Deployment type:** Standard
   - **TPM:** 50,000
5. Click **Deploy**

### Part C: Create Prompt Flow

#### In AI Foundry Portal

1. Navigate to **Prompt flow** in your project
2. Click **Create**
3. Select **Standard flow**
4. Name it: `customer-support-flow`

#### Flow Structure

```yaml
# flow.dag.yaml
inputs:
  customer_query:
    type: string
    default: "How do I reset my password?"

outputs:
  response:
    type: string
    reference: ${generate_response.output}

nodes:
  - name: classify_intent
    type: llm
    source:
      type: code
      path: classify_intent.jinja2
    inputs:
      deployment_name: gpt-4o-deployment
      query: ${inputs.customer_query}
    
  - name: generate_response
    type: llm
    source:
      type: code
      path: generate_response.jinja2
    inputs:
      deployment_name: gpt-4o-deployment
      query: ${inputs.customer_query}
      intent: ${classify_intent.output}
```

#### Prompt Templates

Create `classify_intent.jinja2`:
```jinja
system:
You are an intent classifier. Classify the customer query into one of these categories:
- password_reset
- billing_question
- technical_support
- general_inquiry

Respond with only the category name.

user:
Query: {{query}}

Intent:
```

Create `generate_response.jinja2`:
```jinja
system:
You are a helpful customer support assistant. Provide a clear, concise response based on the customer's intent.

Intent: {{intent}}

Guidelines:
- Be professional and friendly
- Provide step-by-step instructions when appropriate
- Offer to escalate if you cannot help

user:
{{query}}
```

### Part D: Test and Evaluate

#### Test the Flow

1. In Prompt flow editor, click **Run**
2. Enter test input: "I forgot my password and can't log in"
3. Review the output at each node

#### Create Evaluation

1. Go to **Evaluations**
2. Click **Create evaluation**
3. Select metrics:
   - Groundedness
   - Relevance
   - Coherence
4. Upload test dataset (JSON lines format):

```jsonl
{"customer_query": "How do I reset my password?", "expected_intent": "password_reset"}
{"customer_query": "Why was I charged twice?", "expected_intent": "billing_question"}
{"customer_query": "My app keeps crashing", "expected_intent": "technical_support"}
```

### Part E: Deploy as Endpoint

1. In Prompt flow, click **Deploy**
2. Configure:
   - **Endpoint name:** `support-assistant-endpoint`
   - **Deployment name:** `support-v1`
   - **VM size:** Standard_DS3_v2
   - **Instance count:** 1
3. Click **Deploy**

### Part F: Use the SDK

```python
from azure.ai.ml import MLClient
from azure.identity import DefaultAzureCredential

# Connect to project
ml_client = MLClient(
    credential=DefaultAzureCredential(),
    subscription_id="your-subscription",
    resource_group_name="rg-ai102-labs",
    workspace_name="contoso-support-project"
)

# Call deployed endpoint
import urllib.request
import json

def call_endpoint(query):
    url = "https://support-assistant-endpoint.eastus.inference.ml.azure.com/score"
    api_key = "your-endpoint-key"
    
    data = {"customer_query": query}
    body = json.dumps(data).encode('utf-8')
    
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {api_key}'
    }
    
    req = urllib.request.Request(url, body, headers)
    response = urllib.request.urlopen(req)
    
    return json.loads(response.read())

# Test
result = call_endpoint("How do I change my subscription plan?")
print(result)
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Deploy hub and project | ✅ |
| Deploy AI models | ✅ |
| Create prompt flows | ✅ |
| Evaluate models | ✅ |
| Deploy as endpoints | ✅ |

---

## Next Lab

[Lab 11: Building AI Agents →](lab-11-ai-agents.md)
