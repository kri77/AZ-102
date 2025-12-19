# Lab 12: Custom Vision Models

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will train custom image classification and object detection models using Azure Custom Vision.

**Learning Objectives:**
- Create Custom Vision projects
- Label and upload training images
- Train classification and object detection models
- Evaluate model performance
- Deploy and consume custom models

**Exam Relevance:** Implement custom vision models (10-15%)

---

## Scenario

**Contoso Manufacturing** needs to:

1. **Quality Inspection:** Classify products as pass/fail
2. **Defect Detection:** Detect and locate defects on products
3. **Inventory Counting:** Count items on warehouse shelves

---

## Steps

### Part A: Create Custom Vision Resources

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"

# Create Custom Vision training resource
az cognitiveservices account create \
    --name "custom-vision-training-$RANDOM" \
    --resource-group $RESOURCE_GROUP \
    --kind CustomVision.Training \
    --sku S0 \
    --location $LOCATION \
    --yes

# Create Custom Vision prediction resource
az cognitiveservices account create \
    --name "custom-vision-prediction-$RANDOM" \
    --resource-group $RESOURCE_GROUP \
    --kind CustomVision.Prediction \
    --sku S0 \
    --location $LOCATION \
    --yes
```

### Part B: Create Image Classification Project

#### Using Custom Vision Portal

1. Go to [Custom Vision Portal](https://www.customvision.ai/)
2. Sign in and create new project:
   - **Name:** Product Quality Classifier
   - **Resource:** Your training resource
   - **Project Type:** Classification
   - **Classification Type:** Multiclass
   - **Domain:** General [A2]
3. Click **Create project**

#### Upload Training Images

1. Click **Add images**
2. Upload images for each class:
   - `good_quality/` → Tag as "Good"
   - `defective/` → Tag as "Defective"
3. Minimum 15 images per tag (50+ recommended)

#### Train the Model

1. Click **Train**
2. Select **Quick Training** (or Advanced for more iterations)
3. Wait for training to complete

#### Evaluate Performance

Review metrics:
- **Precision:** Of predicted positives, how many are correct?
- **Recall:** Of actual positives, how many were found?
- **AP (Average Precision):** Overall accuracy per class

### Part C: Object Detection Project

1. Create new project:
   - **Project Type:** Object Detection
   - **Domain:** General [A2]

2. Upload images and draw bounding boxes around objects

3. Train and evaluate

### Part D: Python Implementation

```python
import os
from dotenv import load_dotenv
from azure.cognitiveservices.vision.customvision.training import CustomVisionTrainingClient
from azure.cognitiveservices.vision.customvision.prediction import CustomVisionPredictionClient
from azure.cognitiveservices.vision.customvision.training.models import ImageFileCreateBatch, ImageFileCreateEntry
from msrest.authentication import ApiKeyCredentials

load_dotenv()

# Training client
training_credentials = ApiKeyCredentials(in_headers={"Training-key": os.getenv("CV_TRAINING_KEY")})
trainer = CustomVisionTrainingClient(os.getenv("CV_TRAINING_ENDPOINT"), training_credentials)

# Prediction client
prediction_credentials = ApiKeyCredentials(in_headers={"Prediction-key": os.getenv("CV_PREDICTION_KEY")})
predictor = CustomVisionPredictionClient(os.getenv("CV_PREDICTION_ENDPOINT"), prediction_credentials)

def create_classification_project(name):
    """Create a new classification project."""
    # Get domain
    domains = trainer.get_domains()
    classification_domain = next(d for d in domains if d.type == "Classification" and "General" in d.name)
    
    project = trainer.create_project(name, domain_id=classification_domain.id)
    return project

def add_training_images(project_id, tag_name, image_folder):
    """Upload images for a tag."""
    # Create or get tag
    tags = trainer.get_tags(project_id)
    tag = next((t for t in tags if t.name == tag_name), None)
    if not tag:
        tag = trainer.create_tag(project_id, tag_name)
    
    # Upload images
    image_list = []
    for filename in os.listdir(image_folder):
        if filename.endswith(('.jpg', '.png', '.jpeg')):
            with open(os.path.join(image_folder, filename), 'rb') as f:
                image_list.append(ImageFileCreateEntry(
                    name=filename,
                    contents=f.read(),
                    tag_ids=[tag.id]
                ))
    
    # Upload in batches of 64
    for i in range(0, len(image_list), 64):
        batch = ImageFileCreateBatch(images=image_list[i:i+64])
        trainer.create_images_from_files(project_id, batch)
    
    print(f"Uploaded {len(image_list)} images for tag '{tag_name}'")

def train_project(project_id):
    """Train the project."""
    iteration = trainer.train_project(project_id)
    
    while iteration.status != "Completed":
        iteration = trainer.get_iteration(project_id, iteration.id)
        print(f"Training status: {iteration.status}")
        import time
        time.sleep(10)
    
    print("Training complete!")
    return iteration

def publish_iteration(project_id, iteration_id, publish_name):
    """Publish the trained model."""
    prediction_resource_id = os.getenv("CV_PREDICTION_RESOURCE_ID")
    trainer.publish_iteration(project_id, iteration_id, publish_name, prediction_resource_id)
    print(f"Published as '{publish_name}'")

def predict_image(project_id, publish_name, image_path):
    """Classify an image."""
    with open(image_path, 'rb') as f:
        results = predictor.classify_image(project_id, publish_name, f.read())
    
    print("Predictions:")
    for prediction in results.predictions:
        print(f"  {prediction.tag_name}: {prediction.probability:.2%}")
    
    return results.predictions

def predict_url(project_id, publish_name, image_url):
    """Classify an image from URL."""
    results = predictor.classify_image_url(project_id, publish_name, image_url)
    return results.predictions

# Example usage
if __name__ == "__main__":
    PROJECT_ID = os.getenv("CV_PROJECT_ID")
    PUBLISH_NAME = "production-v1"
    
    # Predict
    predictions = predict_image(PROJECT_ID, PUBLISH_NAME, "test_image.jpg")
    top_prediction = max(predictions, key=lambda p: p.probability)
    print(f"\nResult: {top_prediction.tag_name} ({top_prediction.probability:.2%})")
```

### Part E: Export Model for Edge Deployment

1. In Custom Vision portal, go to **Performance**
2. Click **Export**
3. Choose platform:
   - **TensorFlow** (Android, Linux)
   - **CoreML** (iOS)
   - **ONNX** (Windows, cross-platform)
   - **Docker** (container)
4. Download and integrate into your application

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Choose classification vs detection | ✅ |
| Label images | ✅ |
| Train custom models | ✅ |
| Evaluate metrics | ✅ |
| Publish and consume | ✅ |

---

## Next Lab

[Lab 13: Custom Language Models (CLU) →](lab-13-custom-language.md)
