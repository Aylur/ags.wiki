Variable is just a simpler Service that holds a value.

```js
const myVar = ags.Variable('initial-value', {
    // listen is what will be passed to Utils.subprocess, so either a string or string[]
    listen: ags.App.configDir + '/script.sh',

    // poll is a [interval: number, cmd: string[] | string]
    // string and string[] is what gets passed to Utils.execAsync
    poll: [1000, 'date'],
    poll: [1000, ['bash', '-c', 'date']],

    // or [number, function]
    poll: [1000, () => { return new Date(); }],
});

// updating its value
myVar.value = 'new-value';
myVar.setValue('new-value');

// getting its value
print(myVar.value);
print(myVar.getValue());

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
