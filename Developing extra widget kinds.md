## Architecture

The eXtraWidget architecture is fairly modular. Complete understanding of it is not strictly required for developing new kinds of widgets, but it can't hurt to have an overview.

Here is the dependency diagram:

![](https://raw.githubusercontent.com/CRESS-Surrey/eXtraWidgets/master/doc/dependencies.png?token=AA3d0n_42Njh_PmD6qb2HsSL_wuvsS-7ks5UhyUFwA%3D%3D)

It is basically a summary of the information contained in the main [`build.sbt`](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/build.sbt). Each module is a separate sbt sub-project and compiles to its own JAR.

All new widget kinds should only depend on the `api` JAR.

Ideally, `api` would have contained only interfaces, but as it stands, it contains implementations as well. Future work on the project should try to move most implementations to `core`.

The point of having separate modules for `core` and `xw` (the latter being the extension itself) is that, in theory, the extension is only one of the possible ways to manipulate extra widgets. We could envision a plugin that would manipulate all widgets through the GUI. This plugin would depend on `core` and could co-exist with the extension while remaining independent from it.

## Widget Kinds

As you can see from [the source code of various widget kinds bundled with the extension](https://github.com/CRESS-Surrey/eXtraWidgets/tree/master/xw/widgets), you need to define at least two classes to create a new widget kind:

- A class that extends [`uk.ac.surrey.xw.api.WidgetKind`](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/api/src/main/scala/uk/ac/surrey/xw/api/WidgetKind.scala). This is the definition of your widget that will be loaded at runtime by the extension to find out what properties are available for your kind and what to name the primitives that it will generate.

- A class that extends [`uk.ac.surrey.xw.api.ExtraWidget`](https://github.com/CRESS-Surrey/eXtraWidgets/blob/master/api/src/main/scala/uk/ac/surrey/xw/api/ExtraWidget.scala). This is the class of your widgets themselves, those that will appear on the screen.

We'll say a few words about each of those in turn. This, along with (Properties)[#properties], should be enough to get you started.

### The `WidgetKind` Class

You should refer to [the ScalaDoc](https://cress-surrey.github.io/eXtraWidgets/#uk.ac.surrey.xw.api.WidgetKind) for details, but when extending

### The `ExtraWidget` Class

## Properties

## A note about Java

I think it should be possible to create new widget kinds using Java (or any other JVM language, for that matter), but I haven't tried. That being said, interacting with NetLogo in general is much easier from Scala then from Java. And there is a better chance that I will be able to help you with your project if you use Scala.