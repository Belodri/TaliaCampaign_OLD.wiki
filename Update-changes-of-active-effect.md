```js
const effect = actor.effects.getName("name goes here");
const {key, mode, value} = effect.changes[0];
const v = (parseInt(value) + 1) % 6;
await effect.update({changes: [{key, mode, value: v}]});
```