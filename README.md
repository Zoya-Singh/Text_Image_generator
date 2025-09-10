Text to Image Generator:

This project generates high-quality images from natural language text prompts using Stable Diffusion.
It was built to explore how AI models can transform written descriptions into visual outputs.
The repository contains a Jupyter Notebook implementation where users can enter any prompt 
(e.g., “A futuristic city skyline at night with neon lights”) and view the generated images.

Overview
This project implements a text-to-image generation pipeline using the Stable Diffusion model.
It converts natural language prompts into images,
enabling exploration of generative models for creative and research purposes. 
The repository contains a Jupyter Notebook implementation that demonstrates the full workflow: preparing the prompt, 
running the model inference, saving outputs and visualizing results.
The goal of this project was to understand how diffusion-based generative models map text embeddings into visual outputs, 
experiment with prompt engineering and model parameters, and produce a reproducible notebook that documents the full experiment lifecycle.


Features

Prompt-based generation – Input any natural language description.
AI-generated images – Produces unique images using Stable Diffusion.
Notebook-based workflow – Easy to understand, step-by-step execution.
Customizable prompts – Experiment with different creative inputs.
Output storage – Save generated images locally.


Tech Stack:

Python 3.x
PyTorch – Deep learning framework
Diffusers (HuggingFace) – Stable Diffusion pipeline
Transformers – For text embeddings
PIL (Pillow) – Image handling
