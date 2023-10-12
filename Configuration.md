Prerequisites: [JavaScript](https://github.com/Aylur/ags/wiki/javascript)

When you start `ags`, it will try to `import` the `default` `export` from a module which defaults to `~/.config/ags/config.js`. Even if you mutate this object after initialization, the config **will not be reloaded**.
In other words, `config.js` gets executed like a shell script.

```js
// example content of ~/.config/ags/config.js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import App from 'resource:///com/github/Aylur/ags/app.js';

const exampleWindow = Widget.Window({
    name: 'example-window',
    child: Widget.Label({
        label: 'example-content',
    }),
});

export default {
    closeWindowDelay: {
        'window-name': 500, // milliseconds
    },
    notificationPopupTimeout: 5000, // milliseconds
    cacheNotificationActions: false,
    maxStreamVolume: 1.5, // float
    style: App.configDir + '/style.css',
    windows: [
        // NOTE: the window will still render, if you don't pass it here
        // but if you don't, the window can't be toggled through App or cli
        exampleWindow,
    ],
};
```

## The exported config object

| Field | Description |
|-------|-------------|
| `closeWindowDelay` | delays the closing of a window, this is useful for making animations with a revealer
| `notificationPopupTimeout` | how long should a notification be flagged for popup
| `cacheNotificationActions` | wether to cache notification actions, so that they can be reloaded
| `maxStreamVolume` | maximum possible volume on an Audio Stream
| `style` | path to a css file.
| `windows` | list of [Windows](https://github.com/Aylur/ags/wiki/Basic-Widgets#window).

