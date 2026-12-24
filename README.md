# ft-models

Model artifacts for FimTale's search, published as GitHub releases. Deploys pin each artifact by URL and
SHA-256 (ft-go `tools/encoder/model.json`), so a file here is never replaced in place: a new version gets a
new release.

## qwen3-embedding-4b-lora-13c

A LoRA adapter for Qwen3-Embedding-4B, fine-tuned to match Chinese My Little Pony fan fiction to readers'
natural-language requests (premise, characters, pairings, tone), including fandom nicknames for characters
and pairings.

- File: `qwen3-embedding-4b-fimtale-lora-13c-f16.gguf`, 66 MB, F16. Rank 16, alpha 32, on the attention and
  MLP projections. SHA-256 `87a03c1e96e8137d5611c41ea013d989f67062834df65239541f78d44db2b6ac`.
- It only works on the base it was trained for, unchanged: `Qwen3-Embedding-4B-q4_0.gguf` from
  [Mungert/Qwen3-Embedding-4B-GGUF](https://huggingface.co/Mungert/Qwen3-Embedding-4B-GGUF) at revision
  `3de17723009252ca6a5cd68b47986482220e43f3`, SHA-256
  `8d93da03cba3972d4ec9439e9a63e04abe04d1e4037e6b241d10a82011886444`.
- Converted with llama.cpp b12559 (`convert_lora_to_gguf.py`).

```sh
llama-server -m Qwen3-Embedding-4B-q4_0.gguf --lora qwen3-embedding-4b-fimtale-lora-13c-f16.gguf \
  --embedding --pooling last \
  --override-kv tokenizer.ggml.eos_token_id=int:151643,tokenizer.ggml.add_eos_token=bool:true
```

- Queries start with `Instruct: Retrieve fiction works that match the reader's description, including the
  requested premise, characters, tone or themes.\nQuery:`. Documents have no prefix.
- FimTale cuts inputs to 448 characters, keeps the first 1536 of the 2560 dimensions and renormalizes them.
  Documents are the labeled title, categories, tags, intro and preface (ft-go `WorkEmbeddingText`).

Training, in two LoRA stages: contrastive training on synthetic search requests written for public FimTale
works, then distillation that teaches the model a reviewed table of character aliases and pairing names. The
training data isn't published.

## License

Apache-2.0, like the base model. The adapters are derivatives of Qwen3-Embedding-4B; see [NOTICE](NOTICE).
