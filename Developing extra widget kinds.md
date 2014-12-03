## Architecture

The eXtraWidget architecture is fairly modular. Complete understanding of it is not strictly required for developing new kinds of widgets, but it can't hurt to have an overview.

Here is the dependency diagram:

![](https://raw.githubusercontent.com/nicolaspayette/eXtraWidgets/master/doc/dependencies.png?token=AA3d0n_42Njh_PmD6qb2HsSL_wuvsS-7ks5UhyUFwA%3D%3D)

It is basically a summary of the information contained in the main [`build.sbt`](https://github.com/nicolaspayette/eXtraWidgets/blob/master/build.sbt). Each module is a separate sbt sub-project and compiles to its own JAR.

All new widget kinds should only depend on the `api` JAR. Ideally, `api` would have contained only interfaces, but as it stands, it contains implementations as well. Future work on the project should try to move most implementations to `core`.

The point of having separate modules for `core` and `xw` (the latter being the extension itself) is that, in theory, the extension is only one of the possible ways to manipulate extra widgets. We could envision a plugin that would manipulate all widgets through the GUI. This plugin would depend on `core` and could co-exist with the extension while remaining independent from it.

## Widget Kinds

As you can see from [the source code of various widget kinds bundled with the extension](https://github.com/nicolaspayette/eXtraWidgets/tree/master/xw/widgets), you need to define at least two classes to create a new widget kind:

- a class that extends `uk.ac.surrey.xw.api.WidgetKind`.

- a class that extends `uk.ac.surrey.xw.api.ExtraWidget`
