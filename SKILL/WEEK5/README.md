# WEEK 5 – Token Economics: Cost and Rate-Limit Budgeting

## Aim
To calculate token usage, estimate API costs and check rate limits for a Generative AI application.

## Technologies Used
- Python
- Environment Variables (.env)
- Unit Testing

## Concepts Used
- Input Tokens
- Output Tokens
- Requests Per Minute (RPM)
- Tokens Per Minute (TPM)
- Daily and Monthly Budget
- Safety Margin

## Folder Structure

```text
WEEK5/
├── budget.py
├── test_budget.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## Configuration

The `.env` file contains:

```env
INPUT_PRICE_PER_MILLION=0.30
OUTPUT_PRICE_PER_MILLION=1.20
REQUESTS_PER_DAY=2000
AVG_INPUT_TOKENS=1200
AVG_OUTPUT_TOKENS=300
PEAK_REQUESTS_PER_MINUTE=30
RPM_LIMIT=60
TPM_LIMIT=100000
MONTHLY_BUDGET_USD=50
DAILY_BUDGET_USD=2
SAFETY_MARGIN_PERCENT=20
```

## Execution Steps

1. Configure the token prices and budget details in `.env`.
2. Run the unit tests:

```bash
python -m unittest test_budget.py -v
```

3. Execute the main program:

```bash
python budget.py
```

4. The program calculates daily token usage and estimated costs.
5. It checks RPM, TPM and budget limits.
6. It displays PASS or REVIEW based on the results.

## Example Input

```text
Requests Per Day: 2000
Average Input Tokens: 1200
Average Output Tokens: 300
Input Price: $0.30 per million
Output Price: $1.20 per million
RPM Limit: 60
TPM Limit: 100000
Daily Budget: $2
Monthly Budget: $50
Safety Margin: 20%
```

## Expected Output

```text
Daily Input Tokens: 2400000
Daily Output Tokens: 600000
Total Daily Tokens: 3000000

Estimated Daily Cost: $1.44
Estimated Monthly Cost: $43.20

Peak RPM with Safety Margin: 36
Peak TPM with Safety Margin: 54000

RPM Status: PASS
TPM Status: PASS
Daily Budget Status: PASS
Monthly Budget Status: REVIEW
```

## Result

Successfully implemented token economics calculations to estimate API costs, monitor token usage and check rate limits and budget constraints.
