# NLU Intent Classifier

Fine-tuned DistilBERT model for intent classification in conversational AI applications. This project uses LoRA (Low-Rank Adaptation) for efficient fine-tuning on OpenShift AI.

## Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 96.69% |
| F1 Score | 96.69% |
| Precision | 96.77% |
| Recall | 96.69% |

## Supported Intents

- `GREETING` - User greetings
- `CHECK_BALANCE` - Balance inquiry
- `BILLING_ISSUE` - Billing problems
- `CANCEL_SUBSCRIPTION` - Subscription cancellation
- `MODIFY_PROFILE` - Profile updates
- `ROAMING_ACTIVATION` - Roaming activation requests
- `ROAMING_DEACTIVATION` - Roaming deactivation requests
- `PAYMENT_ISSUE` - Payment problems
- `PLAN_CHANGE` - Plan modification
- `TECHNICAL_SUPPORT` - Technical assistance
- `OUT_OF_SCOPE` - Off-topic queries
- ... and more (20 total intents)

## Project Structure
