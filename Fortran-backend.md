Suppose we have some variables we would like to send as a group (e.g. they are from one time step). An interface like this would be nice:
```
key = redis_incr(c, 'set1')
call redis_push_var(key, varname1, vardata1)
call redis_push_var(key, varname2, vardata2)
call redis_pub('set1', key)
```
This could create a structure in the key-value store like this:
```
"set1:1" = {varname1: id1, varnaem2: id2}
id1: {data...}
id2: {data...}
...
```