```js
const buttons = ["adv", "norm", "dis"].reduce((acc, action) => {
  acc[action] = {label: action.capitalize(), callback};
  return acc;
}, {});

function callback([html], event) {
  const action = event.currentTarget.dataset.button;
  return {
    adv: "+ 1d6",
    dis: "- 1d6"
  }[action] ?? "";
}

const d6 = await Dialog.wait({buttons});

const roll = await new Roll(`1d12[Hope] + 1d12[Fear] ${d6}`).evaluate();
const isCrit = roll.dice[0].total === roll.dice[1].total;
const isHope = roll.dice[0].total > roll.dice[1].total;
const isFear = roll.dice[0].total < roll.dice[1].total;

await roll.toMessage({
  speaker: ChatMessage.implementation.getSpeaker({actor: actor}),
  flavor: isCrit ? "Crit" : isHope ? "Hope Wins" : isFear ? "Fear Wins" : ""
});

```