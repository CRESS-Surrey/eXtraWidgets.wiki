Those are the widget kinds that are bundled with the extension. Other kinds [could also be added](Developing-Extra-Widget-Kinds).

---
## Tab

A tab is not a widget _per se_ (and not included in the list reported by [`xw:widgets`](Primitives#xwwidgets)), but it is mostly manipulated in the same way.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-tab` | `xw:tabs` | None

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
`xw:color` | `xw:set-color` | [Color](Colors) | `white`
`xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
`xw:key` | None | String | n/a
`xw:kind` | None | String | `"TAB"`
`xw:order` | `xw:set-order` | Number | `0`
`xw:title` | `xw:set-title` | String | `""`

---
## Button

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-button` | `xw:buttons` | None

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
`xw:color` | `xw:set-color` | [Color](Colors) | `[188 188 230 255]`
`xw:commands` | `xw:commands` | String | `""`
`xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
`xw:height` | `xw:set-height` | Number | `25`
`xw:hidden?` | `xw:hidden?` | Boolean | `false`
`xw:key` | None | String | n/a
`xw:kind` | None | String | `"BUTTON"`
`xw:label` | `xw:set-label` | String | `""`
`xw:tab` | `xw:set-tab` | String | Last created tab
`xw:text-color` | `xw:set-text-color` | [Color](Colors) | `black`
`xw:text-size` | `xw:set-text-size` | Number | `12`
`xw:width` | `xw:set-width` | Number | `150`
`xw:x` | `xw:set-x` | Number | `10`
`xw:y` | `xw:set-y` | Number | `10`

---
## Checkbox

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds)
--- | ---
`xw:create-checkbox` | `xw:checkboxes`

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---


---
## Chooser

---
## Multichooser

---
## Note

---
## Numeric Input

---
## Slider

---
## Text Input

---