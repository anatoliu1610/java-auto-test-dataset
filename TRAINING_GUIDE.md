# DeepSeek-Coder Fine-tuning on Google Colab

## Quick Start Guide

### Step 1: Prepare Dataset
Upload `dataset.jsonl` to Google Drive:
- Path: `/content/drive/MyDrive/java-auto-test-dataset/dataset.jsonl`

### Step 2: Open Colab
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Upload `colab-notebook.ipynb` or create new notebook

### Step 3: Run Cells
Follow the notebook cells in order:

1. **Mount Drive** - Connect your Google Drive
2. **Install** - Install LLaMA-Factory
3. **Clone** - Get LLaMA-Factory repo
4. **Config** - Setup dataset config
5. **Upload** - Put dataset on Drive
6. **Train** - Start training (T4 GPU ~30 min)
7. **Export** - Merge LoRA weights
8. **Download** - Get your model

## Training Options

### If T4 (15GB VRAM):
```bash
--per_device_train_batch_size 4
--gradient_accumulation_steps 4
```

### If A100 (40GB VRAM):
```bash
--per_device_train_batch_size 8
--gradient_accumulation_steps 2
```

### If T4 + OOM:
```bash
--per_device_train_batch_size 2
--gradient_accumulation_steps 8
```

## Model Options

| Model | Size | VRAM Needed |
|-------|------|-------------|
| DeepSeek-Coder-1.3B | 2.6GB | ~4GB |
| DeepSeek-Coder-6.7B | 13GB | ~16GB |
| DeepSeek-Coder-33B | 66GB | ~48GB |

## After Training

### Option A: Use with Ollama
```bash
# Convert to GGUF format
llama.cpp convert-hf-to-gguf /content/drive/MyDrive/finetuned-model-merged

# Or use Ollama directly
ollama create java-tester -f Modelfile
ollama run java-tester "Напиши тест логина"
```

### Option B: Use with LM Studio
- Download merged model from Drive
- Import in LM Studio
- Chat locally

## Tips

1. **More data = better model** (add 100-500+ examples)
2. **3 epochs** is good starting point
3. **LoRA** = faster + uses less VRAM
4. **Temperature 0.7** for balanced responses
