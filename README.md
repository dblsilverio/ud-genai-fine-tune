# Udacity - GenAI Nanodegree

## Generative AI Fundamentals

## Lightweight Fine-Tuning Project

Parameter-efficient fine-tuning (PEFT) using LoRA on GPT-2 for sentiment classification.

### Requirements

- Python 3.10+
- uv

### Setup

```bash
# Install uv if not installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment and install dependencies
uv venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows

uv pip install torch "transformers<4.46" datasets peft numpy jupyter
```

### Run

```bash
jupyter notebook LightweightFineTuning.ipynb
```

### Project Structure

- `LightweightFineTuning.ipynb` - Main notebook with PEFT implementation
- `/tmp/peft_model/` - Saved fine-tuned model weights (created after training)

### References

- [PEFT Documentation](https://huggingface.co/docs/peft/index)
- [LoRA Conceptual Guide](https://huggingface.co/docs/peft/main/en/conceptual_guides/lora)
- [LoRA Methods Task Guide](https://huggingface.co/docs/peft/en/task_guides/lora_based_methods)
- [LoRA API Reference](https://huggingface.co/docs/peft/package_reference/lora)
