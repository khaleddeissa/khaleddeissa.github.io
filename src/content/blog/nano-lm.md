---
title: "nano-lm: A 100-Million-Parameter Language Model You Can Explore"
date: 2026-12-08
excerpt: "A simple tour of nano-lm: how it reads and writes text, what attention and caching do, how it was trained, and what its speed and evaluation results really show."
references:
  - label: "The original Transformer paper: Attention Is All You Need"
    url: "https://arxiv.org/abs/1706.03762"
  - label: "The Illustrated Transformer: a visual follow-up explanation"
    url: "https://jalammar.github.io/illustrated-transformer/"
  - label: "Public GPT architecture diagram (Wikimedia Commons, CC0)"
    url: "https://commons.wikimedia.org/wiki/File:Full_GPT_architecture.svg"
  - label: "Public query-key-value attention diagram (Wikimedia Commons, CC BY-SA 4.0)"
    url: "https://commons.wikimedia.org/wiki/File:Attention-qkv.png"
  - label: "nano-lm source code on GitHub"
    url: "https://github.com/khaleddeissa/nano-lm"
  - label: "nano-lm model card and files on Hugging Face"
    url: "https://huggingface.co/khaledeissa/nano-lm"
  - label: "Project overview and model architecture"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/00_overview.md"
  - label: "Tokenizer implementation"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/01_tokenization.md"
  - label: "Embeddings and rotary position embeddings"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/02_embeddings_and_rope.md"
  - label: "Attention, GQA, and QK normalization"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/03_attention_gqa.md"
  - label: "SwiGLU, RMSNorm, and residual connections"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/04_feedforward_swiglu_rmsnorm.md"
  - label: "Transformer block and model implementation"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/05_transformer_block_and_model.md"
  - label: "Datasets and preparation"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/13_datasets.md"
  - label: "How the KV cache and prompt cache work"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/11_kv_cache_and_prompt_caching.md"
  - label: "Training details and speed logs"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/06_training_pretraining.md"
  - label: "Chat format and supervised fine-tuning"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/07_sft_chat_format_loss_masking.md"
  - label: "Thinking and reasoning mode"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/08_reasoning_thinking.md"
  - label: "Tool calling and the agent loop"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/09_tool_calling.md"
  - label: "Inference, sampling, and streaming"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/10_inference_sampling_streaming.md"
  - label: "Distributed training on two T4 GPUs"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/12_distributed_training_kaggle_t4.md"
  - label: "Glossary and possible next steps"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/14_glossary_and_next_steps.md"
  - label: "Answer-quality evaluation and limitations"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/docs/15_answer_quality.md"
  - label: "Dataset preparation notebook"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-1-dataset.ipynb"
  - label: "Training notebook"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-2-training.ipynb"
  - label: "Interactive GPU inference showcase notebook"
    url: "https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-3-inference-showcase.ipynb"
---
## What nano-lm is

**nano-lm** is a small language model project built to make the parts of a modern text assistant easier to inspect. Its main trained model, `nano-100m`, has **100.1 million parameters**. It is a decoder-only Transformer: it reads text from left to right and learns to predict what comes next. It can format chat, optionally write a `<think>` reasoning section, stream output as it is generated, and request structured tool calls.

The project implements the model, tokenizer, training loop, inference engine, chat formatting, tools, and evaluation in Python and PyTorch. It is not a wrapper around a downloaded base model. The main model files and tokenizer are on [Hugging Face](https://huggingface.co/khaledeissa/nano-lm), and the implementation and detailed project docs are in the [GitHub repository](https://github.com/khaleddeissa/nano-lm).

The repository also defines smaller and larger configurations. `nano-tiny` is used for tests, `nano-mini` is small enough for CPU experiments, and `nano-1b` / `nano-2b` are architecture studies. The completed training run described here is `nano-100m`; the larger configurations were not trained as part of that run.

## A quick foundation: what is an LLM doing?

An LLM is a neural network trained to continue a sequence. Given the text “The sky is”, it estimates which token is likely to come next. It does not look up a prewritten answer. It calculates scores for possible next tokens, turns those scores into probabilities, chooses a token, appends it to the text, and repeats.

The basic loop is:

```text
text → token IDs → model calculations → next-token probabilities
     → choose one token → append it → repeat
```

During training, the model sees many examples where the next token is known. It adjusts its parameters (the learned numbers inside it) so that the correct next token gets a higher probability. At chat time, the same learned calculations are used to continue a conversation. This explains both the model's strength and its limits: it is good at patterns represented in its training, but a plausible continuation is not automatically a verified fact.

### From IDs to meaning-shaped vectors

Computers work with numbers, so the tokenizer first maps text pieces to integer IDs. An **embedding table** then looks up a vector for each ID. For nano-100m, each token becomes a list of 768 learned numbers. These numbers are not dictionary definitions; training shapes them so that useful relationships can be represented by later calculations.

The model also needs order. Without positions, the token vectors for “dog bites person” and “person bites dog” would contain the same pieces. nano-lm uses **rotary position embeddings (RoPE)** to add position information to attention's queries and keys. The model can therefore use both token content and relative order when deciding what matters.

### What “Transformer” and “decoder-only” mean

A **Transformer** is a kind of neural network: a system that repeatedly applies learned numerical operations to input data. It is built from repeated blocks. In each block, attention lets token positions exchange information, then a feed-forward network changes the information at each position. A block does not contain a list of grammar rules; its behavior comes from numerical weights learned during training.

Your understanding is partly right: a typical **encoder** can use the whole input, including words to the left and right of the current word. A **causal decoder** can use only the current position and positions before it in the sequence. The reason for the mask is to prevent a next-token model from seeing the answer it is meant to predict.

There are three common arrangements, and “encoder” does not mean “translation-only”:

| Design | What each position can look at | Common jobs |
| --- | --- | --- |
| Encoder-only | All positions in the input | Classifying text, finding similar texts, extracting information, or filling a missing word. |
| Decoder-only | The current and earlier positions in one sequence | Continuing text, chat, code generation, and other next-token tasks. nano-lm uses this design. |
| Encoder-decoder | The encoder reads the whole source; the decoder reads its output prefix and can also attend to the encoded source | Translation and other input-to-output tasks such as summarization. |

In an encoder-decoder translation model, the decoder is not blind to the future *source* words: a separate cross-attention step lets it consult the encoder's representation of the full source sentence. Its causal mask applies to the *target sentence being written*, so it cannot look ahead at future translated words. nano-lm has no separate encoder or cross-attention: the prompt and generated answer share one left-to-right sequence. That matches its “continue this conversation” training goal.

nano-lm uses **decoder-only** because its basic job is continuation: given the conversation so far, predict the next token. The prompt and the answer are placed in one sequence, and the causal mask lets each position use the earlier conversation without seeing later answer tokens. This is a natural fit for chat generation and means the same stack processes both the prompt and the answer. “Decoder-only” does not mean it cannot understand an input; it means it processes input in the same left-to-right stream it uses to generate output.

<pre class="mermaid">
flowchart LR
    subgraph E[Encoder style: read an input]
        E1[Whole input sentence] --> E2[Can use words on both sides]
        E2 --> E3[Contextual representation]
    end
    subgraph D[Decoder-only style: continue a sequence]
        D1[Prompt so far] --> D2[Can use current and earlier tokens]
        D2 --> D3[Predict next token]
        D3 --> D4[Append token and repeat]
    end
    subgraph ED[Encoder-decoder style: transform input to output]
        X1[Source sentence] --> X2[Encoder reads source]
        X2 --> X3[Decoder writes target using source]
        X3 --> X4[Translated sentence]
    end
</pre>

There are three related uses of the word **decode** in this project, so it helps to keep them apart. A *decoder-only Transformer* is the model architecture just described. *Decoding* at runtime is the repeated process of choosing the next token and adding it to the answer. A *tokenizer's decoder* turns generated token IDs back into readable text. The first is a network design, the second is generation, and the third is text conversion.

The general Transformer was introduced in the paper [Attention Is All You Need](https://arxiv.org/abs/1706.03762). The original architecture includes both an encoder and a decoder; nano-lm uses the decoder-only style common to text-generating GPT models.

![Public GPT architecture diagram showing embeddings, repeated Transformer blocks, and next-token output](https://upload.wikimedia.org/wikipedia/commons/5/51/Full_GPT_architecture.svg)

_Image: “Full GPT architecture.svg” by Marxav and Mrmw, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Full_GPT_architecture.svg), dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)._

The interactive flow below traces generation: when a token is chosen, it is appended and becomes part of the context for the next prediction.

<pre class="mermaid">
flowchart LR
    A[Text prompt] --> B[Tokenizer]
    B --> C[Token IDs]
    C --> D[Embeddings and positions]
    D --> E[Transformer blocks]
    E --> F[Scores for next token]
    F --> G[Choose a token]
    G --> H[Append token]
    H --> I{Finished?}
    I -- No --> E
    I -- Yes --> J[Display answer]
</pre>

```text
token vectors + position information
        ↓
[RMSNorm → attention → add to input → RMSNorm → feed-forward → add to input]
        ↓ repeat the block
scores over the vocabulary → probabilities for the next token
```

An **attention head** is one learned view of the context. Multiple heads can learn to focus on different relationships. A **residual connection** adds a block's update to the vector already flowing through the model, so each block can refine the representation instead of rebuilding it from scratch. Normalization keeps vector scales well behaved. The final linear layer converts the last vector into one score, or **logit**, per vocabulary token.

### A small walk-through: how the pieces cooperate

First, the counts: **one nano-100m model has 12 Transformer blocks**. People often call these blocks “layers”; in this article, those two words mean the same thing. **Inside each block** is one attention sublayer and one feed-forward sublayer. The attention sublayer has **12 query heads**, with **4 key/value heads shared in groups**. So it is not 12 separate Transformers, and it is not 12 full, independent Q/K/V sets.

Imagine the prompt is “Mina put the glass near the edge because it was”. The tokenizer turns it into IDs; each position gets a vector and a position signal. The picture below writes the sentence as words for readability, although BPE may split a word into multiple positions. It expands one Transformer block and follows the query at “was”. **Every input position is processed by all twelve query heads in that block at the same time.** The sentence is not cut into twelve pieces, and it is not one head per word. In every head, each position gets its own query. The head compares those queries with keys from allowed positions and uses the resulting weights to blend those positions' value vectors. nano-100m has 12 query heads and 4 key/value heads; each group of 3 query heads shares one key/value head.

For the “was” query, every head makes a different set of weights over the same allowed earlier positions. In a made-up example, Head 1 might assign 60% of its weight to “glass” and 25% to “edge”; Head 2 might assign 50% to “because” and 30% to “it”. Each head multiplies the corresponding value vectors by its weights and adds them together, producing 64 numbers for “was”. These percentages are only teaching examples, not nano-lm measurements. The real weights are learned numbers and usually cannot be summarized as a neat human concept.

After attention, the twelve 64-number results for each position are joined (`12 × 64 = 768`) and projected back to the model width. A residual connection adds that attention update to the incoming vector. RMSNorm keeps the scale steady. The same feed-forward network is then applied separately to every position: it changes the features at “Mina”, “put”, “glass”, and the other positions, without mixing words with one another. Another residual addition keeps the earlier information. That completes one block. The updated sequence then enters block 2, and the same process repeats through block 12.

At the final prompt position, “was”, the output layer converts its final vector into 32,000 scores, one for each token in nano-lm's vocabulary. Softmax can turn those scores into probabilities. The model can then choose a next token, append it after “was”, and run another decode step. The drawing shows the architecture and data flow exactly at a high level; any example “focus” or likely next word is illustrative. We cannot tell from this diagram that a particular real head has a neat human label, and the figure does not show measured activations from the trained checkpoint.

### What comes out of a head, a block, and the whole model?

This is the key distinction: **the heads and blocks pass numbers to one another; they do not emit words.** A word-looking result appears only after the final output scores are converted to a token choice.

| Stage | What it produces for each position | Is it a word yet? |
| --- | --- | --- |
| One attention head | A list of **64 numbers**: that head's weighted blend of value information. | No. It is a small numerical update. |
| All 12 heads together | Their 12 lists are joined (`12 × 64 = 768`) and projected into one **768-number vector** for that position. | No. Still numbers. |
| Feed-forward part | A changed **768-number vector** for each position. The same network is applied separately at every position. | No. Still numbers. |
| One Transformer block (also called one layer here) | The updated sequence: one **768-number vector per input position**. | No. The same prompt positions continue to the next block. |
| After all 12 blocks + output layer | For the final position, **32,000 scores**, one for each vocabulary token ID. | Not yet. Scores are not text. |
| Choose and decode one token | One token ID, then its visible text spelling. A token may be a whole word, a word piece, punctuation, or spacing. | Yes, it becomes a text piece. |

Here is the same journey with the data sizes shown. `T` means how many token positions are in the current prompt; the batch dimension is omitted because inference here uses one sequence.

In everyday wording, an **attention head** is one attention calculation: it has a query projection and reads keys and values. Q, K, and V are three numeric roles inside that calculation, not three separate heads. A block has 12 query heads; groups of three query heads share one of its four key/value heads. Every token position is processed by all 12 query heads in parallel.

| Place in the journey | Shape in nano-100m | What it means |
| --- | --- | --- |
| Tokenizer output | `T` integer IDs | One ID per token piece. |
| Embedding output / block input | `T × 768` numbers | One vector per position. |
| Query projections in one block | `12 × T × 64` numbers | 12 query-head views for all positions. |
| Key and value projections | each `4 × T × 64` numbers | Four K heads and four V heads, each shared across 3 query heads. |
| Attention + output projection | `T × 768` numbers | Joined head results, one updated vector per position. |
| SwiGLU feed-forward | `T × 768` in and `T × 768` out | Internally expands to width 2,048, processes each position separately, then returns to 768. |
| Final output layer during generation | last `768`-number vector → `32,000` scores | Scores for possible next token IDs. During training, the model also scores earlier positions to learn what token should follow each one. |

There are **two different kinds of weights/probabilities** here. Attention weights answer “which earlier positions should this head use?” The final vocabulary probabilities answer “which token ID should come next?” Head weights are over positions; output probabilities are over the 32,000 token IDs. Head weights never directly choose a word.

So for this prompt, the “was” position stays a vector through all 12 blocks. At the end, the model might score the token `fragile` highest. It chooses that token ID and the tokenizer displays `fragile` (or possibly just one piece of that word). Then the selected token is appended to the prompt, and the model repeats the process to choose what comes after it. During the next decode step, the new token is processed; the model does not turn all 12 heads into 12 words.

![Simple five-step figure showing the full prompt entering all attention heads, the heads making different weighted mixtures, their numeric outputs being joined, the feed-forward network and 12 repeated blocks, then token probabilities selecting the next text piece](../../assets/blog/nano-lm-forward-pass.svg)

_The diagram expands the structure of one representative block and marks that the same pattern repeats 12 times. The colored head groups show nano-100m's 12 query heads sharing four key/value heads; they do not claim that a specific group learned a human-readable purpose._

![Diagram following the final prompt vector through blocks 1 to 12, then through the vocabulary projection and softmax to one selected token](../../assets/blog/nano-lm-blocks-to-token.svg)

There is **no averaging of the twelve blocks**. Block 2 receives Block 1's updated vectors; Block 3 receives Block 2's, and so on. Repeating the block gives the model more stages to refine and combine patterns. The final output layer alone turns the last position's vector into scores for possible next tokens.

![Detailed diagram of one nano-100m block showing the full token sequence, the query for “was,” its query and shared key/value projections, attention weights, the 64-number head output, joined head outputs, residual additions, and the feed-forward network](../../assets/blog/nano-lm-one-block.svg)

This close-up answers “what does a head do?” for the highlighted position. Every head repeats the same recipe for every position: make a query, score the allowed keys, turn scores into percentages, and use those percentages to blend the values. The pictured percentages are toy values only. Each head's result is a 64-number vector—not a word, sentence, or probability.

## From ordinary text to numbers

A neural network does not read letters directly. First, a **tokenizer** turns text into token IDs (integers). nano-lm uses a 32,000-entry, byte-level **BPE** tokenizer trained for this project. BPE starts with small pieces and repeatedly joins common neighboring pieces. A familiar word may become one token; an unusual word can be split into several.

Starting from bytes means unusual characters and emoji can still be represented: there is no unknown-character problem. The tokenizer also splits digits individually, so `1234` becomes `1 2 3 4`. That makes the same digit pieces reusable across different numbers, which is helpful for a small model learning arithmetic.

Some token IDs are reserved for structure: beginning and ending messages, ending a document, marking reasoning, and opening or closing a tool call. These markers let the model and runtime identify boundaries exactly, including while text is streaming.

### What is a “position” in the sentence?

A **position** is simply a numbered slot in the token sequence after tokenization: first piece, second piece, third piece, and so on. It is not a location in a sentence diagram and does not itself mean “subject” or “noun.” If the displayed word `glass` is split into two BPE tokens, those are two positions. At every position, the model keeps a vector of numbers. RoPE adds the order signal so attention can tell which vector came before another.

![Diagram showing text divided into tokenizer pieces, each piece assigned a token ID and position number, then looked up as a 768-number vector with position information](../../assets/blog/nano-lm-token-positions.svg)

The key format to remember is: readable text becomes token IDs, and token IDs become vectors. The Transformer blocks receive the vectors, not the original sentence as words. One vector stays aligned with each token position as it moves through the blocks.

## Inside the model

The model turns each token ID into a vector of 768 numbers, then passes the vectors through 12 Transformer blocks. Each block has two main parts: attention shares information across positions, and a feed-forward network transforms each position. A final output layer produces a score for every possible next token.

“100.1 million parameters” means the model has about 100.1 million learned numerical values. It does not mean it memorized 100 million words. The parameters are shared across all positions and are reused for every generated token.

```text
text → token IDs → token vectors
     → 12 × (attention + feed-forward)
     → scores for the next token
```

Here are the main implementation choices in the trained 100M model:

| Part | What nano-lm uses | In plain language |
| --- | --- | --- |
| Token and output weights | 32,000 tokens × 768 numbers; shared input/output matrix | The same learned table helps read a token and score it as a possible next token. Sharing saves about 24.6 million parameters. |
| Attention | 12 query heads, 4 key/value heads; head size 64 | Multiple attention views, with groups sharing stored context to reduce memory. |
| Position information | RoPE (rotary position embeddings), base 500,000 | Adds token order by rotating query and key vectors according to each token's position. |
| Attention stability | QK-norm | Normalizes query and key vectors before attention scores are calculated. |
| Feed-forward network | SwiGLU, width 2,048 | A gated transformation applied to each token vector. |
| Normalization | Pre-norm RMSNorm, calculated in fp32 | Keeps values at a stable scale; normalization is done before each main block component. |
| Connections | Residual additions; no linear biases | Each block adds its update to the existing vector, helping information and training signals pass through the stack. |

### Where do 100.1 million parameters come from?

A **parameter** is one learned number inside a weight matrix or normalization scale. A model's parameter count is the number of these learned numbers added together. It is not a count of words, examples, or predictions. For nano-100m, the pieces add up like this (biases are disabled in the linear layers):

The same counting rule works for other Transformer designs: for every distinct learned matrix, multiply its input width by its output width, then add learned normalization scales and any other learned tables. Encoder layers, decoder layers, and encoder-decoder cross-attention each bring their own matrices. If two parts share one weight table, count that table once. The architecture and dimensions determine the total; the name “LLM” does not.

| Part | Calculation | Learned numbers, approximately |
| --- | --- | ---: |
| Token embedding table | `32,000 vocabulary entries × 768 numbers` | 24,576,000 |
| Attention projections in one block | Q: `768 × 768`; K: `768 × 256`; V: `768 × 256`; output: `768 × 768`; plus Q/K norm scales | 1,572,992 |
| SwiGLU feed-forward in one block | Three matrices: `3 × 768 × 2,048` | 4,718,592 |
| Two block RMSNorm scales | `2 × 768` | 1,536 |
| All 12 blocks | `12 × (1,572,992 + 4,718,592 + 1,536)` | 75,517,440 |
| Final RMSNorm | `768` | 768 |
| **Total** | Embedding + 12 blocks + final norm | **100,094,208 ≈ 100.1 million** |

Here is the attention arithmetic in slower steps. A matrix with `768 × 768` has 768 rows of 768 learned numbers, so it contains `589,824` parameters. The query matrix has that shape because 12 query heads × 64 numbers per head = 768 query numbers. The key and value matrices each output only `4 × 64 = 256` numbers because nano-100m has four shared key/value heads. So each of those matrices has `768 × 256 = 196,608` parameters. The output matrix turns the joined 768 head numbers back into 768 numbers, so it has `768 × 768 = 589,824` parameters. The Q and K normalization scales add `2 × 64 = 128` learned values.

```text
Attention in one block
= Q + K + V + output matrix + Q/K scales
= 589,824 + 196,608 + 196,608 + 589,824 + 128
= 1,572,992 parameters

SwiGLU in one block
= 3 matrices × (768 × 2,048 numbers)
= 3 × 1,572,864
= 4,718,592 parameters

One whole block
= attention + SwiGLU + two RMSNorm scales
= 1,572,992 + 4,718,592 + (2 × 768)
= 6,293,120 parameters
```

The `3` in the SwiGLU calculation comes from its three learned matrices: two expand the vector to the 2,048-wide hidden space, and one projects the result back to 768 numbers. The three matrices each contain `768 × 2,048` values. Put simply, the block has about **1.57M attention numbers + 4.72M feed-forward numbers + 1,536 normalization numbers = 6.29M learned numbers**. Repeating that with separate weights 12 times gives `12 × 6,293,120 = 75,517,440` block parameters.

The output projection uses the same weight table as the token embedding, so that 24,576,000-number table is counted once. If input and output tables were separate, this model would have about 24.6 million more parameters. The [architecture documentation](https://github.com/khaleddeissa/nano-lm/blob/main/docs/05_transformer_block_and_model.md) has the formulas and the count script.

![Parameter-count diagram showing nano-100m's shared embedding table, attention matrices, SwiGLU matrices, normalization scales, twelve repeated blocks, and the 100.1 million total](../../assets/blog/nano-lm-parameters.svg)

### Attention: choosing what to reuse

For each token, attention builds a **query** (what it is looking for), a **key** (what information it offers), and a **value** (what it can pass on). A simplified formula is:

```text
Attention(Q, K, V) = softmax(Q × Kᵀ / √d) × V
```

`Q × Kᵀ` scores how well each query matches each key. Dividing by `√d` keeps scores from growing too large. `softmax` turns the scores into weights that add up to 1; those weights are used to combine the values. A **causal mask** blocks future positions, so a token can only use itself and earlier tokens when learning next-token prediction.

Here is a tiny made-up calculation. Suppose a query gives three earlier keys the scores `[2, 1, 0]`. Softmax turns those scores into weights of about `[0.67, 0.24, 0.09]`: the first key matches most, but the others still contribute a little. If their value vectors were `[1, 0]`, `[0, 2]`, and `[3, 1]`, attention would combine them like this:

```text
0.67 × [1, 0] + 0.24 × [0, 2] + 0.09 × [3, 1]
≈ [0.94, 0.57]
```

That result is the context mixture for this one position and one head. Real nano-lm vectors have 64 numbers per head, not two, and the scores come from learned query-key dot products. This small example just makes the weighting operation visible.

One way to picture a single attention step: the current token asks a question (query), compares it with labels attached to earlier tokens (keys), then blends the earlier tokens' information (values). If “Paris” is relevant to a later question about France, the query-key match can give that position a larger weight. The network learns the queries, keys, and values from data; these labels are an intuition, not literal stored questions or facts. The weights for a row add to 1, so attention forms a weighted mixture of available values.

Here is a more concrete way to read the formula. Suppose the current word is “it” in “The cup fell because it was cracked.” Its **query** is a learned vector representing the kind of context this position is seeking. Every earlier word has a **key**, another learned vector used for matching. Comparing the query with each key gives scores; softmax turns those scores into weights. If “cup” receives a high weight, its **value** vector contributes more to the context mixture. The result is sent back into the model for more processing. Q, K, and V are calculated from the current token vectors by learned projections; they are not literal text labels or a dictionary lookup.

The causal mask matters here too. While learning to predict the token after “it”, that position may inspect “The cup fell because it”, but not “was cracked.” If it could see the future answer, training would amount to giving away the answer key.

In ordinary multi-head attention, every query head has its own key and value head. nano-lm uses **grouped-query attention (GQA)**: 12 query heads share just 4 key/value heads. Each group of three queries uses one key/value pair. This cuts the stored key/value information to one third of the 12-head version. nano-lm uses PyTorch's fused scaled dot-product attention operation; it does not implement FlashAttention-2. On the project's NVIDIA T4 hardware, PyTorch selects its memory-efficient attention kernel instead.

### What “heads in parallel” means

Think of a token vector as a long worksheet. The model applies different learned projections to it to make query, key, and value vectors. In multi-head attention, it also makes several smaller query/key/value views, called **heads**. Each head performs the same kind of matching calculation at the same time, but with its own learned projection weights. One head might become sensitive to a nearby word, another to a name mentioned earlier, and another to word order. Those are examples of patterns heads can learn, not fixed roles assigned by a programmer.

For nano-100m, the model width is 768. It makes 12 query heads of 64 numbers each (`12 × 64 = 768`). The results of those heads are joined back together and projected into a 768-number update. Because the heads are independent calculations within a layer, the GPU can process them in parallel. Parallel here means the heads run side by side for the same layer; the model still goes through its 12 Transformer blocks in order.

You can picture the shape change like dividing a 768-column worksheet into 12 smaller worksheets, each with 64 columns. Every head computes its own attention mixture. Then the 12 results are placed side by side again, and a learned output projection mixes them into the next 768-number vector. The splitting is a calculation detail: the model does not split the sentence into 12 chunks, and all heads can look across the same available token positions.

GQA keeps all 12 query views but uses only 4 key/value views. Each key/value head is shared by a group of 3 query heads. Sharing reduces the K/V information that must be kept in memory for each earlier token, which is especially helpful during generation. It does not shrink the number of query heads, and it does not mean the model reads only four tokens.

<pre class="mermaid">
flowchart TD
    X[One token vector] --> Q[12 query projections]
    X --> KV[4 key/value projections]
    Q --> A1[Queries 1 to 3 attend with K/V group 1]
    KV --> A1
    Q --> A2[Queries 4 to 6 attend with K/V group 2]
    KV --> A2
    Q --> A3[Queries 7 to 9 attend with K/V group 3]
    KV --> A3
    Q --> A4[Queries 10 to 12 attend with K/V group 4]
    KV --> A4
    A1 --> C[Join all 12 head results]
    A2 --> C
    A3 --> C
    A4 --> C
    C --> O[Output projection]
</pre>

The Q, K, and V names can sound abstract, but their job is practical: decide **what this position is looking for**, **what each position can match on**, and **what information to pass along**. GQA keeps several query views while sharing a smaller set of keys and values. This saves cache memory; it does not mean that only four parts of the sentence are considered.

This public diagram shows how a query is compared with keys and how the resulting weights combine the values. It is a close-up of the attention equation above; GQA changes how heads share keys and values, not the basic calculation.

![Public query-key-value attention diagram showing query and key scores converted into weights that combine values](https://upload.wikimedia.org/wikipedia/commons/8/81/Attention-qkv.png)

_Image: “Attention-qkv.png” by Numiri, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Attention-qkv.png), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Shown without modification._

<pre class="mermaid">
flowchart LR
    Q[Current token query Q] --> S[Compare Q with earlier keys K]
    K[Earlier token keys K] --> S
    S --> W[Softmax: turn scores into weights]
    W --> M[Weighted mixture]
    V[Earlier token values V] --> M
    M --> O[Context-aware token vector]
</pre>

The model also uses **QK-norm**: it normalizes query and key vectors before comparing them. If these vectors grow too large, their dot products can become extreme and the softmax can concentrate too sharply on a few positions. Keeping their scale under control helps make attention and training more stable, especially with fp16 calculations.

### Position, feed-forward layers, and normalization

Attention on its own does not know which token came first. **RoPE** rotates each query and key according to its position. A useful property is that the query/key comparison depends on the distance between positions:

```text
position-aware score(q at m, k at n) depends on n − m
```

The implementation applies RoPE to queries and keys, not values, and computes its position tables in fp32 to preserve precision. The cache length tells it which position comes next during generation.

Attention moves information between tokens. The **SwiGLU feed-forward network** then transforms each token's vector on its own:

```text
SwiGLU(x) = Wdown( SiLU(Wgate x) ⊙ (Wup x) )
SiLU(z)   = z × sigmoid(z)
```

The gate controls which parts of the transformed vector pass through. In this model, the feed-forward layers contain most of the per-layer parameters. **RMSNorm** rescales each vector using its root-mean-square value, without subtracting the mean. Residual connections add each attention or feed-forward result back to its input instead of replacing it.

In everyday terms, normalization is similar to adjusting the volume of a signal before processing it: the information remains, but the scale is kept predictable. RMSNorm computes the root-mean-square size of a vector and scales it toward a learned target size. It does not make values identical and does not remove all variation. nano-lm uses **pre-norm**, meaning the normalization is applied before attention and before the feed-forward calculation in each block. Its normalization calculations use fp32, even when some other operations use fp16.

In symbols, for vector `x`, one simplified RMSNorm form is `RMSNorm(x) = g ⊙ x / sqrt(mean(x²) + ε)`, where `g` is a learned scale and `ε` prevents division by zero. The useful idea is simply “measure the vector's typical size, then rescale it.”

The names **RMSNorm** and **RMSProp** are easy to mix up, but they do different jobs. RMSNorm is a layer inside the network that keeps activation sizes manageable. RMSProp is an optimizer, a method for updating learned weights during training. nano-lm uses RMSNorm in the model and **AdamW**, not RMSProp, to train its weights.

If you did use **RMSProp**, it would adjust a weight using both the current gradient and a running average of recent squared gradients. Roughly, it scales each gradient by `1 / sqrt(average of recent gradient² + ε)`. A weight with consistently large gradients gets a smaller step; one with smaller gradients can get a larger relative step. This adaptive step size can help when different weights learn at different speeds. **AdamW** also tracks an average of gradient directions and squared gradients, then adds a separate weight-decay rule. nano-lm chose AdamW for its training runs; RMSProp is mentioned here because its name resembles RMSNorm, but it is not the optimizer used in this project.

### What a feed-forward layer adds

Attention lets one token use information from other positions. The feed-forward network is the other half of a Transformer block: it processes each position's current vector independently, expanding it into a wider temporary representation, applying a learned non-linear transformation, and projecting it back to the model width. The non-linearity matters because stacking only linear operations would still behave like one linear operation. nano-lm uses **SwiGLU**, whose learned gate can let some features through more strongly than others. In short, attention shares information across tokens; feed-forward layers transform what each token now represents.

## How the model learned

Training has two stages. **Pre-training** teaches the model to predict the next token in general text. **Supervised fine-tuning (SFT)** then teaches it to respond in assistant conversations and follow the project's chat and tool formats.

### Pre-training

**Training** means showing examples to the network, measuring how far its predictions are from the desired ones, and adjusting the learned weights to reduce that error. In **pre-training**, the desired answer is simply the next token in a text passage. If the passage is “The sky is blue”, the model learns a series of predictions: after “The”, expect “sky”; after “The sky”, expect “is”; and so on. The cross-entropy loss is a score that gets larger when the model assigns low probability to the correct next token. Training tries to make this score smaller.

For `N` next-token predictions, the basic objective can be written as `loss = −(1/N) Σ log P(correct next token)`. In plain language: give a low loss when the correct continuation had high probability, and a high loss when it had low probability.

The text was assembled from three sources: about 60% FineWeb-Edu-dedup (filtered web text), 30% Cosmopedia-v2 (synthetic textbook-like explanations), and 10% FineMath-4+ (math text and worked solutions). Mixing sources gives the model different kinds of language and examples. The pipeline tokenizes and packs text into consecutive 2,048-token examples, adding an end-of-document marker. A deterministic batcher lets a training run resume from its step without saving a separate data-loader position. The [datasets documentation](https://github.com/khaleddeissa/nano-lm/blob/main/docs/13_datasets.md) explains filtering, sources, and the separate fine-tuning data in more detail.

<pre class="mermaid">
flowchart LR
    A[Text datasets] --> B[Clean and tokenize]
    B --> C[Next-token examples]
    C --> D[Model predictions]
    D --> E[Compare with correct next tokens]
    E --> F[Loss and gradients]
    F --> G[Optimizer updates weights]
    G --> D
</pre>

### Batches, gradients, and the optimizer

A **batch** is a group of examples processed together. The model compares its predictions with the known next tokens and computes a **gradient**: a set of directions indicating how each learned weight should change to reduce the loss. **Backpropagation** is the calculation that traces the prediction error backward through the network to find those directions. An **optimizer** uses them to update the weights. nano-lm uses AdamW, which tracks smoothed gradient information to choose an update size for each weight; its weight-decay part gently discourages some weights from growing unnecessarily large. This is why optimizer is not another name for the model: it is the training rule that changes the model.

The desired global batch is too large to fit in one T4's memory, so training uses **gradient accumulation**. It processes several small batches, adds their gradients together, then makes one optimizer update. With four examples per micro-batch, eight accumulation steps, and two GPUs, one update represents `4 × 8 × 2 = 64` sequences. **Gradient clipping** caps an unusually large combined gradient, reducing the chance that one loss spike causes a damaging update.

The dataset building steps are shown in the [dataset preparation notebook](https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-1-dataset.ipynb); the end-to-end pre-training and SFT run is in the [training notebook](https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-2-training.ipynb).

The completed run processed **300 million tokens** in **2,288 steps**. Each optimizer step used 64 sequences across two GPUs:

```text
4 sequences per micro-batch × 8 accumulated micro-batches × 2 GPUs
= 64 sequences × 2,048 tokens
= 131,072 tokens per optimizer step
```

Training used two NVIDIA T4 GPUs with **Distributed Data Parallel (DDP)**. Each GPU holds a copy of the same model and works on different examples; the GPUs then average their gradients so both copies make the same update. This lets the run process more examples per step, although synchronization has a cost. The T4 does not support bfloat16, so matrix operations used fp16 autocasting while the master weights remained fp32. fp16 uses less memory and can run faster, but its numeric range is limited: very small gradients may round down to zero, and very large values may overflow.

**GradScaler** helps with that fp16 range problem. It temporarily multiplies the loss before calculating gradients, making small gradients easier to represent. Before the optimizer update, it divides the gradients back to their intended scale; if it detects invalid values such as infinity or NaN, it skips that update and adjusts the scale. It is a numerical-safety aid during training, not a model layer and not part of ordinary inference. The run also warms the learning rate up gradually, then lowers it over time, giving training a gentler start and smaller final steps.

Checkpoints save the model weights and the optimizer/training state. The run records a configuration signature and weight hash; when resuming, it checks those match so a changed configuration or mismatched checkpoint is not silently continued. Checkpoints can sync to Hugging Face, allowing a later training session to continue.

### Supervised fine-tuning and chat format

**Supervised fine-tuning (SFT)** is another short training stage, now using examples with a desired response. Pre-training teaches continuation in general; SFT teaches the model what an assistant conversation should look like. nano-lm used **221,234 training conversations over three epochs**. Its data combined compact SmolTalk conversations for general chat, knowledge and grounded-answer examples for factual responses and context use, MetaMathQA and GSM8K training examples for worked maths, generated reasoning and tool-use tasks for controlled examples, and identity examples so the model can describe itself honestly.

Each conversation is built from **messages**, which are records with a role and content. A `system` message gives instructions, `user` contains the person's input, `assistant` is the model's response, and `tool` carries a result returned by external code. An assistant message can also have a separate reasoning field or structured tool-call records; a tool message can name which tool replied. These roles are labels that tell the template how to frame the text, not four different neural networks. The project uses a ChatML-style format with explicit boundary tokens, so the model can learn where each message begins and ends.

A key implementation detail is **loss masking**. The model sees the full conversation, but only assistant responses and the assistant's end marker contribute to the SFT loss. User questions, system instructions, and tool results are masked. This trains the model to produce answers, not to imitate the user or memorise the prompt. Long samples are dropped instead of cut off mid-answer.

The final pre-training loss was **3.3312**, with a last recorded validation loss of **3.2419** at step 2,250. The final SFT loss was **0.6128**, with validation loss **0.6421** at step 20,500. These losses are not directly comparable: SFT loss is calculated only on assistant tokens. Each validation estimate used up to 20 batches.

![nano-100m pre-training chart showing training and validation loss over 2,288 steps](https://raw.githubusercontent.com/khaleddeissa/nano-lm/main/docs/results/nano_100m_pretraining_loss.png)

_Pre-training loss across the completed 300-million-token run._

![nano-100m supervised fine-tuning chart showing training and validation loss over 20,739 steps](https://raw.githubusercontent.com/khaleddeissa/nano-lm/main/docs/results/nano_100m_sft_loss.png)

_SFT loss across three training epochs. It covers assistant response tokens only, so compare it with its own validation curve rather than the pre-training loss._

## Reasoning mode and tools

The project offers two response modes. `/no_think` (the default) asks for a direct answer. `/think` allows a `<think> ... </think>` block before the answer, useful for multi-step questions. The runtime can stop a reasoning block at its configured token budget and then ask the model to answer. This is supervised imitation of worked examples; it does not guarantee the reasoning is correct or provide reinforcement-learned reasoning.

Tool calling is a protocol between the model and the host application. The model can emit a structured request such as:

```text
<tool_call>{"name":"calculator","arguments":{"expression":"1234*56"}}</tool_call>
```

The **model does not execute the tool**. The host validates and runs the registered function, appends its result as a tool message, and asks the model to continue. The registry builds JSON schemas from Python functions and their type hints. The agent loop supports multiple calls, reports errors back to the model, and has a maximum number of rounds to prevent an endless loop. The built-in calculator parses a limited set of arithmetic operations rather than using Python's `eval`; tool arguments from any model should still be treated as untrusted input.

Included tools cover arithmetic, unit conversion, and current time. Demo tools include deterministic, offline examples for search and weather; they do not connect to the live internet. A separate optional integration provides live web search when configured by the application.

### Messages and the agent's input/output types

The project has a few small data types that keep the conversation organized. A **`Message`** is one item with a role and content; an assistant message may additionally carry a thinking field or structured `ToolCall`s. A **`ToolCall`** records a tool name and its arguments. These structured fields are safer and easier for the host program to inspect than trying to guess intent from ordinary prose.

The surrounding agent has three useful types: **`AgentInput`** is what the caller sends (the message list, thinking choice, sampling settings, and tool-round limit); **`AgentOutput`** is the completed response plus messages produced, usage counts, finish reason, and warnings; and **`AgentEvent`** is one update during streaming. Events can report `thinking`, visible `text`, a `tool_call`, a `tool_result`, or `done`. This separation lets a notebook or user interface show text as it arrives, run approved tools through the host, and still receive a final structured result. The roles and types organize data; they are not extra model components.

## Generating text: prefill, decode, and caches

Generation has two phases. **Prefill** processes the prompt positions in parallel and fills the KV cache. **Decode** produces one token at a time, reading the available context to predict the next token. The time to first token mostly includes prefill; the wait between later tokens mostly comes from decode.

This runtime decoding happens after an application calls the inference engine, for example through `NanoEngine.generate()` or `NanoEngine.stream_tokens()` (the agent also exposes `run()` and `run_stream()`). The engine first turns the conversation messages into prompt token IDs. It prefills that prompt, selects one new token, appends it, and feeds it back through the model to get the next token's scores. This repeats until a stop token or length limit. A non-streaming call collects all tokens and returns at the end; a streaming call yields text as soon as complete pieces are available. The tokenizer's streaming decoder separately buffers partial byte sequences so a multi-byte character is not shown broken in half.

<pre class="mermaid">
flowchart TD
    A[Prompt] --> B[Prefill all prompt tokens]
    B --> C[Store keys and values in KV cache]
    C --> D[Predict one new token]
    D --> E[Add token and its key/value]
    E --> F{Stop token or length limit?}
    F -- No --> D
    F -- Yes --> G[Return generated text]
    H[Matching earlier prompt] -. reuse .-> C
</pre>

The distinction is easier to see in a prompt like “A small bird sat on the”. During **prefill**, the model processes all of those prompt tokens and prepares the internal information needed to continue. During **decode**, it predicts a token such as “branch”, adds it to the sequence, and predicts again. The next-token layer produces logits (raw scores); a softmax conceptually turns them into probabilities. Greedy decoding picks the highest-scoring token. Sampling can choose among likely alternatives: temperature adjusts how peaked the probabilities are, while top-k and top-p limit the candidate set. These settings change the style and variability of output, not the model's underlying knowledge.

For a miniature example, imagine the output layer assigns the candidate tokens `branch`, `nest`, and `cloud` raw scores (logits) `[2, 1, 0]`. Softmax converts them to probabilities of roughly 67%, 24%, and 9%. Greedy decoding chooses `branch`, the largest one. Sampling may choose `nest`, because it still has some probability. After choosing, the model appends that token and calculates a fresh distribution for the next position. The vocabulary has 32,000 possible IDs in nano-lm, so this toy list shows only three candidates.

The visual explainer [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) walks through embeddings, attention scores, multi-head attention, and the original encoder-decoder layout with diagrams. Its original example uses an encoder-decoder model; nano-lm's decoder-only design follows the left-to-right generation path described here.

### Keeping a long chat useful: `HistoryCompactor`

The trained model has a 2,048-token context limit. When a chat grows beyond that, the basic `NanoAgent` handles it by dropping older turns while keeping the system message. The interactive chat app offers another option: a host-side helper called **`HistoryCompactor`**. It summarizes older turns into a small memory note, then keeps newer turns in full. This can preserve useful context that simple truncation would discard, but the summary is still generated by a small model and can miss or alter details.

In the CLI, history compaction is **on by default**. It runs only when the next prompt is close to the context budget. By default, it tries to keep the last four complete turns, plus the current unanswered user message, verbatim. It uses the loaded model for an internal summary pass and limits the memory note to 128 tokens. The compactor removes summarized turns from the raw history to make room, then returns a prompt with the note labeled as background context. The note is not sent as a tool call or stored in the raw history. If a generated summary is unusable, the compactor falls back to clipped source text rather than keeping an empty note.

The feature is optional. Start the chat CLI with `--no_history_summary` to turn it off and return to dropping the oldest turns at the context limit. Adjust the number of recent turns with `--keep_recent_turns` or the memory-note size with `--history_summary_tokens`. `/memory` shows the current note, and `/reset` clears it along with the chat.

Library users can opt in by keeping a `HistoryCompactor` beside their agent and calling it before each request (after creating the engine, agent, registry, history, and sampling settings):

```python
from nano_lm import HistoryCompactor

memory = HistoryCompactor(engine, keep_recent_turns=4, max_summary_tokens=128)
context_messages = memory.prepare(history, tools=registry, thinking=False, max_new_tokens=256)
answer = agent.run(AgentInput(context_messages, thinking=False, sampling=sampling))
history.extend(answer.new_messages)
```

Reuse the same `memory` and `history` objects across turns; for a new chat, clear or rebuild `history` and call `memory.reset()`. The summary is only kept in process memory, so it is not a permanent record. Treat it as a convenience for conversational continuity, not a precise transcript or a source of truth. The standalone agent still uses oldest-turn dropping unless the caller adds this compactor.

The **KV cache** is short for **key-value cache**. To understand why it exists, remember that attention compares a new token's query with keys from earlier tokens, then uses their values to build context. While generating the next word, those earlier tokens have not changed, so their keys and values do not need to be calculated again. The cache keeps them ready; only the new token's key and value are added. This avoids repeating work at every decoding step.

The cache is **not another attention head and not a learned part of the model**. It is temporary memory used by the attention sublayer while generating. Each Transformer block has its own saved K/V numbers. In nano-100m, GQA means each block saves four key heads and four value heads for each token position. When a new token is generated, that block's query reads its saved keys, blends its saved values, and adds the new token's K/V to the cache.

![KV-cache diagram showing prompt prefill saving key and value vectors for each block, then each new token reusing the saved vectors and appending its new key and value](../../assets/blog/nano-lm-kv-cache.svg)

Without a KV cache, generating a sequence of `n` tokens repeatedly processes much of the same prefix. With a cache, each earlier token's key and value are computed once and reused. In exchange, the cache occupies memory and grows with the number of tokens, layers, and key/value heads. For nano-100m at the full 2,048-token context, the documented fp16 cache is about **25 MB**. With GQA it is about one third the size of a 12-key/value-head cache. The project tests that cached token-by-token decoding gives the same logits as a full forward pass.

The separate **prompt-prefix cache** reuses the longest already-seen token prefix across requests. It is an in-process least-recently-used cache with up to eight entries. It can also reuse the generated part of an earlier turn, which helps when an agent calls a tool and then continues the same conversation. Exact token IDs matter; if the tokenized prefix differs, reuse stops at the first difference. Prompt caching changes how much computation is repeated, not what answer the model should produce.

These are two related caches at different moments. The **KV cache** avoids recomputing earlier tokens while one answer is being generated. The **prompt-prefix cache** saves a snapshot so a later request can reuse the matching beginning of an earlier prompt. Think of the first as keeping your place while reading one chapter, and the second as bookmarking pages you have already read for your next visit. The cache stores intermediate calculations, not the model's factual knowledge or a permanent conversation memory.

The engine processes uncached prompts in chunks of 512 tokens. It supports greedy or sampled output, temperature, top-k, top-p, and an optional repetition penalty. Its default settings favor accuracy for a small model: temperature 0.2, top-k 40, top-p 0.9, with repetition penalty off. A loop guard can stop repeated patterns. The prompt must leave room for at least 16 new tokens in the 2,048-token context.

Streaming and non-streaming generation share one implementation. As token IDs arrive, the agent recognizes special markers and emits separate `thinking`, `text`, `tool_call`, `tool_result`, and `done` events. A streaming decoder buffers incomplete byte sequences so it does not display a broken partial character.

## Speed and optimization: what was actually measured?

The project records training throughput and a focused prompt-cache comparison. These measure different things:

| Measurement | Result | Setup and meaning |
| --- | --- | --- |
| Pre-training throughput | Usually **20,000–22,000 tokens/second** | Total across two NVIDIA T4 GPUs during the completed training run; startup was slower. |
| Prompt processing with a shared prefix | **2.55 s cold; 0.08 s warm** (about **34× faster**) | 1,500-token shared prefix plus 5–6 new tokens, one CPU core, and random model weights. Measures prompt-cache reuse, not trained-model generation. |
| CPU token decoding | About **39 ms per token** | One CPU core with random model weights, as noted in the inference docs. This is not a trained-model GPU speed result. |

The repository does not report a general tokens-per-second inference benchmark for the trained checkpoint. So the 34× figure should be read narrowly: for that repeated prefix and test setup, caching avoided reprocessing almost all of the prompt. It does not mean every answer is 34 times faster. For a fair optimization comparison, use the same trained checkpoint, prompt, output length, device, and settings; measure prefill, decode, and memory separately; and check that answer quality stays acceptable.

Other memory and speed choices are explicit in the implementation. Grouped-query attention reduces KV-cache size. Tied embeddings reduce the parameter count. Fused scaled dot-product attention avoids materializing the entire attention-score matrix in memory. Gradient checkpointing is implemented for training: it recomputes layer activations during backpropagation, saving memory at roughly 30% extra compute time. More advanced ideas such as quantization, speculative decoding, sliding-window attention, paged caches, and continuous batching are not implemented in this project.

### Quantization, in plain language

**Quantization** stores model numbers with fewer bits. For example, an fp32 value uses 32 bits; an 8-bit representation uses 8 bits, so the stored weights can take roughly one quarter of the space. This can reduce memory use and sometimes speed up inference, especially on hardware with fast low-bit operations. The trade-off is rounding: the smaller representation approximates the original values, and too much approximation can hurt output quality. Quantization is not currently implemented in nano-lm; the downloadable inference checkpoint described here is FP16. FP16 is already smaller than fp32, but it is a floating-point format, not the low-bit quantization discussed above.

## How well does it answer?

The project created a held-out evaluation set of **570 cases** with new question phrasings and names. It measures two things: whether an answer is **appropriate** (on topic and in the expected form) and whether it is **exactly correct** (the expected fact, answer, or tool arguments).

An **evaluation set** is a collection of questions kept aside to check the model after training. nano-lm deliberately uses new phrasings and names so a score reflects whether the model handles a task pattern, rather than simply repeating an example it saw word-for-word. “Appropriate” asks whether the response is the right kind of response; “exactly correct” checks its factual answer or tool arguments. A response can be appropriate but wrong, which is why both scores matter. This project-built set is useful for diagnosing nano-lm, but it is not a standardized benchmark for comparing models in general.

| Category | Cases | Appropriate | Exactly correct |
| --- | ---: | ---: | ---: |
| Chat and safety | 15 | 100.0% | 100.0% |
| Exact tasks | 45 | 82.2% | 60.0% |
| Grounded questions | 39 | 94.9% | 71.8% |
| Honest “I don't know” | 14 | 100.0% | 100.0% |
| Knowledge questions | 104 | 89.4% | 74.0% |
| Multi-turn memory | 21 | 95.2% | 95.2% |
| Topic switching in a chat | 32 | 56.2% | 46.9% |
| Reasoning steps | 120 | 95.8% | 84.2% |
| Tool choice | 24 | 83.3% | 83.3% |
| Multi-step tools | 19 | 63.2% | 15.8% |
| Tool use | 107 | 93.5% | 84.1% |
| Yes/no and logic | 30 | 63.3% | 63.3% |
| **Overall** | **570** | **87.7%** | **75.3%** |

This is a project-specific evaluation set, not a standardized public benchmark, and the smaller categories have noisy percentages. Topic changes and exact arguments in multi-step tool use were among the weakest areas. The model card also reports 5% on the first 100 GSM8K test examples, but the project's current scorer only extracts a numeric answer when the output contains the literal words “answer is.” Treat that figure as preliminary, not as a reliable benchmark score.

The model can still make factual mistakes, arithmetic errors, incomplete or repetitive answers, and weak multi-step reasoning. It has no built-in live web access. For important decisions, verify its output. See the [full evaluation notes](https://github.com/khaleddeissa/nano-lm/blob/main/docs/15_answer_quality.md) for the scoring definitions and caveats.

## Try the model

The Hugging Face model card says that downloading requires an account with access to the repository. Install the package and authenticate first:

```bash
pip install "huggingface_hub>=0.24"
pip install git+https://github.com/khaleddeissa/nano-lm.git
hf auth login
```

Then download the FP16 supervised-fine-tuned checkpoint and tokenizer, and run a short chat:

```python
from huggingface_hub import hf_hub_download
from nano_lm import AgentInput, Message, NanoAgent, NanoEngine, SamplingParams, demo_registry

repo_id = "khaledeissa/nano-lm"
checkpoint = hf_hub_download(repo_id, filename="sft/model_fp16.safetensors")
tokenizer = hf_hub_download(repo_id, filename="tokenizer.json")
engine = NanoEngine.from_checkpoint(checkpoint, tokenizer)
agent = NanoAgent(engine, demo_registry())

result = agent.run(AgentInput(
    [Message.user("What is 1234 × 56?")],
    thinking=True,
    sampling=SamplingParams(temperature=0.2, max_new_tokens=256),
))
print(result.message.content)
```

The checkpoint uses nano-lm's own model configuration and loader; it is not directly compatible with the usual `AutoModelForCausalLM` shortcut. The `demo_registry()` tools are local examples, not live services. The model card identifies the model as English, text generation, and Apache-2.0 licensed; always check the dataset cards for their own conditions.

For an interactive, GPU-backed tour that does not require writing this Python setup yourself, open the [nano-lm-3 inference showcase notebook](https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-3-inference-showcase.ipynb) in Kaggle. It walks through loading the model on CUDA, ordinary inference, thinking mode, token-by-token streaming, tool calling, a multi-turn chat loop, and checking GPU use. The notebook has been run by the project author.

nano-lm is useful as a working map of a small assistant: text becomes tokens, attention connects context, training shapes predictions, and runtime code handles caching, streaming, and tools. Its size makes the implementation possible to study piece by piece, while its measured results also show where a small model still needs improvement.
