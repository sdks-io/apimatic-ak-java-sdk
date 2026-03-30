
# Account Holder Entity

Extends `Customer` and adds a `relationship` field to define the customer's relationship with an account

*This model accepts additional fields of type Object.*

## Structure

`AccountHolderEntity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CustomerId` | `String` | Optional | Long-term persistent identity of the end-user. This identity must be unique to the owning institution | String getCustomerId() | setCustomerId(String customerId) |
| `Name` | [`CustomerNameAccountHolderEntity`](../../doc/models/customer-name-account-holder-entity.md) | Optional | The end-user's name | CustomerNameAccountHolderEntity getName() | setName(CustomerNameAccountHolderEntity name) |
| `BusinessCustomer` | [`BusinessCustomerEntityAccountHolderEntity`](../../doc/models/business-customer-entity-account-holder-entity.md) | Optional | The business customer information, only used if 'type' is 'BUSINESS'. | BusinessCustomerEntityAccountHolderEntity getBusinessCustomer() | setBusinessCustomer(BusinessCustomerEntityAccountHolderEntity businessCustomer) |
| `Addresses` | [`List<DeliveryAddress>`](../../doc/models/delivery-address.md) | Optional | An array of the customer's physical mail addresses | List<DeliveryAddress> getAddresses() | setAddresses(List<DeliveryAddress> addresses) |
| `Telephones` | [`List<Telephone>`](../../doc/models/telephone.md) | Optional | **Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<Telephone> getTelephones() | setTelephones(List<Telephone> telephones) |
| `Email` | `List<String>` | Optional | An array of the end-user's electronic mail addresses | List<String> getEmail() | setEmail(List<String> email) |
| `Accounts` | [`List<Account>`](../../doc/models/account.md) | Optional | List of accounts related to this end-user<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<Account> getAccounts() | setAccounts(List<Account> accounts) |
| `Relationship` | [`AccountHolderRelationshipAccountHolderEntity`](../../doc/models/account-holder-relationship-account-holder-entity.md) | Optional | Customer's relationship to the account | AccountHolderRelationshipAccountHolderEntity getRelationship() | setRelationship(AccountHolderRelationshipAccountHolderEntity relationship) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "customerId": "customerId4",
  "name": {
    "first": "first6",
    "middle": "middle6",
    "last": "last0",
    "prefix": "prefix8",
    "suffix": "suffix0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "businessCustomer": {
    "name": "name8",
    "registeredAgents": [
      {
        "first": "first6",
        "middle": "middle6",
        "last": "last0",
        "prefix": "prefix8",
        "suffix": "suffix0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "first": "first6",
        "middle": "middle6",
        "last": "last0",
        "prefix": "prefix8",
        "suffix": "suffix0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "registeredId": "registeredId2",
    "industryCode": {
      "type": "type8",
      "code": "code0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "domicile": {
      "region": "region2",
      "country": "country0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "addresses": [
    {
      "line1": "line16",
      "line2": "line28",
      "line3": "line36",
      "city": "city4",
      "state": "state0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "line1": "line16",
      "line2": "line28",
      "line3": "line36",
      "city": "city4",
      "state": "state0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "telephones": [
    {
      "number": "number4",
      "type": "CELL",
      "country": "country0",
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

