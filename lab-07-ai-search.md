# Lab 7: Azure AI Search Fundamentals

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will create an Azure AI Search service, build a search index, configure data sources and indexers, and learn query syntax. This covers fundamental search capabilities; advanced skillsets are covered in the advanced labs.

**Learning Objectives:**
- Provision Azure AI Search service
- Create indexes with proper field definitions
- Configure data sources and indexers
- Write queries using simple and full Lucene syntax
- Implement filtering, faceting, and sorting

**Exam Relevance:** Implement knowledge mining solutions (15-20%)

---

## Scenario

**Contoso Legal** needs a document search solution for their case files:

1. **Full-Text Search:** Search across thousands of legal documents
2. **Filtering:** Filter by case type, date, attorney
3. **Faceted Navigation:** Browse by category
4. **Relevance:** Return the most relevant results first

---

## Steps

### Part A: Create Azure AI Search Service

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
SEARCH_NAME="search-lab-$RANDOM"

# Create Search service (Free tier for lab)
az search service create \
    --name $SEARCH_NAME \
    --resource-group $RESOURCE_GROUP \
    --sku Free \
    --location $LOCATION

# Get admin key
az search admin-key show \
    --service-name $SEARCH_NAME \
    --resource-group $RESOURCE_GROUP

# Get query key
az search query-key list \
    --service-name $SEARCH_NAME \
    --resource-group $RESOURCE_GROUP
```

### Part B: Create Storage and Upload Sample Data

```bash
STORAGE_NAME="searchdata$RANDOM"

# Create storage account
az storage account create \
    --name $STORAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --sku Standard_LRS

# Get connection string
CONNECTION_STRING=$(az storage account show-connection-string \
    --name $STORAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --query connectionString -o tsv)

# Create container
az storage container create \
    --name "documents" \
    --connection-string "$CONNECTION_STRING"
```

Create sample documents (`sample_docs.json`):

```json
[
    {
        "id": "1",
        "title": "Contract Agreement - Acme Corp",
        "content": "This agreement is entered into between Contoso Legal and Acme Corporation for legal services...",
        "category": "Contract",
        "attorney": "John Smith",
        "date": "2024-01-15",
        "tags": ["corporate", "services"]
    },
    {
        "id": "2", 
        "title": "Litigation Brief - Johnson vs State",
        "content": "Legal brief submitted on behalf of the defendant in the case of Johnson versus State...",
        "category": "Litigation",
        "attorney": "Sarah Johnson",
        "date": "2024-02-20",
        "tags": ["criminal", "defense"]
    },
    {
        "id": "3",
        "title": "Patent Application - Tech Innovation",
        "content": "Patent application for innovative technology solution in artificial intelligence...",
        "category": "Intellectual Property",
        "attorney": "Michael Chen",
        "date": "2024-03-10",
        "tags": ["patent", "technology", "AI"]
    }
]
```

### Part C: Create Index via REST API

```bash
SEARCH_ENDPOINT="https://$SEARCH_NAME.search.windows.net"
ADMIN_KEY="your-admin-key"

# Create index
curl -X PUT "$SEARCH_ENDPOINT/indexes/legal-documents?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "legal-documents",
        "fields": [
            {"name": "id", "type": "Edm.String", "key": true, "filterable": true},
            {"name": "title", "type": "Edm.String", "searchable": true, "filterable": true, "sortable": true},
            {"name": "content", "type": "Edm.String", "searchable": true, "analyzer": "en.microsoft"},
            {"name": "category", "type": "Edm.String", "searchable": true, "filterable": true, "facetable": true},
            {"name": "attorney", "type": "Edm.String", "searchable": true, "filterable": true, "facetable": true},
            {"name": "date", "type": "Edm.DateTimeOffset", "filterable": true, "sortable": true},
            {"name": "tags", "type": "Collection(Edm.String)", "searchable": true, "filterable": true, "facetable": true}
        ]
    }'
```

### Part D: Upload Documents

```bash
# Upload documents to index
curl -X POST "$SEARCH_ENDPOINT/indexes/legal-documents/docs/index?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "value": [
            {
                "@search.action": "upload",
                "id": "1",
                "title": "Contract Agreement - Acme Corp",
                "content": "This agreement is entered into between Contoso Legal and Acme Corporation...",
                "category": "Contract",
                "attorney": "John Smith",
                "date": "2024-01-15T00:00:00Z",
                "tags": ["corporate", "services"]
            },
            {
                "@search.action": "upload",
                "id": "2",
                "title": "Litigation Brief - Johnson vs State",
                "content": "Legal brief submitted on behalf of the defendant...",
                "category": "Litigation",
                "attorney": "Sarah Johnson",
                "date": "2024-02-20T00:00:00Z",
                "tags": ["criminal", "defense"]
            },
            {
                "@search.action": "upload",
                "id": "3",
                "title": "Patent Application - Tech Innovation",
                "content": "Patent application for innovative AI technology...",
                "category": "Intellectual Property",
                "attorney": "Michael Chen",
                "date": "2024-03-10T00:00:00Z",
                "tags": ["patent", "technology", "AI"]
            }
        ]
    }'
```

### Part E: Query the Index

#### Simple Search
```bash
# Search for "agreement"
curl -X GET "$SEARCH_ENDPOINT/indexes/legal-documents/docs?api-version=2024-07-01&search=agreement" \
    -H "api-key: $ADMIN_KEY"
```

#### Search with Filter
```bash
# Filter by category
curl -X GET "$SEARCH_ENDPOINT/indexes/legal-documents/docs?api-version=2024-07-01&search=*&\$filter=category eq 'Contract'" \
    -H "api-key: $ADMIN_KEY"
```

#### Faceted Search
```bash
# Get facets for category and attorney
curl -X GET "$SEARCH_ENDPOINT/indexes/legal-documents/docs?api-version=2024-07-01&search=*&facet=category&facet=attorney" \
    -H "api-key: $ADMIN_KEY"
```

### Part F: Python Search Client

Create `search_client.py`:

```python
import os
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.search.documents import SearchClient
from azure.search.documents.indexes import SearchIndexClient

load_dotenv()

def create_search_client():
    endpoint = os.getenv("SEARCH_ENDPOINT")
    key = os.getenv("SEARCH_ADMIN_KEY")
    return SearchClient(endpoint, "legal-documents", AzureKeyCredential(key))

def search_documents(query, filters=None, facets=None):
    client = create_search_client()
    
    results = client.search(
        search_text=query,
        filter=filters,
        facets=facets,
        include_total_count=True
    )
    
    print(f"Found {results.get_count()} documents")
    
    for result in results:
        print(f"\n{result['title']} (Score: {result['@search.score']:.2f})")
        print(f"  Category: {result['category']}")
        print(f"  Attorney: {result['attorney']}")
    
    return results

if __name__ == "__main__":
    # Simple search
    print("=== Searching for 'agreement' ===")
    search_documents("agreement")
    
    # Filtered search
    print("\n=== Contracts only ===")
    search_documents("*", filters="category eq 'Contract'")
    
    # Faceted search
    print("\n=== With facets ===")
    search_documents("*", facets=["category", "attorney"])
```

---

## Query Syntax Reference

| Query Type | Example |
|------------|---------|
| Simple | `search=legal services` |
| Phrase | `search="patent application"` |
| Wildcard | `search=tech*` |
| Filter | `$filter=category eq 'Contract'` |
| Facet | `facet=category,count:10` |
| Sort | `$orderby=date desc` |
| Select | `$select=title,category` |
| Top | `$top=10` |

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Create search index | ✅ |
| Define field attributes | ✅ |
| Query with filters | ✅ |
| Implement facets | ✅ |
| Use sorting | ✅ |

---

## Next Lab

[Lab 8: Document Intelligence →](lab-08-document-intelligence.md)
