# WEEK 8 – Scaled Dot-Product Attention and Multi-Head Attention

## Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention mechanisms using PyTorch and understand how attention weights are calculated and applied.

## Technologies Used
- Python
- PyTorch
- VS Code

## Concepts Used
- Query (Q)
- Key (K)
- Value (V)
- Attention Scores
- Softmax Function
- Scaled Dot-Product Attention
- Multi-Head Attention

## Folder Structure

```text
WEEK8/
├── main.py
├── requirements.txt
└── README.md
```

## Installation Steps

Install the required library:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file contains:

```text
torch
```

## Execution Steps

Run the program using:

```bash
python main.py
```

1. Import PyTorch and required libraries.
2. Create Query, Key and Value tensors.
3. Calculate attention scores using Query and Key.
4. Scale the scores using the square root of the key dimension.
5. Apply Softmax to calculate attention weights.
6. Multiply attention weights with the Value tensor.
7. Implement Multi-Head Attention using two attention heads.
8. Display the attention outputs and tensor shapes.

## Example Input

The program generates random Query, Key and Value tensors.

For Multi-Head Attention, the configuration is:

```text
Embedding Dimension: 8
Number of Attention Heads: 2
Batch Size: 1
Sequence Length: 3
```

## Expected Output

### 1. Scaled Dot-Product Attention

```text
Scaled Dot-Product Attention
--------------------------------
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])

Attention Weights:
tensor([[[0.3112, 0.1796, 0.5093],
         [0.2793, 0.5390, 0.1817],
         [0.3274, 0.1221, 0.5506]]])

Attention Output:
tensor([[[ 0.6890,  0.0384,  0.2265, -0.6392],
         [-0.1541, -0.1958, -0.1950,  0.0441],
         [ 0.8021,  0.0693,  0.2838, -0.7463]]])

Output Shape: torch.Size([1, 3, 4])
```

### 2. Multi-Head Attention

```text
Multi-Head Attention
--------------------------------
Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])

Multi-Head Attention Output:
tensor([[[-0.7872,  0.6845, -0.3708, -0.3551, -0.0860,  0.1045,  0.3284,
           0.3050],
         [-0.8058,  0.7058, -0.3987, -0.3474, -0.0891,  0.0874,  0.3520,
           0.3028],
         [-0.7433,  0.6527, -0.3476, -0.3648, -0.0773,  0.1080,  0.3399,
           0.3042]]])

Output Shape: torch.Size([1, 3, 8])
```

*Note: Since random tensors and randomly initialized weights are used, numerical values may change each time the program runs. The shapes remain the same.*

## Result

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. Calculated attention weights using Softmax, processed multiple attention heads, and generated the final attention outputs.
