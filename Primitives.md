
[`xw:ask`]()
[`xw:clear-all`]()
[<tt>xw:create-<i>&lt;kind&gt;</i></tt>]()
[`xw:export`]()
[`xw:get`]()
[`xw:import`]()
[<tt>xw:<i>&lt;kinds&gt;</i></tt>]()
[`xw:of`]()
[<tt>xw:<i>&lt;property&gt;</i></tt>]()
[`xw:remove`]()
[`xw:select-tab`]()
[`xw:set`]()
[<tt>xw:set-<i>&lt;property&gt;</i></tt>]()
[`xw:widgets`]()
[`xw:with`]()

---
## xw:ask

- <tt>xw:ask <i>widget</i> [ <i>commands</i> ]</tt>
- <tt>xw:ask <i>widgets</i> [ <i>commands</i> ]</tt>

---
## xw:clear-all

- `xw:clear-all`

---
## xw:create-<i>&lt;kind&gt;</i>

- <tt>xw:create-<i>&lt;kind&gt;</i></tt>
- <tt>xw:create-<i>&lt;kind&gt;</i> [ <i>commands</i> ]</tt>

---
## xw:export

- <tt>xw:export <i>filename</i></tt>

---
## xw:get

- <tt>xw:get <i>property</i></tt>

---
## xw:import

- <tt>xw:import <i>filename</i></tt>

---
## xw:<i>&lt;kinds&gt;</i>

- <tt>xw:<i>&lt;kinds&gt;</i></tt>

---
## xw:of

- <tt>[ <i>reporter</i> ] xw:of <i>widget</i>
- <tt>[ <i>reporter</i> ] xw:of <i>widgets</i>

---
## xw:<i>&lt;property&gt;</i>

- <tt>xw:<i>&lt;property&gt;</i></tt>

---
## xw:remove

- <tt>xw:remove <i>widget</i></tt>

If you want to remove multiple widgets at once, you can use this primitive in combination with [`foreach`](http://ccl.northwestern.edu/netlogo/docs/dictionary.html#foreach). For example, to remove all widgets, but keep the tabs:

    foreach xw:widgets xw:remove

---
### `xw:select-tab`
---
### `xw:set`
---
### <tt>xw:set-<i>&lt;property&gt;</i></tt>
---
### `xw:widgets`
---
### `xw:with`