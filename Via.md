For most routes the vias will be automatically inserted. It will
automatically find the layer for the start/stop rectangles, and add a
via up to the routing layer specified.

#### Automatic via
Routes will find the necessary transisitons for routes.

```json
{ "name" : "TESTVIA",
  "class" : "cIcCore::LayoutCell",
  "beforeRoute": [
  {"addConnectivityRoutes" : [
    ["M4","S","-|--","track0"],
	["M1","D","-|--","track4"],
	["M2","B","-|--","track6"]
  ]}
]
```

[[graphics/TESTVIA.png]]
