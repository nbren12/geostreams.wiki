A structure like this would be pretty easy to parse from redis into xarray.
```
"A": { "message":..., "dtype":..., "shape":...}
"A:dims" : ["x", "y", "z"]
"A:coords": {"x": "xm", "y":"ym", "z":"zm"}
"A:attrs": {dict of attributes}
"xm" : { same format as A}
"ym" : { same format as A}
"zm" : { same format as A}
```