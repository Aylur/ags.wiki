# Applications
## signals
* `changed`: should emit when an app is installed/removed, but doesn't always work
## methods
* `query`: `(string) => app[]` takes a string and returns a list of apps that match one of the following: app name, app description, executable name or .desktop file.

### App
* `app`: `Gio.AppInfo`
* `name`: `string`
* `desktop`: `string|null`: the .desktop file without the file extension
* `description`: `string|null`
* `executable`: `string`
* `iconName`: `string`
* `launch`: `() => void`
* `match`: `(string) => boolean`

---
# Audio
## signals
* `changed`: emitted when a stream is added/removed and when the default sink/source changes
* `speaker-changed`
* `microphone-changed`
## properties
* `speaker`: `Stream`: writable
* `microphone`: `Stream`: writable
* `apps`: `Stream[]`
* `speakers`: `Stream[]`
* `microphones`: `Stream[]`
## methods
* `getStream`: `(id: number) => Stream`

### Stream
* `name`: `string`
* `description`: `string|null`
* `iconName`: `string`
* `id`: `number`
* `isMuted`: `boolean`: this should be writable but doesn't work, use `pactl` instead
* `volume`: `number`: writable, between 0 and 1

---
# Battery
## signals
* `changed`
## properties
* `available`: `boolean`
* `percent`: `number`
* `charging`: `boolean`
* `charged`: `boolean`

---
# Bluetooth
## signals
* `changed`
## properties
* `enabled`: `boolean`: writable
* `devices`: `Device[]`
* `connectedDevices`: `Device[]`
## methods
* `toggle`: `() => void`
* `getDevice`: `(address: string) => Device`

### Device
#### properties
* `address`: `string`
* `batteryLevel`: `number`
* `batteryPercentage`: `number`
* `connected`: `boolean`
* `iconName`: `string`
* `alias`: `string`
* `name`: `string`
* `trusted`: `boolean`
* `paired`: `boolean`
#### methods
* `setConnection`: `(connect: boolean) => void`

---
# Hyprland
## signals
* `changed`
* `urgent-window`: `windowaddress: int`
* `keyboard-layout`: `keyboardname: string, layoutname: string`
* `submap`: `name: string`
* `monitor-added`: `name: string`
* `monitor-removed`: `name: string`
## properties
* `active`: `Active`
* `monitors`: `Monitor[]` Monitor is the object you would get with `hyprctl monitors -j`
* `workspaces`: `Workspace[]` Workspace is the object you would get with `hyprctl workspaces -j`
* `clients`: `Client[]` Client is the object you would get with `hyprctl clients -j`
## methods
* `HyprctlGet`: `(string) => object` this is just a util function to run `hyprctl -j <string>` that returns the parsed json object
* `getMonitor`: `(id: number) => Monitor`
* `getWorkspace`: `(id: number) => Workspace`
* `getClient`: `(address: string) => Client`
### Active
* `client`: `{ address: string, title: string, class: string }`
* `monitor`: `string` name of the monitor
* `workspace`: `{ id: number, name: string }`

---
# Mpris
## signals
* `changed`: emits on any change except position change
* `player-changed`: `(busName: string)`
* `player-closed`: `(busName: string)`
* `player-added`: `(busName: string)`
## properties
* `players`: `Player[]`
## methods
* `getPlayer`: `(string) => Player` returns Player that has given string in its busName

### Player
#### signals
* `changed`
* `position`: `(positon: number)`
* `closed`
#### properties
* `busName`: `string` the dbus name that starts with `org.mpris.MediaPlayer2`
* `name`: `string` stripped from busName like `spotify` or `firefox`
* `identity`: `string` name of the player like `Spotify` or `Mozilla Firefox`
* `entry`: `string` .desktop entry without the extension
* `trackArtists`: `string[]` list of artists
* `trackTitle`: `string`
* `trackCoverUrl`: `string` url to the cover art
* `coverPath`: `string` path to the cached cover art
* `playBackStatus`: `"Playing"|"Paused"|"Stopped"`
* `canGoNext`: `boolean`
* `canGoPrev`: `boolean`
* `canPlay`: `boolean`
* `shuffleStatus`: `boolean`
* `loopStatus`: `"None"|"Track"|"Playlist"`
* `volume`: `number`
* `length`: `number`
* `position`: `number`
#### methods
* `playPause`: `() => void`
* `play`: `() => void`
* `stop`: `() => void`
* `next`: `() => void`
* `previous`: `() => void`
* `shuffle`: `() => void`
* `loop`: `() => void`

---
# Network
## signals
* `changed`
## properties
* `connectivity`: `"unknown"|"none"|"portal"|"limited"|"full"`
* `primary`: `"wifi"|"wired"`
* `wired`: `Wired` on startup this might be undefined first, use a `?.` operator
* `wifi`: `Wifi` on startup this might be undefined first, use a `?.` operator
## methods
* `toggleWifi`: `() => void`

### Wifi
#### properties
* `ssid`: `string`
* `strength`: `number`
* `internet`: `"connected"|"connecting"|"disconnected"`
* `enabled`: `boolean`
* `accessPoints`: `AccessPoint`
* `state`: `string`: [NM.DeviceState](https://gjs-docs.gnome.org/nm10~1.0/nm.devicestate) as lowercase string
#### methods
* `scan`: `() => void`

### AccessPoint
#### properties
* `bssid`: `string`
* `address`: `string`
* `lastSeen`: `number`
* `ssid`: `string`
* `active`: `boolean`
* `strength`: `number`
* `iconName`: `string` icon name representing its signal strength

### Wired
* `internet`: `"connected"|"connecting"|"disconnected"`
* `state`: `"enabled"|"disabled"|"unknown"`
* `state`: `string`: [NM.DeviceState](https://gjs-docs.gnome.org/nm10~1.0/nm.devicestate) as lowercase string

---
# Notifications
## signals
* `dismissed`: `(id: number)` notification removed from popups
* `notified`: `(id: number)` notification added to popups and notifications
* `closed`: `(id: number)` notification removed from popups and notifications
## properties
* `dnd`: `boolean` do no disturb, it will permit the notification to be added to Notifications.popups
* `popups`: `Notification[]`
* `notifications`: `Notification[]`
## methods
* `clear`: `() => void`
* `invoke`: `(id: number, action: string) => void`
* `close`: `(id: number) => void`
* `dismiss`: `(id: number) => void`
* `getNotification`: `(id: number) => Notification`
* `getPopup`: `(id: number) => Notification`


### Notification
#### properties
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

---
# SystemTray
## signals
- `added`: `(busName: string)` emitted when a new TrayItem is added
- `removed`: `(busName: string)` emitted when a TrayItem is removed
- `changed`: emitted on both TrayItems added and removed
## properties
- `items`: `TrayItem[]`
## methods
- `getItem`: `(busName: string) => TrayItem | null`

### TrayItem
#### signals
- `changed`: emitted on any change of the TrayItem
- `removed`: `(busName: string)` emitted when this TrayItem is removed
#### properties
- `category`: `string` possible values: `ApplicationStatus`, `Communications`, `SystemServices`, `Hardware`
- `id`: `string`
- `title`: `string`
- `status`: `string` possible values: `Passive`, `Active`, `NeedsAttention`
- `windowId`: `number`
- `isMenu`: `boolean` if true, showing the menu is preferred over activate
- `tooltipMarkup`: `string`
- `icon`: `string | GdkPixbuf.Pixbuf`
#### methods
- `activate`: `(event: Gdk.Event) => void`
- `secondaryActivate`: `(event: Gdk.Event) => void`
- `scroll`: `(event: Gdk.EventScroll) => void`
- `openMenu`: `(event: Gdk.Event) => void`

