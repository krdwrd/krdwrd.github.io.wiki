```
#!html
<script type="application/x-javascript">
<!--
function install (aEvent)
{
  var params = {
    "Foo": { URL: aEvent.target.href,
             IconURL: aEvent.target.getAttribute("iconURL"),
             Hash: aEvent.target.getAttribute("hash"),
             toString: function () { return this.URL; }
    }
  };
  InstallTrigger.install(params);
alert('done');
  return false;
}
-->
</script>

<a href="http://krdwrd.org/addon/krdwrd.xpi"
  iconURL="http://krdwrd.org/addon/krdwrd.png"
  onclick="return install(event);">Install Extension!</a>
```
