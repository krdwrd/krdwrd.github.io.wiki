# The KrdWrd App
The back-end application that processes user annotations and extracts features
from Web pages for further automatic processing.

## Requirements
bash, subversion, awk, Xvfb, XULRunner

## Getting the App up and running

get the current app:
```
$ svn co https://krdwrd.org/svn/trunk/src/app
```

```
>[...]
>Checked out external at revision ... 
```


change into the app's directory:
```
$ cd app/
```


copy our config file into your personal copy that will be used:
```
$ cp config.dist config.app
```


have a look into the file: 
- make sure you have a supported xulrunner
  - check [source:/trunk/src/app/application.ini MinVersion] and execute {{{$
    xulrunner -version}}}
- check the path for your xulrunner
  - in case you have a sysytem-wide installed, and supported xulrunner you can
    re-write the appropriate line as follows:
```
XULRUNNER=${XULRUNNER:-xulrunner}
```

(info on the version we use for development can be found
[source:/trunk/external/XULRunner here].)


try-out the app:
```
$ PATH_TO_YOUR/xulrunner application.ini -pipe https://krdwrd.org/pages/dat/canola/merged/685 -out /tmp/kwfoo
```

```
> you should see a window popping up, a page loading, and you should end up with files:
/tmp/kwfoo.cl
/tmp/kwfoo.dom
/tmp/kwfoo.gold
/tmp/kwfoo.png
/tmp/kwfoo.txt
/tmp/kwfoo.xy
```


get an impression of the output and try:
```
$ paste -d'\t' /tmp/kwfoo.gold  /tmp/kwfoo.txt
```

```
> this will give you a side-by-side view of the assigned tags and the text-nodes
(the text that is spread over more than one text node - e.g. because it is interrupted by a link - will be repeated over so many lines as nodes are covered.)
```

take your favourite image viewer and have a look at {{{/tmp/kwfoo.png}}}.


try the 'screen-less' version of the app, i.e. the wrapper that uses Xvfb to
execute the xulrunner in the background for batch processing:
```
$ ./krdwrd -pipe https://krdwrd.org/pages/dat/canola/merged/685 -out /tmp/kwbar
```

```
> you should now have files /tmp/kwbar.{cl,...,png,...} - just as the former ones.
```

congrats, you are ready to use the app now!

for further information about the app try:
```
./krdwrd
```


...and also have a look at:
```
$ grab.sh -h
```
- a wrapper for the app's {{{-grab}}} command: can be used to get screen-shots + html from a URL.

```
$ harvest.sh -h
```
- a wrapper for {{{grab.sh}}}: needs a list of URLs in a file and can be used for masses of URLs.

```
harvest-g.sh
```
- similar to {{{harvest.sh}}} but is supposed to be run on Oracle's
[http://www.oracle.com/us/products/tools/oracle-grid-engine-075549.html Grid
Engine]; note however, with minor modifications this can be run in parallel via
e.g. ssh connections.
