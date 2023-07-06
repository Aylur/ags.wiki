A Service is a singleton GObject.Object that only gets constructed when a widgets tries to interact with it.
`Service.connect` connects to the Service's 'changed' signal and disconnects when the widget gets destroyed
```js
// imperatively
const widget1 = ags.Widget({/* some widget */});
Service.instance.connect(widget1, () => {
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
Only signals when a Stream is added/removed or the default speaker/microphone changed
* `speaker`: `Stream`
* `microphone`: `Stream`
* `apps`: `Stream[]`
### Stream
* `name`: `string`
* `description`: `string|null`
* `iconName`: `string`
* `id`: `number`
* `isMuted`: `boolean`
* `volume`: `number` between 0 and 1

# Battery
* `available`: `boolean`
* `percent`: `number`
* `charging`: `boolean`
* `charged`: `boolean`

# Bluetooth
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
Doesn't signal on position change
* `getPlayer`: `(string) => Player|null`
* `getPlayer`: `((Map<string, Player>) => Player|null) => Player|null`
```js
const prefer = name => players => {
    let last;
    for (const [busName, player] of players) {
        if (busName.includes(name))
            return player;

        last = player;
    }

    return last;
};

// returns Spotify player or null
ags.Service.Mpris.getPlayer('spotify') 

// returns first available player or null
ags.Service.Mpirs.getPlayer('')

// returns Spotify player if available or the last available player or null
ags.Service.Mpris.getPlayer(prefer('spotify'))
```
### Player
* `busName`: `string`
* `name`: `string` stripped from busName like `spotify` or `firefox`
* `identity`: `string` name of the player like `Spotify` or `Mozilla Firefox`
* `entry`: `string` .desktop entry without the extension
* `trackArtists`: `string[]` list of artists
* `trackTitle`: `string`
* `trackCoverUrl`: `string` url to the cover art
* `coverPath`: `string` path to the cached cover art
* `playBackStatus`: `'Playing'|'Paused'|'Stopped'`
* `canGoNext`: `boolean`
* `canGoPrev`: `boolean`
* `canPlay`: `boolean`
* `shuffleStatus`: `boolean`
* `loopStatus`: `'None'|'Track'|'Playlist'`
* `volume`: `number` between 0 and 1, -1 if the player doesn't support it
* `length`: `number` in seconds, -1 if the player doesn't support it
* `position`: `number` in seconds, -1 if the player doesn't support it
* `playPause`: `() => void`
* `play`: `() => void`
* `stop`: `() => void`
* `next`: `() => void`
* `previous`: `() => void`
* `shuffle`: `() => void`
* `loop`: `() => void`

# Network
* `toggleWifi`: `() => void`
* `connectivity`: `"unknown"|"none"|"portal"|"limited"|"full"`
* `primary`: `"wifi"|"wired"`
* `wifi`: `Wifi`
* `wired`: `Wired`
### Wifi
* `ssid`: `string`
* `strength`: `number`
* `internet`: `"connected"|"connecting"|"disconnected"`
* `enabled`: `boolean`
### Wired
* `internet`: `"connected"|"connecting"|"disconnected"`
* `state`: `"enabled"|"disabled"|"unknown"`

# Notifications
* `clear`: `() => void`
* `invoke`: `(id: number, action: string) => void`
* `close`: `(id: number) => void`
* `dismiss`: `(id: number) => void` this just dismisses the popup
* `dnd`: `boolean`
* `popups`: `Notification[]`
* `notifications`: `Notification[]`
### Notification
* `id`: `number`
* `appName`: `string`
* `appEntry`: `string` .desktop file
* `appIcon`: `string`
* `summary`: `string` title
* `body`: `string`
* `actions`: `{ action: string, label: string }[]`
* `urgency`: `"low"|"normal"|"critical"`
* `time`: `number` you can `GLib.DateTime.new_from_unix_local(time)`
* `image`: `string|null` path to the image