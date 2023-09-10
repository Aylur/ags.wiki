Variable is just a simpler Service that holds a value.

```js
const myVar = ags.Variable('initial-value', {
    // listen is what will be passed to Utils.subprocess, so either a string or string[]
    listen: ags.App.configDir + '/script.sh',
    listen: ['bash', '-c', 'some-command'],

    // you can also pass a transform function
    listen: [ags.App.configDir + '/script.sh', out => JSON.parse(out)],
    listen: [['bash', '-c', 'some-command'], out => JSON.parse(out)],

    // poll is a [interval: number, cmd: string[] | string, transform: (string) => any]
    // string and string[] is what gets passed to Utils.execAsync
    poll: [1000, 'some-command'],
    poll: [1000, 'some-command', out => 'transformed output: ' + out],
    poll: [1000, ['bash', '-c', 'some-command'], out => 'transformed output: ' + out],

    // or [number, function]
    poll: [1000, () => { return new Date(); }],
});

// updating its value
myVar.value = 'new-value';
myVar.setValue('new-value');

// getting its value
print(myVar.value);
print(myVar.getValue());

// temporarily stop it
variable.stopListen(); // this kills the subprocess
variable.stopPoll();

// start it
variable.startListen(); // launches the subprocess again 
variable.startPoll();

// get if they are active
print(variable.isListening);
print(variable.isPolling);

// ags.Variable can be bound to widgets
const label = ags.Widget.Label({
    binds: [
        // [propName: string, variable: Variable]
        // this means that whenever myVar's value changes
        // Label.label will be updated
        ['label', myVar],
    ],
    connections: [
        // you can also connect to it if you need to transform its value
        [myVar, label => {
            label.label = myVar.value.toString();
        }],
    ],
});

// you can also connect to it directly
myVar.connect('changed', ({ value }) => {
    console.log(value);
});

// if you no longer need it, dispose of it
// this will stop the interval and force exit the subprocess
myVar.dispose();
```

#### Example ram usage
```js
export const ram = ags.Variable(0, {
    poll: [5000, 'free', out => divide(out.split('\n')
        .find(line => line.includes('Mem:'))
        .split(/\s+/)
        .splice(1, 2))],
});
```
