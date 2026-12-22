# Detecting Social Engineering Emails: Large Language Models, BERT Encoders, T5, BART, Deep Learning and Classic Machine Learning

Experiment notebooks for the paper *"Fine-Tuned ModernBERT-Base Outperforms LLMs and Classical Models in Detecting Social Engineering Emails"* by Rubab Javaid, Annas Wasim Malik and Ali Saeed (University of Central Punjab, Lahore, Pakistan).

All 31 experiments are public Kaggle notebooks with full code, outputs and trained models. Every notebook uses the same cleaned data, the same split and the same frozen test set of 6,575 emails (checked by a SHA-256 fingerprint). The proposed detector is the fine tuned ModernBERT-base model (99.56% F1 on the test set).

Dataset: [Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset) (Kaggle, CC BY-SA 4.0).

## Kaggle notebooks for all experiments

The Hugging Face Hub ID column gives the exact pretrained model that each notebook fine tunes.

| Class | Model | Hugging Face Hub ID | Notebook |
|---|---|---|---|
| Pilot | Qwen2.5-0.5B-Instruct | see notebook | https://www.kaggle.com/code/awasim/qwen2-5-0-5b-phishing-email-classifier-sft |
| Large language models (LLMs) | Llama-3.2-3B-Instruct | `meta-llama/Llama-3.2-3B-Instruct` (loaded from `unsloth/Llama-3.2-3B-Instruct`) | https://www.kaggle.com/code/awasim/phishing-llm-llama-3-2-3b-instruct |
| | Phi-3.5-mini-instruct | `microsoft/Phi-3.5-mini-instruct` | https://www.kaggle.com/code/awasim/phishing-llm-phi-3-5-mini-instruct |
| | Qwen2.5-3B-Instruct | `Qwen/Qwen2.5-3B-Instruct` | https://www.kaggle.com/code/awasim/phishing-llm-qwen2-5-3b-instruct |
| | Gemma-2-2B-IT | `google/gemma-2-2b-it` (loaded from `unsloth/gemma-2-2b-it`) | https://www.kaggle.com/code/awasim/phishing-llm-gemma-2-2b-it |
| | Mistral-7B-Instruct-v0.3 | `mistralai/Mistral-7B-Instruct-v0.3` (loaded from `unsloth/mistral-7b-instruct-v0.3-bnb-4bit`) | https://www.kaggle.com/code/awasim/phishing-llm-mistral-7b-instruct-v0-3 |
| | TinyLlama-1.1B-Chat | `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | https://www.kaggle.com/code/awasim/phishing-llm-tinyllama-1-1b-chat |
| | SmolLM3-3B | `HuggingFaceTB/SmolLM3-3B` | https://www.kaggle.com/code/awasim/phishing-llm-smollm3-3b |
| BERT family | BERT-base-uncased | `google-bert/bert-base-uncased` | https://www.kaggle.com/code/awasim/phishing-bert-bert-base-uncased |
| | DistilBERT-base-uncased | `distilbert/distilbert-base-uncased` | https://www.kaggle.com/code/awasim/phishing-bert-distilbert-base-uncased |
| | RoBERTa-base | `FacebookAI/roberta-base` | https://www.kaggle.com/code/awasim/phishing-bert-roberta-base |
| | DistilRoBERTa-base | `distilbert/distilroberta-base` | https://www.kaggle.com/code/awasim/phishing-bert-distilroberta-base |
| | ALBERT-base-v2 | `albert/albert-base-v2` | https://www.kaggle.com/code/awasim/phishing-bert-albert-base-v2 |
| | ELECTRA-base-discriminator | `google/electra-base-discriminator` | https://www.kaggle.com/code/awasim/phishing-bert-electra-base-discriminator |
| | DeBERTa-v3-base | `microsoft/deberta-v3-base` | https://www.kaggle.com/code/awasim/phishing-bert-deberta-v3-base |
| | SecureBERT | `ehsanaghaei/SecureBERT` | https://www.kaggle.com/code/awasim/phishing-bert-securebert |
| | ModernBERT-base | `answerdotai/ModernBERT-base` | https://www.kaggle.com/code/awasim/phishing-bert-modernbert-base |
| T5 and BART (encoder-decoder) | T5-small | `google-t5/t5-small` | https://www.kaggle.com/code/awasim/phishing-seq2seq-t5-small |
| | T5-base | `google-t5/t5-base` | https://www.kaggle.com/code/awasim/phishing-seq2seq-t5-base |
| | T5-large | `google-t5/t5-large` | https://www.kaggle.com/code/awasim/phishing-seq2seq-t5-large |
| | BART-base | `facebook/bart-base` | https://www.kaggle.com/code/awasim/phishing-seq2seq-bart-base |
| | BART-large | `facebook/bart-large` | https://www.kaggle.com/code/awasim/phishing-seq2seq-bart-large |
| Deep learning (DL), trained from scratch | RNN | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-rnn |
| | LSTM | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-lstm |
| | GRU | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-gru |
| | BiLSTM | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-bilstm |
| | CNN | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-cnn |
| | CNN-BiLSTM (hybrid) | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-dl-cnn-bilstm |
| Classic machine learning (ML), TF-IDF features | SVM | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-ml-svm |
| | Naive Bayes | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-ml-naive-bayes |
| | Decision Tree | none (trained from scratch) | https://www.kaggle.com/code/awasim/phishing-ml-decision-tree |
