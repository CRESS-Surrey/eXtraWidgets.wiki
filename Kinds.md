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

![Tab](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/tab.png)

A tab is a container for the widgets provided by the extension. Each you [create a new widget](#xwcreate-kind), it is placed on the most recently created tab. Or can explicitly set the widget's [tab property](Properties#tab) with [`xw:set-tab`](#xwset-property).

A tab is not a widget _per se_ (and not included in the list reported by [`xw:widgets`](Primitives#xwwidgets)), but it is mostly manipulated in the same way.

Extra tabs created by the extension are inserted between NetLogo's main Interface tab and the Info tab. You can change the order of the extra tabs relative to one another by setting their [order property](Properties#order).

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-tab` | `xw:tabs` | None

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `white`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"TAB"`
[Order](Properties#order) | `xw:order` | `xw:set-order` | Number | `0`
[Title](Properties#title) | `xw:title` | `xw:set-title` | String | `""`

---
## Button

![Button](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/button.png)

A button runs the string contained in its [Commands](Properties#commands) property when clicked.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-button` | `xw:buttons` | None

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[188 188 230 255]`
[Commands](Properties#commands) | `xw:commands` | `xw:commands` | String | `""`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"BUTTON"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Checkbox

![Checkbox](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/checkbox.png)

A checkbox allows the user to choose if something should be `true` or `false`. It serves the same function as a regular NetLogo switch widget.

The [Selected?](Properties#selected) property contains the current choice.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-checkbox` | `xw:checkboxes` | [Selected?](Properties#selected)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"CHECKBOX"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected?](Properties#selected)** | `xw:selected?` | `xw:set-selected?` | Boolean | `false`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Chooser

![Chooser](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/chooser.png)

A chooser allows the user to choose one value out of a list.

The available values are defined through the [Items](Properties#items) property. They are provided as a list and can be of any valid NetLogo type. (Caveat: some types don't work with [`xw:export`](Primitives#xwexport).)

The [Selected Item](Properties#selected-item) property contains the current choice.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-chooser` | `xw:choosers` | [Selected Item](Properties#selected-item)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Items](Properties#items) | `xw:items` | `xw:set-items` | List | `[]`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"CHOOSER"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected Item](Properties#selected-item)** | `xw:selected-item` | `xw:set-selected-item` | Any | `nobody`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Multi-Chooser

![Multi-Chooser](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/multi-chooser.png)

A multi-chooser allows the user to choose _many_ values out of a list.

(This is normally done by holding the <kbd>Ctrl</kbd> key while clicking on the items.)

The available values are defined through the [Items](Properties#items) property. They are provided as a list and can be of any valid NetLogo type. (Caveat: some types don't work with [`xw:export`](Primitives#xwexport).)

The [Selected Items](Properties#selected-item) property contains a list of the current choices.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-multi-chooser` | `xw:multi-choosers` | [Selected Items](Properties#selected-items)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `100`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Items](Properties#items) | `xw:items` | `xw:set-items` | List | `[]`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"MULTI-CHOOSER"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
**[Selected Items](Properties#selected-items)** | `xw:selected-items` | `xw:set-selected-items` | List | `[]`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#x) | `xw:y` | `xw:set-y` | Number | `10`

---
## Note

![Note](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/note.png)

A note is just text displayed on the screen; the user cannot interact with it.

It is the only extra widget that is _not_ [opaque](Properties#opaque) by default, but you can make it opaque and change its background color if you want to.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-note` | `xw:notes` | [Text](Properties#text)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `white`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `25`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"NOTE"`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `false`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Text](Properties#text)** | `xw:text` | `xw:set-text` | String | `""`
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Numeric Input

![Numeric Input](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/numeric-input.png)

A numeric input box allows the user to enter a number only.

If a user tries to enter anything but a valid number, they will get an error.

This number is contained in the [Value](Properties#value) property.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-numeric-input` | `xw:numeric-inputs` | [Value](Properties#value)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"NUMERIC-INPUT"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Value](Properties#value)** | `xw:value` | `xw:set-value` | Number | `0`
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Slider

![Slider](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/slider.png)

A slider allows the user to select a numeric value by moving the slider back and forth.

This number is contained in the [Value](Properties#value) property.

The range of values selectable by the user is constrained by the [Minimum](Properties#minimum), [Maximum](Properties#maximum) and [Increment](Properties#increment) properties. Note, however, that values you set through code with `xw:set-value` are not bound by these constraints.

The [Units](Properties#units) property allows you to display a label besides the selected number (e.g., `"%"`, `"degrees"`, etc.)

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-slider` | `xw:sliders` | [Value](Properties#value)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Increment](Properties#increment) | `xw:increment` | `xw:set-increment` | Number | `1`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"SLIDER"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Maximum](Properties#maximum) | `xw:maximum` | `xw:set-maximum` | Number | `0`
[Minimum](Properties#minimum) | `xw:minimum` | `xw:set-minimum` | Number | `0`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
[Units](Properties#units) | `xw:units` | `xw:set-units` | String | `""`
**[Value](Properties#value)** | `xw:value` | `xw:set-value` | Number | `50`
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---
## Text Input

![Text input](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/doc/text-input.png)

A text input box allows the user to enter any text that they want.

This text is contained in the [Text](Properties#text) property.

[Create](Primitives#xwcreate-kind) | [List](Primitives#xwkinds) | Default Property
--- | --- | ---
`xw:create-text-input` | `xw:text-inputs` | [Text](Properties#text)

Property | [Getter](Primitives#xwproperty) | [Setter](Primitives#xwset-property) | Type | Default
--- | --- | --- | --- | ---
[Color](Properties#color) | `xw:color` | `xw:set-color` | [Color](Colors) | `[130 188 183 255]`
[Enabled?](Properties#enabled) | `xw:enabled?` | `xw:set-enabled?` | Boolean | `true`
[Font color](Properties#font-color) | `xw:font-color` | `xw:set-font-color` | [Color](Colors) | `black`
[Font size](Properties#font-size) | `xw:font-size` | `xw:set-font-size` | Number | `12`
[Height](Properties#height) | `xw:height` | `xw:set-height` | Number | `50`
[Hidden?](Properties#hidden) | `xw:hidden?` | `xw:hidden?` | Boolean | `false`
[Key](Properties#key) | `xw:key` | None | String | n/a
[Kind](Properties#kind) | `xw:kind` | None | String | `"TEXT-INPUT"`
[Label](Properties#label) | `xw:label` | `xw:set-label` | String | `""`
[Opaque?](Properties#opaque) | `xw:opaque?` | `xw:set-opaque?` | Boolean | `true`
[Tab](Properties#tab) | `xw:tab` | `xw:set-tab` | String | Last created tab
**[Text](Properties#text)** | `xw:text` | `xw:set-text` | String | `""`
[Width](Properties#width) | `xw:width` | `xw:set-width` | Number | `150`
[X](Properties#x) | `xw:x` | `xw:set-x` | Number | `10`
[Y](Properties#y) | `xw:y` | `xw:set-y` | Number | `10`

---