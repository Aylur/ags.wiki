# Running external commands

### Synchronously
```js
// this is synchronous, meaning it will block the shell
const stdoutContent = ags.Utils.exec('notify-send "Hi Mom"'); // returns string

// or if you want something in bash you need to pass an array of strings
const pipedCommand = ags.Utils.exec(['bash', '-c', "uptime | awk '{print $3}' | tr ',' ' '"]);
```

### Asynchronously
```js
// most of the time you are better be using the asynchronous version, which doesn't block
function onSuccess(output, proc) {
    // output is a string
    // proc is the Gio.Subprocess
}
function onFailure(output, proc) {}
ags.Utils.execAsync('some command', onSuccess, onFailure);
```

# Writing and reading files
```js
const contents = ags.Utils.readFile('path-to-file'); // returns a string
ags.Utils.writeFile('Contents: Hi Mom', 'path-to-file'); // asynchronous, returns nothing
```

# Timeout and Interval
```js
// setTimeout and setInterval JavaScript functions are not what you would except
ags.Utils.timeout(1000, () => { /* runs with a second delay */ });
const widget = ags.Utils.interval(Gtk.Widget, 1000, () => {
  // runs immediately and every other second
  // untill the widget is destroyed
});
const id = ags.Utils.interval(null, 1000, () => {
  // runs untill GLib.source_remove(id) is called
});
```