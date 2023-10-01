## properties
* `available`: `boolean` wether a battery is available or not
* `percent`: `number` round number from 0 to 100
* `charging`: `boolean`
* `charged`: `boolean` fully charged or percent == 100 and charging
* `icon-name`: `boolean` fully charged or percent == 100 and charging

## Example Widgets
```js
import Widget from 'resource:///com/github/Aylur/ags/widget.js';
import Battery from 'resource:///com/github/Aylur/ags/service/battery.js';

const batteryProgress = Widget.CircularProgress({
    className: 'progress',
    child: Widget.Icon({
        binds: [['icon', Battery, 'icon-name']],
    }),
    binds: [
        ['value', Battery, 'percent', p => p > 0 ? p / 100 : 0],
        ['className', Battery, 'charging', c => c ? 'charging' : ''],
    ],
});
```
