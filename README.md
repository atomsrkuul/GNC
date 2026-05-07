# GNC — Glasik Notation Codec

A lossless compression algorithm built as a direct structural analog to DEFLATE.

**DEFLATE = LZ77 (sliding window match) + Huffman (entropy coding)**  
**GNC = AC Tokenizer (domain dictionary match) + o1 ANS (entropy coding)**

GNC replaces DEFLATE's two-stage pipeline component-for-component with a domain-aware equivalent. The sliding window is replaced by a pre-trained Aho-Corasick automaton over a static dictionary. Huffman is replaced by order-1 Asymmetric Numeral Systems entropy coding with a pretrained frequency table.

## Benchmark

Tested on LLM conversation corpora, 3 random seeds × 200 samples each:

| Corpus | GNC | DEFLATE | Result |
|--------|-----|---------|--------|
| conversations (LLM export format) | 6.331x | 6.135x | **GNC +3.2%** |
| ShareGPT-v3 | 3.604x | 3.611x | tied (-0.2%) |

GNC beats DEFLATE on structured LLM conversation data. On general chat text it is within noise of DEFLATE. Wider token ID support (2-byte) is the next unlock for general text dominance.

## Architecture

```
Input
  │
  ▼
AC Tokenizer
  │  Pre-trained static dictionary (Aho-Corasick automaton)
  │  Identifies known sequences → token IDs
  │  Unknown bytes pass as literals
  ▼
o1 ANS Encoder
  │  Order-1 Asymmetric Numeral Systems
  │  Models byte-to-byte transitions
  │  Pretrained frequency table — no per-chunk overhead
  ▼
Output
```

## vs DEFLATE

| | DEFLATE | GNC |
|--|---------|-----|
| Dictionary | Sliding window (32KB, runtime) | Static trained dict (domain-specific) |
| Matching | LZ77 greedy backreference | Aho-Corasick multi-pattern scan |
| Entropy | Huffman (order-0) | ANS order-1 (models transitions) |
| Domain knowledge | None | Baked into dictionary at train time |

## Status

**v4.4.0** — matches or beats DEFLATE on LLM conversation data.  
**Next:** 2-byte token IDs → 65536 active tokens → general text dominance.

Part of the [Glasik](https://github.com/atomsrkuul/glasik-core) compression project.

## License

MIT — Robert Rider
