Prerequisites: a little bit of vanilla JavaScript.

# Config

When you start `ags`, it will try to get one js object which is the whole config. Even if you mutate this object after initialization, the config **will not be reloaded**.
This object should be defined in `$HOME/.config/ags/config.js`.

```js
// contents of config.js
var config = {
  /* config goes here */
}
```

You can write anything in this file, all that matters is that there is a `config` variable with the `var` keyword. You should only define things with `var` if it is meant to be exported, otherwise use `const` or `let`. You can read more about GJS's module system in [GJS guide](https://gjs.guide/guides/gjs/intro.html#imports-and-modules)

## The config object

Only mandatory field is `windows` everything else is optional

| Field | Description |
|-------|-------------|
| `baseIconSize` | the default size value for Icon widgets
| `closeWindowDelay` | delays the closing of a window, this is useful for making animations with a revealer
| `exitOnError` | self explanatory, this is useful if some error is not apparent
| `notificationPopupTimeout` | how long should a notification popup show
| `stackTraceOnError` | self explanatory, not very useful though, at least not when working on the config
| `style` | path to a css file.
| `windows` | list of [Windows](https://github.com/Aylur/ags/wiki/windows).




```js
var config = {
  baseIconSize: 18,
  closeWindowDelay: {
    'window-name': 500, // milliseconds
  },
  exitOnError: false,
  notificationPopupTimeout: 5000, // milliseconds
  stackTraceOnError: false,
  style: '/home/username/.config/ags/style.css',
  windows: [
    /* Window definitions go here */
  ]
}
```