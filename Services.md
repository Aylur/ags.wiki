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
* `speaker`: Stream
* `microphone`: Stream
* `apps`: Stream[]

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

