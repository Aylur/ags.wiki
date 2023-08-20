## signals
* `window-toggled`: `(windowName: string, visible: boolean)`
* `config-parsed`: emitted on startup
## properties
* `windows`: `Gtk.Window[]`
* `configDir`: `string` path to the config directory
## methods
* `getWindow`: `(name: string) => Gtk.Window | undefined`
* `closeWindow`: `(name: string) => void`
* `openWindow`: `(name: string) => void`
* `toggleWindow`: `(name: string) => void`
* `quit`: `() => void`
* `resetCss`: `() => void`
* `applyCss`: `(path: string) => void`

# Window toggled signal
```js
// this is only signaled for windows exported in config.js
ags.App.instance.connect('window-toggled', (_app, windowName, visible) => {
    // _app is the App instance
    print(windowName, 'name of toggled window');
    print(visible, 'wether the window is visible or not');
});

const label = ags.Widget.Label({
    connections: [
        [ags.App, (label, windowName, visible) => {
            label.label = `${windowName} is ${visible ? 'visible' : 'not visible'}`;
        }],
    ],
});
```

# Applying CSS
If you want to change the style sheet on runtime
```js
// if you apply multiple, they are all going to apply
ags.App.applyCss('path-to-file');

// to reset applied stylesheets
ags.App.resetCss();
```