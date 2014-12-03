Those are the widget kinds that are bundled with the extension. Other kinds [could also be added](Developing-Extra-Widget-Kinds).

---
## Tab

A tab is not a widget _per se_ (and not included in the list reported by [`xw:widgets`](Primitives#xwwidgets)), but it is mostly manipulated in the same way.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds)
--- | ---
`xw:create-tab` | `xw:tabs`

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
`xw:color` | `xw:set-color` | [Color](Colors) | `white`
`xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
`xw:key` | None | String | n/a
`xw:kind` | None | String | `"TAB"`
`xw:order` | `xw:set-order` | Numeric | `0`
`xw:title` | `xw:set-title` | String | `""`

---
## Button


[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds)
--- | ---
`xw:create-button` | `xw:buttons`

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
`xw:color` | `xw:set-color` | Color | `[188 188 230 255]`
`xw:commands` | `xw:commands` | String | ""
`xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
`xw:height` | `xw:set-height` | Numeric | 50
`xw:key` | None | String | n/a
`xw:kind` | None | String | `"BUTTON"`
`xw:label` | `xw:set-label` | String | ""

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