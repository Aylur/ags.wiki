Variable is just a simpler Service that holds a value.

```js
import Variable from 'resource:///com/github/Aylur/ags/variable.js';
import App from 'resource:///com/github/Aylur/ags/app.js';

const myVar = Variable('initial-value', {
    // listen is what will be passed to Utils.subprocess, so either a string or string[]
    listen: App.configDir + '/script.sh',
    listen: ['bash', '-c', 'some-command'],

    // can also take a transform function
    listen: [App.configDir + '/script.sh', out => JSON.parse(out)],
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

// Variables can be bound to widgets
const label = Widget.Label({
    binds: [
        // [propName: string, variable: Variable]
        // this means that whenever myVar's value changes
        // Label.label will be updated
        ['label', myVar],

        // you can specify a transform function like this
        ['label', myVar, 'value', value => value.toString()],
    ],
    connections: [
        // can also be connected to
        [myVar, self => {
            self.label = myVar.value.toString();
        }],
    ],
});

// connect to it directly
myVar.connect('changed', ({ value }) => {
    console.log(value);
});

// dispose of it, if no longer needed
// this will stop the interval and force exit the subprocess
myVar.dispose();
```

#### Example ram and cpu usage
```js
const divide = ([total, free]) => free / total;

const cpu = Variable(0, {
    poll: [2000, 'top -b -n 1', out => divide([100, out.split('\n')
        .find(line => line.includes('Cpu(s)'))
        .split(/\s+/)[1]
        .replace(',', '.')])],
});

const ram = Variable(0, {
    poll: [2000, 'free', out => divide(out.split('\n')
        .find(line => line.includes('Mem:'))
        .split(/\s+/)
        .splice(1, 2))],
});

const cpuProgress = Widget.CircularProgress({
    binds: [['value', cpu]],
});

const ramProgress = Widget.CircularProgress({
    binds: [['value', ram]],
});
```
