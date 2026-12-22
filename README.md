
# AI-Powered Text Summarizer

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

## Overview

An AI-powered text summarization application that generates concise and meaningful summaries from conversations and textual content using Natural Language Processing (NLP).

The project leverages a fine-tuned T5-small Transformer model trained on the SAMSum dataset and integrates it with a FastAPI backend and an interactive web interface.

## Features

- Abstractive text and dialogue summarization.
- Fine-tuned T5-small Transformer model.
- Automated text cleaning and preprocessing.
- Tokenization using Hugging Face Transformers.
- Summary generation using beam search.
- REST API integration using FastAPI.
- Simple and interactive web interface.
- Automatic CUDA, Apple MPS, and CPU device selection.
- Loading status and error handling.

## Tech Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| NLP | Hugging Face Transformers |
| Model | T5-small |
| Data Processing | Pandas, Regular Expressions |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Templating | Jinja2 |
| Development | Jupyter Notebook |
| Dataset | SAMSum |

## Dataset

The project uses the SAMSum dataset, which contains conversational dialogues paired with human-written summaries.

| Dataset | Original Samples | Samples Used |
|---|---:|---:|
| Training | 14,732 | 4,000 |
| Validation | 818 | 500 |

Random sampling was performed using a fixed random seed of 42 for reproducibility.

## Model Architecture and Configuration

The project uses T5 (Text-to-Text Transfer Transformer), an encoder-decoder architecture designed for sequence-to-sequence NLP tasks.

| Parameter | Configuration |
|---|---|
| Pre-trained Model | t5-small |
| Training Epochs | 6 |
| Training Batch Size | 8 |
| Validation Batch Size | 8 |
| Maximum Input Length | 512 tokens |
| Maximum Summary Length | 150 tokens |
| Weight Decay | 0.01 |
| Warmup Steps | 500 |
| Beam Search | 4 beams |
| Evaluation Strategy | Per Epoch |

## Project Workflow

```mermaid
flowchart TD
    A[SAMSum Dataset] --> B[Text Preprocessing]
    B --> C[Tokenization]
    C --> D[T5-small Fine-tuning]
    D --> E[Save Model and Tokenizer]
    E --> F[FastAPI Backend]
    G[User Input - Web Interface] --> F
    F --> H[Summary Generation]
    H --> I[Display Summary]
```

## Model Training Results

The model was fine-tuned for 6 epochs using the Hugging Face Trainer API.

| Epoch | Training Loss | Validation Loss |
|---|---:|---:|
| 1 | 3.624969 | 0.380839 |
| 2 | 0.397410 | 0.360152 |
| 3 | 0.374082 | 0.354482 |
| 4 | 0.362972 | 0.350377 |
| 5 | 0.355396 | 0.349707 |
| 6 | 0.351204 | 0.349091 |

The decreasing training and validation losses indicate improved model learning throughout the fine-tuning process.

## Project Structure

```text
Text-Summarizer/
├── Text_Summarizer.ipynb
├── app.py
├── index.html
├── saved_summary_model/    # Generated after training
├── results/                # Training checkpoints
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Ratnesh25012005/Text-Summarizer.git
cd Text-Summarizer
```

### 2. Install Dependencies

```bash
pip install torch transformers pandas fastapi uvicorn jinja2 sentencepiece accelerate notebook
```

### 3. Train the Model

Download the SAMSum dataset and place the following files in the project directory:

- `samsum-train.csv`
- `samsum-validation.csv`

Open and execute all the cells in `Text_Summarizer.ipynb`.

After training, the fine-tuned model and tokenizer will be saved in the `saved_summary_model/` directory.

### 4. Start the FastAPI Server

```bash
uvicorn app:app --reload
```

### 5. Access the Application

Open the following URL in your browser:

```text
http://127.0.0.1:8000
```

Interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Displays the web interface |
| POST | /summarize/ | Generates a summary from the input text |

### Example API Request

```json
{
    "dialogue": "John: Are you coming to the meeting tomorrow? Alex: Yes, I will be there at 10 AM."
}
```

### Example API Response

```json
{
    "summary": "Alex will attend the meeting tomorrow at 10 AM."
}
```

The response above is illustrative. Actual generated summaries may vary.

## Applications

- Conversation and chat summarization.
- Meeting transcript summarization.
- Summarization of articles and textual content.
- Customer support conversation analysis.
- Quick information extraction.

## Limitations

- Input text exceeding 512 tokens is truncated.
- The model is primarily fine-tuned for dialogue summarization.
- Generated summaries may occasionally omit important information.

## Future Enhancements

- ROUGE-based model evaluation.
- PDF and document summarization.
- Support for long-form text.
- Multilingual summarization.
- Adjustable summary length.
- Cloud deployment.

## Author

**Ratnesh Singh Bhandari**

B.Tech Computer Science and Engineering (AI & ML)  
SRM University AP

GitHub: [Ratnesh25012005](https://github.com/Ratnesh25012005)

---

If you find this project useful, consider giving it a star on GitHub!
