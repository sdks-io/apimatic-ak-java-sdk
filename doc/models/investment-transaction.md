
# Investment Transaction

Investment Transactions

*This model accepts additional fields of type Object.*

## Structure

`InvestmentTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountId` | `String` | Optional | Corresponds to AccountId in Account | String getAccountId() | setAccountId(String accountId) |
| `Amount` | `Double` | Optional | The amount of money in the account currency.<br><br>If balanceType is `ASSET`:<br><br>1. If `debitCreditMemo` = `DEBIT`, sign is "+" or not present<br>2. If `CREDIT`, sign is "-"<br><br>If balanceType is `LIABILITY`:<br><br>1. If `debitCreditMemo` = `DEBIT`, sign is "-"<br>2. If `CREDIT`, sign is "+" or not present | Double getAmount() | setAmount(Double amount) |
| `Category` | `String` | Optional | Transaction category, preferably MCC or SIC. | String getCategory() | setCategory(String category) |
| `DebitCreditMemo` | [`DebitCreditMemo`](../../doc/models/debit-credit-memo.md) | Optional | Akoya will ensure that this is correctly populated with one of DEBIT or CREDIT and matches the sign of the status field. | DebitCreditMemo getDebitCreditMemo() | setDebitCreditMemo(DebitCreditMemo debitCreditMemo) |
| `Description` | `String` | Optional | The description of the transaction | String getDescription() | setDescription(String description) |
| `ImageIds` | `List<String>` | Optional | Array of image identifiers (unique to transaction) used to retrieve images of check or transaction receipt. | List<String> getImageIds() | setImageIds(List<String> imageIds) |
| `FiAttributes` | [`List<FiAttributeEntity>`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<FiAttributeEntity> getFiAttributes() | setFiAttributes(List<FiAttributeEntity> fiAttributes) |
| `ForeignAmount` | `Double` | Optional | The amount of money in the foreign currency | Double getForeignAmount() | setForeignAmount(Double foreignAmount) |
| `ForeignCurrency` | `String` | Optional | The ISO 4217 code of the foreign currency | String getForeignCurrency() | setForeignCurrency(String foreignCurrency) |
| `LineItem` | [`List<LineItem>`](../../doc/models/line-item.md) | Optional | Breakdown of the transaction details | List<LineItem> getLineItem() | setLineItem(List<LineItem> lineItem) |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Transaction) used to retrieve images of checks or transaction receipts, or invoke other APIs | List<HateoasLink> getLinks() | setLinks(List<HateoasLink> links) |
| `Memo` | `String` | Optional | Secondary transaction description | String getMemo() | setMemo(String memo) |
| `PostedTimestamp` | `LocalDateTime` | Optional | The date and time that the transaction was posted to the account. If not provided then TransactionTimestamp can be used as PostedTimeStamp. | LocalDateTime getPostedTimestamp() | setPostedTimestamp(LocalDateTime postedTimestamp) |
| `Reference` | `String` | Optional | A tracking reference identifier | String getReference() | setReference(String reference) |
| `ReferenceTransactionId` | `String` | Optional | Akoya ensures that this field is populated for all transactions which are reversals, otherwise it is null. Either way it is always present.<br><br>For reverse postings, the identity of the transaction being reversed. For the correction transaction, the identity of the reversing post. For credit card posting transactions, the identity of the authorization transaction. | String getReferenceTransactionId() | setReferenceTransactionId(String referenceTransactionId) |
| `Status` | [`StatusInvestmentTransaction`](../../doc/models/status-investment-transaction.md) | Optional | AUTHORIZATION, MEMO, PENDING, or POSTED | StatusInvestmentTransaction getStatus() | setStatus(StatusInvestmentTransaction status) |
| `SubCategory` | `String` | Optional | Transaction category detail | String getSubCategory() | setSubCategory(String subCategory) |
| `TransactionId` | `String` | Optional | Long term persistent identity of the transaction (unique to account).<br>Transaction IDs should:<br><br>1. be the same for pending and posted<br>2. be different for reversed transactions<br>3. `referenceTransactionId` should be present for reversed transactions' | String getTransactionId() | setTransactionId(String transactionId) |
| `TransactionTimestamp` | `LocalDateTime` | Optional | The date and time that the transaction was added to the server backend systems.<br><br>Akoya ensures that this field is populated for all transactions to which it applies, otherwise it is null. Either way it is always present. | LocalDateTime getTransactionTimestamp() | setTransactionTimestamp(LocalDateTime transactionTimestamp) |
| `AccruedInterest` | `Double` | Optional | Accrued Interest. | Double getAccruedInterest() | setAccruedInterest(Double accruedInterest) |
| `Commission` | `Double` | Optional | Transaction commission. | Double getCommission() | setCommission(Double commission) |
| `ConfirmationNumber` | `String` | Optional | Confirmation number of the transaction. | String getConfirmationNumber() | setConfirmationNumber(String confirmationNumber) |
| `FaceValue` | `Double` | Optional | Cash value for bonds. | Double getFaceValue() | setFaceValue(Double faceValue) |
| `Fees` | `Double` | Optional | Fees applied to the trade. | Double getFees() | setFees(Double fees) |
| `FractionalCash` | `Double` | Optional | Cash for fractional units (used for stock splits). | Double getFractionalCash() | setFractionalCash(Double fractionalCash) |
| `Gain` | `Double` | Optional | For sales. | Double getGain() | setGain(Double gain) |
| `IncomeType` | [`IncomeType`](../../doc/models/income-type.md) | Optional | Type of investment income. CGLONG (capital gains-long term), CGSHORT (capital gains-short term), MISC. | IncomeType getIncomeType() | setIncomeType(IncomeType incomeType) |
| `Inv401KSource` | [`Inv401KSource`](../../doc/models/inv-401-k-source.md) | Optional | Source of money. | Inv401KSource getInv401KSource() | setInv401KSource(Inv401KSource inv401KSource) |
| `Load` | `Double` | Optional | Load on the transaction. | Double getLoad() | setLoad(Double load) |
| `LoanId` | `String` | Optional | For 401k accounts only. This indicates the transaction was due to a loan or a loan repayment. | String getLoanId() | setLoanId(String loanId) |
| `LoanInterest` | `Double` | Optional | How much loan pre-payment is interest. | Double getLoanInterest() | setLoanInterest(Double loanInterest) |
| `LoanPrincipal` | `Double` | Optional | How much loan pre-payment is principal. | Double getLoanPrincipal() | setLoanPrincipal(Double loanPrincipal) |
| `Markup` | `Double` | Optional | Portion of unit price that is attributed to the dealer markup. | Double getMarkup() | setMarkup(Double markup) |
| `NewUnits` | `Double` | Optional | Number of shares after split. | Double getNewUnits() | setNewUnits(Double newUnits) |
| `OldUnits` | `Double` | Optional | Number of shares before split. | Double getOldUnits() | setOldUnits(Double oldUnits) |
| `PayrollDate` | `String` | Optional | The date for the 401k transaction was obtained in payroll. | String getPayrollDate() | setPayrollDate(String payrollDate) |
| `Penalty` | `Double` | Optional | Indicates amount withheld due to a penalty. | Double getPenalty() | setPenalty(Double penalty) |
| `PositionType` | [`PositionType`](../../doc/models/position-type.md) | Optional | - | PositionType getPositionType() | setPositionType(PositionType positionType) |
| `Price` | `Double` | Optional | Unit purchase price. | Double getPrice() | setPrice(Double price) |
| `PriorYearContrib` | `Boolean` | Optional | Indicates this buy was made using prior years contribution. TRUE or FALSE. | Boolean getPriorYearContrib() | setPriorYearContrib(Boolean priorYearContrib) |
| `RunningBalance` | `Double` | Optional | Running balance of the position. | Double getRunningBalance() | setRunningBalance(Double runningBalance) |
| `SecurityId` | `String` | Optional | Unique identifier of security. | String getSecurityId() | setSecurityId(String securityId) |
| `SecurityIdType` | [`SecurityIdTypeInvestmentTransaction`](../../doc/models/security-id-type-investment-transaction.md) | Optional | Security identifier type. | SecurityIdTypeInvestmentTransaction getSecurityIdType() | setSecurityIdType(SecurityIdTypeInvestmentTransaction securityIdType) |
| `SecurityType` | [`SecurityType`](../../doc/models/security-type.md) | Optional | - | SecurityType getSecurityType() | setSecurityType(SecurityType securityType) |
| `Shares` | `Double` | Optional | Required for stock, mutual funds. Number of shares (with decimals). Negative numbers indicate securities are being removed from the account. | Double getShares() | setShares(Double shares) |
| `SplitRatioDenominator` | `Double` | Optional | Split ratio denominator. | Double getSplitRatioDenominator() | setSplitRatioDenominator(Double splitRatioDenominator) |
| `SplitRatioNumerator` | `Double` | Optional | Split ratio numerator. | Double getSplitRatioNumerator() | setSplitRatioNumerator(Double splitRatioNumerator) |
| `StateWithholding` | `Double` | Optional | State tax withholding. | Double getStateWithholding() | setStateWithholding(Double stateWithholding) |
| `SubAccountFund` | [`SubAccountFund`](../../doc/models/sub-account-fund.md) | Optional | From which account money came in. | SubAccountFund getSubAccountFund() | setSubAccountFund(SubAccountFund subAccountFund) |
| `SubAccountSec` | [`SubAccountSec`](../../doc/models/sub-account-sec.md) | Optional | Sub-account security type. | SubAccountSec getSubAccountSec() | setSubAccountSec(SubAccountSec subAccountSec) |
| `Symbol` | `String` | Optional | Ticker symbol. | String getSymbol() | setSymbol(String symbol) |
| `Taxes` | `Double` | Optional | Taxes on the trade. | Double getTaxes() | setTaxes(Double taxes) |
| `TaxExempt` | `Boolean` | Optional | Tax-exempt transaction TRUE or FALSE. | Boolean getTaxExempt() | setTaxExempt(Boolean taxExempt) |
| `TransactionReason` | [`TransactionReason`](../../doc/models/transaction-reason.md) | Optional | Reason for this transaction; CALL (the debt was called), SELL (the debt was sold), MATURITY (the debt reached maturity) | TransactionReason getTransactionReason() | setTransactionReason(TransactionReason transactionReason) |
| `TransactionType` | [`TransactionTypeInvestmentTransaction`](../../doc/models/transaction-type-investment-transaction.md) | Optional | InvestmentTransaction Type | TransactionTypeInvestmentTransaction getTransactionType() | setTransactionType(TransactionTypeInvestmentTransaction transactionType) |
| `TransferAction` | [`TransferAction`](../../doc/models/transfer-action.md) | Optional | Transfer direction. | TransferAction getTransferAction() | setTransferAction(TransferAction transferAction) |
| `UnitPrice` | `Double` | Optional | Price per commonly-quoted unit. Does not include markup/markdown, unitprice. Share price for stocks, mutual funds, and others. Percentage of par for bonds. Per share (not contract) for options. | Double getUnitPrice() | setUnitPrice(Double unitPrice) |
| `Units` | `Double` | Optional | For security-based actions other than stock splits, quantity. Shares for stocks, mutual funds, and others. Face value for bonds. Contracts for options. | Double getUnits() | setUnits(Double units) |
| `UnitType` | [`UnitType`](../../doc/models/unit-type.md) | Optional | - | UnitType getUnitType() | setUnitType(UnitType unitType) |
| `Withholding` | `Double` | Optional | Federal tax withholding. | Double getWithholding() | setWithholding(Double withholding) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "accountId": "accountId2",
  "amount": 139.34,
  "category": "category0",
  "debitCreditMemo": "DEBIT",
  "description": "description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

