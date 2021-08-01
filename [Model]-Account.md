## Game Role
Accounts hold _resource_ information for all numerically based resources in _Watch the Skies_. Each one represents the spending and trading potential for _alien_ and _national_ players and each team starts with a **Treasury** account and an account for each sub-game so they can allocate resources to specific concerns for budgeting.

These are the primary player tool for dealing with transactions be it a simple purchase, activating a unit, or directly trading numerical assets to other teams as part of a **Trade** or an **Alliance**. 

## Mongoose Model - Code
<details><summary>Expand Codeblocks</summary>

### [Main Schema] AccountShema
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

### [Sub-Schema] TransferShema
```js
const TransferSchema = new Schema({
	to: { type: String },
	from: { type: String },
	resource: { type: String },
	amount: { type: Number },
	note: { type: String }
});
```

### [Sub-Schema] BalanceSchema
```js
const BalanceSchema = new Schema({
	type: { type: String },
	balance: { type: Number, default: 0 }
});
```
</details>

### Properties
* [model] «String» The model this object belongs to
* [team] «Ref<Team>» The team that owns the Account
* [owner] «String» The specific owner of the account
* [name] «String» The accounts name
* [code] «String» The account unique code
* [resources] «Array<BalanceSchema>» The balance of all resources held by the account
* [reports] «Array<Ref>» The transaction reports made by this account
* [schedule] «Array<TransferSchema>» Transactions scheduled by this account
* [gameState] «Array<Object>» Previous versions of the account object

## Methods
### Account.deposit()
Deposits resources into the account via a transaction object.
#### **Parameters**
* [trasaction] «Object» Object that conforms to the TransferSchema
#### **Returns**
* [account] «Object» Modified account object

### Account.withdrawl()
Withdrawls resources from the account via a transaction object.
#### **Parameters**
* [trasaction] «Object» Object that conforms to the TransferSchema
#### **Returns**
* [account] «Object» Modified account object

### Account.schedule()
Schedules a transaction to be resolved later by adding it to the schedule array.
#### **Parameters**
* [trasaction] «Object» Object that conforms to the TransferSchema
#### **Returns**
* [message] «String» Message about the scheduled transaction

### Account.transfer()
Triggers a transfer between this account and the other account listed in the transaction.
#### **Parameters**
* [trasaction] «Object» Object that conforms to the TransferSchema
#### **Returns**
* «Void» No return

### Account.report()
Generates a transaction report based on the transaction object.
#### **Parameters**
* [trasaction] «Object» Object that conforms to the TransferSchema
* [type] «String» Designates the type of report ['Deposit', 'Withdrawel'] 
#### **Returns**
* «Void» No return

### Account.validateAccount()
Triggers a validation of the current account object.
#### **Returns**
* «Void» No return