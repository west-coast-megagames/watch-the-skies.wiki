## Game Role
Accounts hold _resource_ information for all numerically based resources in _Watch the Skies_. Each one represents the spending and trading potential for _alien_ and _national_ players and each team starts with a **Treasury** account and an account for each sub-game so they can allocate resources to specific concerns for budgeting.

These are the primary player tool for dealing with transactions be it a simple purchase, activating a unit or directly trading numerical assets to other teams as part of a **Trade** or an **Alliance**. 

## Mongoose Model - Code
<details><summary>Expand Codeblock</summary>

```js
const AccountSchema = new Schema({
	model: { type: String, default: 'Account' },
	team: { type: Schema.Types.ObjectId, ref: 'Team', required: true },
	owner: { type: String },
	name: { type: String, minlength: 2, maxlength: 50, required: true },
	code: { type: String, minlength: 3, maxlength: 3, required: true },
	resources: [BalanceSchema],
	reports: { type: Schema.Types.ObjectId, ref: 'Report' },
	schedule: [TransferSchema],
	gameState: []
});
```
</details>

## Properties
* [STRING] model: The model this object belongs to
* [REF] team: The team that owns the Account
* [STRING] owner: The specific owner of the account
* [STRING] name: The accounts name
* [STRING] code: The account unique code
* [ARRAY - BalanceSchema] resources: The balance of all resources held by the account (BalanceSchema)
* [ARRAY - Ref] reports: The transaction reports made by this account
* [ARRAY - TransferSchema] schedule: Transactions scheduled by this account
* [ARRAY - OBJECT] gameState: Previous versions of the account object

## Methods
* deposit
* Withdrawl
* schedule
* transfer
* report
* validate