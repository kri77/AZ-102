# Lab 8: Document Intelligence

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will use Azure AI Document Intelligence to extract structured data from documents using prebuilt and custom models.

**Learning Objectives:**
- Use prebuilt models (invoices, receipts, IDs)
- Train custom document models
- Create composed models
- Extract tables, entities, and key-value pairs

**Exam Relevance:** Implement document intelligence solutions (15-20%)

---

## Scenario

**Contoso Finance** needs to automate document processing:

1. **Invoice Processing:** Extract vendor, amount, line items
2. **Receipt Scanning:** Capture expenses automatically
3. **ID Verification:** Extract information from identity documents
4. **Custom Forms:** Process proprietary application forms

---

## Steps

### Part A: Create Document Intelligence Resource

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
DOC_INTEL_NAME="doc-intel-$RANDOM"

az cognitiveservices account create \
    --name $DOC_INTEL_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind FormRecognizer \
    --sku S0 \
    --location $LOCATION \
    --yes

DOC_INTEL_ENDPOINT=$(az cognitiveservices account show --name $DOC_INTEL_NAME --resource-group $RESOURCE_GROUP --query "properties.endpoint" -o tsv)
DOC_INTEL_KEY=$(az cognitiveservices account keys list --name $DOC_INTEL_NAME --resource-group $RESOURCE_GROUP --query "key1" -o tsv)
```

### Part B: Analyze with Prebuilt Models

#### Invoice Analysis

```bash
# Analyze invoice from URL
curl -X POST "$DOC_INTEL_ENDPOINT/documentintelligence/documentModels/prebuilt-invoice:analyze?api-version=2024-07-31-preview" \
    -H "Ocp-Apim-Subscription-Key: $DOC_INTEL_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "urlSource": "https://raw.githubusercontent.com/Azure-Samples/cognitive-services-REST-api-samples/master/curl/form-recognizer/sample-invoice.pdf"
    }'
```

### Part C: Python Implementation

```bash
pip install azure-ai-documentintelligence python-dotenv
```

Create `document_processor.py`:

```python
import os
from dotenv import load_dotenv
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.ai.documentintelligence.models import AnalyzeDocumentRequest
from azure.core.credentials import AzureKeyCredential

load_dotenv()

def create_client():
    return DocumentIntelligenceClient(
        endpoint=os.getenv("DOC_INTEL_ENDPOINT"),
        credential=AzureKeyCredential(os.getenv("DOC_INTEL_KEY"))
    )

def analyze_invoice(url):
    """Extract data from invoice."""
    client = create_client()
    
    poller = client.begin_analyze_document(
        "prebuilt-invoice",
        AnalyzeDocumentRequest(url_source=url)
    )
    result = poller.result()
    
    for doc in result.documents:
        print("=== Invoice Analysis ===")
        
        if doc.fields.get("VendorName"):
            print(f"Vendor: {doc.fields['VendorName'].content}")
        if doc.fields.get("InvoiceTotal"):
            print(f"Total: {doc.fields['InvoiceTotal'].content}")
        if doc.fields.get("InvoiceDate"):
            print(f"Date: {doc.fields['InvoiceDate'].content}")
        
        # Line items
        if doc.fields.get("Items"):
            print("\nLine Items:")
            for item in doc.fields["Items"].value:
                desc = item.value.get("Description", {}).content if item.value.get("Description") else "N/A"
                amount = item.value.get("Amount", {}).content if item.value.get("Amount") else "N/A"
                print(f"  - {desc}: {amount}")

def analyze_receipt(url):
    """Extract data from receipt."""
    client = create_client()
    
    poller = client.begin_analyze_document(
        "prebuilt-receipt",
        AnalyzeDocumentRequest(url_source=url)
    )
    result = poller.result()
    
    for doc in result.documents:
        print("=== Receipt Analysis ===")
        if doc.fields.get("MerchantName"):
            print(f"Merchant: {doc.fields['MerchantName'].content}")
        if doc.fields.get("Total"):
            print(f"Total: {doc.fields['Total'].content}")

def analyze_id(url):
    """Extract data from ID document."""
    client = create_client()
    
    poller = client.begin_analyze_document(
        "prebuilt-idDocument",
        AnalyzeDocumentRequest(url_source=url)
    )
    result = poller.result()
    
    for doc in result.documents:
        print("=== ID Document Analysis ===")
        fields_to_extract = ["FirstName", "LastName", "DateOfBirth", "DocumentNumber"]
        for field in fields_to_extract:
            if doc.fields.get(field):
                print(f"{field}: {doc.fields[field].content}")

def extract_layout(url):
    """Extract general layout (tables, text)."""
    client = create_client()
    
    poller = client.begin_analyze_document(
        "prebuilt-layout",
        AnalyzeDocumentRequest(url_source=url)
    )
    result = poller.result()
    
    print("=== Layout Analysis ===")
    print(f"Pages: {len(result.pages)}")
    print(f"Tables: {len(result.tables) if result.tables else 0}")
    
    # Print table data
    if result.tables:
        for i, table in enumerate(result.tables):
            print(f"\nTable {i+1}: {table.row_count} rows x {table.column_count} columns")

if __name__ == "__main__":
    # Sample invoice URL
    invoice_url = "https://raw.githubusercontent.com/Azure-Samples/cognitive-services-REST-api-samples/master/curl/form-recognizer/sample-invoice.pdf"
    
    print("\n" + "="*50)
    analyze_invoice(invoice_url)
```

### Part D: Document Intelligence Studio

1. Navigate to [Document Intelligence Studio](https://documentintelligence.ai.azure.com/)
2. Connect your resource
3. Try different prebuilt models with sample documents
4. Explore custom model training workflow

---

## Prebuilt Models Reference

| Model | Use Case | Key Fields |
|-------|----------|------------|
| `prebuilt-invoice` | Invoices | VendorName, Total, Items |
| `prebuilt-receipt` | Receipts | MerchantName, Total, Items |
| `prebuilt-idDocument` | IDs, Passports | Name, DOB, DocumentNumber |
| `prebuilt-businessCard` | Business cards | Name, Company, Phone |
| `prebuilt-layout` | General documents | Tables, Text, Structure |
| `prebuilt-read` | OCR | Text extraction |

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Use prebuilt models | ✅ |
| Extract data from documents | ✅ |
| Work with tables | ✅ |
| Understand model selection | ✅ |

---

## Next Lab

[Lab 9: RAG Pattern Implementation →](../advanced/lab-09-rag-pattern.md)
