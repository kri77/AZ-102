# Lab 3: Azure OpenAI Fundamentals

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will provision Azure OpenAI resources, deploy GPT and DALL-E models, work with chat completions, implement streaming responses, and explore multimodal capabilities. This lab forms the foundation for generative AI development on Azure.

**Learning Objectives:**
- Provision Azure OpenAI Service resource
- Deploy GPT-4o and DALL-E models
- Work with Chat Completions API
- Configure generation parameters (temperature, top_p, max_tokens)
- Implement streaming responses
- Use multimodal capabilities (vision + text)

**Exam Relevance:** Implement generative AI solutions (15-20%)

---

## Scenario

**Contoso Ltd.** is building an intelligent assistant that can:

1. Answer customer questions using natural language
2. Analyze product images uploaded by customers
3. Generate marketing images for new products
4. Provide consistent, on-brand responses using system prompts

You need to set up the Azure OpenAI infrastructure and create prototype applications demonstrating each capability.

---

## Prerequisites

- Azure subscription with Azure OpenAI access approved
- Resource group from previous labs
- Python 3.9+ with virtual environment
- VS Code with Python extension

> **Note:** Azure OpenAI requires approval. If you don't have access, [request it here](https://aka.ms/oai/access).

---

## Steps

### Part A: Create Azure OpenAI Resource

**Objective:** Deploy Azure OpenAI Service

#### Step 1: Create via Azure Portal

1. Navigate to [Azure Portal](https://portal.azure.com)
2. Click **"Create a resource"**
3. Search for **"Azure OpenAI"**
4. Click **Create**

**Configuration:**
- **Subscription:** Your subscription
- **Resource group:** `rg-ai102-labs`
- **Region:** `East US` (or region with model availability)
- **Name:** `aoai-lab-[yourname]`
- **Pricing tier:** `Standard S0`

5. Click **Review + create**, then **Create**

#### Step 2: Create via CLI (Alternative)

```bash
RESOURCE_GROUP="rg-ai102-labs"
OPENAI_NAME="aoai-lab-$RANDOM"
LOCATION="eastus"

az cognitiveservices account create \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind OpenAI \
    --sku S0 \
    --location $LOCATION \
    --yes
```

#### Step 3: Get Endpoint and Key

```bash
# Get endpoint
az cognitiveservices account show \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "properties.endpoint" -o tsv

# Get key
az cognitiveservices account keys list \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "key1" -o tsv
```

---

### Part B: Deploy Models

**Objective:** Deploy GPT-4o and DALL-E 3 models

#### Step 1: Deploy GPT-4o via Azure AI Foundry

1. Navigate to [Azure AI Foundry](https://ai.azure.com)
2. Select your Azure OpenAI resource
3. Go to **Deployments** → **Create deployment**
4. Select **gpt-4o** model
5. Configure:
   - **Deployment name:** `gpt-4o`
   - **Model version:** Latest
   - **Deployment type:** Standard
   - **Tokens per minute:** 50,000 (or maximum available)
6. Click **Deploy**

#### Step 2: Deploy DALL-E 3

1. In Deployments, click **Create deployment**
2. Select **dall-e-3**
3. Configure:
   - **Deployment name:** `dall-e-3`
   - **Model version:** Latest
4. Click **Deploy**

#### Step 3: Deploy via CLI (Alternative)

```bash
# Deploy GPT-4o
az cognitiveservices account deployment create \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --deployment-name "gpt-4o" \
    --model-name "gpt-4o" \
    --model-version "2024-08-06" \
    --model-format OpenAI \
    --sku-capacity 50 \
    --sku-name "Standard"

# Deploy DALL-E 3
az cognitiveservices account deployment create \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --deployment-name "dall-e-3" \
    --model-name "dall-e-3" \
    --model-version "3.0" \
    --model-format OpenAI \
    --sku-capacity 1 \
    --sku-name "Standard"
```

---

### Part C: Chat Completions API

**Objective:** Work with the Chat Completions API

#### Step 1: Test in Azure AI Foundry Playground

1. In Azure AI Foundry, go to **Playgrounds** → **Chat**
2. Select your `gpt-4o` deployment
3. Set the **System message**:
```
You are a helpful customer service assistant for Contoso Electronics. You help customers with product questions, troubleshooting, and orders. Be professional, friendly, and concise. If you don't know something, say so honestly.
```
4. Test with user messages:
   - "What's your return policy?"
   - "My laptop won't turn on. Can you help?"
   - "Do you have any gaming laptops under $1000?"

#### Step 2: Test via REST API

```bash
ENDPOINT="https://your-resource.openai.azure.com"
API_KEY="your-api-key"
DEPLOYMENT="gpt-4o"

curl "$ENDPOINT/openai/deployments/$DEPLOYMENT/chat/completions?api-version=2024-08-01-preview" \
    -H "Content-Type: application/json" \
    -H "api-key: $API_KEY" \
    -d '{
        "messages": [
            {
                "role": "system",
                "content": "You are a helpful assistant for Contoso Electronics."
            },
            {
                "role": "user",
                "content": "What laptops do you recommend for college students?"
            }
        ],
        "max_tokens": 500,
        "temperature": 0.7
    }'
```

#### Step 3: Understand Parameters

| Parameter | Description | Typical Values |
|-----------|-------------|----------------|
| `temperature` | Randomness (0=deterministic, 2=creative) | 0.7 for conversation |
| `top_p` | Nucleus sampling threshold | 0.95 |
| `max_tokens` | Maximum response length | 500-4000 |
| `frequency_penalty` | Reduce repetition | 0-2 |
| `presence_penalty` | Encourage new topics | 0-2 |

---

### Part D: Build Python Application

**Objective:** Create a chat application with the OpenAI SDK

#### Step 1: Set Up Project

```bash
mkdir openai-lab && cd openai-lab
python -m venv venv
source venv/bin/activate
pip install openai python-dotenv
```

#### Step 2: Create Configuration

Create `.env`:
```env
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_KEY=your-key-here
AZURE_OPENAI_DEPLOYMENT=gpt-4o
AZURE_OPENAI_API_VERSION=2024-08-01-preview
```

#### Step 3: Create Chat Application

Create `chat_app.py`:

```python
import os
from dotenv import load_dotenv
from openai import AzureOpenAI

load_dotenv()

def create_client():
    """Create Azure OpenAI client."""
    return AzureOpenAI(
        api_key=os.getenv("AZURE_OPENAI_KEY"),
        api_version=os.getenv("AZURE_OPENAI_API_VERSION"),
        azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
    )

def chat_completion(client, messages, **kwargs):
    """Get a chat completion."""
    response = client.chat.completions.create(
        model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
        messages=messages,
        max_tokens=kwargs.get("max_tokens", 500),
        temperature=kwargs.get("temperature", 0.7),
        top_p=kwargs.get("top_p", 0.95)
    )
    return response.choices[0].message.content

def chat_with_streaming(client, messages):
    """Get a chat completion with streaming."""
    stream = client.chat.completions.create(
        model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
        messages=messages,
        max_tokens=500,
        temperature=0.7,
        stream=True
    )
    
    full_response = ""
    for chunk in stream:
        if chunk.choices and chunk.choices[0].delta.content:
            content = chunk.choices[0].delta.content
            print(content, end="", flush=True)
            full_response += content
    
    print()  # New line after streaming
    return full_response

def interactive_chat():
    """Run an interactive chat session."""
    client = create_client()
    
    system_prompt = """You are a helpful customer service assistant for Contoso Electronics. 
    You help customers with:
    - Product recommendations
    - Technical troubleshooting
    - Order status and returns
    Be professional, friendly, and concise."""
    
    messages = [{"role": "system", "content": system_prompt}]
    
    print("=" * 50)
    print("Contoso Electronics Assistant")
    print("Type 'quit' to exit, 'clear' to reset conversation")
    print("=" * 50)
    
    while True:
        user_input = input("\nYou: ").strip()
        
        if user_input.lower() == 'quit':
            print("Goodbye!")
            break
        elif user_input.lower() == 'clear':
            messages = [{"role": "system", "content": system_prompt}]
            print("Conversation cleared.")
            continue
        elif not user_input:
            continue
        
        messages.append({"role": "user", "content": user_input})
        
        print("\nAssistant: ", end="")
        response = chat_with_streaming(client, messages)
        
        messages.append({"role": "assistant", "content": response})

def test_parameters():
    """Demonstrate different parameter settings."""
    client = create_client()
    
    prompt = "Write a one-sentence product description for a wireless mouse."
    messages = [{"role": "user", "content": prompt}]
    
    print("Testing different temperature settings:\n")
    
    for temp in [0.0, 0.5, 1.0, 1.5]:
        print(f"Temperature {temp}:")
        response = chat_completion(client, messages, temperature=temp, max_tokens=100)
        print(f"  {response}\n")

if __name__ == "__main__":
    import sys
    
    if len(sys.argv) > 1 and sys.argv[1] == "params":
        test_parameters()
    else:
        interactive_chat()
```

#### Step 4: Run the Application

```bash
# Interactive chat
python chat_app.py

# Test parameters
python chat_app.py params
```

---

### Part E: Image Generation with DALL-E

**Objective:** Generate images using DALL-E 3

#### Step 1: Create Image Generator

Create `image_generator.py`:

```python
import os
import requests
from dotenv import load_dotenv
from openai import AzureOpenAI

load_dotenv()

def create_client():
    return AzureOpenAI(
        api_key=os.getenv("AZURE_OPENAI_KEY"),
        api_version="2024-02-01",
        azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
    )

def generate_image(prompt, size="1024x1024", quality="standard", style="vivid"):
    """
    Generate an image using DALL-E 3.
    
    Args:
        prompt: Description of the image to generate
        size: "1024x1024", "1792x1024", or "1024x1792"
        quality: "standard" or "hd"
        style: "vivid" or "natural"
    """
    client = create_client()
    
    response = client.images.generate(
        model="dall-e-3",
        prompt=prompt,
        size=size,
        quality=quality,
        style=style,
        n=1
    )
    
    image_url = response.data[0].url
    revised_prompt = response.data[0].revised_prompt
    
    return image_url, revised_prompt

def save_image(url, filename):
    """Download and save image from URL."""
    response = requests.get(url)
    with open(filename, 'wb') as f:
        f.write(response.content)
    print(f"Image saved to {filename}")

def main():
    prompts = [
        "A modern laptop on a clean white desk with a cup of coffee, professional product photography",
        "A futuristic wireless mouse with RGB lighting, floating on a dark background",
        "A happy customer using a tablet in a bright, modern living room"
    ]
    
    for i, prompt in enumerate(prompts):
        print(f"\nGenerating image {i+1}: {prompt[:50]}...")
        
        try:
            url, revised_prompt = generate_image(prompt)
            print(f"Revised prompt: {revised_prompt[:100]}...")
            print(f"URL: {url[:80]}...")
            
            # Optionally save the image
            # save_image(url, f"image_{i+1}.png")
            
        except Exception as e:
            print(f"Error: {e}")

if __name__ == "__main__":
    main()
```

---

### Part F: Multimodal (Vision) Capabilities

**Objective:** Analyze images using GPT-4o

#### Step 1: Create Vision Analyzer

Create `vision_analyzer.py`:

```python
import os
import base64
from dotenv import load_dotenv
from openai import AzureOpenAI

load_dotenv()

def create_client():
    return AzureOpenAI(
        api_key=os.getenv("AZURE_OPENAI_KEY"),
        api_version=os.getenv("AZURE_OPENAI_API_VERSION"),
        azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
    )

def encode_image_to_base64(image_path):
    """Encode a local image to base64."""
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode('utf-8')

def analyze_image_from_url(image_url, prompt="Describe this image in detail."):
    """Analyze an image from URL."""
    client = create_client()
    
    response = client.chat.completions.create(
        model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {
                        "type": "image_url",
                        "image_url": {"url": image_url}
                    }
                ]
            }
        ],
        max_tokens=500
    )
    
    return response.choices[0].message.content

def analyze_image_from_file(image_path, prompt="Describe this image in detail."):
    """Analyze a local image file."""
    client = create_client()
    
    # Determine image type
    ext = image_path.split('.')[-1].lower()
    media_type = f"image/{ext}" if ext in ['png', 'gif', 'webp'] else "image/jpeg"
    
    base64_image = encode_image_to_base64(image_path)
    
    response = client.chat.completions.create(
        model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {
                        "type": "image_url",
                        "image_url": {
                            "url": f"data:{media_type};base64,{base64_image}"
                        }
                    }
                ]
            }
        ],
        max_tokens=500
    )
    
    return response.choices[0].message.content

def product_analysis_demo():
    """Demo: Analyze product images for e-commerce."""
    # Using a sample image URL
    sample_url = "https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Cat03.jpg/1200px-Cat03.jpg"
    
    prompts = [
        "Describe this image in detail.",
        "What is the main subject of this image?",
        "If this were a product image, write a short marketing description.",
        "List any potential issues with this image for use on an e-commerce website."
    ]
    
    print("=" * 50)
    print("Image Analysis Demo")
    print("=" * 50)
    
    for prompt in prompts:
        print(f"\nPrompt: {prompt}")
        print("-" * 40)
        response = analyze_image_from_url(sample_url, prompt)
        print(response)

if __name__ == "__main__":
    product_analysis_demo()
```

---

## Validation

Verify your lab completion:

- [ ] Azure OpenAI resource created
- [ ] GPT-4o model deployed and accessible
- [ ] DALL-E 3 model deployed
- [ ] Chat completions working via REST API
- [ ] Interactive Python chat application runs
- [ ] Understand temperature and other parameters
- [ ] Image generation produces valid images
- [ ] Vision/multimodal analysis works

---

## Cleanup

```bash
# Delete deployments (optional)
az cognitiveservices account deployment delete \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP \
    --deployment-name "gpt-4o"

# Or delete entire resource
az cognitiveservices account delete \
    --name $OPENAI_NAME \
    --resource-group $RESOURCE_GROUP
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Provision Azure OpenAI resource | ✅ |
| Deploy Azure OpenAI models | ✅ |
| Submit prompts to generate content | ✅ |
| Configure generation parameters | ✅ |
| Use DALL-E for image generation | ✅ |
| Use multimodal models | ✅ |
| Integrate into applications | ✅ |

---

## Next Lab

[Lab 4: Azure AI Vision & Image Analysis →](lab-04-computer-vision.md)
