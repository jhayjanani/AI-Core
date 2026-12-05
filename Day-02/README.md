# Day 02 - Model Foundations & Prompting Techniques

## Project: AI-Based Support Ticket Classifier

### 1. Objective
The objective of this project is to understand different prompting techniques and build an AI-based support ticket classifier using Python and Groq API.

The classifier reads customer complaints and categorizes them into three categories.

### 2. Categories

| Category | Description |
|---|---|
| Billing | Payment, refund and duplicate charge issues |
| Account Access | Login, password and sign-in issues |
| Needs Review | Unclear or insufficient information |

### 3. Test Dataset

Five fictional customer support tickets were created.

| Ticket No. | Customer Complaint | Expected Label |
|---|---|---|
| 1 | I was charged twice for my order and cannot log in. | Billing |
| 2 | My sign-in verification code never arrived. | Account Access |
| 3 | I cancelled my order but still need a refund. | Billing |
| 4 | My password reset link has expired. | Account Access |
| 5 | Please help me with my issue. | Needs Review |

### 4. Prompting Techniques

#### A. Zero-Shot Prompting

Zero-shot prompting means giving instructions to an AI model without providing examples.

**Prompt:**
```text
Classify the support ticket into one of these categories:
Billing, Account Access, or Needs Review.

If both billing and sign-in issues exist, choose Billing.

Return only one label.
```

#### B. Few-Shot Prompting

Few-shot prompting means providing instructions along with examples to guide the AI model.

**Prompt Examples:**
```text
"Charged twice; can't sign in." -> Billing

"My login link expired." -> Account Access

"Please help." -> Needs Review
```

#### C. JSON Prompting

JSON prompting asks the AI model to return its answer in a structured JSON format.

**Expected Output:**
```json
{
    "label": "Billing"
}
```

### 5. Model Configuration

- API Provider: Groq
- Model: qwen/qwen3.8-27b
- Programming Language: Python
- Temperature: 0
- HTTP Library: Requests

### 6. Project Workflow

1. Create five fictional support tickets.
2. Assign expected labels manually.
3. Test all tickets using Zero-Shot prompting.
4. Test the same tickets using Few-Shot prompting.
5. Test all tickets using JSON prompting.
6. Compare the AI predictions with expected labels.
7. Calculate the scores.
8. Save the results in results.json.

### 7. Evaluation Results

Update the scores after executing the Python program.

| Experiment | Score |
|---|---|
| Zero-Shot Routing | __ / 5 |
| Few-Shot Routing | __ / 5 |
| Valid JSON Responses | __ / 5 |

### 8. Limitation

The AI model may misunderstand unclear customer complaints or produce incorrect classifications even when clear instructions and examples are provided.

### 9. Technologies Used

- Python
- Groq API
- Prompt Engineering
- JSON
- Requests Library
- PowerShell

### 10. Files in This Project

| File | Description |
|---|---|
| support_ticket_classifier.py | Main Python program |
| results.json | Stores experiment results |
| README.md | Project documentation |

### 11. Learning Outcomes

- Understood Zero-Shot and Few-Shot prompting.
- Learned the difference between training and inference.
- Understood how prompts are sent to an AI model through an API.
- Learned JSON output validation.
- Practised evaluating AI model predictions.