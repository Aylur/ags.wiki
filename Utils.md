# Running external commands

### Synchronously
```js
// this is synchronous, meaning it will block the shell
const stdoutContent = ags.Utils.exec('notify-send "Hi Mom"'); // returns string

// or if you want something in bash you need to pass an array of strings
const pipedCommand = ags.Utils.exec(`bash -c "uptime | awk '{print $3}' | tr ',' ' '"`);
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

// while exec takes a a string execAsync actually takes an array
// you can still pass a string, but it gets split into an array by whitespace
// for example, this is invalid
ags.Utils.execAsync('date "+%H:%M:%S %b %e."', date => {});

// this is the correct way
ags.Utils.execAsync(["date", "+%H:%M:%S %b %e."], date => {});
```
Both `exec` and `execAsync` launches the given binary on its own, meaning if you want to use `|` pipes or any other shell operator then launch it with bash.

```js
ags.Utils.execAsync(['bash', '-c', ['something | something && something']);
ags.Utils.exec('bash -c "something | something && something"');
```

Their output will also have newline at the end, if don't need it do
```js
const something = ags.Utils.exec('some-command-with-output').trim();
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
const widget = ags.Utils.interval(1000, () => {
  // runs immediately and once every second
  // untill the widget is destroyed
}, Gtk.Widget);
const id = ags.Utils.interval(1000, () => {
  // runs untill GLib.source_remove(id) is called
});
```