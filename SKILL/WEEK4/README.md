# WEEK 4 – Tokenizer Comparison: BPE, WordPiece and SentencePiece

## Aim
To compare different tokenization techniques and understand how they split text into smaller tokens.

## Technologies Used
- Python
- Hugging Face Transformers
- SentencePiece
- VS Code

## Tokenizers and Models Used

| Tokenization Method | Model |
|---|---|
| BPE | GPT-2 |
| WordPiece | bert-base-multilingual-cased |
| SentencePiece | xlm-roberta-base |

## Languages Tested
- English
- Telugu
- Hindi

## Folder Structure

```text
WEEK4/
├── tokenizer_comparison.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation Steps

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Execution Steps

Run the program:

```bash
python tokenizer_comparison.py
```

1. Load the three pretrained tokenizers.
2. Provide sample text in English, Telugu and Hindi.
3. Each tokenizer splits the text into smaller tokens.
4. Display the generated tokens and token counts.
5. Compare the results of all three tokenizers.

## Example Input

```text
English: Generative Artificial Intelligence
Telugu: నమస్కారం
Hindi: नमस्ते
```

## Expected Output

```text
BPE Tokenizer (GPT-2):
Tokens: [Generated tokens]
Token Count: Displayed

WordPiece Tokenizer (BERT):
Tokens: [Generated tokens]
Token Count: Displayed

SentencePiece Tokenizer (XLM-R):
Tokens: [Generated tokens]
Token Count: Displayed
```

*Note: Actual tokens and counts depend on the pretrained tokenizer.*

## Result

Successfully implemented and compared BPE, WordPiece and SentencePiece tokenization methods using English, Telugu and Hindi text.
