Since the widget toolkit is **GTK3** the theeming is done with **CSS**.

* [CSS tutorial](https://www.w3schools.com/css/)
* [GTK CSS Overview wiki](https://docs.gtk.org/gtk3/css-overview.html)
* [GTK CSS Properties Overview wiki ](https://docs.gtk.org/gtk3/css-properties.html)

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
const scss = ags.App.configDir + '/style.scss';
const css = ags.App.configDir + '/style.css';

// make sure sassc is installed on your system
ags.Utils.exec(`sassc ${scss} ${css}`);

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
ags.Utils.subprocess([
    'inotifywait',
    '--recursive',
    '--event', 'create,modify',
    '-m', ags.App.configDir + '/scss',
], () => {
    const scss = ags.App.configDir + '/style.scss';
    const css = ags.App.configDir + '/style.css';
    ags.Utils.exec(`sassc ${scss} ${css}`);
    ags.App.resetCss();
    ags.App.applyCss(`${tmp}/style.css`);
});
```