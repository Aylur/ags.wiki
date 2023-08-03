### [list of basic widgets](https://github.com/Aylur/ags/wiki/Basic-Widgets)

A widget can be one of
* `string` which is just a short hand for `{ type: "label", label: "string" }`
* `Gtk.Widget` it can be an instance of an existing `Gtk.Widget`, but makes sure you only assign it as a child once, because a widget can only belong to one parent
* `() => Gtk.Widget` which is a function that returns a `Gtk.Widget`, `ags.Widget` also returns a `Gtk.Widget`
* `object` a plain JavaScript object, with the only mandatory property being `type`, everything else is optional

These are the properties every widget has.

| Property | Type | Description |
|----------|------|-------------|
| type     | string or function | Read below
| className | string | Class CSS selector. If you want to add more than one just separate them by spaces, e.g `"one two"`.
| style | string | Inline CSS.
| halign | string |  Horizontal alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`.
| valign | string |  Vertical alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`.
| hexpand | boolean  | Expand horizontally.
| vexpand | boolean |  Expand vertically.
| sensitive | boolean | Sensitivity of the widget.
| tooltip | string | Tooltip popup when the widget is hovered over.
| visible | boolean | Visibility of the widget. Setting this to `false` doesn't have any effect if the parent container calls `show_all()`.
| properties | tuple[] | Read below.
| connections | connection[] | Read below.
| setup | function | Read below.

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
};

// or you can use the setup prop
const withSetup = {
  type: 'some-widget',
  setup: widget => {
    // imperatively
    // you can do anything with the widget here
  },
};
```

### User defined types
```js
// define a function on Widget.widgets that returns a Gtk.Widget
ags.Widget.widgets['name-of-your-type'] = ({ prop1, prop2 }) => {
  const label1 = new imports.gi.Gtk.Label({ label: 'hello' });
  // or
  const label2 = ags.Widget({ type: 'label', label: 'hello' });

  return label2;
}

// prop1 and prop2 can be passed when you use this type
const myLabel1 = ags.Widget({
  type: 'name-of-your-type',
  prop1: 'hello',
  prop2: 'mom',
});

// doing this is essentially the same
const nameOfYourType = ({ prop1, prop2 }) => Widget({
  type: 'label',
  label: prop1+' '+prop2,
  className: 'my-label-type',
});

const myLabel2 = ags.Widget({
  type: () => nameOfYourType({
    prop1: 'hello',
    prop2: 'mom',
  }),
  className: 'second-class-name',
});
```

The base properties like `className` can't be passed down.
```js
const myType = ({ className }) => {
  print(className); // className will always be undefined here
  return ags.Widget({ type: 'label' });
};

const label = ags.Widget({
  type: myType,
  className: 'my-label' // the className will be set, but it won't be passed down
});
```
What `ags.Widget` is doing is it constructs the widget given by type, then sets `className` and other properties that a widget has on it.

### Connections
```js
const { Hyprland } = ags.Service;

// let's say you want a label that shows the currently focused window's title 
const myLabelImperative = () => {
  // make the label and initalize its text
  const label = new imports.gi.Gtk.Label({
    label: Hyprland.active.client.title,
  });

  // connect to Hyprland Service so whenever it updates we set the label's text
  const id = Hyprland.instance.connect('changed', () => {
    label.label = Hyprland.active.title;
  });
  // disconnect if the label gets destroyed
  label.connect('destroy', () => Hyprland.instance.disconnect(id));

  // return the label
  return label;
};

// ↑ that looks kind of ugly so lets use the connections property instead
const myLabelDeclarative = {
  type: 'label',

  // no need to initalize it with the label property
  label: Hyprland.active.client, // unnecessary

  // connections sets up the connect, disconnect and calls the function
  connections: [
    // [Service, callback, event] event is 'changed' by default
    [Hyprland, label => {
      // this gets run whenever Hyprland signals
      label.label = Hyprland.active.client;
    }, 'changed'],
  ],
};

// the connection can also be a ['signal', callback]
// where the signal is the name of a signal that the widget emits
// e.g when button is clicked it emits the 'clicked' signal
const myButton = {
  type: 'button',
  connections: [
    ['clicked', button => { /*do something*/ }],
  ],
};

// [number, callback] is also valid
const clock = {
  type: 'label',
  // will run immediately upon construction and every second
  connections: [[1000, label => label.label = exec('date')]],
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
  // you could also use setup
  setup: button => {
    button._counter = 0;
  },
  onClick: button => {
    const label = button.get_child();
    if (button._counter > 5)
      label.label = 'more than five';
  },
};

// you can set any property on any object, that is the beauty of JavaScript
// but make sure that the property you are trying to set is not something
// predefined for Gtk.Widget like Gtk.Label's label property
// prefixing with an underscore is good practice to avoid conflicts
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
// ags.Widget property names are not always equivalent to the Gtk.Widget ones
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

## Setting styles and classNames dynamically
```js
// ags.Widget also sets two util functions
// toggleClassName(className: string, condition = true) => void;
const button1 = ags.Widget({
  type: 'button',
  setup: button => {
    const someCondition = true;
    button.toggleClassName('my-button', someCondition);
  },
});

// setStyle(css: string) => void
const button2 = ags.Widget({
  type: 'button',
  setup: button => {
    // will reset previous styles
    button.setStyle('background-color: red;');
  },
});
```
