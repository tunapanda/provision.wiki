## Overview
The idea here is to set up a linux box that can act as a WAP/gateway with optional [LTSP](http://www.ltsp.org) support, host local instances of some sites (e.g. wikipedia via [Wikipedia for Schools](http://schools-wikipedia.org)), and transparently direct all content requests that go through it to (in order of preference):

1. The corresponding local content, if present
1. The requested remote content, if present and there is internet access
  * bonus points for caching along the way
  * ..and also for having a switch we can flip to not bother with this step if we know there's no Internet
1. A default catch-all page if all else fails

## Discussion
[This issue](https://github.com/tunapanda/provision/issues/20) is being used to track work on this project. Please feel free to leave comments and suggestions there. 

## References
My hope is that this can be done using a combination of iptables and nginx.

* [iptables redirection to proxy](http://www.tldp.org/HOWTO/TransparentProxy-6.html)
* [nginx for proxying (and caching?)](http://nginx.com/resources/admin-guide/reverse-proxy/)
  * I am assuming/hoping that the [proxy_intercept_errors](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_intercept_errors) directive can be used to facilitate the multiple levels of fallback described above. If not, and there isn't another way to do this, we may be stuck. 

## Visual
This flowchart attempts to illustrate the idea in more detail...

![This flowchart attempts to illustrate the idea in more detail...](https://docs.google.com/drawings/d/1OwfO5xdLNnJFjnxfB3KDenele9ePJoUNzeITfYZI1Ac/pub?w=914&amp;h=817)