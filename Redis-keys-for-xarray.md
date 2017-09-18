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

A potential function for this in C could be given by

```c
void xr_push(redisContext *c, char *key, char *dims, char *coords);
void xr_put_att(redisContext *c, char *key, char * name,
                void * val_ptr, char * dtype);
```

Writing the dimension information can already be done with `redis_push`.
