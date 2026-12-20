# Zero-shot topic classification with AI

A Transformers pipeline ranks candidate topics for an input sentence without task-specific training.

[Read the notebook](main.ipynb)

## Try it

Add a fourth label and inspect how the relative scores change. The highest score depends on the candidate set.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-zero-shot-topic-routing/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "sentencepiece" "sacremoses" "protobuf"
```
