# Test Protocol

Protocol for manual testing of the Addon.

Legend:
* action of yours
  * output to control for

# Test A (basic functionality)

* create a new firefox profile
* start firefox
* goto AddOn and execute the installation steps as described there
  1. restart firefox
    i. whenever the proxy login form appears from now on, username and password are already entered
  1. open the popup menu
    i. submit and grab are disabled
  1. click corpus - canola
    * (personal authentication for krdwrd.org site is required)
    i. you are served with a fresh, unannotated page
    i. when hovering over the document, you get pink highlighting
    i. the 'tracking' menu option is checked
  1. uncheck the 'tracking' option
    i. highlighting is now off, 
    i. 'tracking' is now un-checked
  1. re-enable tracking
    i. highlighting is on again
  1. annotate blocks with all three different tags, clear at least one tag
    i. popup menu entries for all annotations work
    i. keyboard shortcuts work
  1. hit 'submit' in the popup menu
    i. a 'upload complete' notification appears
    i. a new fresh page gets served
  1. deactivate tracking once again
  1. hit 'grab'
    i. a new fresh page gets served
    i. tracking is on again
  1. hit the 'grab' keyboard shortcut
    i. a new fresh page gets served
  1. goto a random non-krdwrd website
    i. 'submit' is disabled
  1. goto 'my stats'
  1. select the last annotated page
    i. it is the page you submitted before
    i. it has the tags you gave it before
  1. change a tag (clear existing or add new)
  1. hit the submit keyboard shortcut
    i. a 'upload complete' notification appears
    i. a new fresh page gets served
  1. goto 'my stats'
  1. select the last annotated page
    i. the modifications you made right before were saved correctly
  * **iff** successful, goto [Test Results](TestResults) and enter your data
    there. file a bug otherwise

