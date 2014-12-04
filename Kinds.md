Those are the widget kinds that are bundled with the extension:

[Tab](Kinds#tab),
[Button](Kinds#button),
[Checkbox](Kinds#checkbox),
[Chooser](Kinds#chooser),
[Multi-Chooser](Kinds#multi-chooser),
[Note](Kinds#note),
[Numeric Input](Kinds#numeric-input),
[Slider](Kinds#slider),
[Text-Input](Kinds#text-input).

(Other kinds [could also be added](Developing-Extra-Widget-Kinds).)

---
## Tab

A tab is not a widget _per se_ (and not included in the list reported by [`xw:widgets`](Primitives#xwwidgets)), but it is mostly manipulated in the same way.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-tab` | `xw:tabs` | None

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `white`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"TAB"`
[Order](Properties#Order) | `xw:order` | `xw:set-order` | Number | `0`
[Title](Properties#Title) | `xw:title` | `xw:set-title` | String | `""`

---
## Button

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-button` | `xw:buttons` | None

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[188 188 230 255]`
[Commands](Properties#Commands) | `xw:commands` | `xw:commands` | String | `""`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"BUTTON"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Checkbox

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-checkbox` | `xw:checkboxes` | [Selected](Properties#Selected)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"CHECKBOX"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected?](Properties#Selected?)** | `xw:selected?` | `xw:set-selected?` | Boolean | `false`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Chooser

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-chooser` | `xw:choosers` | [Selected Item](Properties#Selected-Item)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Items](Properties#Items) | `xw:items` | `xw:set-items` | List | `[]`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"CHOOSER"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected Item](Properties#Selected-Item)** | `xw:selected-item` | `xw:set-selected-item` | Any | `nobody`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Multi-Chooser


[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-multi-chooser` | `xw:multi-choosers` | [Selected Items](Properties#Selected-Items)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `100`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Items](Properties#Items) | `xw:items` | `xw:set-items` | List | `[]`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"MULTI-CHOOSER"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected Items](Properties#Selected-Items)** | `xw:selected-items` | `xw:set-selected-items` | List | `[]`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`


---
## Note

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-note` | `xw:notes` | [Text](Properties#Text)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `white`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"NOTE"`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `false`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Text](Properties#Text)** | `xw:text` | `xw:set-text` | String | `""`
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`


---
## Numeric Input

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-numeric-input` | `xw:numeric-inputs` | [Value](Properties#Value)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"NUMERIC-INPUT"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Value](Properties#Value)** | `xw:value` | `xw:set-value` | Number | `0`
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Slider

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-slider` | `xw:sliders` | [Value](Properties#Value)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Increment](Properties#Increment) | `xw:increment` | `xw:set-increment` | Number | `1`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"SLIDER"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Maximum](Properties#Maximum) | `xw:maximum` | `xw:set-maximum` | Number | `0`
[Minimum](Properties#Minimum) | `xw:minimum` | `xw:set-minimum` | Number | `0`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Units](Properties#Units) | `xw:units` | `xw:set-units` | String | `""`
**[Value](Properties#Value)** | `xw:value` | `xw:set-value` | Number | `50`
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Text Input

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-text-input` | `xw:text-inputs` | [Text](Properties#Text)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#Color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#Enabled?) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#Font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#Font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#Height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#Hidden?) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#Key) | `xw:key` | None | String | n/a
[Kind](Properties#Kind) | `xw:kind` | None | String | `"TEXT-INPUT"`
[Label](Properties#Label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#Opaque?) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#Tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Text](Properties#Text)** | `xw:text` | `xw:set-text` | String | `""`
[Width](Properties#Width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#X) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#Y) | `xw:y` | `xw:set-y` | Number | `10`

---