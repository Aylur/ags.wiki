# Properties

| Property | Type      | Default | Description |
|----------|-----------|---------|-------------|
| name | string  | `"gtk-layer-shell"` | Name of the window. This has to be unique.
| anchor | string[] | `[]` | Valid values are `"top"`, `"bottom"`, `"left"`, `"right"`. Anchor points of the window. Leave it empty to make it centered.
| child | [Widget](https://github.com/Aylur/ags/wiki/widget) | | Windows can only have one child. To have more, wrap them in a container widget e.g box.
| className | string | | Class CSS selector. If you want to add more than one, just separate them by spaces, e.g `"one two"`.
| style | string | | Inline CSS.
| visible | boolean | `true` | if popup is set to `true` this is set to `false`
| exclusive | boolean | `false` | Tells the window manager to leave space for the window and not tile other windows over it.
| focusable | boolean | `false` | Useful if you have an `entry` or other widgets that require user input.
| layer | string | `"top"` | Valid values are `"overlay"`, `"top"`, `"bottom"`, `"background"`.
| margin | number[] or number | `0` | Corresponds to CSS notation, e.g `[0, 6]` would have 0 margin on the top and bottom and would have 6 on the right and left, while `6` would have 6 on all sides.
| monitor | number | | Which monitor to show the window on. If it is left undefined the window will show on the currently focused monitor.
| popup | boolean | `false` | This makes the window not show by default but only when it is explicitly opened. If it is set to `true` pressing `ESC` while the window has focus will close it.
| setup | function | | a function which gets called with the Gtk.Window as the only argument.

# Example
A bar on the top of the screen as an example.
```js
// ags.window returns a Gtk.Window
// but you probably don't need this
const window = ags.Window({
  name: 'bar',
  className: 'bar',
  monitor: 0,
  anchor: ['top', 'left', 'right'],
  exclusive: true,
  child: { /*Widget*/ },
});
```