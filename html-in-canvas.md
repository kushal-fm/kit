# Melt the pixels, keep the component

HTML-in-Canvas lets a canvas draw real HTML: your actual card, text field, toggle and button. A shader can bend it however you like, and it still takes clicks, typing and Tab, and screen readers and browser agents can still read it. Before this, an effect like that meant a picture of the component.

This is the setup from the reel, in the order I'd build it. It needs Chrome 157 or later. As of December 2026 other browsers don't have it, so step 6 (the fallback) is not optional.

## 1. Put the component inside the canvas

Mark the canvas `content="drawable"` and the element you want to draw `drawable`. Use the same component and tokens as the rest of the product. Don't rebuild it for the effect.

```html
<canvas id="stage" content="drawable" aria-label="Settings card">
  <div id="card" drawable>
    <form class="card" aria-label="Notifications">
      <label>Email <input type="email"></label>
      <label><input type="checkbox" role="switch" checked> New episodes</label>
      <button type="submit">Save</button>
    </form>
  </div>
</canvas>
```

Put the hard shadow and any outer ring inside the drawable element, for example with padding on a wrapper. Anything outside its box isn't in the picture the canvas gets.

## 2. Check for support before anything else

```js
const canvas = document.getElementById('stage');
const supported = canvas.content === 'drawable' && 'updateElementGeometry' in canvas;
```

If it's false, go to step 6.

## 3. Draw on the paint event

The canvas fires `paint` whenever the component changes: typing, hover, a focus ring. Draw there. For a shader that animates on its own, ask for the next paint at the end.

```js
canvas.addEventListener('paint', () => {
  draw();               // your WebGL or 2D drawing, below
  canvas.requestPaint(); // keep animating
});
canvas.requestPaint();
```

**2D canvas:** `ctx.drawElementImage(card, x, y)`. Clicks follow whatever transform the context has, on their own.

**WebGL:** set the canvas's `width` and `height` first (its CSS size times `devicePixelRatio`), because the size below is measured in canvas pixels. Then make the texture at the component's size, and copy the component into it each paint. Make it again if the size changes.

```js
const size = canvas.getElementImageDefaultSize(card); // canvas pixels, can be fractional
const w = Math.round(size.width), h = Math.round(size.height);
gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA8, w, h, 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
// in paint:
gl.texElementSubImage2D(gl.TEXTURE_2D, 0, 0, 0, card);
```

## 4. Tell the browser where the component is

In WebGL the browser can't see where your shader put the card, so clicks land in the wrong place until you tell it. Use one `DOMMatrix` both to place the card in your vertex shader and to report it:

```js
const m = new DOMMatrix().translate(cx, cy).rotate(tiltX, tiltY, 0).translate(-w / 2, -h / 2);
canvas.updateElementGeometry(card, { canvasTransform: m });
gl.uniformMatrix4fv(uMatrix, false, m.toFloat32Array());
```

Call it every paint the card moves. A matrix can only describe a flat card, so if your shader bends the surface, keep the part under the cursor still. In the reel's demo the melt fades out within about 250px of the pointer, so whatever you aim at is where the browser thinks it is.

## 5. Check the parts you can't see

- [ ] Click every control while the effect is at its strongest. The right one responds.
- [ ] Tab through it. The focus ring shows, in the order you expect. Style `:focus-visible` on the component itself, so the ring is in the picture and bends with it.
- [ ] Type into every field.
- [ ] Read the accessibility tree. In Chrome DevTools, open Elements and then the Accessibility pane, or run Playwright's `locator('canvas').ariaSnapshot()`. You should see your form, fields, switch and button with their names. If the list is empty, the canvas is showing a picture.
- [ ] Turn on reduced motion and make sure the effect calms down: `matchMedia('(prefers-reduced-motion: reduce)')`.

## 6. Fall back to the plain component

Where the check in step 2 fails, show the same component without the canvas. Keep the canvas's children as normal HTML (the default, `content="fallback"`), or move the element out of the canvas. Nobody should get a dead picture.

## What it can't draw

Cross-origin images and iframes, visited-link colours, system colours and spelling underlines are left out of the snapshot on purpose, for privacy. Keep the component to your own assets.

---

Sources: Chrome for Developers, [HTML-in-Canvas in Chrome 157](https://developer.chrome.com/blog/html-in-canvas), [Technical concepts](https://developer.chrome.com/docs/web-platform/html-in-canvas/concepts) and [the WICG explainer](https://github.com/WICG/html-in-canvas). The API is new and may still change: if a name here doesn't work, check those pages first.
