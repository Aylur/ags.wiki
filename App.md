# Interacting with windows
```js
// in config.js
const popup = {
    name: 'popup-window',
    popup: true,
    child: /* some widget */
};

var config = {
    windows: [
        popup,
    ],
};

// in any js file
// returns Gtk.Window or undefined if there is no window with given name
const window = ags.App.getWindow('window-name')

// opening the window
ags.App.getWindow('popup-window').show();

// hiding the window
ags.App.getWindow('popup-window').hide();

// or toggle
ags.App.toggleWindow('popup-window');
```

# Window toggled signal
```js
// this is only signaled when using App.toggleWindow
ags.App.instance.connect('window-toggled', (_app, windowName, visible) => {
    // _app is the App instance
    print(windowName, 'name of toggled window');
    print(visible, 'wether the window is visible or not');
});

const widget = {
  type: 'some-widget',
  connections: [
    [App, (widget, windowName, visible) => {
      print(`${windowName} is ${visible ? 'visible' : 'not visible'}`);
    }],
  ],
};
```

# Applying CSS
If you want to change the style sheet on runtime
```js
ags.App.applyCss('path-to-file');
```