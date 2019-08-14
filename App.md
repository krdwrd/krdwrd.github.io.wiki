# The KrdWrd App

A XULRunner application and can be used to grab pages, merge multiple
annotations for a page, and create feature files to be used with SVMs. 
You find more information [here](App-krdwrd).

## Grabbing many pages

### Prepare grabf.sh ===
  
You need a working [wiki:App/krdwrd App] for this to work!

* `grabf.sh` is a simple wrapper around the App's grab mode with two important features:
  * follow mode: the App's follow mode is inviked, i.e. 
    1. the App does not terminate
    2. `grabf.sh` redirects the App's output into a FIFO file
  * grid logic:
    - the App locks its `~/.krdwrd.org` directory (just as Firefox locks
      its directory) hence, to execute more than one in parallel some hacks need
      to be in place
    - the App runs with Xvfb - more than one App per session doesn't work that
      well, i.e. even more hacks need to be put in place

### Follow Mode
invoke:
```
./grabf.sh -f http://krdwrd.org /tmp/kwfoo
```

you should see (something similar to):
```
OPT: JS disabled
OPT: timeout disabled, follow mode
DJS: cl.pipe, dom.pipe, txt.pipe, xy.pipe, bte.pipe
CMD: grab
FUZ: undefined
URL: http://krdwrd.org/
HTML: true
TXT: 501 chars
PNG: true
RES: SUCCESS
APP: READY
```
...and the files should be in `/tmp/kwfoo.*`.
Also note that a file:`./krdwrd.fifo` should have been created!

a second invocation, e.g.:
``` 
/grabf.sh -f https://krdwrd.org /tmp/kwbar
```
should work faster (and you should find a running process).

### Grid/Parallel Execution
another Xvfb sessions needs to be started (the one so far was handled by the scripts...)

fire one up with:
```
Xvfb :71 -screen 0 1024x768x24 > Xvfb-01.log 2>&1 &
```

now to make use of the grid feature invoke:
```
export GRID=01; export GR_DISPLAY=71; ./grabf.sh -g -f https://krdwrd.org /tmp/kwbar
```
where `GR_DISPLAY` needs to be the same as the Xvfb is running for, and
`GRID` is a unique number for the App. E.g. running with home directories
shared among many computers you can always run on the same `GR_DISPLAY` but
need to make sure that `GRID` is unique over *all* hosts. 
Also note that a directory `~/.krdwrd.org.${GRID}` should have been
created, and a new FIFO file:`./krdwrd.fifo.${GRID}`.

### Use harvest.sh to grab *really* many Pages
When `grabf.sh` works properly `harvest.sh` can be used on URLs from
files, one URL per line.

```
mkdir pages && cd pages
Xvfb :71 -screen 0 1024x768x24 > Xvfb-01.log 2>&1 &
export GRID=01; export GR_DISPLAY=71; nice ../harvest.sh ../testURLs.ggx [../moreURLs.ggx] [...]
```
preferably, all this within a screen session.
