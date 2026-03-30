
# Loan Transaction Details

*This model accepts additional fields of type Object.*

## Structure

`LoanTransactionDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LoanTransaction` | [`LoanTransaction`](../../doc/models/loan-transaction.md) | Optional | Loan Transaction | LoanTransaction getLoanTransaction() | setLoanTransaction(LoanTransaction loanTransaction) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "loanTransaction": {
    "accountId": "accountId6",
    "amount": 163.78,
    "category": "category4",
    "debitCreditMemo": "DEBIT",
    "description": "description6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

