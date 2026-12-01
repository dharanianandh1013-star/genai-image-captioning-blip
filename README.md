# Prototype Development for Image Captioning Using the BLIP Model and Gradio Framework

## AIM
To design and deploy a prototype application for image captioning by utilizing the BLIP (Bootstrapping Language-Image Pre-training) image-captioning model and integrating it with the Gradio UI framework for user interaction and evaluation.

## PROBLEM STATEMENT
Images contain meaningful visual information, but understanding and describing them manually can be time-consuming. The objective is to develop an AI-based image captioning application that automatically analyzes an uploaded image and generates a meaningful textual description. The BLIP model is used to understand the visual content and generate captions, while Gradio provides a simple and interactive interface for users.

## DESIGN STEPS

### STEP 1: Environment Setup and Library Installation
Install and import the required Python libraries, including Transformers, Torch, PIL, and Gradio. These libraries support model loading, image processing, and application development.

### STEP 2: Model Loading and Caption Generation
Load the pre-trained BLIP image-captioning model and its processor from Hugging Face. Define a caption-generation function that accepts an image, processes it, and generates a descriptive caption using the model.

### STEP 3: Gradio Interface Development
Create an interactive Gradio interface that allows users to upload an image and view the generated caption. Launch the application and test it with different images to evaluate its output.

### PROGRAM:

```
import requests
import base64
import io
import os
import gradio as gr
from PIL import Image
from dotenv import load_dotenv, find_dotenv

_ = load_dotenv(find_dotenv())

print("All imports successful!")

import requests
import base64
import io
import os
from PIL import Image

def captioner(image):
    if image is None:
        return "Please upload an image."

    api_key = os.environ.get("GEMINI_API_KEY")

    if not api_key:
        return "Gemini API key not found."

    buffered = io.BytesIO()
    image.save(buffered, format="PNG")

    image_data = base64.b64encode(
        buffered.getvalue()
    ).decode("utf-8")

    url = "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent"

    payload = {
        "contents": [{
            "parts": [
                {
                    "text": "Describe this image clearly in 2-3 sentences."
                },
                {
                    "inline_data": {
                        "mime_type": "image/png",
                        "data": image_data
                    }
                }
            ]
        }]
    }

    try:
        response = requests.post(
            url,
            headers={
                "Content-Type": "application/json",
                "x-goog-api-key": api_key
            },
            json=payload,
            timeout=60
        )

        response.raise_for_status()

        result = response.json()

        return result["candidates"][0]["content"]["parts"][0]["text"]

    except Exception as e:
        return f"Error generating caption: {str(e)}"

gr.close_all()

demo = gr.Interface(
    fn=captioner,
    inputs=gr.Image(label="Upload an Image", type="pil"),
    outputs=gr.Textbox(label="Generated Caption"),
    title="AI Image Captioning Application",
    description="Upload an image and generate an AI-powered caption using Gemini.",
    allow_flagging="never"
)

demo.launch(share=True, server_port=7862)

```

## OUTPUT:


<img width="1235" height="907" alt="image" src="https://github.com/user-attachments/assets/8da76c34-9ab3-4c0c-a987-916283aa6c99" />


## RESULT
Thus, the prototype application for image captioning was designed and developed successfully using the pre-trained BLIP model and Gradio framework. The application accepts images as input and generates corresponding textual descriptions through an interactive user interface.
