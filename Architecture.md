This is the documentation about the architecture of the plugin and the extension. People wanting to develop new widgets should not really need to know this. They can refer instead to [the developer documentation](Developing-Extra-Widget-Kinds).

Here is the dependency diagram:

![](https://raw.githubusercontent.com/nicolaspayette/eXtraWidgets/master/doc/dependencies.png?token=AA3d0n_42Njh_PmD6qb2HsSL_wuvsS-7ks5UhyUFwA%3D%3D)

It is basically a summary of the information contained in the main [`build.sbt`](https://github.com/nicolaspayette/eXtraWidgets/blob/master/build.sbt). Each module is a separate sbt sub-project and compiles to its own JAR.

All new widget kinds should only depend on the `api` JAR. Ideally, `api` would have contained only interfaces, but as it stands, it contains implementations as well. Future work on the project should try to move most implementations to `core`.

The point of having separate modules for `core` and `xw` (the latter being the extension itself) is that, in theory, the extension is only one of the possible ways to manipulate extra widgets. We could envision a plugin that would manipulate all widgets through the GUI. This plugin would depend on `core` and could co-exist with the extension while remaining independent from it.

