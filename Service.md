A Service is an instance of a [GObject.Object](https://gjs-docs.gnome.org/gobject20~2.0/gobject.object) that emits signals when its state changes. Widgets can connect to them and execute a callback function on their signals which are usually functions that updates the widget's properties.

```js
const widget = Widget.Label({
    // there can be any number of connections and binds
    connections: [
        // the signal is 'changed' if not specified
        // [Service, callback, signal = 'changed']

        // using the function keyword
        [SomeService, function(self, ...otherArgs) {
            // self is a reference to the widget instance
            self.label = 'new label';

            // there can be other arguments based on signals
        }],

        // using a lambda function
        [SomeService, (self, ...otherArgs) => {
            self.label = 'new label';
        }]
    ],

    // binds are connections, that connect to the 'notify::service-prop' signal
    binds: [
        // [selfProp, Service, targetProp, transfromMethod = function(out) { return out; }]

        // sets self.selfProp to SomeService.serviceProp on notify::service-prop signal
        ['self-prop', SomeService, 'service-prop']
    ],

    // this is what the bind above translates to
    connections: [
        [SomeService, function(self, serviceProp) {
            self.selfProp = serviceProp;
        }, 'notify::service-prop']
    ]
});
```

you can also connect to signals outside of widgets
```js
SomeService.connect('changed', (service, ...args) => {
    print(service, ...args);
});
```

# List of builtin services

> [!IMPORTANT]
> Import `default` and don't import the service class from the module, unless you need the type when using typescript.
```js
// this is the service instance
import Battery from 'resource:///com/github/Aylur/ags/service/battery.js';

// this is also the same instance
import { battery } from 'resource:///com/github/Aylur/ags/service/battery.js';

// DON'T import it this way, this is the class
import { Battery } from 'resource:///com/github/Aylur/ags/service/battery.js';
```

> [!NOTE]  
> Every service has a `"changed"` signal which is emitted on any kind of state change, unless stated otherwise.

* [Applications](https://github.com/Aylur/ags/wiki/Applications)
* [Audio](https://github.com/Aylur/ags/wiki/Audio)
* [Battery](https://github.com/Aylur/ags/wiki/Battery)
* [Bluetooth](https://github.com/Aylur/ags/wiki/Bluetooth)
* [Hyprland](https://github.com/Aylur/ags/wiki/Hyprland)
* [Mpris](https://github.com/Aylur/ags/wiki/Mpris)
* [Network](https://github.com/Aylur/ags/wiki/Network)
* [Notifications](https://github.com/Aylur/ags/wiki/Notifications)
* [SystemTray](https://github.com/Aylur/ags/wiki/SystemTray)

# Writing custom Services

Here is an example Service for `brightnessctl`
```js
import Service from 'resource:///com/github/Aylur/ags/service.js';

class BrightnessService extends Service {
    // every subclass of GObject.Object has to register itself
    static {
        // takes three arguments
        // the class itself
        // an object defining the signals
        // an object defining its properties
        Service.register(
            this,
            {
                // 'name-of-signal': [type as a string from GObject.TYPE_<type>],
                'screen-changed': ['float'],
            },
            {
                // 'kebab-cased-name': [type as a string from GObject.TYPE_<type>, 'r' | 'w' | 'rw']
                // 'r' means readable
                // 'w' means writable
                // guess what 'rw' means
                'screen-value': ['float', 'rw'],
            },
        );
    }

    _screenValue = 0;

    // the getter has to be in snake_case
    get screen_value() { return this._screenValue; }

    // the setter has to be in snake_case too
    set screen_value(percent) {
        if (percent < 0)
            percent = 0;

        if (percent > 1)
            percent = 1;

        Utils.execAsync(`brightnessctl s ${percent * 100}% -q`)
            .then(() => {
                this._screen = percent;

                // signals has to be explicity emitted
                this.emit('changed'); // emits "changed"
                this.notify('screen-value'); // emits "notify::screen-value"

                // or use Service.changed(propName: string) which does the above two
                // this.changed('screen-value');
            })
            .catch(print);
    }

    constructor() {
        super();
        const current = Number(exec('brightnessctl g'));
        const max = Number(exec('brightnessctl m'));
        this._screenValue = current / max;
    }

    // overwriting the connect method, let's you
    // change the default event that widgets connect to
    connect(event = 'screen-changed', callback) {
        return super.connect(event, callback);
    }
}

// the singleton instance
const service = new BrightnessService();

// make it global for easy use with cli
globalThis.brightness = service;

// export to use in other modules
export default service;
```

```js
import Brightness from './brightness.js';

const label = Label({
    binds: [
        ['label', Brightness, 'screen-value', v => `${v}`],
    ],

    connections: [
        [Brightness, self => {
            // all three are valid
            self.label = `${Brightness.screenValue}`;
            self.label = `${Brightness.screen_value}`;
            self.label = `${Brightness['screen-value']}`;
        }, 'notify::screen-value'],
    ]
});
```

> [!IMPORTANT]
> This class will only call `brightnessctl` and won't actually check for changes, so now instead of running `brightnessctl` directly, use `ags --run-js` to have it in sync
```bash
ags run-js "brightness.screen = 0.5"
```
