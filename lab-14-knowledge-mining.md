# Lab 14: Knowledge Mining with Skillsets

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will build an AI enrichment pipeline using Azure AI Search skillsets to extract insights from documents using OCR, entity recognition, key phrase extraction, and custom skills.

**Learning Objectives:**
- Create AI enrichment pipelines
- Configure built-in cognitive skills
- Create custom skills with Azure Functions
- Project enriched data to knowledge stores

**Exam Relevance:** Implement knowledge mining solutions (15-20%)

---

## Scenario

**Contoso Research** has thousands of research papers and needs to:

1. Extract text from PDFs and images (OCR)
2. Identify key entities (people, organizations, locations)
3. Extract key phrases and topics
4. Enable semantic search across all documents

---

## Steps

### Part A: Set Up Resources

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
STORAGE_NAME="knowledgemining$RANDOM"
SEARCH_NAME="search-km-$RANDOM"
AI_SERVICE_NAME="ai-services-km-$RANDOM"

# Create resources
az storage account create --name $STORAGE_NAME --resource-group $RESOURCE_GROUP --location $LOCATION --sku Standard_LRS
az storage container create --name "documents" --account-name $STORAGE_NAME
az search service create --name $SEARCH_NAME --resource-group $RESOURCE_GROUP --sku Standard --location $LOCATION
az cognitiveservices account create --name $AI_SERVICE_NAME --resource-group $RESOURCE_GROUP --kind CognitiveServices --sku S0 --location $LOCATION --yes
```

### Part B: Create Data Source

```bash
SEARCH_ENDPOINT="https://$SEARCH_NAME.search.windows.net"
ADMIN_KEY="your-admin-key"

curl -X PUT "$SEARCH_ENDPOINT/datasources/research-docs?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "research-docs",
        "type": "azureblob",
        "credentials": {"connectionString": "YOUR_STORAGE_CONNECTION"},
        "container": {"name": "documents"}
    }'
```

### Part C: Create Skillset with AI Enrichment

```bash
curl -X PUT "$SEARCH_ENDPOINT/skillsets/research-skillset?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "research-skillset",
        "cognitiveServices": {
            "@odata.type": "#Microsoft.Azure.Search.CognitiveServicesByKey",
            "key": "YOUR_AI_SERVICES_KEY"
        },
        "skills": [
            {
                "@odata.type": "#Microsoft.Skills.Vision.OcrSkill",
                "name": "ocr",
                "context": "/document/normalized_images/*",
                "inputs": [{"name": "image", "source": "/document/normalized_images/*"}],
                "outputs": [{"name": "text", "targetName": "text"}]
            },
            {
                "@odata.type": "#Microsoft.Skills.Text.MergeSkill",
                "name": "merge",
                "context": "/document",
                "inputs": [
                    {"name": "text", "source": "/document/content"},
                    {"name": "itemsToInsert", "source": "/document/normalized_images/*/text"}
                ],
                "outputs": [{"name": "mergedText", "targetName": "merged_content"}]
            },
            {
                "@odata.type": "#Microsoft.Skills.Text.V3.EntityRecognitionSkill",
                "name": "entities",
                "context": "/document/merged_content",
                "categories": ["Person", "Organization", "Location"],
                "inputs": [{"name": "text", "source": "/document/merged_content"}],
                "outputs": [
                    {"name": "persons", "targetName": "people"},
                    {"name": "organizations", "targetName": "organizations"},
                    {"name": "locations", "targetName": "locations"}
                ]
            },
            {
                "@odata.type": "#Microsoft.Skills.Text.KeyPhraseExtractionSkill",
                "name": "keyphrases",
                "context": "/document/merged_content",
                "inputs": [{"name": "text", "source": "/document/merged_content"}],
                "outputs": [{"name": "keyPhrases", "targetName": "keyPhrases"}]
            }
        ]
    }'
```

### Part D: Create Index

```bash
curl -X PUT "$SEARCH_ENDPOINT/indexes/research-index?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "research-index",
        "fields": [
            {"name": "id", "type": "Edm.String", "key": true},
            {"name": "content", "type": "Edm.String", "searchable": true},
            {"name": "merged_content", "type": "Edm.String", "searchable": true},
            {"name": "keyPhrases", "type": "Collection(Edm.String)", "searchable": true, "facetable": true},
            {"name": "people", "type": "Collection(Edm.String)", "filterable": true, "facetable": true},
            {"name": "organizations", "type": "Collection(Edm.String)", "filterable": true, "facetable": true},
            {"name": "locations", "type": "Collection(Edm.String)", "filterable": true, "facetable": true}
        ]
    }'
```

### Part E: Create and Run Indexer

```bash
curl -X PUT "$SEARCH_ENDPOINT/indexers/research-indexer?api-version=2024-07-01" \
    -H "Content-Type: application/json" \
    -H "api-key: $ADMIN_KEY" \
    -d '{
        "name": "research-indexer",
        "dataSourceName": "research-docs",
        "targetIndexName": "research-index",
        "skillsetName": "research-skillset",
        "parameters": {
            "configuration": {
                "dataToExtract": "contentAndMetadata",
                "imageAction": "generateNormalizedImages"
            }
        },
        "outputFieldMappings": [
            {"sourceFieldName": "/document/merged_content", "targetFieldName": "merged_content"},
            {"sourceFieldName": "/document/merged_content/keyPhrases", "targetFieldName": "keyPhrases"},
            {"sourceFieldName": "/document/merged_content/people", "targetFieldName": "people"},
            {"sourceFieldName": "/document/merged_content/organizations", "targetFieldName": "organizations"},
            {"sourceFieldName": "/document/merged_content/locations", "targetFieldName": "locations"}
        ]
    }'

# Run indexer
curl -X POST "$SEARCH_ENDPOINT/indexers/research-indexer/run?api-version=2024-07-01" -H "api-key: $ADMIN_KEY"
```

### Part F: Query Enriched Index

```bash
# Search with facets
curl "$SEARCH_ENDPOINT/indexes/research-index/docs?api-version=2024-07-01&search=*&facet=organizations&facet=keyPhrases,count:10" \
    -H "api-key: $ADMIN_KEY"

# Filter by entity
curl "$SEARCH_ENDPOINT/indexes/research-index/docs?api-version=2024-07-01&search=*&\$filter=organizations/any(o: o eq 'Microsoft')" \
    -H "api-key: $ADMIN_KEY"
```

---

## Built-in Skills Reference

| Skill | Purpose |
|-------|---------|
| OCR | Extract text from images |
| Merge | Combine text from multiple sources |
| Entity Recognition | Extract people, orgs, locations |
| Key Phrase Extraction | Identify important phrases |
| Language Detection | Detect document language |
| Sentiment | Analyze sentiment |
| Image Analysis | Generate captions, tags |
| Custom WebApi | Your own processing logic |

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Create skillsets | ✅ |
| Configure AI enrichment | ✅ |
| Create custom skills | ✅ |
| Output field mappings | ✅ |
| Query enriched content | ✅ |

---

## Congratulations!

You have completed all 14 labs. Review weak areas and take practice exams!

[← Back to Lab Index](../README.md)
