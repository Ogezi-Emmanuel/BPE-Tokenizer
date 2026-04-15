# Byte-Pair Encoding (BPE) Tokenizer from Scratch

## Objective

This project demonstrates the implementation of a Byte-Pair Encoding (BPE) tokenizer entirely from scratch using pure Python. The primary goal is to build a foundational text-compression algorithm similar to those used in modern Large Language Models (LLMs) like GPT-4 and LLaMA.

## The "Goldilocks" Dilemma of NLP

Neural networks process numerical data, not raw text. Therefore, text must be converted into integers (tokenized) before being fed into an AI model. Traditional tokenization methods present challenges:

*   **Word-Level Tokenization**: Creates vast vocabularies and struggles with out-of-vocabulary (OOV) words (e.g., typos).
*   **Character-Level Tokenization**: Results in tiny vocabularies but leads to very long sequences for common words, quickly exhausting the AI's context window.

**The Solution: Sub-word Tokenization (BPE)**
BPE addresses this dilemma by starting with raw UTF-8 bytes and iteratively merging the most frequent adjacent byte pairs into new, single tokens. This allows common words and sub-word units to become single tokens, while rare words are broken down into smaller, manageable chunks.

## Web3 Application

Standard tokenizers are often trained on general text corpora (like Wikipedia). This project highlights the inefficiency of such tokenizers for specialized domains like Web3. By building a custom BPE tokenizer, we can train it specifically on Web3 syntax (e.g., `msg.sender`, `uint256`, `0x...` wallet addresses). This is a crucial step towards building AI tools for smart contract auditing and other Web3 applications.

## Core Components

The tokenizer relies on two helper functions:

*   `get_stats(ids)`: Scans a list of integers (representing bytes or merged tokens) and counts the frequency of every adjacent pair.
*   `merge(ids, pair, idx)`: Replaces all occurrences of a target `pair` in a list of integers with a new, single integer `idx`.

## Tokenizer Architecture (`BPETokenizer` Class)

The `BPETokenizer` class encapsulates the BPE logic with three main responsibilities:

1.  **`__init__`**: Initializes the tokenizer, setting up `merges` (rules for merging pairs) and `vocab` (mapping integers to byte sequences). The base vocabulary includes all 256 standard UTF-8 bytes.
2.  **`train(text, vocab_size, verbose=False)`**:
    *   Takes a large corpus of text and converts it into a list of UTF-8 integers.
    *   Iteratively applies the BPE algorithm:
        *   Calculates pair frequencies using `get_stats`.
        *   Identifies the most frequent pair.
        *   Assigns a new token ID (starting from 256) to this pair.
        *   Merges the pair throughout the text using `merge`.
        *   Stores the merge rule and updates the vocabulary.
    *   Continues until the target `vocab_size` is reached.
3.  **`encode(text)`**:
    *   Takes a new string of text.
    *   Converts it to UTF-8 integers.
    *   Applies the learned merge rules in the exact order they were trained to compress the text into a sequence of token IDs.
4.  **`decode(ids)`**:
    *   Takes a list of token IDs (e.g., from an AI model).
    *   Maps each ID back to its corresponding byte sequence using the learned vocabulary.
    *   Joins the byte sequences and decodes them back into human-readable UTF-8 text, with error handling (`errors="replace"`) for robustness.

## Training and Benchmarking

The tokenizer is trained on a substantial corpus of Solidity source code (approximately 9.8 million characters) from decentralized applications (DApps) obtained from Kaggle.

Experiments are conducted with different vocabulary sizes (100, 200, and 300 additional merges beyond the base 256 bytes) to observe the impact on compression ratios.

### Test Cases:

*   **Simple Solidity Function**: `function transfer(address to, uint256 amount) public {`
*   **Complex DeFi Staking Contract**: A full Solidity contract demonstrating a more extensive real-world scenario.
*   **Out-of-Distribution (OOD) Data**: Testing with NFT token codes to evaluate performance on unseen but related data.

### Results:

The benchmarking results demonstrate that increasing the number of merges (and thus the vocabulary size) leads to better compression ratios, as the tokenizer learns more specialized sub-word units relevant to Solidity syntax. The encoding and decoding processes are shown to be perfectly reversible, ensuring data integrity.

| Model        | Token Count (Simple Function) | Compression Ratio (Simple Function) | Token Count (DeFi Contract) | Compression Ratio (DeFi Contract) |
| :----------- | :---------------------------- | :---------------------------------- | :-------------------------- | :-------------------------------- |
| 100_merges   | 23                            | 1.76X                               | 710                         | 2.01X                             |
| 200_merges   | 15                            | 2.41X                               | 567                         | 2.51X                             |
| 300_merges   | 11                            | 2.79X                               | 490                         | 2.91X                             |

These results highlight the effectiveness of training a domain-specific BPE tokenizer for improved compression and representation of specialized codebases.
