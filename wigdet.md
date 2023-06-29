# Properties
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| type     | string or function | | Read below. |
| className | string | | Class CSS selector. If you want to add more than one just separate them by spaces, e.g `"one two"`.
| style | string | | Inline CSS. |
| halign | string | fill | Horizontal alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`. |
| valign | string | fill | Vertical alignment. Valid values are `"start"`, `"center"`, `"end"`, `"fill"`. |
| hexpand | boolean | false | Expand horizontally. |
| vexpand | boolean | false | Expand vertically. |
| sensitive | boolean | | Sensitivity of the widget. Default value is based on the widget. |
| tooltip | string | | Tooltip popup when the widget is hovered over. |
| visible | boolean | true | Visibility of the widget. Setting this to `false` doesn't have any effect if the parent container calls `show_all()` |
| properties | tuple[] | [] | Read below. |
| connections | tuple[] | [] | Read below. |