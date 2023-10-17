`Widget` functions return an instance of [Gtk.Widget](https://gjs-docs.gnome.org/gtk30~3.0/gtk.widget). Most common widgets are subclassed and have a few additional properties.

[List of builtin widget](https://github.com/Aylur/ags/wiki/Basic-Widgets)

When you call `Widget` or a one of the builtin widget functions, these are the additional properties on top of the base Gtk.Widget one

| Property | Type | Description |
|----------|------|-------------|
| type     | Gtk.Widget constructor | This is only available on `Widget()`, see example below.
| className | string | List of class CSS selectors separated by white space.
| classNames | string[] | List of class CSS selectors.
| css | string | Inline CSS. e.g `label { color: white; }`. if both `style` and `css` is set `css` takes precedence
| style | string | like `css` but with the `*` selector. e.g `color: white;`.
| halign | string |  Horizontal alignment. This property is an enum by default, but for convenience can be given with a string, so one of `"start"`, `"center"`, `"end"`, `"fill"`.
| valign | string |  Vertical alignment. This is also for convenience like halign.
| properties | tuple[] | Read below.
| connections | connection[] | Read below.
| binds | bind[] | Read below.
| setup | function | Read below.

Some common Gtk.Widget properties you might want for example

| Property | Type | Description |
|----------|------|-------------|
| hexpand | boolean  | Expand horizontally.
| vexpand | boolean |  Expand vertically.
| sensitive | boolean | Makes the widget interactable.
| tooltipText | string | Tooltip popup when the widget is hovered over.
| visible | boolean | Visibility of the widget. Setting this to `false` doesn't have any effect if the parent container calls `show_all()`, for example when you set a Box's childen dynamically.

### Connections
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import Audio from 'resource:///com/github/Aylur/ags/service/audio.js';
import Gtk from 'gi://Gtk';

// let's say you want a label that shows the current volume level
// this is how you would do it with Gtk
const MyLabelImperative = () => {

    // make the label and initalize its text
    const label = new Gtk.Label({
        label: `${Audio.speaker.volume * 100}%`,
    });

    // connect to Audio Service so whenever it updates we update the label's text
    const id = Audio.instance.connect('changed', () => {
        label.label = `${Audio.speaker.volume * 100}%`;
    });

    // disconnect if the label gets destroyed
    label.connect('destroy', () => Audio.instance.disconnect(id));

    // return the label
    return label;
};

// then
const label = MyLabelImperative();

// ↑ that looks kind of ugly so lets use Widget.Label and connections property instead
const MyLabelDeclarative = () => Widget.Label({
    // no need to initalize it with the label property
    label: `${Audio.speaker.volume * 100}%`, // unnecessary

    // connections sets up the connect, disconnect and calls the function
    connections: [
        // [Service, callback, event] event is 'changed' by default
        [Audio, self => {
            // this gets run whenever Audio signals 'speaker-changed'
            self.label = `${Audio.speaker.volume * 100}%`;
        }, 'speaker-changed'],
    ],
});

// the connection can also be a ['signal', callback]
// where the signal is the name of a signal that the widget emits
// e.g when button is clicked it emits the 'clicked' signal
const myButton = Widget.Button({
    connections: [
        ['clicked', self => { /*do something*/ }],
    ],
});

// [number, callback] is also valid
const clock = Widget.Label({
    // will run immediately upon construction and every second
    connections: [[1000, self => self.label = exec('date')]],
});
```

### Binds
A bind is a simple connection that updates a widget's property with another object's property.

```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import Battery from 'resource:///com/github/Aylur/ags/service/battery.js';

const label1 = Widget.Label({
    binds: [
        [
            'label', // selfProp: string
            Battery, // targetObject: GObject.Object
            'percent', // targetProp: string "value" by default
            percent => `${percent}%`, // transform: (val) => val
        ],
    ],

    // this is what it translates to
    connections: [
        [
            Battery,
            self => self['label'] = `${Battery['percent']}%`,
            'notify::percent',
        ],
    ],
});

// it can also be used to bind other widgets
const label2 = Widget.Label({
    binds: [
        // whenever label1's label prop changes
        // label2's label will get updated
        ['label', label, 'label'],
    ],
});

// prop names have to be in kebab-case
const icon = Widget.Icon({
    binds: [
        // selfProp can be in kebab-case snake_case or camelCase
        // but targetProp has to be in kebab-case
        ['icon', Battery, 'icon-name'],
    ],
});
```

### Properties
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';

// let's make a button that counts the times it was clicked
const CounterButton = () => {
    let count = 0;

    return Button({
        child: Label(`${count}`),
        onClicked: button => {
            count++;
            button.child.label = `${count}`;
        },
    });
};

// then you can use it by calling it
const counter1 = CounterButton();

// using properties
const counter2 = Button({
    properties: [
        ['count', 0],
    ],
    child: Label('0'),
    onClicked: button => {
        button._count++;
        button.child.label = `${button._count}`;
    },
});

// you can set any property on any object (which is a blessing and a curse on dynamic languages like JS)
// make sure that the property you are trying to set is not something
// predefined for Gtk.Widget like Gtk.Label's label property
// prefixing with an underscore is good practice to avoid conflicts
const label = Label({
    // this is label._label
    properties: [
        ['label', 'hi mom'],
    ],
    // this is label.label
    label: 'hi mom',
});
```

### Using Gtk.Widgets not builtin
you can call Widget and specify a type
the type is a class that can be constructed with the new keyword

```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import Gtk from 'gi://Gtk';

const calendar1 = Widget({
    type: Gtk.Calendar,
    showDayNames: false,
    showHeading: true,
    connections: [/* */]
});

// if you don't need additional things like connections, you can simply
const calendar2 = new Gtk.Calendar({
    showDayNames: false,
    showHeading: true,
});
```

### Setup
the setup prop is useful when you want to nest widgets and also do something imperatively
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import Gtk from 'gi://Gtk';

const nested = Widget.Box({
    children: [
        Widget.Label('nested example'),
        Widget({
            type: Gtk.SpinButton,
            setup: self => {
                // range can be only set like this
                self.set_range(0, 100);
                self.set_increments(1, 5);
            },
        }),
    ],
});
```

## Setting styles and classNames dynamically
setting `style` or `css` will remove previously set styles

```js
// Widget also sets two util functions
const label = Widget.Label('example-label');

// toggleClassName(className: string, condition = true) => void;
// add class name
label.toggleClassName('my-awesome-label', true)

// remove class name
label.toggleClassName('my-awesome-label', false)

// setStyle(css: string) => void
label.setStyle('color: aqua;');

// setCss(css: string) => void
label.setCss('label { color: aqua; }');
```

## Custom Widgets
```js
// to define a custom widget, create a function
function CounterButton(({ color = 'aqua', ...rest })) {
    let count = 0;

    let label = Widget.Label({
        label: '0',
        style: `color: ${color}`,
    });

    return Widget.Button({
        ...rest, // spread passed parameters
        child: label,
        onClicked: () => {
            label.label = `${count++}`;
        }
    })
}

// or like this
const CounterButton = ({ color = 'aqua', ...rest }) => Button({
    ...rest,
    properties: [['count', 0]],
    child: Label({
        label: '0',
        style: `color: ${color}`,
    }),
    onClicked: self => {
        self.child.label = `${self._count++}`;
    },
});

// then simply call it
const button = CounterButton({
    color: 'blue',
    className: 'my-widget',
});
```
