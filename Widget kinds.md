Those are the widget kinds that are bundled with the extension. Other kinds [could also be added](Developing-Extra-Widget-Kinds).

---
## Tab

A tab is not a widget _per se_ (and not included in the list reported by [`xw:widgets`](Primitives#xwwidgets)), but it is mostly manipulated in the same way.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds)
--- | ---
`xw:create-tab` | `xw:tabs`

[Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
`xw:kind` | None | String | `"TAB"`
`xw:key` | None | String | n/a
`xw:title` | `xw:set-title` | String | `""`
`xw:color` | `xw:set-color` | Color | `white`
`xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
`xw:order` | `xw:set-order` | Numeric | `0`

---
## Button

---
## Checkbox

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