# Assignment 8 — Huffman Encoding

**Course:** CSE 143: Computer Programming II  
**Institution:** University of Washington  
**Language:** Java

---

## Overview

Implements **Huffman encoding**, a lossless data compression algorithm that assigns shorter bit codes to more frequent characters. The implementation covers tree construction, encoding, and decoding.

### How It Works

**Tree construction:**
1. Count character frequencies in the input.
2. Initialize a `PriorityQueue<HuffmanNode>` with one leaf node per character, ordered by frequency (lowest first). `HuffmanNode` implements `Comparable<HuffmanNode>`.
3. Repeatedly dequeue two minimum-frequency nodes, merge them under a new parent with combined frequency, and re-enqueue until one root remains.

**Encoding:** Traverse the tree, assigning `0` for left branches and `1` for right. Each leaf's path from root is its variable-length code. The encoded file is written bit-by-bit.

**Decoding:** Read bits one at a time, traversing the tree left (`0`) or right (`1`) until reaching a leaf — that character is output. Repeat until the end-of-file pseudo-character is encountered.

### Key Classes

| Class | Role |
|---|---|
| `HuffmanNode` | Tree node storing character, frequency, and left/right children |
| `HuffmanTree` | Builds the tree from a frequency array; encodes and decodes bit streams |

---

## Bonus — Huffman Tree 2 (Self-Describing Header)

An extended variant in which the frequency table is embedded directly into the encoded file, rather than passed separately to the decoder. This makes the encoded file self-contained and independently decodable.

The standard `HuffmanTree` requires the decoder to be given the original frequency array out-of-band. `HuffmanTree2` writes the frequency counts as a header at the start of the encoded file and reads them back at the start of decoding — no external metadata needed. The tree construction, encoding, and decoding algorithms are otherwise identical to the base assignment.

| Class | Role |
|---|---|
| `HuffmanNode` | Shared node structure (same as base assignment) |
| `HuffmanTree2` | Encodes with embedded header; decodes by first reconstructing the frequency array |

---

## Repository Structure

```
(8) Huffman/
├── README.md       ← you are here
├── src/            ← private submodule (HuffmanTree source + test programs + score report)
└── bonus/          ← HuffmanTree2 source + test programs + score report
```

> **Academic integrity:** Source code is kept private to protect UW CSE 143 course materials. Contact me directly for access.
