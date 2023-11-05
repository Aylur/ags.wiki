```js
import * as Utils from 'resource:///com/github/Aylur/ags/utils.js'
```

or only the functions you need
```js
import { execAsync, exec } from 'resource:///com/github/Aylur/ags/utils.js'
```

# Running external commands

### Synchronously

This is synchronous, meaning it will block the shell
```js
const echo = Utils.exec('echo "Hi Mom"') // returns string
console.log(echo) // logs "Hi Mom"
```

```js
const uptime = Utils.exec(`bash -c "uptime | awk '{print $3}' | tr ',' ' '"`)
console.log(uptime)
```

### Asynchronously

This won't block,
```js
Utils.execAsync(['echo', 'Hi Mom'])
  .then(out => print(out))
  .catch(err => print(err));
```

> [!WARNING]
> While `exec` takes a string `execAsync` actually takes an array. You can still pass a string, but it gets split into an array by white spaces.

This is invalid, and will throw an error
```js
Utils.execAsync('date "+%H:%M:%S %b %e."');
```

This is the correct way
```js
Utils.execAsync(["date", "+%H:%M:%S %b %e."]);
```

> [!NOTE]
> Both `exec` and `execAsync` launches the given binary on its own, meaning if you want to use `|` pipes or any other shell operator then you have to run it with bash.
```js
Utils.execAsync(['bash', '-c', ['something | something && something']);
Utils.exec('bash -c "something | something && something"');
```

# Running external scripts
Takes three or four arguments, returns [Gio.Subprocess](https://gjs-docs.gnome.org/gio20~2.0/gio.subprocess)
```js
const proc = Utils.subprocess(
  // command to run, in an array just like execAsync
  ['bash', '-c', 'path-to-bash-script'],

  // callback when the program outputs something to stdout
  (output) => print(output),

  // callback on error
  (err) => logError(err),

  // optional widget parameter
  // if the widget is destroyed the subprocess is forced to quit
  widget,
);
```

Killing the process
```js
proc.force_exit()
```

# Writing and reading files

Synchronously reading, returns a string
```js
const contents = Utils.readFile('path-to-file')
```

Asynchronously reading, returns a Promise
```js
Utils.readFileAsync('path-to-file')
  .then(content => print('contents of the file: ' + content))
  .catch(logError)
```

Asynchronously writing, returns a Promise
```js
Utils.writeFile('Contents: Hi Mom', 'path-to-file')
  .then(file => print('file is the Gio.File'))
  .catch(err => print(err))
```

# Timeout and Interval

You can use native JS `setTimeout` and `setInterval`, they return a [GLib.Source](https://docs.gtk.org/glib/struct.Source.html)

Timeout
```js
const source = setTimeout(() => { /* callback */ }, 1000)
```

Interval
```js
const source = setInterval(() => { /* callback */ }, 1000)
```

To cancel them use `GLib.Source.destroy`
```js
source.destroy()
```

You can use the ones from `Utils`
```js
const id = Utils.timeout(1000, () => {
  // runs with a second delay
})
```

The widget parameter is optional
```js
const id = Utils.interval(1000, () => {
  // runs immediately and once every second
})
```

If you pass a widget to `Utils.interval`, it will automatically be canceled, when the widget is destroyed
```js
const widget = Widget.Label()
const id = Utils.interval(1000, () => {}, label)
widget.destroy()
```

To cancel them use `GLib.source_remove`
```js
GLib.source_remove(id)
```

# Lookup an Icon name
```js
const icon = Utils.lookUpIcon('dialog-information-symbolic')

if (icon) {
	// icon is the corresponding Gtk.IconInfo
}
else {
	// null if it wasn't found in the current Icon Theme
}
```
