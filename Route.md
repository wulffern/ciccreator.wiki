Routing in ciccreator is done using functions in [[LayoutCell]], addDirectedRoutes and addConnectivityRoutes. One should start with addConnectivityRoutes, because that is easiest to use, however, it can only access the ports on instances in a subcircuit.

See [https://github.com/wulffern/ciccreator/tree/master/examples/routes.spi] and [https://github.com/wulffern/ciccreator/tree/master/examples/routes.json] for the example source code used in this wiki

#addConnectivityRoute
See [[LayoutCell]] for detailed description of arguments. ConnectivityRoute uses regular expressions to match the net names. For example, take the spice circuit below

```spice
.subckt TEST A B
XA1 B DDD
XA2 A DDD
XB1 B DDD  
XB2 A DDD
.ends
```

Without any routes, we'll get
```json
{ "name" : "TEST", "class" : "cIcCore::LayoutCell"}
```

[[graphics/TEST.png]]