# Lab 13: Custom Language Models (CLU)

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will create Conversational Language Understanding (CLU) models for intent classification and entity extraction, and build a custom question answering knowledge base.

**Learning Objectives:**
- Create CLU projects with intents and entities
- Train and test language understanding models
- Build question answering knowledge bases
- Deploy and consume custom language models

**Exam Relevance:** Implement custom language models (15-20%)

---

## Scenario

**Contoso Travel** needs:

1. **Booking Assistant:** Understand travel booking requests (intents: book_flight, book_hotel, cancel_booking)
2. **FAQ Bot:** Answer common travel questions
3. **Entity Extraction:** Extract dates, locations, passenger counts

---

## Steps

### Part A: Create Language Resource

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
LANGUAGE_NAME="language-clu-$RANDOM"

az cognitiveservices account create \
    --name $LANGUAGE_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind TextAnalytics \
    --sku S \
    --location $LOCATION \
    --yes
```

### Part B: Create CLU Project in Language Studio

1. Go to [Language Studio](https://language.cognitive.azure.com/)
2. Select **Conversational language understanding**
3. Click **Create new project**
4. Configure:
   - **Name:** travel-assistant
   - **Language:** English
   - **Description:** Travel booking assistant
5. Click **Create**

### Part C: Define Intents and Entities

#### Add Intents

| Intent | Description |
|--------|-------------|
| `BookFlight` | User wants to book a flight |
| `BookHotel` | User wants to book a hotel |
| `CancelBooking` | User wants to cancel a reservation |
| `GetBookingStatus` | User wants to check booking status |
| `None` | Default/fallback intent |

#### Add Entities

| Entity | Type | Examples |
|--------|------|----------|
| `destination` | Learned | Paris, New York, Tokyo |
| `origin` | Learned | London, Seattle |
| `departureDate` | Prebuilt (DateTime) | tomorrow, next Friday |
| `returnDate` | Prebuilt (DateTime) | in two weeks |
| `passengerCount` | Prebuilt (Number) | 2, three |

### Part D: Add Utterances

Add training utterances for each intent:

**BookFlight:**
```
I want to fly from Seattle to Paris next Monday
Book me a flight to Tokyo
I need to book a flight for 2 people to New York on December 15th
Can you find flights from London to Barcelona?
I'd like to travel from Boston to Miami tomorrow
```

**BookHotel:**
```
I need a hotel in Paris for 3 nights
Book a room in downtown Seattle
Find me a hotel near Times Square from March 5 to March 10
I want to stay at a hotel in Tokyo
Reserve a room for two adults in Barcelona
```

**CancelBooking:**
```
Cancel my flight booking
I need to cancel my hotel reservation
Please cancel booking reference ABC123
I want to cancel my trip
Cancel my reservation for next week
```

**GetBookingStatus:**
```
What's the status of my booking?
Check my reservation
Is my flight confirmed?
When is my hotel check-in?
Show me my booking details
```

### Part E: Train and Test

1. Click **Training jobs** → **Start a training job**
2. Name: `v1`
3. Wait for training to complete
4. Go to **Testing deployments**
5. Test with queries:
   - "I want to fly to Paris next week"
   - "Cancel my hotel reservation"

### Part F: Deploy the Model

1. Go to **Deploying a model**
2. Click **Add deployment**
3. Name: `production`
4. Select your trained model
5. Click **Deploy**

### Part G: Python Implementation

```python
import os
from dotenv import load_dotenv
from azure.ai.language.conversations import ConversationAnalysisClient
from azure.core.credentials import AzureKeyCredential

load_dotenv()

def create_client():
    return ConversationAnalysisClient(
        endpoint=os.getenv("LANGUAGE_ENDPOINT"),
        credential=AzureKeyCredential(os.getenv("LANGUAGE_KEY"))
    )

def analyze_conversation(text):
    """Analyze user utterance for intent and entities."""
    client = create_client()
    
    result = client.analyze_conversation(
        task={
            "kind": "Conversation",
            "analysisInput": {
                "conversationItem": {
                    "participantId": "user1",
                    "id": "1",
                    "modality": "text",
                    "language": "en",
                    "text": text
                },
                "isLoggingEnabled": False
            },
            "parameters": {
                "projectName": "travel-assistant",
                "deploymentName": "production",
                "verbose": True
            }
        }
    )
    
    prediction = result["result"]["prediction"]
    
    print(f"Query: {text}")
    print(f"Top Intent: {prediction['topIntent']} ({prediction['intents'][0]['confidenceScore']:.2%})")
    
    if prediction.get("entities"):
        print("Entities:")
        for entity in prediction["entities"]:
            print(f"  - {entity['category']}: {entity['text']} ({entity['confidenceScore']:.2%})")
    
    return prediction

def process_booking_request(user_input):
    """Process a booking request and extract structured data."""
    prediction = analyze_conversation(user_input)
    
    intent = prediction["topIntent"]
    entities = {e["category"]: e["text"] for e in prediction.get("entities", [])}
    
    if intent == "BookFlight":
        return {
            "action": "book_flight",
            "origin": entities.get("origin"),
            "destination": entities.get("destination"),
            "departure_date": entities.get("departureDate"),
            "passengers": entities.get("passengerCount", "1")
        }
    elif intent == "BookHotel":
        return {
            "action": "book_hotel",
            "location": entities.get("destination"),
            "check_in": entities.get("departureDate"),
            "check_out": entities.get("returnDate")
        }
    elif intent == "CancelBooking":
        return {"action": "cancel"}
    else:
        return {"action": "unknown"}

if __name__ == "__main__":
    test_queries = [
        "I want to fly from Seattle to Paris next Monday",
        "Book a hotel in Tokyo for 3 nights",
        "Cancel my reservation",
        "What's the status of my booking?"
    ]
    
    for query in test_queries:
        print("\n" + "="*50)
        result = process_booking_request(query)
        print(f"Structured result: {result}")
```

### Part H: Custom Question Answering

1. In Language Studio, select **Custom question answering**
2. Create project: `travel-faq`
3. Add QnA pairs:

| Question | Answer |
|----------|--------|
| What is your cancellation policy? | Cancellations made 24 hours before departure receive a full refund. |
| What luggage can I bring? | Each passenger can bring one carry-on (7kg) and one checked bag (23kg). |
| How do I change my booking? | Log into your account and select 'Modify Booking' or call support. |

4. Add alternate questions for each QnA pair
5. Train and deploy

```python
def answer_question(question):
    """Get answer from knowledge base."""
    client = create_client()
    
    result = client.analyze_conversation(
        task={
            "kind": "CustomConversation",
            "analysisInput": {
                "conversationItem": {
                    "participantId": "user",
                    "id": "1",
                    "modality": "text",
                    "language": "en",
                    "text": question
                }
            },
            "parameters": {
                "projectName": "travel-faq",
                "deploymentName": "production"
            }
        }
    )
    
    answers = result["result"]["answers"]
    if answers:
        top_answer = answers[0]
        print(f"Q: {question}")
        print(f"A: {top_answer['answer']} (confidence: {top_answer['confidenceScore']:.2%})")
    
    return answers
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Create intents and entities | ✅ |
| Add utterances | ✅ |
| Train language models | ✅ |
| Deploy and test | ✅ |
| Question answering | ✅ |

---

## Next Lab

[Lab 14: Knowledge Mining with Skillsets →](lab-14-knowledge-mining.md)
