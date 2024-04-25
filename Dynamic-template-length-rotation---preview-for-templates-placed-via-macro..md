Proof of concept by Zhell and Freeze.

Dynamic template length/rotation for templates placed via macro.
Scroll for length change, ctrl for rotation change. Includes preview.

```js
const item = await fromUuid("Actor.KAdMSvk04fDbORB4.Item.aZlhpeXDF6ftb8Rk");

class AbilityTemplate2 extends dnd5e.canvas.AbilityTemplate {
  _onRotatePlacement(event) {
    let update = {};
    event.stopPropagation(); 
    if(event.ctrlKey) {
      event.preventDefault(); // Avoid zooming the browser window
      const delta = canvas.grid.type > CONST.GRID_TYPES.SQUARE ? 30 : 15;
      const snap = event.shiftKey ? delta : 5;
      update = {direction: this.document.direction + (snap * Math.sign(event.deltaY))};
    }
    if (event.shiftKey) {
      const distance = this.document.distance;
      update = {distance: distance + (5 * Math.sign(event.deltaY))};
    }
    this.document.updateSource(update);
    this.refresh();
  }
}

AbilityTemplate2.fromItem(item).drawPreview();

```