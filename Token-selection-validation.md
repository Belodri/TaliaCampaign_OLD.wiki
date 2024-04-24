Makes sure a token is selected before executing code below.
There's no way to cancel this other than refreshing though!

```js
canvas.tokens.releaseAll();

ui.notifications.info("Select 1 token.");

const size = () => {
  return canvas.tokens.controlled.length === 1;
};

await new Promise(async resolve => {
  let s;
  while(!s) {
    await new Promise(r => setTimeout(r, 150));
    s = size();
  }
  resolve();
});

ui.notifications.info("Yay, finally.");
```