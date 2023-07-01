A widget can be one of
* `string` which is just a short hand for `{ type: "label", label: "string" }`
* `Gtk.Widget` it can be an instance of an existing `Gtk.Widget`, but makes sure you only assign it as a child once, because a widget can only have one parent
* `() => Gtk.Widget` which is a function that returns a `Gtk.Widget` e.g `ags.Widget` also returns a `Gtk.Widget`
* `object` a plain JavaScript object with properties discussed below

These are the properties every widget has.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| type     | string or function | | Read below. |
| className | string | | Class CSS selector. If you want to add more than one just separate them by spaces, e.g `"one two"`.
| style | string | | Inline CSS. |
| halign | string | fill | Horizontal alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`. |
| valign | string | fill | Vertical alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`. |
| hexpand | boolean | false | Expand horizontally. |
| vexpand | boolean | false | Expand vertically. |
| sensitive | boolean | | Sensitivity of the widget. Default value is based on the widget. |
| tooltip | string | | Tooltip popup when the widget is hovered over. |
| visible | boolean | true | Visibility of the widget. Setting this to `false` doesn't have any effect if the parent container calls `show_all()` |
| properties | tuple[] | [] | Read below. |
| connections | tuple[] | [] | Read below. |

### Type
The type can be a `string` which should be the name of a builtin widget or a user defined one. The type can also be a function that returns a `Gtk.Widget`, it is useful if you want a Gtk widget that is not predefined, e.g the calendar widget.
```js
// if you just want a plain calendar
const simple = {
  type: imports.gi.Gtk.Calendar.new,
  // other properties like className, style, halign, etc
}

// or if you want to set things on the calendar
const complex = {
  type: () => {
    const calendar = imports.gi.Gtk.Calendar.new();
    // imperatively
    // you can do anything with the widget here
    return calendar;
  },
  // other properties like className, style, halign, etc
}
```
### User defined types
```js
// define a function on Widget.widgets that returns a Gtk.Widget
ags.Widget.widgets['name-of-your-type'] = ({ prop1, prop2 }) => {
  // these are equivalent
  const label1 = new imports.gi.Gtk.Label({ label: 'hello' });
  const label2 = ags.Widget({ type: 'label', label: 'hello' });

  return label1;
}

// prop1 and prop2 can be passed when you use this type
const myLabel = ags.Widget({
  type: 'name-of-your-type',
  prop1: 'hello',
  prop2: 'mom',
  className: 'awesome-label', // this won't work though
  hexpand: true, // neither will this
});

ags.Widget.widgets['name-of-your-type'] = ({ prop1, prop2, ...rest }) => {
  // pass the other properties
  const label1 = new Gtk.Label({ ...rest, label: 'hello' }); // this won't work
  const label2 = ags.Widget({ ...rest, type: 'label', label: 'hello' });

  return label2;
}

const myLabel2 = ags.Widget({
  type: 'name-of-your-type',
  prop1: 'hello',
  prop2: 'mom',
  className: 'awesome-label', // now it works
  hexpand: true, // this too
});
```
You don't necessarily have to define widgets like this, you can also use the `GJS` module system and export/import your functions.

### Connections
```js
const { Hyprland } = ags.Service;

// let's say you want a label that shows the currently focused clients 
const myLabelImperative = () => {
  // make the label and initalize its text
  const label = new imports.gi.Gtk.Label({
    label: Hyprland.active.client.title,
  });

  // connect to Hyprland Service so whenever it updates we set the label's text
  Hyprland.connect(label, () => {
    label.label = Hyprland.active.title;
  });

  // return the label
  return label;
};

// ↑ this looks kind of ugly so lets use the connections property instead
const myLabelDeclarative = {
  type: 'label',

  // no need to initalize it with the label property
  label: Hyprland.active.client, // unnecessary

  // connections sets up the connect and calls the function once
  connections: [
    // [Service, callback]
    [Hyprland, label => label.label = Hyprland.active.client],
  ],
};

// the tuple can also be a ['signal', callback]
// where the signal is the name of a signal that the widget emits
// e.g when button is clicked it emits the 'clicked' signal
const myButton = {
  type: 'button',
  connections: [
    ['clicked', button => { /*do something*/ }],
  ],
};

// and lastly it can be [GObject.Object, connectionId]
// since ags.App is not a Service you can't do
// connections: [App, widget => {}]
// but you can do
const myLabel = {
  type: 'label',
  connections: [
    [ags.App, ags.App.connect('window-toggled', (app, windowName, visible) => {
      // unfortunately you can't access the label here
      // so the only option is the ugly way
    })],
  ],
};

const myUglyLabel = () => {
  const label = ags.Widget({
    type: 'label',
    connections: [
      [ags.App, ags.App.connect('window-toggled', (app, window) => {
        // now you can
        label.label = window;
      })],
    ],
  });
  return label;
};
```

For the Gtk signals like button's `clicked` signal refer to the [GTK3 docs](https://gjs-docs.gnome.org/gtk30~3.0/)

### Properties
```js
// let's make a button that counts the times it was clicked
const counter1 = {
  type: 'button',
  child: { type: 'label', label: '0' },
  onClick: button => {
    const label = button.get_child();
    // convert string to number, increment it, then back to string
    label.label = `${Number(label.label)+1}`;
  },
};

// what if we dont set the label to a number but something else?
// how do we keep track of the number?
const counter2 = {
  type: 'button',
  child: { type: 'label', label: 'something' },
  properties: [
    // this does button._counter = 0
    ['counter', 0],
  ],
  onClick: button => {
    const label = button.get_child();
    if (button._counter > 5)
      label.label = 'more than five';
  },
};

// you can also set any property on any object, that is the beauty of JavaScript
// but make sure that the property you are trying to set is not something
// predefined for Gtk.Widget like Gtk.Label's label property
// that is why it prefixes it with an underscore
const label = {
  type: 'label',
  // this is label._label
  properties: [
    ['label', 'hi mom'],
  ],
  // this is label.label
  label: 'hi ma',
};

// DISCLAMER
// ags.Widget property names are not always equivalent to the Gtk.Widget one
const box = {
  type: 'box',
  orientation: 'vertical',
  connections: [
    [SomeService, box => {
      // this throws an error because Gtk.Box.orientation is not a string
      box.orientation = 'horizontal';

      // correct way is to use the Gtk value
      box.orientation = Gtk.Orientation.HORIZONTAL;
    }],
  ],
};
```


# Basic Widgets

Let's define a custom type first. The `Command` type can be a `string` or a `function`. If Command is a string, it will get run as a command in a subprocess, if it is a function that function gets called with the widget as the only parameter.
Now I am going to assume you are not familiar with programming, so here is a disclamer.
```js
// let's say you want a button that opens a window
const button = {
  type: 'button',
  child: 'Click Me',

  // don't do this, as this will call this method when the widget gets created
  // not correct, this is a function call
  onClick: App.toggleWindow('some-window'),

  // make it a callback method instead
  // correct, this is a function definition
  onClick: () => App.toggleWindow(),

  // or with the function keyword
  // correct
  onClick: function() { App.toggleWindow('window'); },
}
```

### box

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| orientation | string | horizontal | Valid values are `"vertical"` or `"v"`, `"horizontal"` or `"h"`. |
| homogeneous | boolean | false | Males children widgets the same length or width depending on orientation. |
| children | Widget[] | [] | The list of child widgets. |

### button

| Property | Type |
|----------|------|
| child | Widget |
| onClick | Command |
| onSecondaryClick | Command |
| onScrollUp | Command |
| onScrollDown | Command |

### centerbox

This is a Box with exactly three children

### dynamic

| Property | Type |
|----------|------|
| items | { value: any, widget: Widget }[] |

```js
// Dynamic is a Gtk.Box which has an update method
// that sets what children are shown
const dynamicWidget = ({
  type: 'dynamic',
  items: [
    // value can be anything, widget is a Widget
    { value: 1, widget: { type: 'label', label: 'first workspace is active'} },
    { value: 2, widget: { type: 'label', label: 'second workspace is active'} },
  ],
  connections: [[Hyprland, dynamic => {
    const ws = Hyprland.active.workspace.id;

    // the dynamic.update takes a function as its only argument
    // that function gets called with a value
    // if that function returns true the corresponding widget gets shown
    const update = function(value) {
      return value === ws;
      // if you are not familiar with js look up the difference between == and ===
    }

    // if ws == 1 then 'first workspace is active' is shown
    dynamic.update(update);
  }]],
});
```

### entry

| Property | Type | Description |
|----------|------|-------------|
| placeholder | string | |
| onChange | Command | |
| onAccept | Command | |
| password | boolean | Replaces the input with * characters |

### eventbox

| Property | Type |
|----------|------|
| child | Widget |
| onClick | Command |
| onSecondaryClick | Command |
| onMiddleClick | Command |
| onHover | Command |
| onHoverLost | Command |
| onScrollUp | Command |
| onScrollDown | Command |

### icon
this is a Gtk.Image

| Property | Type | Description |
|----------|------|-------------|
| icon | string | Name of the icon. |
| size | number | |

### label

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| label | string | | The text to show. |
| maxWidth | number | 0 | Max characters. 0 means unset. |
| markup | boolean | false | Wether to use [Pango Markup](https://docs.gtk.org/Pango/pango_markup.html). |
| wrap | boolean | false | Wraps text if there is not enough space. |
| justify | string | center | Valid values are `"left"`, `"center"`, `"right"`, `"fill"`. |
| angle | number | 0 | Number between 0 and 360. |
| xalign | number | 0.5 | Number between 0 and 1 where 0 is left, 0.5 is center and 1 is right. |
| yalign | number | 0.5 | Number between 0 and 1 where 0 is top, 0.5 is center and 1 is bottom. |

### overlay

Takes the size of the first child, then places subsequent children on top of each other and won't render them outside the container.
| Property | Type |
|----------|------|
| children | Widget[] |

### progressbar

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| orientation | string | horizontal | Valid values are `"vertical"` or `"v"`, `"horizontal"` or `"h"`. |
| inverted | boolean | false | Inverts direction of the progress bar. |
| value | number | 0 | Initial value number between 0 and 1. |

```js
// To update the value of a progressbar use progress.setValue or progress.set_fraction
const workspaceProgress = {
  type: 'progressbar',
  properties: [
    ['max', 7],
  ],
  connections: [
    [Hyprland, progress => {
      // number between 0 and 1
      progress.setValue(Hyprland.active.workspace.id / progress._max);
    }],
  ],
};
```

### revealer

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| child | Widget | | |
| transition | string | crossfade | Valid values are `"none"`, `"crossfade"`, `"slide_left"`, `"slide_right"`, `"slide_down"`, `"slide_up"`. |
| duration | number | 300 | Duration of the animation in milliseconds. |

### scrollable

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| child | Widget | | |
| hscroll | string | automatic | Valid values are `"always`, `"automatic"`, `"external"`, `"never"`. |
| vscroll | string | automatic | Valid values are `"always`, `"automatic"`, `"external"`, `"never"`. |

### slider

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| orientation | string | horizontal | Valid values are `"vertical"` or `"v"`, `"horizontal"` or `"h"`. |
| inverted | boolean | false | Inverts direction of the slider. |
| value | number | 0 | Initial value number between min and max. |
| min | number | 0 | Min value. |
| max | number | 1 | Max value. |
| drawValue | boolean | false | Draws its value on the screen. |
| onChange | Command | | If Command is a string "{}" placeholder will get swapped with the value, and if Command is a function it will get called with the value as its only parameter instead of the widget. |
