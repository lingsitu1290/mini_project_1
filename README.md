# Mini Project 1: Home DIY Repair Q&A Synthetic Data Generator

A Colab notebook that generates synthetic home DIY repair Q&A pairs with an LLM (via OpenRouter), then checks their quality in six steps:

1. **Generate** Q&A items with structured (tool-calling) output.
2. **Quality gate:** batch validation filters out malformed or low-quality items.
3. **Human labeling:** a small sample is labeled by hand through a CLI prompt.
4. **LLM-as-judge:** the same items are labeled by an LLM judge.
5. **Judge calibration:** agreement metrics between human and LLM labels.
6. **Analysis and visualization** of the results.

## Running

Open `home_diy_repair_qa_synthetic_data.ipynb` in Google Colab and add an `OPENROUTER_API_KEY` under **Secrets** (the key icon in the sidebar). The notebook reads it with `userdata.get`; no key is stored in the notebook.
