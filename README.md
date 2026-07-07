# Generative AI by Hand

**Tracing LLMs, Diffusion, and Transformers with Pencil and Paper**  
*By Chaman Singh Verma*

---

## 📖 The Philosophy
Most machine learning resources treat neural network operations as a black box—wrapping attention blocks, backpropagation tapes, and diffusion parameters in high-level library functions (like `model.forward()` or `loss.backward()`). 

This workbook is designed to strip away those abstractions. By tracing small-scale matrix operations, activation layers, reinforcement learning rewards, and context windows by hand, you will develop a deep, whiteboard-ready intuition of the mathematical machinery powering modern generative AI models (including Llama-3, DeepSeek-R1, and Sora).

---

## 🛠️ Book Structure
The workbook is organized into **30 chapters** featuring exactly **114 exercises**:

1. **Foundations (Chapters 1–7):** Matrix algebra (determinants, eigenvalues, SVD, OLS linear probing), probability basics, text tokenization (BPE, byte-level models), MLE sequence likelihoods, multi-head attention (MQA, GQA, sparse, online Softmax), and positional encodings (sinusoidal, RoPE, RoPE scaling).
2. **Calculus & Autograd (Chapters 8–12):** Derivatives, Jacobian multiplication, Wengert list backpropagation (reverse-mode autodiff, gradient clipping, weight decay), activation functions (GLU, SwiGLU, GELU), and an end-to-end mathematical capstone trace of a single-layer Transformer block.
3. **Advanced Sequences & Alignment (Chapters 13–16):** Recurrent sequences (RNN, LSTM cell state), Mixture of Experts (MoE routing, Switch Transformers), vector embeddings and RAG search (Cosine matching, Reciprocal Rank Fusion), and RLHF alignment math (PPO clipped objectives, DPO, GRPO, KTO).
4. **Diffusion & Latents (Chapters 17–20):** Variational Autoencoders (VAEs), reparameterization tricks, DDPM forward/reverse diffusion noising schedules, classifier-free guidance (CFG), custom training loops (Adam parameter updates, cosine learning rate decay), and cross-family comparative mappings.
5. **Systems, Projections & Scaling (Chapters 21–26):** Multimodal foundations (CLIP contrastive alignment, Sora's AdaLN normalizations, video spacetime patching, audio spectrogram projection), agentic context accumulation scaling ($O(K^2)$ token cost loops), tool Softmax routing, optimization foundations (GANs, perplexity metrics), nanoGPT code walk-throughs (parameter counting, causal self-attention), PyTorch autograd runtimes, and KV cache compression (TurboQuant).
6. **Interface, Search & Acceleration (Chapters 27–30):** A paper-reading checklist guide, whiteboard interview preparation questions, test-time reasoning (Chain of Thought, Tree of Thoughts value search), and inference acceleration (parallel speculative decoding rejection sampling, sliding window local causal masking).
7. **Appendix A (Solutions):** Detailed, step-by-step arithmetic solutions for every single exercise in the book.

---

## 🚀 How to Build the Manuscript
The book is written in LaTeX using a clean book structure. To compile the `.tex` source file into a high-quality PDF:

### **Prerequisites**
You need a LaTeX distribution installed on your system:
*   **macOS:** [MacTeX](https://www.tug.org/mactex/)
*   **Linux/Ubuntu:** `sudo apt-get install texlive-full`
*   **Windows:** [MiKTeX](https://miktex.org/)

### **Compilation Commands**
To compile all indexes, table of contents, and cross-references correctly, run `pdflatex` twice in your shell terminal:
```bash
# First pass to generate auxiliary outline mappings
pdflatex -interaction=nonstopmode generate_ai_by_hand_book.tex

# Second pass to resolve all internal cross-references
pdflatex -interaction=nonstopmode generate_ai_by_hand_book.tex
```
The output file will be written to `generate_ai_by_hand_book.pdf`.

---

## 📂 Key Files
*   `generate_ai_by_hand_book.tex`: The main LaTeX source file containing the textbook manuscript.
*   `generate_ai_by_hand_book.pdf`: The final, compiled, publication-ready PDF document (**262 pages, 114 exercises**).
*   `README.md`: This project summary guide.
