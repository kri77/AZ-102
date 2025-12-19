# Lab 5: Azure AI Language & Text Analytics

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will explore Azure AI Language services for text analytics, including sentiment analysis, entity recognition, key phrase extraction, and PII detection. These are the built-in capabilities; custom language models are covered in a later advanced lab.

**Learning Objectives:**
- Analyze sentiment and opinions in text
- Extract key phrases and named entities
- Detect and redact personally identifiable information (PII)
- Perform language detection
- Link entities to knowledge bases

**Exam Relevance:** Implement natural language processing solutions (15-20%)

---

## Scenario

**Contoso Customer Insights** needs to process customer feedback from multiple channels:

1. **Social Media Monitoring:** Analyze sentiment of brand mentions
2. **Support Ticket Triage:** Extract key topics and entities from tickets
3. **Compliance:** Detect and redact PII in customer communications
4. **Global Reach:** Detect language for routing to appropriate teams

You will build a text analytics pipeline to handle these requirements.

---

## Prerequisites

- Azure subscription
- Resource group `rg-ai102-labs`
- Python 3.9+ with virtual environment

---

## Steps

### Part A: Create Language Resource

**Objective:** Deploy Azure AI Language service

#### Step 1: Create via CLI

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
LANGUAGE_NAME="language-lab-$RANDOM"

# Create Language resource
az cognitiveservices account create \
    --name $LANGUAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind TextAnalytics \
    --sku S \
    --location $LOCATION \
    --yes

# Get endpoint and key
LANGUAGE_ENDPOINT=$(az cognitiveservices account show \
    --name $LANGUAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "properties.endpoint" -o tsv)

LANGUAGE_KEY=$(az cognitiveservices account keys list \
    --name $LANGUAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "key1" -o tsv)

echo "Endpoint: $LANGUAGE_ENDPOINT"
echo "Key: $LANGUAGE_KEY"
```

---

### Part B: Sentiment Analysis

**Objective:** Analyze sentiment in customer feedback

#### Step 1: Test via REST API

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2023-04-01" \
    -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "kind": "SentimentAnalysis",
        "parameters": {
            "modelVersion": "latest",
            "opinionMining": true
        },
        "analysisInput": {
            "documents": [
                {"id": "1", "language": "en", "text": "The new product is amazing! I love the design and performance."},
                {"id": "2", "language": "en", "text": "Terrible customer service. Waited 2 hours and nobody helped me."},
                {"id": "3", "language": "en", "text": "The product arrived on time. It works as expected."}
            ]
        }
    }'
```

#### Step 2: Understand Response Structure

```json
{
    "documents": [
        {
            "id": "1",
            "sentiment": "positive",
            "confidenceScores": {
                "positive": 0.98,
                "neutral": 0.01,
                "negative": 0.01
            },
            "sentences": [...]
        }
    ]
}
```

**Sentiment Values:** `positive`, `negative`, `neutral`, `mixed`

#### Step 3: Opinion Mining

Opinion mining extracts aspects and opinions:
- "The **battery life** is **excellent**" → Aspect: battery life, Opinion: excellent (positive)
- "The **screen** is **too small**" → Aspect: screen, Opinion: too small (negative)

---

### Part C: Named Entity Recognition

**Objective:** Extract entities from text

#### Step 1: Test Entity Recognition

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2023-04-01" \
    -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "kind": "EntityRecognition",
        "parameters": {
            "modelVersion": "latest"
        },
        "analysisInput": {
            "documents": [
                {"id": "1", "language": "en", "text": "Microsoft was founded by Bill Gates and Paul Allen in Albuquerque on April 4, 1975. The company is now headquartered in Redmond, Washington."}
            ]
        }
    }'
```

#### Step 2: Entity Categories

| Category | Examples |
|----------|----------|
| Person | Bill Gates, Paul Allen |
| Organization | Microsoft, Apple |
| Location | Redmond, Washington |
| DateTime | April 4, 1975 |
| Quantity | 100 employees |
| URL | www.microsoft.com |
| Email | contact@example.com |
| Phone Number | +1-555-123-4567 |

#### Step 3: Entity Linking

Link entities to Wikipedia for disambiguation:

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2023-04-01" \
    -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "kind": "EntityLinking",
        "parameters": {
            "modelVersion": "latest"
        },
        "analysisInput": {
            "documents": [
                {"id": "1", "language": "en", "text": "I visited the Space Needle in Seattle last summer."}
            ]
        }
    }'
```

---

### Part D: PII Detection and Redaction

**Objective:** Detect and redact sensitive information

#### Step 1: Detect PII

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2023-04-01" \
    -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "kind": "PiiEntityRecognition",
        "parameters": {
            "modelVersion": "latest",
            "piiCategories": ["All"]
        },
        "analysisInput": {
            "documents": [
                {"id": "1", "language": "en", "text": "My name is John Smith, my email is john.smith@example.com, and my phone is 555-123-4567. My SSN is 123-45-6789."}
            ]
        }
    }'
```

#### Step 2: PII Categories

| Category | Description |
|----------|-------------|
| Person | Names of individuals |
| Email | Email addresses |
| Phone Number | Phone numbers |
| US Social Security Number | SSN |
| Credit Card Number | Card numbers |
| IP Address | IPv4/IPv6 addresses |
| Physical Address | Street addresses |
| Organization | Company names (when sensitive) |

#### Step 3: Redacted Text

The response includes a `redactedText` field with PII replaced:
```
"My name is **********, my email is *********************, and my phone is ************. My SSN is ***********."
```

---

### Part E: Key Phrase Extraction

**Objective:** Extract main topics from text

#### Step 1: Extract Key Phrases

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2023-04-01" \
    -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" \
    -H "Content-Type: application/json" \
    -d '{
        "kind": "KeyPhraseExtraction",
        "parameters": {
            "modelVersion": "latest"
        },
        "analysisInput": {
            "documents": [
                {"id": "1", "language": "en", "text": "Azure AI Language provides natural language processing capabilities for text analytics, including sentiment analysis, entity recognition, and key phrase extraction. These services help developers build intelligent applications."}
            ]
        }
    }'
```

**Expected Output:**
```json
{
    "keyPhrases": [
        "Azure AI Language",
        "natural language processing capabilities",
        "text analytics",
        "sentiment analysis",
        "entity recognition",
        "key phrase extraction",
        "intelligent applications"
    ]
}
```

---

### Part F: Build Python Application

**Objective:** Create a comprehensive text analytics pipeline

#### Step 1: Set Up Project

```bash
mkdir language-lab && cd language-lab
python -m venv venv
source venv/bin/activate
pip install azure-ai-textanalytics python-dotenv
```

#### Step 2: Create Configuration

Create `.env`:
```env
LANGUAGE_ENDPOINT=https://your-resource.cognitiveservices.azure.com
LANGUAGE_KEY=your-key-here
```

#### Step 3: Create Text Analytics Pipeline

Create `text_analytics.py`:

```python
import os
from dotenv import load_dotenv
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

load_dotenv()

class TextAnalyticsPipeline:
    """Comprehensive text analytics pipeline."""
    
    def __init__(self):
        endpoint = os.getenv("LANGUAGE_ENDPOINT")
        key = os.getenv("LANGUAGE_KEY")
        self.client = TextAnalyticsClient(
            endpoint=endpoint,
            credential=AzureKeyCredential(key)
        )
    
    def detect_language(self, documents):
        """Detect language of documents."""
        response = self.client.detect_language(documents=documents)
        results = []
        for doc in response:
            if not doc.is_error:
                results.append({
                    "id": doc.id,
                    "language": doc.primary_language.name,
                    "iso_code": doc.primary_language.iso6391_name,
                    "confidence": doc.primary_language.confidence_score
                })
        return results
    
    def analyze_sentiment(self, documents, show_opinion_mining=True):
        """Analyze sentiment with opinion mining."""
        response = self.client.analyze_sentiment(
            documents=documents,
            show_opinion_mining=show_opinion_mining
        )
        
        results = []
        for doc in response:
            if not doc.is_error:
                result = {
                    "id": doc.id,
                    "sentiment": doc.sentiment,
                    "confidence": {
                        "positive": doc.confidence_scores.positive,
                        "neutral": doc.confidence_scores.neutral,
                        "negative": doc.confidence_scores.negative
                    },
                    "opinions": []
                }
                
                # Extract opinion mining results
                for sentence in doc.sentences:
                    for mined_opinion in sentence.mined_opinions:
                        target = mined_opinion.target
                        for assessment in mined_opinion.assessments:
                            result["opinions"].append({
                                "target": target.text,
                                "assessment": assessment.text,
                                "sentiment": assessment.sentiment
                            })
                
                results.append(result)
        
        return results
    
    def extract_entities(self, documents):
        """Extract named entities."""
        response = self.client.recognize_entities(documents=documents)
        
        results = []
        for doc in response:
            if not doc.is_error:
                entities = []
                for entity in doc.entities:
                    entities.append({
                        "text": entity.text,
                        "category": entity.category,
                        "subcategory": entity.subcategory,
                        "confidence": entity.confidence_score
                    })
                results.append({
                    "id": doc.id,
                    "entities": entities
                })
        
        return results
    
    def detect_pii(self, documents, categories=None):
        """Detect PII and return redacted text."""
        response = self.client.recognize_pii_entities(
            documents=documents,
            categories_filter=categories
        )
        
        results = []
        for doc in response:
            if not doc.is_error:
                pii_entities = []
                for entity in doc.entities:
                    pii_entities.append({
                        "text": entity.text,
                        "category": entity.category,
                        "confidence": entity.confidence_score
                    })
                results.append({
                    "id": doc.id,
                    "redacted_text": doc.redacted_text,
                    "pii_entities": pii_entities
                })
        
        return results
    
    def extract_key_phrases(self, documents):
        """Extract key phrases."""
        response = self.client.extract_key_phrases(documents=documents)
        
        results = []
        for doc in response:
            if not doc.is_error:
                results.append({
                    "id": doc.id,
                    "key_phrases": doc.key_phrases
                })
        
        return results
    
    def link_entities(self, documents):
        """Link entities to Wikipedia."""
        response = self.client.recognize_linked_entities(documents=documents)
        
        results = []
        for doc in response:
            if not doc.is_error:
                linked = []
                for entity in doc.entities:
                    linked.append({
                        "name": entity.name,
                        "url": entity.url,
                        "data_source": entity.data_source,
                        "matches": [m.text for m in entity.matches]
                    })
                results.append({
                    "id": doc.id,
                    "linked_entities": linked
                })
        
        return results
    
    def full_analysis(self, text, doc_id="1"):
        """Run all analyses on a single text."""
        documents = [{"id": doc_id, "text": text}]
        
        return {
            "language": self.detect_language(documents),
            "sentiment": self.analyze_sentiment(documents),
            "entities": self.extract_entities(documents),
            "key_phrases": self.extract_key_phrases(documents),
            "pii": self.detect_pii(documents)
        }


def main():
    """Demo the text analytics pipeline."""
    pipeline = TextAnalyticsPipeline()
    
    # Sample customer feedback
    feedback = [
        {"id": "1", "text": "I absolutely love the new Surface Pro! The screen is gorgeous and battery life is amazing. Best purchase I've made this year."},
        {"id": "2", "text": "Very disappointed with customer service. Called three times and waited over an hour each time. The representative was unhelpful."},
        {"id": "3", "text": "Product is okay. Does what it's supposed to do. Nothing special but no complaints either."},
        {"id": "4", "text": "My name is Sarah Johnson. Please contact me at sarah.johnson@email.com or 555-987-6543 regarding order #12345."}
    ]
    
    print("=" * 60)
    print("TEXT ANALYTICS PIPELINE DEMO")
    print("=" * 60)
    
    # Language Detection
    print("\n📌 LANGUAGE DETECTION")
    print("-" * 40)
    languages = pipeline.detect_language([f["text"] for f in feedback])
    for lang in languages:
        print(f"Doc {lang['id']}: {lang['language']} ({lang['confidence']:.2%})")
    
    # Sentiment Analysis
    print("\n📌 SENTIMENT ANALYSIS")
    print("-" * 40)
    sentiments = pipeline.analyze_sentiment(feedback)
    for sent in sentiments:
        print(f"Doc {sent['id']}: {sent['sentiment'].upper()}")
        print(f"  Scores: +{sent['confidence']['positive']:.2f} "
              f"~{sent['confidence']['neutral']:.2f} "
              f"-{sent['confidence']['negative']:.2f}")
        if sent['opinions']:
            print("  Opinions:")
            for op in sent['opinions'][:3]:
                print(f"    - {op['target']}: {op['assessment']} ({op['sentiment']})")
    
    # Entity Recognition
    print("\n📌 ENTITY RECOGNITION")
    print("-" * 40)
    entities = pipeline.extract_entities(feedback)
    for ent in entities:
        if ent['entities']:
            print(f"Doc {ent['id']}:")
            for e in ent['entities'][:5]:
                print(f"  - {e['text']} [{e['category']}] ({e['confidence']:.2%})")
    
    # Key Phrases
    print("\n📌 KEY PHRASES")
    print("-" * 40)
    key_phrases = pipeline.extract_key_phrases(feedback)
    for kp in key_phrases:
        print(f"Doc {kp['id']}: {', '.join(kp['key_phrases'][:5])}")
    
    # PII Detection
    print("\n📌 PII DETECTION")
    print("-" * 40)
    pii = pipeline.detect_pii(feedback)
    for p in pii:
        if p['pii_entities']:
            print(f"Doc {p['id']}:")
            print(f"  Original has {len(p['pii_entities'])} PII entities")
            print(f"  Redacted: {p['redacted_text'][:80]}...")
            for entity in p['pii_entities']:
                print(f"    - {entity['category']}: {entity['text']}")


if __name__ == "__main__":
    main()
```

#### Step 4: Run the Application

```bash
python text_analytics.py
```

---

## Validation

Verify your lab completion:

- [ ] Language resource created and accessible
- [ ] Sentiment analysis returns correct sentiment labels
- [ ] Opinion mining extracts aspect-based sentiment
- [ ] Entity recognition identifies people, organizations, locations
- [ ] PII detection finds sensitive information
- [ ] PII redaction works correctly
- [ ] Key phrase extraction returns relevant topics
- [ ] Entity linking connects to Wikipedia
- [ ] Python SDK application runs successfully

---

## Cleanup

```bash
az cognitiveservices account delete \
    --name $LANGUAGE_NAME \
    --resource-group $RESOURCE_GROUP
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Extract key phrases | ✅ |
| Extract entities | ✅ |
| Determine sentiment | ✅ |
| Detect language | ✅ |
| Detect PII | ✅ |

---

## Next Lab

[Lab 6: Speech Services & Translation →](lab-06-speech-services.md)
