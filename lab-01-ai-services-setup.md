# Lab 1: Azure AI Services Setup & Authentication

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will provision Azure AI Services resources, configure multiple authentication methods, integrate with Azure Key Vault for secure secret management, and test API calls using both REST and SDK approaches. This foundational lab establishes the infrastructure you'll use throughout your certification preparation.

**Learning Objectives:**
- Create and configure Azure AI Services (multi-service resource)
- Understand the difference between multi-service and single-service resources
- Implement key-based and managed identity authentication
- Integrate with Azure Key Vault for secret management
- Test APIs using REST and Python SDK

**Exam Relevance:** Plan and manage an Azure AI solution (20-25%)

---

## Scenario

You are a solution architect at **Contoso Ltd.** tasked with setting up the AI infrastructure for a new customer service automation project. Your requirements are:

1. Deploy Azure AI Services with enterprise-grade security
2. Implement managed identity authentication (no keys in code)
3. Store secrets in Azure Key Vault for compliance
4. Support multiple AI capabilities (text analytics, vision, speech)
5. Establish monitoring and cost management practices

The solution must follow Azure best practices for security and be ready for production deployment.

---

## Prerequisites

- Azure subscription with Contributor access
- Azure CLI installed (`az --version`)
- Python 3.9+ installed
- VS Code with Azure and Python extensions

---

## Steps

### Part A: Create Resource Group and AI Services

**Objective:** Deploy a multi-service Azure AI resource

#### Step 1: Create Resource Group

```bash
# Login to Azure
az login

# Set variables
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
AI_SERVICE_NAME="ai102-services-$RANDOM"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION
```

#### Step 2: Create Azure AI Services (Multi-Service)

```bash
# Create the AI Services resource
az cognitiveservices account create \
    --name $AI_SERVICE_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind CognitiveServices \
    --sku S0 \
    --location $LOCATION \
    --yes

# Get the endpoint
az cognitiveservices account show \
    --name $AI_SERVICE_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "properties.endpoint" -o tsv

# Get the keys
az cognitiveservices account keys list \
    --name $AI_SERVICE_NAME \
    --resource-group $RESOURCE_GROUP
```

#### Step 3: Verify in Azure Portal

1. Navigate to [Azure Portal](https://portal.azure.com)
2. Go to your resource group `rg-ai102-labs`
3. Click on your AI Services resource
4. Navigate to **Keys and Endpoint**
5. Note down:
   - **Endpoint URL**
   - **Key 1** (for testing)

---

### Part B: Test with REST API

**Objective:** Verify the service works using direct REST calls

#### Step 1: Test Language Detection

Using **curl**:

```bash
# Set your values
ENDPOINT="https://your-endpoint.cognitiveservices.azure.com"
API_KEY="your-api-key"

# Test language detection
curl -X POST "$ENDPOINT/text/analytics/v3.1/languages" \
    -H "Ocp-Apim-Subscription-Key: $API_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "documents": [
            {"id": "1", "text": "Hello, how are you today?"},
            {"id": "2", "text": "Bonjour, comment allez-vous?"},
            {"id": "3", "text": "Hola, ¿cómo estás?"}
        ]
    }'
```

**Expected Response:**
```json
{
    "documents": [
        {"id": "1", "detectedLanguage": {"name": "English", "iso6391Name": "en", "confidenceScore": 1.0}},
        {"id": "2", "detectedLanguage": {"name": "French", "iso6391Name": "fr", "confidenceScore": 1.0}},
        {"id": "3", "detectedLanguage": {"name": "Spanish", "iso6391Name": "es", "confidenceScore": 1.0}}
    ]
}
```

#### Step 2: Test Sentiment Analysis

```bash
curl -X POST "$ENDPOINT/text/analytics/v3.1/sentiment" \
    -H "Ocp-Apim-Subscription-Key: $API_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "documents": [
            {"id": "1", "language": "en", "text": "I love this product! It works perfectly."},
            {"id": "2", "language": "en", "text": "This is the worst experience ever. Very disappointed."},
            {"id": "3", "language": "en", "text": "The item arrived on time."}
        ]
    }'
```

---

### Part C: Configure Azure Key Vault

**Objective:** Store secrets securely in Key Vault

#### Step 1: Create Key Vault

```bash
KEY_VAULT_NAME="kv-ai102-$RANDOM"

# Create Key Vault
az keyvault create \
    --name $KEY_VAULT_NAME \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --enable-rbac-authorization false

# Store the AI Services key
az keyvault secret set \
    --vault-name $KEY_VAULT_NAME \
    --name "ai-services-key" \
    --value "$(az cognitiveservices account keys list --name $AI_SERVICE_NAME --resource-group $RESOURCE_GROUP --query 'key1' -o tsv)"

# Store the endpoint
az keyvault secret set \
    --vault-name $KEY_VAULT_NAME \
    --name "ai-services-endpoint" \
    --value "$(az cognitiveservices account show --name $AI_SERVICE_NAME --resource-group $RESOURCE_GROUP --query 'properties.endpoint' -o tsv)"
```

#### Step 2: Verify Secrets

```bash
# List secrets
az keyvault secret list --vault-name $KEY_VAULT_NAME -o table

# Retrieve a secret
az keyvault secret show --vault-name $KEY_VAULT_NAME --name "ai-services-key" --query "value" -o tsv
```

---

### Part D: Enable Managed Identity

**Objective:** Configure passwordless authentication

#### Step 1: Enable System-Assigned Managed Identity

```bash
# Enable managed identity on AI Services
az cognitiveservices account identity assign \
    --name $AI_SERVICE_NAME \
    --resource-group $RESOURCE_GROUP

# Get the principal ID
PRINCIPAL_ID=$(az cognitiveservices account show \
    --name $AI_SERVICE_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "identity.principalId" -o tsv)

echo "Principal ID: $PRINCIPAL_ID"
```

#### Step 2: Grant Key Vault Access

```bash
# Set access policy for the managed identity
az keyvault set-policy \
    --name $KEY_VAULT_NAME \
    --object-id $PRINCIPAL_ID \
    --secret-permissions get list
```

---

### Part E: Test with Python SDK

**Objective:** Build a Python application using the SDK

#### Step 1: Set Up Python Environment

```bash
# Create project directory
mkdir ai-services-lab && cd ai-services-lab

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install required packages
pip install azure-ai-textanalytics azure-identity azure-keyvault-secrets python-dotenv
```

#### Step 2: Create Configuration File

Create `.env` file:

```env
AZURE_AI_ENDPOINT=https://your-endpoint.cognitiveservices.azure.com
AZURE_AI_KEY=your-key-here
KEY_VAULT_NAME=your-keyvault-name
```

#### Step 3: Create the Application

Create `analyze_text.py`:

```python
import os
from dotenv import load_dotenv
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

load_dotenv()

def get_credentials_from_keyvault():
    """Retrieve credentials from Azure Key Vault."""
    credential = DefaultAzureCredential()
    vault_url = f"https://{os.getenv('KEY_VAULT_NAME')}.vault.azure.net"
    secret_client = SecretClient(vault_url=vault_url, credential=credential)
    
    endpoint = secret_client.get_secret("ai-services-endpoint").value
    key = secret_client.get_secret("ai-services-key").value
    
    return endpoint, key

def create_client_with_key():
    """Create client using API key authentication."""
    endpoint = os.getenv("AZURE_AI_ENDPOINT")
    key = os.getenv("AZURE_AI_KEY")
    return TextAnalyticsClient(endpoint=endpoint, credential=AzureKeyCredential(key))

def create_client_with_managed_identity():
    """Create client using managed identity (for Azure-hosted apps)."""
    endpoint = os.getenv("AZURE_AI_ENDPOINT")
    credential = DefaultAzureCredential()
    return TextAnalyticsClient(endpoint=endpoint, credential=credential)

def analyze_documents(client):
    """Analyze sample documents."""
    documents = [
        "I absolutely love this new feature! It's amazing and works perfectly.",
        "The service was terrible. I waited for hours and nobody helped me.",
        "The package arrived yesterday. It contained the items I ordered.",
        "Azure AI services provide powerful capabilities for developers."
    ]
    
    # Language Detection
    print("\n=== Language Detection ===")
    response = client.detect_language(documents=documents)
    for idx, doc in enumerate(response):
        if not doc.is_error:
            print(f"Document {idx+1}: {doc.primary_language.name} (confidence: {doc.primary_language.confidence_score:.2f})")
    
    # Sentiment Analysis
    print("\n=== Sentiment Analysis ===")
    response = client.analyze_sentiment(documents=documents)
    for idx, doc in enumerate(response):
        if not doc.is_error:
            print(f"Document {idx+1}: {doc.sentiment} (positive: {doc.confidence_scores.positive:.2f}, negative: {doc.confidence_scores.negative:.2f})")
    
    # Key Phrase Extraction
    print("\n=== Key Phrases ===")
    response = client.extract_key_phrases(documents=documents)
    for idx, doc in enumerate(response):
        if not doc.is_error:
            print(f"Document {idx+1}: {', '.join(doc.key_phrases)}")
    
    # Named Entity Recognition
    print("\n=== Named Entities ===")
    response = client.recognize_entities(documents=documents)
    for idx, doc in enumerate(response):
        if not doc.is_error:
            entities = [(e.text, e.category) for e in doc.entities]
            print(f"Document {idx+1}: {entities}")

if __name__ == "__main__":
    print("Testing with API Key authentication...")
    client = create_client_with_key()
    analyze_documents(client)
```

#### Step 4: Run and Test

```bash
python analyze_text.py
```

---

## Validation

Verify your lab completion by checking:

- [ ] AI Services resource created and accessible
- [ ] REST API calls return successful responses
- [ ] Key Vault contains both secrets
- [ ] Managed identity is enabled
- [ ] Python SDK successfully analyzes text
- [ ] All four text analytics features work (language, sentiment, key phrases, entities)

---

## Cleanup

To avoid ongoing charges, delete the resources:

```bash
# Delete the entire resource group (removes all resources)
az group delete --name $RESOURCE_GROUP --yes --no-wait
```

Or keep resources for future labs and delete later.

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Create Azure AI resources | ✅ |
| Configure authentication methods | ✅ |
| Manage keys and endpoints | ✅ |
| Use Azure Key Vault integration | ✅ |
| Implement managed identity | ✅ |
| Use REST APIs | ✅ |
| Use Python SDK | ✅ |

---

## Next Lab

[Lab 2: Content Safety & Responsible AI →](lab-02-content-safety.md)
