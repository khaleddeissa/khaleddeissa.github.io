---
title: "nano-lm: A 100-Million-Parameter Language Model You Can Explore"
date: 2026-12-08
excerpt: "A simple tour of nano-lm: how it reads and writes text, what attention and caching do, how it was trained, and what its speed and evaluation results really show."
references:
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
---
## What nano-lm is

**nano-lm** is a small language model project built to make the parts of a modern text assistant easier to inspect. Its main trained model, `nano-100m`, has **100.1 million parameters**. It is a decoder-only Transformer: it reads text from left to right and learns to predict what comes next. It can format chat, optionally write a `<think>` reasoning section, stream output as it is generated, and request structured tool calls.

The project implements the model, tokenizer, training loop, inference engine, chat formatting, tools, and evaluation in Python and PyTorch. It is not a wrapper around a downloaded base model. The main model files and tokenizer are on [Hugging Face](https://huggingface.co/khaledeissa/nano-lm), and the implementation and detailed project docs are in the [GitHub repository](https://github.com/khaleddeissa/nano-lm).

The repository also defines smaller and larger configurations. `nano-tiny` is used for tests, `nano-mini` is small enough for CPU experiments, and `nano-1b` / `nano-2b` are architecture studies. The completed training run described here is `nano-100m`; the larger configurations were not trained as part of that run.

## From ordinary text to numbers

A neural network does not read letters directly. First, a **tokenizer** turns text into token IDs (integers). nano-lm uses a 32,000-entry, byte-level **BPE** tokenizer trained for this project. BPE starts with small pieces and repeatedly joins common neighboring pieces. A familiar word may become one token; an unusual word can be split into several.

Starting from bytes means unusual characters and emoji can still be represented: there is no unknown-character problem. The tokenizer also splits digits individually, so `1234` becomes `1 2 3 4`. That makes the same digit pieces reusable across different numbers, which is helpful for a small model learning arithmetic.

Some token IDs are reserved for structure: beginning and ending messages, ending a document, marking reasoning, and opening or closing a tool call. These markers let the model and runtime identify boundaries exactly, including while text is streaming.

## Inside the model

The model turns each token ID into a vector of 768 numbers, then passes the vectors through 12 Transformer blocks. Each block has two main parts: attention shares information across positions, and a feed-forward network transforms each position. A final output layer produces a score for every possible next token.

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

### Attention: choosing what to reuse

For each token, attention builds a **query** (what it is looking for), a **key** (what information it offers), and a **value** (what it can pass on). A simplified formula is:

```text
Attention(Q, K, V) = softmax(Q × Kᵀ / √d) × V
```

`Q × Kᵀ` scores how well each query matches each key. Dividing by `√d` keeps scores from growing too large. `softmax` turns the scores into weights that add up to 1; those weights are used to combine the values. A **causal mask** blocks future positions, so a token can only use itself and earlier tokens when learning next-token prediction.

In ordinary multi-head attention, every query head has its own key and value head. nano-lm uses **grouped-query attention (GQA)**: 12 query heads share just 4 key/value heads. Each group of three queries uses one key/value pair. This cuts the stored key/value information to one third of the 12-head version. nano-lm uses PyTorch's fused scaled dot-product attention operation; it does not implement FlashAttention-2. On the project's NVIDIA T4 hardware, PyTorch selects its memory-efficient attention kernel instead.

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

## How the model learned

Training has two stages. **Pre-training** teaches the model to predict the next token in general text. **Supervised fine-tuning (SFT)** then teaches it to respond in assistant conversations and follow the project's chat and tool formats.

### Pre-training

The training text was assembled from three sources: about 60% FineWeb-Edu-dedup, 30% Cosmopedia-v2, and 10% FineMath-4+. The data pipeline tokenizes and packs text into consecutive 2,048-token examples, adding an end-of-document marker. A deterministic batcher lets a training run resume from its step without saving a separate data-loader position.

The dataset building steps are shown in the [dataset preparation notebook](https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-1-dataset.ipynb); the end-to-end pre-training and SFT run is in the [training notebook](https://github.com/khaleddeissa/nano-lm/blob/main/notebooks/nano-lm-2-training.ipynb).

The completed run processed **300 million tokens** in **2,288 steps**. Each optimizer step used 64 sequences across two GPUs:

```text
4 sequences per micro-batch × 8 accumulated micro-batches × 2 GPUs
= 64 sequences × 2,048 tokens
= 131,072 tokens per optimizer step
```

Training used two NVIDIA T4 GPUs with data parallelism (DDP): each GPU holds a copy of the model, processes part of the batch, and synchronizes gradients before the update. The T4 does not support bfloat16, so matrix operations used fp16 autocasting and gradient scaling while the master weights remained fp32. The optimizer was AdamW, with gradient clipping and a warm-up then cosine-decay learning-rate schedule.

Checkpoints save the model weights and the optimizer/training state. The run records a configuration signature and weight hash; when resuming, it checks those match so a changed configuration or mismatched checkpoint is not silently continued. Checkpoints can sync to Hugging Face, allowing a later training session to continue.

### Supervised fine-tuning and chat format

SFT used **221,234 training conversations over three epochs**. Its data combined compact SmolTalk conversations, knowledge and grounded-answer examples, MetaMathQA and GSM8K training examples, generated reasoning and tool-use tasks, and identity examples. The project uses a ChatML-style format with system, user, assistant, and tool roles.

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

## Generating text: prefill, decode, and caches

Generation has two phases. **Prefill** processes the prompt positions in parallel and fills the KV cache. **Decode** produces one token at a time, reading the available context to predict the next token. The time to first token mostly includes prefill; the wait between later tokens mostly comes from decode.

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

The **KV cache** stores attention keys and values for tokens already processed. Without it, the model would need to recompute that information as it generates each new token. For nano-100m at the full 2,048-token context, the documented fp16 cache is about **25 MB**. With GQA it is about one third the size of a 12-key/value-head cache. The project tests that cached token-by-token decoding gives the same logits as a full forward pass.

The separate **prompt-prefix cache** reuses the longest already-seen token prefix across requests. It is an in-process least-recently-used cache with up to eight entries. It can also reuse the generated part of an earlier turn, which helps when an agent calls a tool and then continues the same conversation. Exact token IDs matter; if the tokenized prefix differs, reuse stops at the first difference. Prompt caching changes how much computation is repeated, not what answer the model should produce.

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

## How well does it answer?

The project created a held-out evaluation set of **570 cases** with new question phrasings and names. It measures two things: whether an answer is **appropriate** (on topic and in the expected form) and whether it is **exactly correct** (the expected fact, answer, or tool arguments).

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

nano-lm is useful as a working map of a small assistant: text becomes tokens, attention connects context, training shapes predictions, and runtime code handles caching, streaming, and tools. Its size makes the implementation possible to study piece by piece, while its measured results also show where a small model still needs improvement.
