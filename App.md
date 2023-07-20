## signals
* `window-toggled`: `(windowName: string, visible: boolean)`
* `config-parsed`: emitted on startup
## properties
* `windows`: `Gtk.Window[]`
## methods
* `getWindow`: `(name: string) => Gtk.Window | undefined`
* `closeWindow`: `(name: string) => void`
* `openWindow`: `(name: string) => void`
* `toggleWindow`: `(name: string) => void`
* `quit`: `() => void`
* `applyCss`: `(path: string) => void`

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
    }, 'window-toggled'],
  ],
};
```

# Applying CSS
If you want to change the style sheet on runtime
```js
ags.App.applyCss('path-to-file');
```