# PG-GPT

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ebhosdest/pg-gpt/blob/main/pg_gpt.ipynb)


A decoder-only Transformer language model trained from scratch on Paul Graham's essays. Implemented in PyTorch following the architecture from *Attention Is All You Need* (Vaswani et al., 2017).

## Highlights

- **Architecture:** Decoder-only Transformer (the GPT family)
- **Parameters:** 4.79M
- **Training corpus:** Paul Graham essays (2.94M characters)
- **Training time:** 23.6 minutes on a free Colab T4 GPU
- **Final validation loss:** 1.18 (perplexity ≈ 3.26)

## Architecture details

| Component                  | Value                                  |
|----------------------------|----------------------------------------|
| Embedding dimension        | 256                                    |
| Attention heads            | 8 (head dim 32)                        |
| Transformer blocks         | 6                                      |
| Context window             | 128 tokens                             |
| Vocabulary                 | 103 (character-level)                  |
| Optimizer                  | AdamW with cosine LR schedule + warmup |
| Weight tying               | Input embeddings tied to output head   |

## How to run

1. Open `pg_gpt.ipynb` in Google Colab
2. Set runtime to GPU: **Runtime → Change runtime type → T4 GPU**
3. Run all cells top to bottom
4. Total runtime: ~25 minutes

## Sample output

> *"The most important quality in a founder is a language for the problem."*

The model has no semantic understanding of any word it generates. It has learned the statistical structure of Paul Graham's prose at the character level, and produces text that matches that structure. This is the same mechanism behind hallucination in large language models, made transparent at small scale.

## References

- Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS 2017.
- Karpathy, A. (2022). *nanoGPT*. Reference implementation.

## License

Code is MIT licensed. Training data (Paul Graham essays) is the property of Paul Graham — see [paulgraham.com](http://www.paulgraham.com/articles.html).
