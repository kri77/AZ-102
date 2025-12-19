# Lab 6: Speech Services & Translation

[← Back to Lab Index](../README.md)

---

## Summary

In this lab, you will work with Azure AI Speech services for speech-to-text, text-to-speech, and speech translation. You'll also explore SSML for customizing speech output and Azure Translator for text translation.

**Learning Objectives:**
- Implement speech-to-text recognition
- Generate speech from text with customization
- Use SSML for advanced speech synthesis
- Translate speech in real-time
- Translate text and documents

**Exam Relevance:** Process and translate speech (Part of 15-20%)

---

## Scenario

**Contoso Global Communications** needs to build:

1. **Voice Transcription:** Convert customer calls to text for analysis
2. **Voice Assistant:** Generate natural-sounding responses
3. **Multilingual Support:** Real-time translation for global customers
4. **Document Translation:** Translate product manuals to multiple languages

---

## Steps

### Part A: Create Resources

```bash
RESOURCE_GROUP="rg-ai102-labs"
LOCATION="eastus"
SPEECH_NAME="speech-lab-$RANDOM"
TRANSLATOR_NAME="translator-lab-$RANDOM"

# Create Speech resource
az cognitiveservices account create \
    --name $SPEECH_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind SpeechServices \
    --sku S0 \
    --location $LOCATION \
    --yes

# Create Translator resource
az cognitiveservices account create \
    --name $TRANSLATOR_NAME \
    --resource-group $RESOURCE_GROUP \
    --kind TextTranslation \
    --sku S1 \
    --location global \
    --yes

# Get credentials
SPEECH_KEY=$(az cognitiveservices account keys list --name $SPEECH_NAME --resource-group $RESOURCE_GROUP --query "key1" -o tsv)
TRANSLATOR_KEY=$(az cognitiveservices account keys list --name $TRANSLATOR_NAME --resource-group $RESOURCE_GROUP --query "key1" -o tsv)
```

### Part B: Set Up Project

```bash
mkdir speech-lab && cd speech-lab
python -m venv venv
source venv/bin/activate
pip install azure-cognitiveservices-speech python-dotenv requests
```

Create `.env`:
```env
SPEECH_KEY=your-speech-key
SPEECH_REGION=eastus
TRANSLATOR_KEY=your-translator-key
```

### Part C: Speech-to-Text

Create `speech_to_text.py`:

```python
import os
import azure.cognitiveservices.speech as speechsdk
from dotenv import load_dotenv

load_dotenv()

def recognize_from_microphone():
    """Recognize speech from microphone."""
    speech_config = speechsdk.SpeechConfig(
        subscription=os.getenv("SPEECH_KEY"),
        region=os.getenv("SPEECH_REGION")
    )
    speech_config.speech_recognition_language = "en-US"
    
    audio_config = speechsdk.audio.AudioConfig(use_default_microphone=True)
    recognizer = speechsdk.SpeechRecognizer(speech_config=speech_config, audio_config=audio_config)
    
    print("Speak into your microphone...")
    result = recognizer.recognize_once_async().get()
    
    if result.reason == speechsdk.ResultReason.RecognizedSpeech:
        print(f"Recognized: {result.text}")
        return result.text
    elif result.reason == speechsdk.ResultReason.NoMatch:
        print("No speech could be recognized")
    return None

if __name__ == "__main__":
    recognize_from_microphone()
```

### Part D: Text-to-Speech with SSML

Create `text_to_speech.py`:

```python
import os
import azure.cognitiveservices.speech as speechsdk
from dotenv import load_dotenv

load_dotenv()

def synthesize_text(text, voice_name="en-US-JennyNeural"):
    """Convert text to speech."""
    speech_config = speechsdk.SpeechConfig(
        subscription=os.getenv("SPEECH_KEY"),
        region=os.getenv("SPEECH_REGION")
    )
    speech_config.speech_synthesis_voice_name = voice_name
    
    synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config)
    result = synthesizer.speak_text_async(text).get()
    
    if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
        print("Speech synthesized successfully")

def synthesize_ssml():
    """Demonstrate SSML capabilities."""
    speech_config = speechsdk.SpeechConfig(
        subscription=os.getenv("SPEECH_KEY"),
        region=os.getenv("SPEECH_REGION")
    )
    synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config)
    
    ssml = """
    <speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis" xml:lang="en-US">
        <voice name="en-US-JennyNeural">
            Welcome to <emphasis level="strong">Contoso</emphasis>.
            <break time="500ms"/>
            <prosody rate="slow" pitch="low">
                This is important information.
            </prosody>
        </voice>
    </speak>
    """
    
    result = synthesizer.speak_ssml_async(ssml).get()
    return result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted

if __name__ == "__main__":
    synthesize_text("Hello! Welcome to Azure Speech services.")
    synthesize_ssml()
```

### Part E: Text Translation

Create `translation.py`:

```python
import os
import requests
import uuid
from dotenv import load_dotenv

load_dotenv()

def translate(text, target_languages):
    """Translate text to multiple languages."""
    endpoint = "https://api.cognitive.microsofttranslator.com/translate"
    
    params = {'api-version': '3.0', 'to': target_languages}
    headers = {
        'Ocp-Apim-Subscription-Key': os.getenv("TRANSLATOR_KEY"),
        'Ocp-Apim-Subscription-Region': os.getenv("SPEECH_REGION"),
        'Content-type': 'application/json',
        'X-ClientTraceId': str(uuid.uuid4())
    }
    
    response = requests.post(endpoint, params=params, headers=headers, json=[{'text': text}])
    return response.json()

if __name__ == "__main__":
    text = "Azure AI services are powerful tools for developers."
    result = translate(text, ['es', 'fr', 'de'])
    
    print(f"Original: {text}\n")
    for translation in result[0]['translations']:
        print(f"{translation['to']}: {translation['text']}")
```

---

## Key Exam Topics Covered

| Topic | Covered |
|-------|---------|
| Implement speech-to-text | ✅ |
| Implement text-to-speech | ✅ |
| Use SSML | ✅ |
| Translate text | ✅ |

---

## Next Lab

[Lab 7: Azure AI Search Fundamentals →](lab-07-ai-search.md)
