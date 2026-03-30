
# Insurance Transaction Details

*This model accepts additional fields of type Object.*

## Structure

`InsuranceTransactionDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InsuranceTransaction` | [`InsuranceTransaction`](../../doc/models/insurance-transaction.md) | Optional | Insurance transactions | InsuranceTransaction getInsuranceTransaction() | setInsuranceTransaction(InsuranceTransaction insuranceTransaction) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "insuranceTransaction": {
    "accountId": "accountId4",
    "amount": 123.56,
    "category": "category2",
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

