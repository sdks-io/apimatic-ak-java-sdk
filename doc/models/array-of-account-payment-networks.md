
# Array of Account Payment Networks

*This model accepts additional fields of type Object.*

## Structure

`ArrayOfAccountPaymentNetworks`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentNetworks` | [`List<PaymentNetworkSupportedByAccount>`](../../doc/models/payment-network-supported-by-account.md) | Optional | Array of payment networks | List<PaymentNetworkSupportedByAccount> getPaymentNetworks() | setPaymentNetworks(List<PaymentNetworkSupportedByAccount> paymentNetworks) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "paymentNetworks": [
    {
      "bankId": "bankId0",
      "identifier": "identifier2",
      "identifierType": "identifierType4",
      "type": "type0",
      "transferIn": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "bankId": "bankId0",
      "identifier": "identifier2",
      "identifierType": "identifierType4",
      "type": "type0",
      "transferIn": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "bankId": "bankId0",
      "identifier": "identifier2",
      "identifierType": "identifierType4",
      "type": "type0",
      "transferIn": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

