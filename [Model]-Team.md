## Game Role
Aircraft are the basic Airbased unit in _Watch the Skies_, they represent a single craft for both alien and national players capable of several mission types in the interception system of the **operations** sub-game. They are also the primary tool for gaining recon areal information and generating salvage from shooting down opposing aircraft.

## Mongoose Model
<details><summary>Expand Base Model Codeblock</summary>

```js
const TeamSchema = new Schema({
  model: { type: String, default: 'Team'},
  name: { type: String, required: true, unique: true, minlength: 2, maxlength: 50 },
  shortName: { type: String, minlength: 2, maxlength: 30 },
  teamCode: { type: String, required: true, unique: true, minlength: 2, maxlength: 3 },
  teamType: { type: String, required: true, minlength: 1, maxlength: 1, default: 'N', enum: ['N', 'A', 'M', 'C', 'P'] },
  homeCountry: { type: Schema.Types.ObjectId, ref: 'Country' }
});
```
</details>

<details><summary>Expand National Discriminator Codeblock</summary>

```js
const National = Team.discriminator("National", new Schema({
  type: { type: String, default: 'National' },
  roles: [RoleSchema],
  prTrack: [Number],
  agents: { type: Number, min: 0, default: 0 },
  prLevel: { type: Number },
  sciRate: { type: Number, default: 25 }
}));
```
</details>

<details><summary>Expand Alien Discriminator Codeblock</summary>

```js
const Alien = Team.discriminator("Alien", new Schema({
  type: { type: String, default: 'Alien' },
  roles: [RoleSchema],
  actionPts: { type: Number, default: 25 },
  agents: { type: Number, min: 0, default: 0 },
  sciRate: { type: Number, default: 25 }
}));
```
</details>

<details><summary>Expand Control Discriminator Codeblock</summary>

```js
const Control = Team.discriminator("Control", new Schema({
  type: { type: String, default: 'Control' },
  sciRate: { type: Number, default: 25},
  roles: [RoleSchema]
}));
```
</details>

<details><summary>Expand Media Discriminator Codeblock</summary>

```js
const Media = Team.discriminator("Media", new Schema({
  type: { type: String, default: 'Media' },
  agents: { type: Number }
}));
```
</details>

## Properties - Base Model Properties

## Model Methods