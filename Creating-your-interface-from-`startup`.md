In most cases, you will want your extra tabs to appear right away when a user loads your model. NetLogo offers a way to do that, through the [`startup`](http://ccl.northwestern.edu/netlogo/docs/dict/startup.html) procedure, which runs automatically when a model is opened. Just call your interface creation code from there.

If any global variables are used in the creation of your interface, you should remember to initialize them in `startup` (instead of `setup`, as is normally the case in NetLogo models).

Another caveat is that, as stated in [`startup`'s documentation](http://ccl.northwestern.edu/netlogo/docs/dict/startup.html):

> `startup` does not run when a model is run headless from the command line, or by parallel BehaviorSpace.

If you want `startup` to run from BehaviorSpace, you can put a call to it in the **Setup commands** section of your experiment definition (see [the documentation of BehaviorSpace](http://ccl.northwestern.edu/netlogo/docs/behaviorspace.html)).

