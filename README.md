\# Pizza Palace | Qwen3 LLM Fine-Tuning



Domain-specific fine-tuning of Qwen3-4B using Unsloth and QLoRA to develop a conversational customer support assistant for a pizza restaurant.



!\[Python](https://img.shields.io/badge/Python-3776AB?logo=python\&logoColor=white)

!\[PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch\&logoColor=white)

!\[Qwen3](https://img.shields.io/badge/Model-Qwen3--4B-blue)

!\[Unsloth](https://img.shields.io/badge/Framework-Unsloth-green)

!\[QLoRA](https://img.shields.io/badge/Fine--Tuning-QLoRA-orange)



\## Project Overview



This project demonstrates an end-to-end large language model fine-tuning workflow, from conversational dataset preparation to model training, evaluation, inference, and deployment preparation.



The objective is to adapt a general-purpose language model into a specialized customer support assistant capable of providing friendly, context-aware responses grounded in a restaurant menu.



\## Key Features



\- Parameter-efficient fine-tuning using QLoRA

\- 4-bit model quantization for reduced GPU memory usage

\- Conversational dataset preprocessing using ChatML

\- Supervised fine-tuning with assistant-only loss masking

\- Training and validation loss monitoring

\- Post-training inference testing

\- Model export workflows for Ollama and vLLM



\## Technical Stack



| Component | Technology |

|---|---|

| Base Model | Qwen3-4B |

| Fine-Tuning | QLoRA |

| Framework | Unsloth |

| Deep Learning | PyTorch |

| Training | Hugging Face TRL |

| Dataset Processing | Hugging Face Datasets |

| Visualization | Matplotlib |

| Environment | Google Colab / NVIDIA T4 |

| Deployment Targets | Ollama, vLLM |



\## Training Workflow



```mermaid

flowchart TD

&#x20;   A\[Conversational Dataset] --> B\[Chat Template Formatting]

&#x20;   B --> C\[Qwen3-4B 4-bit Model]

&#x20;   C --> D\[LoRA Adapters]

&#x20;   D --> E\[Supervised Fine-Tuning]

&#x20;   E --> F\[Loss Evaluation]

&#x20;   F --> G\[Inference Testing]

&#x20;   G --> H\[GGUF Export]

&#x20;   G --> I\[Merged 16-bit Export]

&#x20;   H --> J\[Ollama]

&#x20;   I --> K\[vLLM]

```



\## Dataset



The project uses conversational JSONL datasets structured around restaurant customer support interactions.



Each conversation contains:



\- System instructions and restaurant menu

\- Customer inquiries

\- Expected assistant responses



Separate training and validation datasets are used to monitor model generalization.



\## Training Configuration



| Hyperparameter | Value |

|---|---|

| Quantization | 4-bit |

| LoRA Rank | 16 |

| LoRA Alpha | 16 |

| LoRA Dropout | 0 |

| Maximum Sequence Length | 1024 |

| Learning Rate | 2e-4 |

| Training Epochs | 3 |

| Batch Size | 2 |

| Gradient Accumulation | 4 |

| Effective Batch Size | 8 |

| Optimizer | AdamW 8-bit |

| Evaluation Interval | 20 steps |

| Random Seed | 3407 |



\## Evaluation



The notebook monitors training and validation loss throughout the fine-tuning process to assess learning behavior and identify potential overfitting.



Post-training inference testing examines the model's ability to respond to customer inquiries using the provided restaurant menu.



\## Model Export and Deployment



| Format | Intended Use |

|---|---|

| LoRA Adapters | Lightweight checkpoint and reuse |

| GGUF Q4\_K\_M | Local inference using Ollama |

| Merged 16-bit | GPU-based serving using vLLM |



\## Repository Structure



```text

QwenPizzaFinetning/

├── README.md

├── .gitignore

├── Qwen3\_PizzaPalace\_finetune.ipynb

├── pizza\_palace\_400\_train.jsonl

└── pizza\_palace\_400\_val.jsonl

```



\## Getting Started



1\. Clone this repository.

2\. Open the Jupyter notebook in Google Colab.

3\. Enable a GPU runtime.

4\. Upload the training and validation datasets.

5\. Execute the notebook cells sequentially.

6\. Evaluate the model and export the desired format.



\## Skills Demonstrated



\- Large Language Model Fine-Tuning

\- Parameter-Efficient Fine-Tuning (PEFT)

\- Model Quantization

\- Conversational Data Preparation

\- Supervised Fine-Tuning

\- Model Evaluation

\- GPU Memory Optimization

\- LLM Deployment Preparation



\## Author



\*\*Saeed Basheir\*\*



\[GitHub](https://github.com/Saeedindeed) |

\[LinkedIn](https://www.linkedin.com/in/saeed-basheir/)

