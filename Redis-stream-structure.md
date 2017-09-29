Unique keys can be created by [calling INCR](https://stackoverflow.com/a/25449048/1208392).


PUBSUB seems like the right paradigm for this project, but we could also use a redis list as a work queue. 

We can have a channel structure like this:
`{processor rank}.{variable set}.{variable name}`