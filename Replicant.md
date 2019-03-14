Replicants are objcts which monitor changes to a variable's value.

You can check [Nodecg Doc](https://nodecg.com/NodeCG.html#Replicant) to know how to use Replicant.

You only need "tournament" to create your scoreboard layout.

#### Replicant will be updated in 'change' event.
```js
nodecg.Replicant('tournament').on('change', (newValue, oldValue) => {
  // get tournament value here
  tournament = newValue;
});
```

### Replicant - tournament
```js
{
  event: 'Event/Tournament Name',
  progress: 'Grand Finals',
  location: 'Tokyo, Japan',
  final: 2,
  // Which Side is the Loser (Only used in Grand Final)
  bo: 3,
  // Best of 3 / 5
  player: [{
    displayName: 'Prefix｜Player1 [L]',
    country: 'US',
    twitter: 'player1_twitter',
    score: 1,
    stock_icon: ['+1', null, null, null, null], 
    // each fighter's id
    // + -> win
    // - -> lose
    color: null,
    // only used in 2v2 doubles
  },
  ...
  ],
}
```
#### Example
```
use 'tournament.event' to get event/tournament name.
use 'tournament.player[0].name' to get player 1's name
use 'tournament.player[1].twitter' to get player 2's twitter

...
```
### Replicant - playerlist
```js
['Zackray', 'Nairo', ...]
```
use an array to store player list.

### Replicant - playerDB
```js
{
  GamerTag: {
    name: 'PlayerName',
    prefix: 'Prefix/Sponsor',
    country: 'Country Code',
    twitter: 'Twitter id',
    fighters: ['1'], // fighter's id
  },
  ...
}
```
#### Example
```js
{
  Zackray: {
    name: 'ザクレイ',
    prefix: 'GW',
    country: 'JP',
    twitter: 'Ssb4_Zackray',
    fighters: ['44'],
  },
  Nairo: {
    name: 'Nairo',
    prefix: 'NRG',
    country: 'US',
    twitter: 'NairoMK',
    fighters: ['21e', '54', '29'],
  },
}
```