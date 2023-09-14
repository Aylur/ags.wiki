# Running external commands

### Synchronously
```js
// this is synchronous, meaning it will block the shell
const echo = ags.Utils.exec('echo "Hi Mom"'); // returns string
console.log(echo) // logs "Hi Mom"

const uptime = ags.Utils.exec(`bash -c "uptime | awk '{print $3}' | tr ',' ' '"`);
console.log(uptime)
```

### Asynchronously
```js
// execAsync is a Promise
ags.Utils.execAsync(['echo', 'Hi Mom'])
  .then(out => print(out))
  .catch(err => print(err));

// while exec takes a string execAsync actually takes an array
// you can still pass a string, but it gets split into an array by whitespaces
// for example, this is invalid
ags.Utils.execAsync('date "+%H:%M:%S %b %e."');

// this is the correct way
ags.Utils.execAsync(["date", "+%H:%M:%S %b %e."]);
```
Both `exec` and `execAsync` launches the given binary on its own, meaning if you want to use `|` pipes or any other shell operator then launch it with bash.

```js
ags.Utils.execAsync(['bash', '-c', ['something | something && something']);
ags.Utils.exec('bash -c "something | something && something"');

```
# Running external scripts
```js
// takes three arguments, returns Gio.Subprocess
const subprocess = ags.Utils.subprocess(
  ['bash', '-c', 'path-to-bash-script'], // command to run, in an array just like execAsync
  (output) => print(output), // callback when the program outputs something to stdout
  (err) => logError(err), // callback on error
  widget, // optional widget, if the widget is destroyed the subprocess is force quit
);

proc.force_exit();
```

# Writing and reading files
```js
// synchronous, returns a string
const contents = ags.Utils.readFile('path-to-file');

// asynchronous, returns a Promise
ags.Utils.readFileAsync('path-to-file')
  .then(content => print('contents of the file: ' + content))
  .catch(logError);

// asynchronous, returns a Promise
ags.Utils.writeFile('Contents: Hi Mom', 'path-to-file')
  .then(file => print('file is the Gio.File'))
  .catch(err => print(err));
```

# Timeout and Interval
```js
// setTimeout and setInterval JavaScript functions
// are not what you would except them to be in gjs
const id = ags.Utils.timeout(1000, () => {
  // runs with a second delay
  // you can cancel with GLib.source_remove(id)
});

// widget argument is optional
const id = ags.Utils.interval(1000, () => {
  // runs immediately and once every second
  // until the widget is destroyed or
  // until GLib.source_remove(id) is called
}, widget);
```

# Lookup an Icon name
```js
const icon = ags.Utils.lookUpIcon('dialog-information-symbolic');
if (icon)
	// icon is the corresponding Gtk.IconInfo
else
	// null if it wasn't found in the current Icon Theme
```

# Running external scripts
This would be the equivalent to `deflisten` in *Eww*
```js
const proc = ags.Utils.subprocess(
  ['bash', '-c', 'path-to-bash-script'], // command to run, in an array just like execAsync
  (output) => print(output), // callback when the program outputs something to stdout
  (err) => logError(err), // callback on error
);

// if you want to kill the process
proc.force_exit();
```