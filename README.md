# Pizza Palace — Qwen3 Fine-Tuning

A domain-specific LLM fine-tuning project using Qwen3, Unsloth and QLoRA to build a restaurant customer support assistant.

## Overview

This project explores how a general-purpose large language model can be adapted to a specific business domain through supervised fine-tuning on conversational data.

## Technologies

- Python
- Qwen3
- Unsloth
- QLoRA and PEFT
- PyTorch
- Hugging Face Transformers
- Google Colab

## Project Workflow

1. Prepare conversational training and validation datasets.
2. Load the quantized pre-trained model.
3. Configure LoRA adapters.
4. Perform supervised fine-tuning.
5. Monitor training and validation loss.
6. Test the fine-tuned model through inference.
7. Prepare the model for deployment.

## Repository Contents

| File | Description |
|---|---|
| `Qwen3_PizzaPalace_finetune.ipynb` | Fine-tuning notebook |
| `pizza_palace_400_train.jsonl` | Training dataset |
| `pizza_palace_400_val.jsonl` | Validation dataset |

## Getting Started

Clone the repository, open the notebook in Google Colab, enable a GPU runtime, and execute the cells sequentially.

## Skills Demonstrated

LLM fine-tuning, model quantization, conversational dataset preparation, parameter-efficient training, model evaluation and inference.

## Author

**Saeed Basheir**

[LinkedIn](https://www.linkedin.com/in/saeed-basheir/) · [GitHub](https://github.com/Saeedindeed)
