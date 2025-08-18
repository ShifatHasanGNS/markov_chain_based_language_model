# Markov Chain Based Language Model

**A "Proof of Concept" for "Markov Chain" that can be used to develop a "Simple Language Model".**

A Markov-Chain based text generator language model written in pure Python (no external NLP libraries required). This project generates human-like text by learning patterns from training data and can create coherent sentences and paragraphs.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
  - [1. Train a Model](#1-train-a-model)
  - [2. Generate Text](#2-generate-text)
- [Usage Guide](#usage-guide)
  - [Training (`train.ipynb`)](#training-trainipynb)
  - [Testing (`test.ipynb`)](#testing-testipynb)
- [Temperature Guide](#temperature-guide)
- [Technical Details](#technical-details)
  - [Model Architecture](#model-architecture)
  - [Text Preprocessing](#text-preprocessing)
  - [Generation Algorithm](#generation-algorithm)
- [Performance Notes](#performance-notes)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
- [Tips for Better Results](#tips-for-better-results)

## Project Overview

This project demonstrates a proof-of-concept implementation of a Markov Chain-based language model for text generation. Built entirely in pure Python without external NLP libraries, it trains on provided text data to learn patterns and generate coherent sentences or paragraphs. The model uses a fixed 7-gram approach for predicting word sequences, incorporating features like temperature control for creativity, advanced preprocessing, and quality analysis. It's designed for ease of use in Jupyter Notebooks, allowing users to train models and generate text by modifying configuration variables directly.

## Features

- Pure Python Implementation: No NLTK, spaCy, or other NLP libraries required
- Fixed 7-gram Support: Trains a 7-gram model
- Advanced Text Preprocessing: Smart tokenization preserving punctuation and structure
- Temperature Control: Adjust creativity vs. coherence in generation
- Multiple Output Formats: Generate sentences or paragraphs
- Quality Analysis: Analyze generated text for diversity and structure
- Efficient Storage: Models saved in optimized pickle format

## Installation

1. Clone or download the project files
2. No additional dependencies required - uses only Python standard library

## Quick Start

### 1. Train a Model

Open `train.ipynb` in Jupyter Notebook or similar environment.

Modify configuration variables if needed (e.g., `data_path`, `n_gram` is fixed at 7 but can be changed).

Run the cells to train and save the model to `markov_model.pkl`.

### 2. Generate Text

Open `test.ipynb` in Jupyter Notebook or similar environment.

Modify configuration variables if needed (e.g., `num_sentences`, `temperature`, `start_text`).

Run the cells to load the model and generate text.

## Usage Guide

### Training (`train.ipynb`)

- Set `data_path` to a folder or single file, or directly set `text_corpus` for custom text.
- Run sections sequentially to preprocess, train, and save the model.
- The model is always a single 7-gram Markov Chain (default; can be adjusted).

### Testing (`test.ipynb`)

- Set `model_path` to the trained model.
- Configure generation parameters like `num_sentences`, `temperature`, `start_text`, and `generate_as_paragraph`.
- Run to generate text.
- Optionally, analyze the generated text quality.

## Temperature Guide

The temperature parameter controls the creativity vs. coherence trade-off:

- 0.5-0.8: Conservative, more predictable, follows training data closely
- 0.9-1.1: Balanced generation (1.0 is default)
- 1.2-2.0: Creative, more random, can produce surprising combinations

## Technical Details

### Model Architecture

- 7-gram Markov Chain: Uses sliding window approach for state transitions
- State Representation: Tuples of 6 words predicting the next word
- Transition Storage: Efficient Counter objects for weighted sampling
- Memory Optimization: Pickle serialization for fast loading/saving

### Text Preprocessing

- Smart Tokenization: Preserves punctuation and handles contractions
- Sentence Segmentation: Advanced regex patterns for accurate splitting
- Case Handling: Configurable case preservation
- Length Filtering: Remove overly short/long sentences
- Punctuation Preservation: Maintains natural punctuation patterns

### Generation Algorithm

- Weighted Random Sampling: Uses transition frequencies for realistic output
- Temperature Scaling: Adjusts probability distributions for creativity control
- Sentence Structure: Ensures proper capitalization and punctuation
- Context Maintenance: Sliding window preserves local coherence

## Performance Notes

- Training Speed: ~1-2 minutes for 1MB of text on modern hardware
- Memory Usage: ~10-20MB RAM per 1MB of training data
- Model Size: Compressed models are typically 5-15MB for book-length texts
- Generation Speed: ~1000 words per second on average hardware

## Troubleshooting

### Common Issues

1. "No .txt files found"

   - Ensure your text files are in the correct directory
   - Check file extensions are exactly `.txt`

2. "UnicodeDecodeError"

   - Change `encoding` variable to 'latin-1'
   - Ensure text files are properly encoded

3. "No valid sentences found"

   - Adjust `min_sentence_length` to a lower value
   - Verify your text contains sentence-ending punctuation

4. Poor generation quality

   - Use more training data (aim for 100KB+ text)
   - Adjust temperature

### Tips for Better Results

1. Training Data Quality: Use well-written, properly punctuated text
2. Data Quantity: More data generally produces better results (aim for 100KB+ text)
3. Temperature Tuning: Start with 1.0 and adjust based on desired creativity

---

_**Contact**_

[Facebook](https://www.facebook.com/ShifatHasanGNS/)
&emsp;
[Instagram](https://www.instagram.com/ShifatHasanGNS/)
&emsp;
[Linkedin](https://www.linkedin.com/in/md-shifat-hasan-8179402b4/)
&emsp;
[X](https://x.com/ShifatHasanGNS)
