Since the widget toolkit is **GTK3** the theeming is done with **CSS**.

> [!IMPORTANT]  
> GTK is **not the web**, while most features are also implemented in GTK, you can't assume anything that works on the web will work with GTK. Refer to the [GTK docs](https://docs.gtk.org/gtk3/css-overview.html) to see what is available.

* [CSS tutorial](https://www.w3schools.com/css/)
* [GTK CSS Overview wiki](https://docs.gtk.org/gtk3/css-overview.html)
* [GTK CSS Properties Overview wiki ](https://docs.gtk.org/gtk3/css-properties.html)

You have three options:
Specify it at startup
```js
// config.js
export default {
    style: '/full/path/to/file.css'
}
```

> [!WARNING]
> This will apply over other stylesheets applied before. You can reset stylesheets with `App.resetCss`

Apply it at runtime
```js
import App from 'resource:///com/github/Aylur/ags/app.js';

App.resetCss() // reset if need
App.applyCss('/full/path/to/file.css')
```

If you are not sure about the widget hierarchy or any CSS selector, you can use the [GTK inspector](https://wiki.gnome.org/Projects/GTK/Inspector)

```bash
# to bring up the inspector run
ags inspector
```

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/info.svg">
>   <img alt="Info" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/info.svg">
> </picture><br>
>
> If you are coming from [Eww](https://github.com/elkowar/eww) and you want to use SCSS

```js
// in config.js
import App from 'resource:///com/github/Aylur/ags/app.js';
import { exec } from 'resource:///com/github/Aylur/ags/utils.js';

const scss = App.configDir + '/style.scss';
const css = App.configDir + '/style.css';

// make sure sassc is installed on your system
exec(`sassc ${scss} ${css}`);

export default {
    style: css,
    windows: [ /* */ ]
}
```

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/info.svg">
>   <img alt="Info" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/info.svg">
> </picture><br>
>
> There is no autoreload but you can use `inotifywait` to autoreload css

```js
import App from 'resource:///com/github/Aylur/ags/app.js';
import { subprocess, exec } from 'resource:///com/github/Aylur/ags/utils.js';

subprocess([
    'inotifywait',
    '--recursive',
    '--event', 'create,modify',
    '-m', App.configDir + '/scss',
], () => {
    const scss = App.configDir + '/style.scss';
    const css = App.configDir + '/style.css';
    exec(`sassc ${scss} ${css}`);
    App.resetCss();
    App.applyCss(css);
});
```
