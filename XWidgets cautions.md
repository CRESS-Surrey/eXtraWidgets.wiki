Not really disadvantages, more like coding differences

Need to choose whether to duplicate xwidgets and global variables. If duplicate, then can use normal NetLogo code while handling variables but need to explicitly transfer values between the widgets and variables. Alternatively can use use xw:get and xw:set statements wherever would otherwise use the variable and set respectively.

The xwidgets are created dynmically (typically during startup) so are not saved with model. This means default values must be hardcoded and any customisation is lost when the model is closed.

Startup procedure to create the additional interface elements. Note that BehaviorSpace (and headless) does not use startup procedure but is avialable in BS box.

Output widgets (eg plots, monitors) not available