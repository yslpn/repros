# Motion animation in a visible popup stalls when its opener is hidden

The opener loads Motion 15.0.2 and opens a second window. Clicking **Animate**
in the popup calls the opener’s `Motion.animate(0, 100, …)` and displays each
value in the popup. The duration is 350 ms.

## Reproduce

From this directory, serve the HTML file:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

1. Open <http://127.0.0.1:8000/> and click **Open popup**. Arrange the two
   windows side by side so both documents are visible.
2. In the popup, click **Animate**. The output reaches **100.0**.
3. Switch to another tab in the opener window and minimize that window.
   Leave the popup visible and click **Animate** again.
4. Check the visibility readout in the popup. When it says
   **opener hidden, popup visible**, the output stays at **0** past the
   animation duration.
5. Restore the opener window and select its original tab. The output reaches
   **100.0** without another click.

Expected behavior is for the animation to finish while the popup is visible,
including when the opener is hidden. Reproduced in Chrome 158.0.8127.108 on
macOS 27.2.1. The HTML file loads the pinned Motion build from jsDelivr.
