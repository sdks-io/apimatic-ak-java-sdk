
# An Array of Statements

A paginated array of account statements

*This model accepts additional fields of type Object.*

## Structure

`AnArrayOfStatements`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`Links`](../../doc/models/links.md) | Optional | - | Links getLinks() | setLinks(Links links) |
| `Statements` | [`List<StatementEntity>`](../../doc/models/statement-entity.md) | Optional | An array of Statement, each with its HATEOAS link to retrieve the account statement | List<StatementEntity> getStatements() | setStatements(List<StatementEntity> statements) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "links": {
    "next": {
      "href": "href4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "prev": {
      "href": "href8",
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
  "statements": [
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13",
      "description": "description8",
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "href": "href6",
          "action": "PATCH",
          "types": [
            "application/json",
            "application/pdf"
          ],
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
    },
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13",
      "description": "description8",
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "href": "href6",
          "action": "PATCH",
          "types": [
            "application/json",
            "application/pdf"
          ],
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

