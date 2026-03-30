
# Statement Entity

An account statement

*This model accepts additional fields of type Object.*

## Structure

`StatementEntity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountId` | `String` | Optional | Corresponds to accountId in Account entity | String getAccountId() | setAccountId(String accountId) |
| `StatementId` | `String` | Optional | Long-term persistent identity of the statement | String getStatementId() | setStatementId(String statementId) |
| `StatementDate` | `LocalDate` | Optional | Date of the statement in ISO 8601. | LocalDate getStatementDate() | setStatementDate(LocalDate statementDate) |
| `Description` | `String` | Optional | Description of statement. Should include description of type of statement: monthly, quarterly, yearly. | String getDescription() | setDescription(String description) |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs | List<HateoasLink> getLinks() | setLinks(List<HateoasLink> links) |
| `Status` | [`StatusStatementEntity`](../../doc/models/status-statement-entity.md) | Optional | Availability status of statement | StatusStatementEntity getStatus() | setStatus(StatusStatementEntity status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "accountId": "accountId8",
  "statementId": "statementId2",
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
```

