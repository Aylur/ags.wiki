## signals
* `changed` should emit when an app is installed or uninstalled but doesn't always work

## methods
* `query`: `(string) => App[]` takes a string and returns a list of apps that match one of the following: app name, app description, executable name or .desktop file.

## properties
* `list`: `App[]` a full list of available applications

### App
#### properties
* `app`: [Gio.DesktopAppInfo](https://gjs-docs.gnome.org/gio20~2.0/gio.desktopappinfo) the corresponding app info object
* `name`: `string` name of the app
* `desktop`: `string | null` the .desktop file without the file extension
* `description`: `string | null` description of the app
* `executable`: `string` name of the executable binary
* `iconName`: `string` the Icon entry in the corresponding .desktop file, can be a named icon or a path to an image
* `frequency`: 'number' number to take into consideration when sorting on `query` calls

#### methods
* `launch`: `() => void` launches the app, you could also do `Utils.execAsync(app.executable)`, but the launch method keeps track of the frequency of launches which is used to sort the query
* `match`: `(string) => boolean`: returns wether a search term matches the app

## Example Applauncher
example content of ~/.config/ags/applauncher.js
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import App from 'resource:///com/github/Aylur/ags/app.js';
import Applications from 'resource:///com/github/Aylur/ags/service/applications.js';

const WINDOW_NAME = 'applauncher';

//  widget representing an app
const AppItem = app => Widget.Button({
    onClicked: () => {
        App.closeWindow(WINDOW_NAME);
        app.launch();
    },
    child: Widget.Box({
        children: [
            Widget.Icon({
                icon: app.iconName,
                size: 42,
            }),
            Widget.Box({
                vertical: true,
                valign: 'center',
                children: [
                    Widget.Label({
                        className: 'title',
                        label: app.name,
                        xalign: 0,
                        valign: 'center',
                        truncate: 'end',
                    }),
                    Widget.Label({
                        className: 'description',
                        label: app.description || '',
                        wrap: true,
                        xalign: 0,
                        justification: 'left',
                        valign: 'center',
                    }),
                ],
            }),
        ],
    }),
});

// widget showing an entry and list of AppItems
const Applauncher = ({ width, height, spacing }) => {
    const list = Widget.Box({
        vertical: true,
        spacing,
    });

    const entry = Widget.Entry({
        hexpand: true,
        style: `margin-bottom: ${spacing}px;`,

        // set some text so onChange works the first time
        text: '-',

        // to launch the first item on Enter
        onAccept: ({ text }) => {
            const list = Applications.query(text);
            if (list[0]) {
                App.toggleWindow(WINDOW_NAME);
                list[0].launch();
            }
        },

        // filter out the list
        onChange: ({ text }) => {
            list.children = Applications.query(text).map(AppItem);
        },
    });

    return Widget.Box({
        vertical: true,
        style: `margin: ${spacing * 2}px;`,
        children: [
            entry,

            // wrap the list in a scrollable
            Widget.Scrollable({
                hscroll: 'never',
                style: `
                    min-width: ${width}px;
                    min-height: ${height}px;
                `,
                child: list,
            }),
        ],

        // make entry.text empty on launch
        connections: [[App, (_, name, visible) => {
            if (name !== WINDOW_NAME)
                return;

            entry.text = '';
            if (visible)
                entry.grab_focus();
        }]],
    });
};

// the window containing the Applauncher
export default Widget.Window({
    name: WINDOW_NAME,
    popup: true,
    focusable: true,
    child: Applauncher({
        width: 500,
        height: 500,
        spacing: 12,
    }),
});
```

import it in ~/.config/ags/config.js
```js
import applauncher from './applauncher.js';

export default {
    windows: [applauncher],
}
```

open it with `ags -t applauncher`
