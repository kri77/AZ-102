# Lab 4: Azure AI Vision & Image Analysis

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will work with Azure AI Vision to analyze images, extract text using OCR, detect objects, and understand the capabilities of the Image Analysis 4.0 API. This covers the built-in vision capabilities before you tackle custom models in a later lab.

**Learning Objectives:**
- Analyze images for tags, captions, and objects
- Extract text from images (OCR/Read API)
- Detect and recognize faces
- Use smart cropping and thumbnail generation
- Process images using REST API and SDK

**Exam Relevance:** Implement computer vision solutions (10-15%)

---

## Scenario

**Contoso Retail** needs to automate several image-related processes:

1. **Product Cataloging:** Auto-generate descriptions and tags for product images
2. **Document Processing:** Extract text from scanned receipts and labels
3. **Inventory Management:** Detect and count products on shelves
4. **Accessibility:** Generate alt-text for website images

You will build prototypes for each use case using Azure AI Vision.

---

## Prerequisites

- Azure subscription
- Resource group `rg-ai102-labs`
- Python 3.9+ with virtual environment
- Sample images (provided in steps)

---

## Steps

### Part A: Create Azure AI Vision Resource

**Objective:** Deploy Computer Vision service

#### Step 1: Create via CLI

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
VISION_NAME="vision-lab-$RANDOM"

# Create Computer Vision resource
az cognitiveservices account create \
    --name $VISION_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind ComputerVision \
    --sku S1 \
    --location $LOCATION \
    --yes

# Get endpoint and key
VISION_ENDPOINT=$(az cognitiveservices account show \
    --name $VISION_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "properties.endpoint" -o tsv)

VISION_KEY=$(az cognitiveservices account keys list \
    --name $VISION_NAME \
    --resource-group $RESOURCE_GROUP \
    --query "key1" -o tsv)

echo "Endpoint: $VISION_ENDPOINT"
echo "Key: $VISION_KEY"
```

---

### Part B: Image Analysis 4.0

**Objective:** Analyze images for visual features

#### Step 1: Test via REST API

```bash
# Sample image URL
IMAGE_URL="https://learn.microsoft.com/azure/ai-services/computer-vision/media/quickstarts/presentation.png"

# Analyze image - get caption, tags, objects
curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=caption,tags,objects,people,read" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$IMAGE_URL\"}"
```

#### Step 2: Understand Visual Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| `caption` | Natural language description | Alt-text generation |
| `denseCaptions` | Captions for image regions | Detailed descriptions |
| `tags` | Content tags with confidence | Categorization, search |
| `objects` | Detected objects with bounding boxes | Inventory, detection |
| `people` | People detection with bounding boxes | Crowd analysis |
| `read` | OCR text extraction | Document processing |
| `smartCrops` | Suggested crop regions | Thumbnails |

#### Step 3: Test Different Features

**Caption Generation:**
```bash
curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=caption&language=en&gender-neutral-caption=true" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$IMAGE_URL\"}"
```

**Object Detection:**
```bash
curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=objects" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$IMAGE_URL\"}"
```

---

### Part C: OCR and Text Extraction

**Objective:** Extract text from images

#### Step 1: Read API for Complex Documents

```bash
# Image with text
TEXT_IMAGE="https://learn.microsoft.com/azure/ai-services/computer-vision/media/quickstarts/presentation.png"

# Extract text using Read feature
curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=read" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$TEXT_IMAGE\"}"
```

#### Step 2: Handwritten Text

The Read API also handles handwritten text. Test with handwriting samples:

```bash
HANDWRITING_URL="https://upload.wikimedia.org/wikipedia/commons/d/d5/Handwriting_of_Swami_Vivekananda.jpg"

curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=read" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$HANDWRITING_URL\"}"
```

---

### Part D: Build Python Application

**Objective:** Create a comprehensive image analysis tool

#### Step 1: Set Up Project

```bash
mkdir vision-lab && cd vision-lab
python -m venv venv
source venv/bin/activate
pip install azure-ai-vision-imageanalysis python-dotenv pillow requests
```

#### Step 2: Create Configuration

Create `.env`:
```env
VISION_ENDPOINT=https://your-resource.cognitiveservices.azure.com
VISION_KEY=your-key-here
```

#### Step 3: Create Image Analyzer

Create `image_analyzer.py`:

```python
import os
import json
from dotenv import load_dotenv
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures
from azure.core.credentials import AzureKeyCredential

load_dotenv()

class ImageAnalyzer:
    """Comprehensive image analysis using Azure AI Vision."""
    
    def __init__(self):
        endpoint = os.getenv("VISION_ENDPOINT")
        key = os.getenv("VISION_KEY")
        self.client = ImageAnalysisClient(
            endpoint=endpoint,
            credential=AzureKeyCredential(key)
        )
    
    def analyze_from_url(self, image_url, features=None):
        """Analyze an image from URL."""
        if features is None:
            features = [
                VisualFeatures.CAPTION,
                VisualFeatures.DENSE_CAPTIONS,
                VisualFeatures.TAGS,
                VisualFeatures.OBJECTS,
                VisualFeatures.PEOPLE,
                VisualFeatures.READ
            ]
        
        result = self.client.analyze_from_url(
            image_url=image_url,
            visual_features=features,
            gender_neutral_caption=True,
            language="en"
        )
        
        return result
    
    def analyze_from_file(self, image_path, features=None):
        """Analyze a local image file."""
        if features is None:
            features = [
                VisualFeatures.CAPTION,
                VisualFeatures.TAGS,
                VisualFeatures.OBJECTS,
                VisualFeatures.READ
            ]
        
        with open(image_path, "rb") as f:
            image_data = f.read()
        
        result = self.client.analyze(
            image_data=image_data,
            visual_features=features,
            gender_neutral_caption=True,
            language="en"
        )
        
        return result
    
    def print_results(self, result):
        """Pretty print analysis results."""
        print("\n" + "=" * 60)
        print("IMAGE ANALYSIS RESULTS")
        print("=" * 60)
        
        # Caption
        if result.caption:
            print(f"\n📝 Caption: {result.caption.text}")
            print(f"   Confidence: {result.caption.confidence:.2%}")
        
        # Dense Captions
        if result.dense_captions:
            print(f"\n📋 Dense Captions ({len(result.dense_captions.list)}):")
            for caption in result.dense_captions.list[:5]:
                print(f"   - {caption.text} ({caption.confidence:.2%})")
        
        # Tags
        if result.tags:
            print(f"\n🏷️ Tags ({len(result.tags.list)}):")
            tags = sorted(result.tags.list, key=lambda t: t.confidence, reverse=True)
            for tag in tags[:10]:
                print(f"   - {tag.name}: {tag.confidence:.2%}")
        
        # Objects
        if result.objects:
            print(f"\n📦 Objects Detected ({len(result.objects.list)}):")
            for obj in result.objects.list:
                box = obj.bounding_box
                print(f"   - {obj.tags[0].name}: ({box.x}, {box.y}, {box.width}x{box.height})")
        
        # People
        if result.people:
            print(f"\n👥 People Detected: {len(result.people.list)}")
            for i, person in enumerate(result.people.list):
                box = person.bounding_box
                print(f"   Person {i+1}: confidence {person.confidence:.2%}")
        
        # Text (OCR)
        if result.read:
            print(f"\n📖 Text Extracted:")
            for block in result.read.blocks:
                for line in block.lines:
                    print(f"   {line.text}")
        
        print("\n" + "=" * 60)
    
    def generate_alt_text(self, image_url):
        """Generate accessibility alt-text for an image."""
        result = self.client.analyze_from_url(
            image_url=image_url,
            visual_features=[VisualFeatures.CAPTION, VisualFeatures.TAGS],
            gender_neutral_caption=True
        )
        
        caption = result.caption.text if result.caption else "Image"
        tags = [t.name for t in result.tags.list[:5]] if result.tags else []
        
        alt_text = caption
        if tags:
            alt_text += f" (contains: {', '.join(tags)})"
        
        return alt_text
    
    def extract_text(self, image_url):
        """Extract all text from an image."""
        result = self.client.analyze_from_url(
            image_url=image_url,
            visual_features=[VisualFeatures.READ]
        )
        
        lines = []
        if result.read:
            for block in result.read.blocks:
                for line in block.lines:
                    lines.append(line.text)
        
        return lines
    
    def detect_objects(self, image_url):
        """Detect and list all objects in an image."""
        result = self.client.analyze_from_url(
            image_url=image_url,
            visual_features=[VisualFeatures.OBJECTS]
        )
        
        objects = []
        if result.objects:
            for obj in result.objects.list:
                objects.append({
                    "name": obj.tags[0].name,
                    "confidence": obj.tags[0].confidence,
                    "bounding_box": {
                        "x": obj.bounding_box.x,
                        "y": obj.bounding_box.y,
                        "width": obj.bounding_box.width,
                        "height": obj.bounding_box.height
                    }
                })
        
        return objects


def main():
    """Demo the image analyzer."""
    analyzer = ImageAnalyzer()
    
    # Test images
    test_images = [
        {
            "name": "Presentation",
            "url": "https://learn.microsoft.com/azure/ai-services/computer-vision/media/quickstarts/presentation.png"
        },
        {
            "name": "Street Scene",
            "url": "https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Shibuya_Crossing.jpg/1200px-Shibuya_Crossing.jpg"
        }
    ]
    
    for image in test_images:
        print(f"\n\n🖼️ Analyzing: {image['name']}")
        print(f"URL: {image['url'][:60]}...")
        
        try:
            result = analyzer.analyze_from_url(image["url"])
            analyzer.print_results(result)
            
            # Generate alt text
            alt_text = analyzer.generate_alt_text(image["url"])
            print(f"\n♿ Suggested Alt-Text:\n   \"{alt_text}\"")
            
        except Exception as e:
            print(f"Error analyzing image: {e}")


if __name__ == "__main__":
    main()
```

#### Step 4: Run the Application

```bash
python image_analyzer.py
```

---

### Part E: Smart Cropping and Thumbnails

**Objective:** Generate smart thumbnails

#### Step 1: Smart Crop via API

```bash
# Generate a smart-cropped thumbnail
curl -X POST "$VISION_ENDPOINT/computervision/imageanalysis:analyze?api-version=2024-02-01&features=smartCrops&smartcrops-aspect-ratios=1.0,1.5" \
    -H "Ocp-Apim-Subscription-Key: $VISION_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"url\": \"$IMAGE_URL\"}"
```

The response includes suggested crop regions for different aspect ratios.

---

## Validation

Verify your lab completion:

- [ ] Vision resource created and accessible
- [ ] Caption generation returns meaningful descriptions
- [ ] Tags are extracted with confidence scores
- [ ] Object detection identifies items with bounding boxes
- [ ] OCR extracts text from images
- [ ] Python SDK application runs successfully
- [ ] Alt-text generation produces accessible descriptions

---

## Cleanup

```bash
# Delete the Vision resource
az cognitiveservices account delete \
    --name $VISION_NAME \
    --resource-group $RESOURCE_GROUP

# Or keep for later labs
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Select visual features for image processing | ✅ |
| Detect objects and generate tags | ✅ |
| Extract text from images (OCR) | ✅ |
| Convert handwritten text | ✅ |
| Include image analysis in requests | ✅ |
| Interpret image processing responses | ✅ |

---

## Next Lab

[Lab 5: Azure AI Language & Text Analytics →](lab-05-language-services.md)
