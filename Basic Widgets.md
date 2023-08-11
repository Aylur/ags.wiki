Let's define a custom type first. The `Command` type can be a `string` or a `function`. If Command is a string, it will get run as a command in a **subprocess asynchronously**, if it is a function, that function gets called with the widget as the first parameter.

If `Command` is a `string` then in the case of entry's onChange, onAccept, switch's onActivate and slider's onChange `"{}"` substring will get replaced with the widget's value in string
```js
const slider = {
  type: 'slider',
  onChange: 'echo {}' // will print the value on stdout
}
```

Now I am going to assume you are not familiar with programming, so here is a disclaimer.
```js
// let's say you want a button that opens a window
const button = {
  type: 'button',
  child: 'Click Me',

  // don't do this, as this will call this method when the widget gets created
  onClick: App.toggleWindow('some-window'),

  // make it a callback method instead
  onClick: () => App.toggleWindow(),

  // or with the function keyword
  onClick: function() { App.toggleWindow('window'); },
}
```

### box
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| orientation | string | horizontal | Valid values are `"vertical"` or `"v"`, `"horizontal"` or `"h"`.
| homogeneous | boolean | false | Males children widgets the same length or width depending on orientation.
| children | Widget[] | | The list of child widgets.

### button
| Property | Type |
|----------|------|
| child | Widget |
| onClick | Command |
| onSecondaryClick | Command |
| onMiddleClick | Command |
| onClickRelease | Command |
| onSecondaryClickRelease | Command |
| onMiddleClickRelease | Command |
| onScrollUp | Command |
| onScrollDown | Command |

### centerbox
This is a `box` with exactly three children

### dynamic
| Property | Type |
|----------|------|
| items | { value: any, widget: Widget }[] |

```js
// Dynamic is a Gtk.Box which has an update method
// that sets what child is shown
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

    // if ws === 1 then 'first workspace is active' is shown
	// if no match was found the widget gets hidden
    dynamic.update(update);
  }]],
});
```

### entry
| Property | Type | Description |
|----------|------|-------------|
| placeholder | string | Placeholder when the entry is empty.
| onChange | Command | When the text buffer changes.
| onAccept | Command | When the user presses Enter.
| password | boolean | Replaces the input with * characters.
| text | string | 

### eventbox
| Property | Type |
|----------|------|
| child | Widget |
| onClick | Command |
| onSecondaryClick | Command |
| onMiddleClick | Command |
| onClickRelease | Command |
| onSecondaryClickRelease | Command |
| onMiddleClickRelease | Command |
| onHoverRelease | Command |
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

| Property | Type | Default | Description|
|----------|------|---------|------------|
| children | Widget[] |
| passthrough | boolean | true | whether the overlay childs should pass the input through

### progressbar
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| orientation | string | horizontal | Valid values are `"vertical"` or `"v"`, `"horizontal"` or `"h"`. |
| inverted | boolean | false | Inverts direction of the progress bar. |
| value | number | 0 | Initial value number between 0 and 1. |

```js
// Gtk.ProgressBar's value is called fraction
const workspaceProgress = {
  type: 'progressbar',
  properties: [
    ['max', 7],
  ],
  connections: [
    [Hyprland, progress => {
      progress.fraction = Hyprland.active.workspace.id / progress._max;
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
| revealChild | boolean | false |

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
| onChange | Command | | |

### stack
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| items | \[string, Widget\] | |
| hhomogeneous | boolean | true | 
| vhomogeneous | boolean | true |
| interpolateSize | boolean | false | whether to interpolate size when changing visible child 
| transition | string | none | valid values `none`, `crossfade`, `slide_right`, `slide_left`, `slide_up`, `slide_down`, `slide_left_right`, `slide_up_down`, `over_up`, `over_down`, `over_left`, `over_right`, `under_up`, `under_down`, `under_left`, `under_right`, `over_up_down`, `over_down_up`, `over_left_right`, `over_right_left`
| transitionDuration | number | 200 | how long should the transition take
```js
const stack = {
  type: 'stack',
  items: [
    ['Child1', 'label'],
    ['Child2', { type: 'some-widget' }],
  ],
  setup: stack => {
    // you can set the visible child by calling showChild()
    stack.showChild('Child1');

	// you can also pass a function
	stack.showChild(() => 'Child2');
  },
};
```

### switch
| Property | Type |
|----------|------|
| active | boolean
| onActivate | Command

### menubutton
| Property | Type | Description |
|----------|------|-------------|
| child | Widget
| popover | Widget | should be a popover widget
| onToggled | Command 

### popover
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| child | Widget
| relativeTo | Gtk.Widget | | widget to attach to, no need to set if using menubutton
| modal | boolean | true | if set to true, it hides the popover when a click occurs outside of it
| pointingTo | `{ x: number, y: number, width: number, height: number}` | | relative to the widget that the popover is attached to 

### menu
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| children | Widget | | a child can only be a menuitem
| yOffset | number | 0
| xOffset | number | 0 
| onPopup | Command | | popped-up signal on Gtk.Menu
| onMoveScroll | Command | | move-scrool signal on Gtk.Menu
| attachTo | Gtk.Widget | |
```js
// to have a menu popup on click
const button = {
  type = 'button',
  onClick: (_, event) => Widget({
	  type: 'menu',
  }).popup_at_pointer(event),
};
```

### menuitem
| Property | Type | Description |
|----------|------|-------------|
| child | Widget |
| submenu | Widget | a submenu can only be a menu
| onActivate | Command
| onSelect | Command
| onDeselect | Command
| attachTo | Gtk.Widget
