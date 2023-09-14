A Service is essentially a singleton [GObject.Object](https://gjs-docs.gnome.org/gobject20~2.0/gobject.object). 
```js
const widget = ags.Widget({
    connections: [
        // disconnection is handled when the widget gets destroyed
        [SomeService, widget => {
            // do something
        }, 'changed'],
    ],
});

// you can also connect directly to the instance
// but you need to handle the disconnection yourself
SomeService.instance.connect('changed', () => {
    // do something
});
```

### [Builtin Services](https://github.com/Aylur/ags/wiki/Builtin-Services)
Builtin Services will only be constructed if something accesses their instances. This means for example that the Notification Daemon will not run until something connects to it.

## Writing custom Services

The easiest way to explain it is just to show the source code.
```typescript
class Service extends GObject.Object {
    static {
        // every subclass derived from GObject.Object has to register
        GObject.registerClass({
            Signals: { 'changed': {} },
        }, this);
    }

    // this is a dumbed down verison of registerClass,
    // that only lets define signals
    // and their emitted values using strings instead of GObject.TYPE_TYPE
    static register(service: any, signals?: { [signal: string]: string[] }) {
        const Signals: {
            [signal: string]: { param_types: GObject.GType<unknown>[] }
        } = {};

        if (signals) {
            Object.keys(signals).forEach(signal =>
                Signals[signal] = {
                    param_types: signals[signal].map(t =>
                        GObject[`TYPE_${t.toUpperCase()}`]
                    ),
                },
            );
        }

        GObject.registerClass({ Signals }, service);
    }

    // this is what gets called from a widget's connections prop
    // to have a different default event instead of 'changed'
    // you can overwrite it in the subclass
    connectWidget(
        widget: Gtk.Widget,
        callback: (widget: Gtk.Widget, ...args: any[]) => void,
        event = 'changed'
    ) {
        const bind = this.connect(
            event, (_s, ...args: unknown[]) => callback(widget, ...args));

        widget.connect('destroy', () => {
            widget._destroyed = true;
            this.disconnect(bind);
        });
        GLib.idle_add(GLib.PRIORITY_DEFAULT_IDLE, () => {
            if (!widget._destroyed)
                callback(widget);

            return GLib.SOURCE_REMOVE;
        });
    }
}
```

Here is an example Service for `brightnessctl`
```js
// the service class itself
class BrightnessService extends Service {
    static {
        Service.register(this, {
            // 'name-of-signal': [type as a string from GObject.TYPE_<type>],

            // example
            'screen': ['float'],
        });
    }

    _screen = 0;

    get screen() { return this._screen; }

    set screen(percent) {
        if (percent < 0)
        percent = 0;

        if (percent > 1)
        percent = 1;

        execAsync(`brightnessctl s ${percent * 100}% -q`, () => {
            this._screen = percent;
            this.emit('changed');
            this.emit('screen', percent)
        }, console.log);
    }

    constructor() {
        super();
        const current = Number(exec('brightnessctl g'));
        const max = Number(exec('brightnessctl m'));
        this._screen = current / max;
    }

    // overwriting connectWidget method, let's you
    // change the default event that widgets connect to
    connectWidget(widget, callback, event = 'screen') {
		super.connectWidget(widget, callback, event);
    }
}

// to make it readable, let's organize the interface in another class
class Brightness {
    // makes it accessible from ags.Service.Brightness globally
    // this is useful if you want to access it with ags --run-js
    static { ags.Service.Brightness = this; }

    // to make it work with a widget's connections prop
    // make sure it has an instance property which should be
    // the singleton instance of the service
    static instance = new BrightnessService();

    // this is not necessary, but
    // Brightness.screen looks better than
    // Brightness.instance.screen
    static get screen() { return Brightness.instance.screen; }
    static set screen(value) { Brightness.instance.screen = value; }
}
```

This class will only call `brightnessctl` and won't actually check for changes, so now instead of running `brightnessctl` directly, use `ags run-js` to have it in sync
```bash
ags run-js "ags.Service.Brightness.screen = 0.5"
```
