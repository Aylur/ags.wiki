Let's define a custom type first. The `Command` type can be a `string` or a `function`. If Command is a string, it will get run as a command in a **subprocess asynchronously**, if it is a function, that function gets called with the widget as the first parameter.

If `Command` is a `string` then in the case of entry's `onChange`, `onAccept` and slider's `onChange` `"{}"` substring will get replaced with the widget's value
```js
const slider = Widget.Slider({
    onChange: 'echo {}' // will print the value on stdout
});
```

Now I am going to assume you are not familiar with programming, so here is a disclaimer.
```js
// let's say you want a button that opens a window
const button = Widget.Button({
    child: Widget.Label('Click Me'),

    // don't do this, as this will call this method when the widget gets created
    onClicked: App.toggleWindow('window-name'),

    // make it a callback method instead
    onClicked: () => App.toggleWindow('window-name'),

    // or with the function keyword
    onClicked: function() { App.toggleWindow('window-name'); },

    // or
    onClicked: 'ags --toggle-window window-name',
});
```

import the Widget module like this
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
```


The properties listed are just the additional properties on top of their base Gtk.Widget classes. [Refer to the Gtk3 docs](https://gjs-docs.gnome.org/gtk30~3.0/) for the rest of them.
### Window
subclass of [Gtk.Window](https://gjs-docs.gnome.org/gtk30~3.0/gtk.window)

| Property | Type | Description |
|----------|------|-------------|
| child | Widget |
| name | string | Name of the window. This has to be unique, if you pass it in config.
| anchor | string[] | Valid values are `"top"`, `"bottom"`, `"left"`, `"right"`. Anchor points of the window. Leave it empty to make it centered.
| exclusive | boolean | Tells the window manager to leave space for the window and not tile other windows over it.
| focusable | boolean | Useful if you have an `entry` or other widgets that require user input.
| layer | string | Valid values are `"overlay"`, `"top"`, `"bottom"`, `"background"`. It is `"top"` by default.
| margin | number[] | Corresponds to CSS notation, e.g `[0, 6]` would have 0 margin on the top and bottom and would have 6 on the right and left.
| monitor | number | Which monitor to show the window on. If it is left undefined the window will show on the currently focused monitor.
| popup | boolean | This makes the window not show by default but only when it is explicitly opened. If it is set to `true` pressing `ESC` while the window has focus will close it.
```js
const window = Widget.Window({
    name: 'window-name',
    anchor: ['top', 'left', 'right'],
    exclusive: false,
    focusable: false,
    layer: 'top',
    margin: [0, 6],
    monitor: 0,
    child: Widget.Label('hello'),
});
```
### Box
subclass of [Gtk.Box](https://gjs-docs.gnome.org/gtk30~3.0/gtk.box)

| Property | Type | Description |
|----------|------|-------------|
| vertical | bool | setting `vertical: true` is the same as `orientation: 1` |
| children | Widget[] | List of child widgets.

```js
const box = Widget.Box({
    spacing: 8,
    homogeneous: false,
    vertical: false,

    // set children dynamically
    connections: [
        [SomeService, self => {
            self.children = [
                /* widgets */
            ]

            // or if you want to add one child
            self.add(/* widget */)
            self.show_all();
        }],
    ],
});
```

### Button
subclass of [Gtk.Button](https://gjs-docs.gnome.org/gtk30~3.0/gtk.button)

| Property | Type |
|----------|------|
| child | Widget |
| onClicked | Command |
| onPrimaryClick | Command |
| onSecondaryClick | Command |
| onMiddleClick | Command |
| onPrimaryClickRelease | Command |
| onSecondaryClickRelease | Command |
| onMiddleClickRelease | Command |
| onHover | Command |
| onHoverLost | Command |
| onScrollUp | Command |
| onScrollDown | Command |

```js
const button = Widget.Button({
    child: Widget.Label('click me!'),
    onPrimaryClick: 'echo hello',
    onPrimaryClickRelease: () => console.log('by'),
});
```

### CenterBox
subclass of Box

| Property | Type |
|----------|------|
| startWidget | Gtk.Widget |
| centerWidget | Gtk.Widget |
| endWidget | Gtk.Widget |

```js
const centerBox = Widget.CenterBox({
    spacing: 8,
    vertical: false,
    startWidget: Widget.Label('left widget'),
    centerWidget: Widget.Label('center widget'),
    endWidget: Widget.Label('right widget'),
})
```

### CircularProgress
subclass of [Gtk.Bin](https://gjs-docs.gnome.org/gtk30~3.0/gtk.bin)

| Property | Type | Description |
|----------|------|-------------|
| startAt | number | Number between 0 and 1, e.g 0.75 is the top
| inverted | boolean |
| rounded | boolean | Wether the progress bar should have rounded ends
| value | number | Number between 0 and 1

```js
const progress = Widget.CircularProgress({
    style:
        'min-width: 50px;' + // its size is min(min-height, min-width)
        'min-height: 50px;' +
        'font-size: 6px;' + // to set its thickness set font-size on it
        'margin: 4px;' + // you can set margin on it
        'background-color: #131313;' + // set its bg color
        'color: aqua;', // set its fg color
    connections: [[Battery, self => {
        self.value = Battery.percent / 100;
    }]],
    child: Widget.Icon({
        binds: [['icon', Battery, 'icon-name']],
    }),
    rounded: false,
    inverted: false,
    startAt: 0.75,
});
```

### Entry
subclass of [Gtk.Entry](https://gjs-docs.gnome.org/gtk30~3.0/gtk.entry)

| Property | Type |
|----------|------|
| onChange | Command
| onAccept | Command

```js
const entry = Widget.Entry({
    placeholderText: 'type here',
    text: 'initial text',
    visibility: true, // set to false for passwords
    onAccept: ({ text }) => print(text),
});
```

### EventBox
subclass of [Gtk.EventBox](https://gjs-docs.gnome.org/gtk30~3.0/gtk.eventbox)

| Property | Type |
|----------|------|
| child | Widget |
| onPrimaryClick | Command |
| onSecondaryClick | Command |
| onMiddleClick | Command |
| onPrimaryClickRelease | Command |
| onSecondaryClickRelease | Command |
| onMiddleClickRelease | Command |
| onHover | Command |
| onHoverLost | Command |
| onScrollUp | Command |
| onScrollDown | Command |

### Icon
subclass of [Gtk.Image](https://gjs-docs.gnome.org/gtk30~3.0/gtk.image)

| Property | Type | Description |
|----------|------|-------------|
| icon | string | Name of an icon or path to a file |
| size | number | Forced size |

```js
Widget.Icon({ icon: 'dialog-information-symbolic' })

// if you only want an icon, it can be shortened like this
Widget.Icon('dialog-information-symbolic')

// if you don't set a size, it will be computed from css font-size
Widget.Icon({
    icon: 'dialog-information-symbolic',
    style: 'font-size: 30px',
});

// NOTE:
// setting the icon dynamically has a flicker currently
// to fix it, use a forced size
Widget.Icon({
    icon: 'dialog-information-symbolic',
    size: 30,
});
```
### Label
subclass of [Gtk.Label](https://gjs-docs.gnome.org/gtk30~3.0/gtk.label)

| Property | Type | Description |
|----------|------|-------------|
| justification | string | Valid values are `"left"`, `"center"`, `"right"`, `"fill"`. Same as `justify` but represented as a string instead of enum. |
| truncate | string | Valid values are `"none"`, `"start"`, `"middle"`, `"end"`. Same as `ellipsize` but represented as a string instead of enum. |

```js
const label = Widget.Label({
    label: 'some text to show',
    justification: 'left',
    truncate: 'end',
    xalign: 0,
    maxWidthChars: 24,
    wrap: true,
    useMarkup: true,
});
```

### Overlay
subclass of [Gtk.Overlay](https://gjs-docs.gnome.org/gtk30~3.0/gtk.overlay)
Takes the size of its first child, then places subsequent children on top of each other and won't render them outside the container.

| Property | Type | Description|
|----------|------|------------|
| child | Widget | Child which will determine the size of the overlay
| overlays | Widget[] | Overlayed children
| passthrough | boolean | Whether the overlay childs should pass the input through

### ProgressBar
subclass of [Gtk.ProgressBar](https://gjs-docs.gnome.org/gtk30~3.0/gtk.progressbar)

| Property | Type | Description |
|----------|------|-------------|
| vertical | bool | Setting `vertical: true` is the same as `orientation: 1` |
| value | number | Same as `ProgressBar.fraction` |

### Revealer
subclass of [Gtk.Revealer](https://gjs-docs.gnome.org/gtk30~3.0/gtk.revealer)

| Property | Type | Description |
|----------|------|-------------|
| child | Widget | |
| transition | string | Valid values are `"none"`, `"crossfade"`, `"slide_left"`, `"slide_right"`, `"slide_down"`, `"slide_up"`. This is `transitionType` represented as a string instead of enum. |

```js
const revealer = Widget.Revealer({
    revealChild: false,
    transitionDuration: 1000,
    transition: 'slide_right',
    child: Widget.Label('hello!'),
    connections: [[2000, self => {
        self.revealChild = !self.revealChild;
    }]],
});
```

### Scrollable
subclass of [Gtk.ScrolledWindow](https://gjs-docs.gnome.org/gtk30~3.0/gtk.scrolledwindow)

| Property | Type | Description |
|----------|------|-------------|
| child | Widget | |
| hscroll | string | Valid values are `"always`, `"automatic"`, `"external"`, `"never"`. |
| vscroll | string | Valid values are `"always`, `"automatic"`, `"external"`, `"never"`. |

```js
const scrollable = Widget.Scrollable({
    hscroll: 'always',
    vscroll: 'never',
    style: 'min-width: 20px;',
    child: Widget.Label('Lorem ipsum dolor sit amet, ' +
        'officia excepteur ex fugiat reprehenderit enim ' +
        'labore culpa sint ad nisi Lorem pariatur mollit'),
});
```

### Slider
subclass of [Gtk.Scale](https://gjs-docs.gnome.org/gtk30~3.0/gtk.scale)

| Property | Type | Description |
|----------|------|-------------|
| vertical | bool | Setting `vertical: true` is the same as `orientation: 1` |
| value | number |
| min | number |
| max | number |
| onChange | Command | If this is a string "{}" substring will get replaced with the value

### Stack
subclass of [Gtk.Stack](https://gjs-docs.gnome.org/gtk30~3.0/gtk.stack)

| Property | Type | Description |
|----------|------|-------------|
| items | \[string, Widget\] | name - Widget pairs |
| shown | string | Name of the widget to show. This can't be set on construction, instead the first give widget will be shown. |
| transition | string | `transitionType` represented as a string. Valid values are `none`, `crossfade`, `slide_right`, `slide_left`, `slide_up`, `slide_down`, `slide_left_right`, `slide_up_down`, `over_up`, `over_down`, `over_left`, `over_right`, `under_up`, `under_down`, `under_left`, `under_right`, `over_up_down`, `over_down_up`, `over_left_right`, `over_right_left`

```js
const stack = Widget.Stack({
    items: [
        ['child1', Widget.Label('first child')],
        ['child2', Widget.Label('second child')],
    ],
    connections: [
        [SomeService, self => {
            self.shown = 'child2';
        }],
    ],
});
```

### Menu
subclass of [Gtk.Menu](https://gjs-docs.gnome.org/gtk30~3.0/gtk.menu)

| Property | Type |
|----------|------|
| children | MenuItem[] |
| onPopup | Command |
| onMoveScroll | Command |

```js
// to have a menu popup on click
const button = Widget.Button({
    child: Widget.Label('click to open menu'),
    onClicked: (_, event) => Widget.Menu({
        children: [
            Widget.MenuItem({
                child: Widget.Label('hello'),
            }),
        ],
    }).popup_at_pointer(event),
});
```

### MenuItem
subclass of [Gtk.MenuItem](https://gjs-docs.gnome.org/gtk30~3.0/gtk.menuitem)

| Property | Type | Description |
|----------|------|-------------|
| child | Widget |
| onActivate | Command
| onSelect | Command
| onDeselect | Command
