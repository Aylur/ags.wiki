A Service is a singleton GObject.Object that only gets constructed when a widgets tries to interact with it.
`Service.connect` connects to the Service's 'changed' signal and disconnects if the widget is destroyed
```js
// imperatively
const widget1 = ags.Widget({/* some widget */});
Service.connect(widget1, () => {
  // do something
});

// using connections property
const widget2 = ags.Widget({
  connections: [
    [Service, widget => {
      // do something
    }],
  ],
});
```

# Applications
signals when an application gets installed/uninstalled
* `query`: `(string) => app[]` takes a string and returns a list of apps that matches
### App
* `app`: `Gio.AppInfo`
* `name`: `string`
* `desktop`: `string|null` the .desktop file
* `description`: `string|null`
* `executable`: `string`
* `iconName`: `string`
* `launch`: `() => void`
* `match`: `(string) => boolean`

# Audio
signals when a stream is added/removed or when the default speaker/microphone changes
* `speaker`: `Stream`
* `microphone`: `Stream`
* `apps`: `Stream[]`
### Stream
* `name`: `string`
* `description` `string`|`null`
* `iconName`: `string`
* `id`: `number`
* `isMuted`: `boolean`
* `volume`: `number` between 0 and 1

# Battery
signals when the state changes
* `available`: `boolean`
* `percent`: `number`
* `charging`: `boolean`
* `charged`: `boolean`

# Bluetooth
signals when a device is added/removed/connected/disconnected and on connected device changes
* `toggle`: `() => void`
* `enabled`: `boolean`
* `devices`: `Device[]`
* `connectedDevices`: `Device[]`
### Device
* `address`: `string`
* `batteryLevel`: `number`
* `batteryPercentage`: `number`
* `connected`: `boolean`
* `iconName`: `string`
* `alias`: `string`
* `name`: `string`
* `trusted`: `boolean`
* `paired`: `boolean`

# Hyprland
* `active`: `Active`
* `monitors`: `Map<name, Monitor>`
* `workspaces`: `Map<id, Workspace>`
* `clients`: `Map<address, Client>`
* `HyprctlGet`: `(string) => object`
### Active
* `client`: `{ address: string, title: string, class: string }`
* `monitor`: `string`
* `workspace`: `{ id: number, name: string }`
### Monitor
* `id`: `monitor`
* `name`: `string`
* `focused`: `boolean`
* `activeWorkspace`: `{ id: number, name: string }`
### Workspace
* `id`: `number`
* `name`: `string`
* `windows`: `number` number of clients on this workspace
* `monitor`: `string` name of monitor
### Client
* `address`: `string`
* `pid`: `number`
* `workspace`: `{ id: number, name: string }`
* `monitor`: `number` id of monitor
* `class`: `string`
* `title`: `string`
* `floating`: `boolean`

# Mpris
* `getPlayer`: `(string) => Player|null`
* `getPlayer`: `((Map<string, Player>) => Player|null) => Player|null`
### Player
* ``: ``
* ``: ``