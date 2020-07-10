## Game Role
Aircraft are the basic Airbased unit in _Watch the Skies_, they represent a single craft for both alien and national players capable of several mission types in the interception system of the **operations** sub-game. They are also the primary tool for gaining recon areal information and generating salvage from shooting down opposing aircraft.

## Mongoose Model - Code
<details><summary>Expand Codeblock</summary>

```js
const AircraftSchema = new Schema({
  model: { type: String, default: 'Aircraft'},
  type: { type: String, min: 2, maxlength: 50,
          enum:['Interceptor', 'Transport', 'Decoy', 'Fighter' ], default: 'Interceptor'},
  name: { type: String, required: true, min: 2, maxlength: 50 },
  team: { type: Schema.Types.ObjectId, ref: 'Team'},
  zone: { type: Schema.Types.ObjectId, ref: 'Zone'},
  country: { type: Schema.Types.ObjectId, ref: 'Country'},
  site: { type: Schema.Types.ObjectId, ref: 'Site' },
  baseOrig: { type: Schema.Types.ObjectId, ref: 'Site'},
  mission: { type: String },
  status: {
    damaged: { type: Boolean, default: false },
    deployed: { type: Boolean, default: false },
    destroyed: { type: Boolean, default: false },
    ready: { type: Boolean, default: true },
    upgrade: { type: Boolean, default: false },
    repair: { type: Boolean, default: false },
    secret: { type: Boolean, default: false }
  },
  systems: [{ type: Schema.Types.ObjectId, ref: 'Equipment' }],
  stats: {
    hull: { type: Number, default: 3 },
    hullMax: { type: Number, default: 3 },
    attack: { type: Number, default: 0 },
    penetration: { type: Number, default: 0 },
    armor: { type: Number, default: 0 },
    evade: { type: Number, default: 0 },
    range: { type: Number, default: 0 },
    cargo: { type: Number, default: 0 },
    passiveRolls: [Number],
    activeRolls: [Number]
  },
  serviceRecord: [{ type: Schema.Types.ObjectId, ref: 'Log' }]
});
```
</details>

## Properties

## Functions