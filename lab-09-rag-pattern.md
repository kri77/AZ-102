# Lab 9: RAG Pattern Implementation

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will implement a Retrieval-Augmented Generation (RAG) solution combining Azure AI Search with Azure OpenAI to ground LLM responses in your own data.

**Learning Objectives:**
- Understand RAG architecture and components
- Create vector embeddings for documents
- Implement hybrid search (keyword + vector)
- Ground Azure OpenAI responses with retrieved context
- Evaluate retrieval quality

**Exam Relevance:** Implement RAG pattern (15-20% - Generative AI)

---

## Scenario

**Contoso Knowledge Base** needs an AI assistant that answers questions using internal documentation:

1. Employees ask questions about company policies
2. System retrieves relevant documents from knowledge base
3. LLM generates accurate answers grounded in retrieved content
4. Responses include source citations

---

## Architecture

```
User Query → Embedding → Vector Search → Retrieved Docs → LLM + Context → Response
                              ↓
                    Azure AI Search (Vector Index)
                              ↓
                    Azure OpenAI (GPT-4o)
```

---

## Steps

### Part A: Create Resources

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"

# You need: Azure OpenAI, Azure AI Search, Storage Account
# Reuse from previous labs or create new
```

### Part B: Create Vector-Enabled Search Index

```bash
SEARCH_ENDPOINT="https://your-search.search.windows.net"
ADMIN_KEY="your-admin-key"

# Create index with vector field
curl -X PUT "$SEARCH_ENDPOINT/indexes/knowledge-base?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "knowledge-base",
        "fields": [
            {"name": "id", "type": "Edm.String", "key": true},
            {"name": "title", "type": "Edm.String", "searchable": true},
            {"name": "content", "type": "Edm.String", "searchable": true},
            {"name": "category", "type": "Edm.String", "filterable": true, "facetable": true},
            {"name": "contentVector", "type": "Collection(Edm.Single)", "searchable": true, "vectorSearchDimensions": 1536, "vectorSearchProfileName": "vector-profile"}
        ],
        "vectorSearch": {
            "algorithms": [
                {"name": "hnsw-algo", "kind": "hnsw", "hnswParameters": {"m": 4, "efConstruction": 400, "efSearch": 500, "metric": "cosine"}}
            ],
            "profiles": [
                {"name": "vector-profile", "algorithmConfigurationName": "hnsw-algo"}
            ]
        }
    }'
```

### Part C: Build RAG Pipeline

Create `rag_pipeline.py`:

```python
import os
from dotenv import load_dotenv
from openai import AzureOpenAI
from azure.core.credentials import AzureKeyCredential
from azure.search.documents import SearchClient
from azure.search.documents.models import VectorizedQuery

load_dotenv()

class RAGPipeline:
    def __init__(self):
        # OpenAI client for embeddings and chat
        self.openai_client = AzureOpenAI(
            api_key=os.getenv("AZURE_OPENAI_KEY"),
            api_version="2024-08-01-preview",
            azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
        )
        
        # Search client
        self.search_client = SearchClient(
            endpoint=os.getenv("SEARCH_ENDPOINT"),
            index_name="knowledge-base",
            credential=AzureKeyCredential(os.getenv("SEARCH_ADMIN_KEY"))
        )
        
        self.embedding_model = "text-embedding-ada-002"
        self.chat_model = os.getenv("AZURE_OPENAI_DEPLOYMENT", "gpt-4o")
    
    def get_embedding(self, text):
        """Generate embedding for text."""
        response = self.openai_client.embeddings.create(
            model=self.embedding_model,
            input=text
        )
        return response.data[0].embedding
    
    def index_document(self, doc_id, title, content, category):
        """Index a document with its vector embedding."""
        embedding = self.get_embedding(content)
        
        document = {
            "id": doc_id,
            "title": title,
            "content": content,
            "category": category,
            "contentVector": embedding
        }
        
        self.search_client.upload_documents([document])
        print(f"Indexed: {title}")
    
    def hybrid_search(self, query, top_k=3):
        """Perform hybrid search (keyword + vector)."""
        query_embedding = self.get_embedding(query)
        
        vector_query = VectorizedQuery(
            vector=query_embedding,
            k_nearest_neighbors=top_k,
            fields="contentVector"
        )
        
        results = self.search_client.search(
            search_text=query,
            vector_queries=[vector_query],
            top=top_k,
            select=["id", "title", "content", "category"]
        )
        
        return list(results)
    
    def generate_response(self, query, context_docs):
        """Generate response using retrieved context."""
        # Build context from retrieved documents
        context = "\n\n".join([
            f"[{doc['title']}]\n{doc['content']}"
            for doc in context_docs
        ])
        
        system_prompt = """You are a helpful assistant that answers questions based on the provided context.
        
Rules:
- Only use information from the provided context
- If the context doesn't contain the answer, say "I don't have information about that in my knowledge base"
- Cite the source document when providing information
- Be concise and accurate"""
        
        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": f"Context:\n{context}\n\nQuestion: {query}"}
        ]
        
        response = self.openai_client.chat.completions.create(
            model=self.chat_model,
            messages=messages,
            temperature=0.3,
            max_tokens=500
        )
        
        return response.choices[0].message.content
    
    def ask(self, query):
        """End-to-end RAG query."""
        print(f"\nQuery: {query}")
        print("-" * 50)
        
        # Retrieve relevant documents
        docs = self.hybrid_search(query)
        
        print(f"Retrieved {len(docs)} documents:")
        for doc in docs:
            print(f"  - {doc['title']} (score: {doc['@search.score']:.2f})")
        
        # Generate response
        response = self.generate_response(query, docs)
        
        print(f"\nResponse:\n{response}")
        return response

def main():
    rag = RAGPipeline()
    
    # Index sample documents
    sample_docs = [
        ("1", "Vacation Policy", "Employees are entitled to 20 days of paid vacation per year. Vacation requests must be submitted 2 weeks in advance. Unused vacation days can be carried over up to 5 days.", "HR"),
        ("2", "Remote Work Policy", "Employees may work remotely up to 3 days per week. Remote work requires manager approval. Employees must be available during core hours 10am-3pm.", "HR"),
        ("3", "Expense Reimbursement", "Business expenses must be submitted within 30 days. Receipts are required for expenses over $25. Travel expenses require pre-approval for amounts over $500.", "Finance"),
        ("4", "IT Security Policy", "All devices must have encryption enabled. Passwords must be at least 12 characters. Two-factor authentication is required for all company systems.", "IT"),
    ]
    
    print("Indexing documents...")
    for doc in sample_docs:
        rag.index_document(*doc)
    
    print("\n" + "="*60)
    print("RAG DEMO")
    print("="*60)
    
    # Test queries
    queries = [
        "How many vacation days do I get?",
        "Can I work from home?",
        "What are the password requirements?",
        "What's the process for expense reports?"
    ]
    
    for query in queries:
        rag.ask(query)
        print("\n")

if __name__ == "__main__":
    main()
```

### Part D: Using Azure OpenAI "On Your Data"

You can also use the built-in "On Your Data" feature:

```python
def ask_with_data_sources(query):
    """Use Azure OpenAI's built-in data source integration."""
    client = AzureOpenAI(
        api_key=os.getenv("AZURE_OPENAI_KEY"),
        api_version="2024-08-01-preview",
        azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
    )
    
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": query}],
        extra_body={
            "data_sources": [{
                "type": "azure_search",
                "parameters": {
                    "endpoint": os.getenv("SEARCH_ENDPOINT"),
                    "index_name": "knowledge-base",
                    "authentication": {
                        "type": "api_key",
                        "key": os.getenv("SEARCH_ADMIN_KEY")
                    }
                }
            }]
        }
    )
    
    return response.choices[0].message.content
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Implement RAG pattern | ✅ |
| Ground models with data | ✅ |
| Create vector indexes | ✅ |
| Use Azure AI Search with OpenAI | ✅ |

---

## Next Lab

[Lab 10: Azure AI Foundry & Prompt Flow →](lab-10-ai-foundry.md)
