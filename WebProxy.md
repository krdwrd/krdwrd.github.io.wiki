# Web Proxies

## public Web Proxy
This proxy is read-only, i.e. no new objects can be fetched *through* it.

The KrdWrd web server only provides HTML sources for pages. All embedded objects are loaded via our proxy at
```
http://proxy.krdwrd.org:8080
```
or an alternative at
```
http://proxy2.krdwrd.org:993
```

### Note
the following hosts are still accessible via http and https 
```
mozilla.com
*.mozilla.com
mozilla.org
*.mozilla.org
mozillazine.org
*.mozillazine.org
dorando.at
*.dorando.at
```

## Harvesting Web Proxy
This proxy allows new objects to be fetched *through* it; the objects will then
be available for the other proxy. This harvesting proxy is available at
```
http://192.168.0.1:8081
```

### Note
* even when online we try to be conservative about fetching ''old'' content, i.e., in particular, '''we do not re-request pages''' 
  * with {{{Pragma: no-cache}}}
  * with {{{Cache-Control: no-cache}}}
  * with {{{Cache-Control: max-age=0}}}
  * if the request from the client contains a cookie
  * that have expired
* this proxy can be used as a tunneling proxy for https requests (no caching but surfing...)

## wwwoffle Web Interface
wwwoffle offers a nice [web interface](https://krdwrd.org/wwwoffle/)

cf. #32, #36, and #37
