# WEEK 7 – Next Token Probability using GPT-2

## Aim
To inspect next-token probabilities and identify the top 5 candidate tokens using a small open-source language model with Hugging Face Transformers.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- GPT-2
- CSV
- VS Code

## Model Used
- Model Name: `openai-community/gpt2`
- Model Type: GPT-2
- Library: Hugging Face Transformers

## Folder Structure

```text
WEEK7/
├── main.py
├── requirements.txt
├── week7_probability_results.csv
└── README.md
```

## Installation Steps

Install the required libraries:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file contains:

```text
torch
transformers
```

## Execution Steps

Run the program using:

```bash
python main.py
```

1. Load the GPT-2 pretrained model and tokenizer.
2. Define four input prompts.
3. Convert the prompts into token IDs.
4. Get the model's next-token logits.
5. Apply Softmax to convert logits into probabilities.
6. Identify the top 5 next-token candidates.
7. Display each candidate token with its probability.
8. Save all results into a CSV file.

## Example Input

The program uses the following four prompts:

```text
1. The cat is
2. Artificial intelligence is
3. India is a
4. Machine learning helps
```

## Expected Output

The program displays the input token IDs and the top 5 next-token candidates with their probabilities.

### Output 1

```text
PROMPT: The cat is

Input Token IDs: [464, 3797, 318]

Top 5 Next-Token Candidates:

Rank: 1 | Token: ' a'      | Probability: 0.064335
Rank: 2 | Token: ' still'  | Probability: 0.033348
Rank: 3 | Token: ' not'    | Probability: 0.029782
Rank: 4 | Token: ' now'    | Probability: 0.023040
Rank: 5 | Token: ' in'     | Probability: 0.020840
```

### Output 2

```text
PROMPT: Artificial intelligence is

Input Token IDs: [8001, 9542
