# XulRunner Application

source: https://github.com/krdwrd/src_app

[XUL+XPCOMP](http://developer.mozilla.org/en/docs/XULRunner) based application
for batch processing of html pages (cf #31).

The file system layout matches that of the [Add-on](AddOn), with the main
difference being the definition of a `<window>` in
[main.xul](https://github.com/krdwrd/src_app/blob/master/chrome/content/main.xul). 

Most .js files in
[chrome/content/](https://github.com/krdwrd/src_app/tree/master/chrome/content)
are shared between [Add-on](AddOn) and [XULRunner](XulRunner) application. They
are maintained in the [Add-on](AddOn) and linked in from the
`extensions/krdwrd@krdwrd.org` directory, which is a git submodule.

For use without a graphical interface, we use `xvfb` on linux. The
`./krdwrd.sh` wrapper script takes care of this and sets the required
[XULRunner](XulRunner) parameters.

*If such a virtual screen is not available, the app will display as a grey window - no harm done.*
