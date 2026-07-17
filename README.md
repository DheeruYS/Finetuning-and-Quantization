## Fine-tuning and Quantization of GPT-2 for Text Classification
---

## 📊 Results Summary

### Model Performance

| Model | Accuracy | F1-Score | Size (MB) | Inference (ms) | Compression |
|-------|----------|----------|-----------|----------------|-------------|
| Baseline FP32 | 0.9459 | 0.9458 | 474.71 | 94.13 | 1.00x |
| INT8 Scratch | 0.9459 | 0.9458 | 118.68 | 96.00 | 4.00x |
| INT8 BitsAndBytes | 0.9459 | 0.9458 | 168.36 | 247.94 | 2.82x |
| NF4 BitsAndBytes | 0.9458 | 0.9457 | 127.86 | 56.37 | 3.71x |

### Key Findings

- **Best Overall:** NF4 BitsAndBytes (40% faster, 3.71x compression, minimal accuracy loss)
- **Best Compression:** INT8 Scratch (4x reduction, 75% memory savings)
- **Accuracy Preservation:** All quantization methods maintain >94.5% accuracy

---

## 📝 Implementation Details

### Dataset
- **Name:** AG News
- **Task:** 4-class text classification (World, Sports, Business, Sci/Tech)
- **Training samples:** 120,000
- **Test samples:** 7,600

### Model Architecture
- **Base Model:** GPT-2 (124.4M parameters)
- **Fine-tuning:** Full parameter training for 3 epochs
- **Optimizer:** AdamW (lr=2e-5)
- **Batch size:** 16
- **Max sequence length:** 128 tokens

### Quantization Methods

#### 1. INT8 Scratch Implementation
- Custom linear quantization: FP32 → INT8
- Per-tensor scale and zero-point calculation
- Symmetric quantization range: [-128, 127]
- Dequantization at model load time

#### 2. INT8 BitsAndBytes
- Library-optimized 8-bit quantization
- Dynamic quantization during inference
- Mixed-precision support

#### 3. NF4 BitsAndBytes
- 4-bit NormalFloat quantization
- Asymmetric bins optimized for normally distributed weights
- Double quantization enabled
- Compute dtype: float16

## 📚 References

### Papers
- **GPT-2:** Radford et al. (2019) - "Language Models are Unsupervised Multitask Learners"
- **Quantization:** Jacob et al. (2018) - "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference"
- **BitsAndBytes:** Dettmers et al. (2022) - "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale"
- **NF4:** Dettmers et al. (2023) - "QLoRA: Efficient Finetuning of Quantized LLMs"

### Libraries
- **Transformers:** https://huggingface.co/docs/transformers
- **BitsAndBytes:** https://github.com/TimDettmers/bitsandbytes
- **PyTorch:** https://pytorch.org/

---

### Task 1: Evaluation Metrics
- Analysis of ROUGE, BLEU, BERTScore
- Reference-free evaluation (Perplexity)
- Custom metric: Semantic Coherence Score (SCS)

### Task 2: Fine-tuning and Quantization
- **2.1:** Baseline FP32 fine-tuning
- **2.2:** Custom INT8 quantization implementation
- **2.3:** Library-based 8-bit and 4-bit quantization
- **2.4:** Comprehensive analysis and reporting

---

## 📄 License

Educational use only. Implementation created for Advanced NLP coursework.

---

## 🙏 Acknowledgments

- HuggingFace team for Transformers library
- Tim Dettmers for BitsAndBytes library
- AG News dataset creators
- Course instructors and TAs

---