## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:

To develop an interactive image generation application using the Stable Diffusion model and Gradio framework. The application accepts text prompts and generates images based on user input. It also provides options to customize image generation using negative prompts, inference steps, guidance scale, width, and height.

### DESIGN STEPS:

#### STEP 1:
- Import the required libraries such as OS, Requests, JSON, PIL, Base64, and Gradio.
- Load the Hugging Face API key and configure the Stable Diffusion text-to-image API endpoint.

#### STEP 2:
- Create helper functions to send text prompts and parameters to the Stable Diffusion API.
- Convert the generated Base64 image output into a PIL image for display.

#### STEP 3:
- Develop an interactive Gradio interface with input fields for positive prompt, negative prompt, inference steps, guidance scale, width, and height.
- Generate and display the image using the Submit button.
### PROGRAM:
```
import os
import io
import IPython.display
from PIL import Image
import base64 
from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv()) # read local .env file
hf_api_key = os.environ['HF_API_KEY']

# Helpfunction
import requests, json

#Text-to-image endpoint
def get_completion(inputs, parameters=None, ENDPOINT_URL=os.environ['HF_API_TTI_BASE']):
    headers = {
      "Authorization": f"Bearer {hf_api_key}",
      "Content-Type": "application/json"
    }   
    data = { "inputs": inputs }
    if parameters is not None:
        data.update({"parameters": parameters})
    response = requests.request("POST",
                                ENDPOINT_URL,
                                headers=headers,
                                data=json.dumps(data))
    return json.loads(response.content.decode("utf-8"))


prompt = "a pomerian on a street"
result = get_completion(prompt)
IPython.display.HTML(f'<img src="data:image/png;base64,{result}" />')

import gradio as gr 

#A helper function to convert the PIL image to base64
#so you can send it to the API
def base64_to_pil(img_base64):
    base64_decoded = base64.b64decode(img_base64)
    byte_stream = io.BytesIO(base64_decoded)
    pil_image = Image.open(byte_stream)
    return pil_image

def generate(prompt):
    output = get_completion(prompt)
    result_image = base64_to_pil(output)
    return result_image

gr.close_all()
demo = gr.Interface(fn=generate,
                    inputs=[gr.Textbox(label="Your prompt")],
                    outputs=[gr.Image(label="Result")],
                    title="Image Generation with Stable Diffusion",
                    description="Generate any image with Stable Diffusion",
                    allow_flagging="never",
                    examples=["the spirit of a tamagotchi wandering in the city of Vienna","a mecha robot in a favela"])

demo.launch(share=True)

import gradio as gr 

#A helper function to convert the PIL image to base64 
# so you can send it to the API
def base64_to_pil(img_base64):
    base64_decoded = base64.b64decode(img_base64)
    byte_stream = io.BytesIO(base64_decoded)
    pil_image = Image.open(byte_stream)
    return pil_image

def generate(prompt, negative_prompt, steps, guidance, width, height):
    params = {
        "negative_prompt": negative_prompt,
        "num_inference_steps": steps,
        "guidance_scale": guidance,
        "width": width,
        "height": height
    }
    
    output = get_completion(prompt, params)
    pil_image = base64_to_pil(output)
    return pil_image

gr.close_all()
demo = gr.Interface(fn=generate,
                    inputs=[
                        gr.Textbox(label="Your prompt"),
                        gr.Textbox(label="Negative prompt"),
                        gr.Slider(label="Inference Steps", minimum=1, maximum=100, value=25,
                                 info="In how many steps will the denoiser denoise the image?"),
                        gr.Slider(label="Guidance Scale", minimum=1, maximum=20, value=7, 
                                  info="Controls how much the text prompt influences the result"),
                        gr.Slider(label="Width", minimum=64, maximum=512, step=64, value=512),
                        gr.Slider(label="Height", minimum=64, maximum=512, step=64, value=512),
                    ],
                    outputs=[gr.Image(label="Result")],
                    title="Image Generation with Stable Diffusion",
                    description="Generate any image with Stable Diffusion",
                    allow_flagging="never"
                    )

demo.launch(share=True, server_port=int(os.environ['PORT2']))

demo.close()


```

### OUTPUT:
<img width="959" height="465" alt="image" src="https://github.com/user-attachments/assets/f22e21a0-f4be-43bf-819e-fb6a860d9c47" />
<img width="955" height="461" alt="image" src="https://github.com/user-attachments/assets/444484d4-9bfb-4273-8143-7c9ef0fd8918" />

<img width="955" height="442" alt="image" src="https://github.com/user-attachments/assets/84c18bea-f3ff-437a-ada7-4c02ec900131" />


### RESULT:
Thus, an interactive image generation application using the Stable Diffusion model and Gradio framework was successfully developed and implemented. The application generates images based on user-provided text prompts with customizable generation parameters.





### RESULT:
Thus, an interactive image generation application using the Stable Diffusion model and Gradio framework was successfully developed and implemented. The application generates images based on user-provided text prompts with customizable generation parameters.




### RESULT:
Thus, an interactive image generation application using the Stable Diffusion model and Gradio framework was successfully developed and implemented. The application generates images based on user-provided text prompts with customizable generation parameters.





### RESULT:
Thus, an interactive image generation application using the Stable Diffusion model and Gradio framework was successfully developed and implemented. The application generates images based on user-provided text prompts with customizable generation parameters.

