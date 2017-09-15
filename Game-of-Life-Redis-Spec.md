We're using Redis as a key-value store and cache.

Here's the message spec:

```
# each message will have the following structure, representing a complete time step
# from the game of life.
"A:[timestep]": {"dimension": "[x],[y]",
                 "message": [bytes]}

# Where:
#    [timestep] = a unique integer identifying this timestep.
#    [x], [y]   = the number of rows and columns, respectively, in the matrix.
#    [bytes]    = a long string of bytes representing the game board at this time step.
#                 The string of bytes represents a series of 4-byte ints.
  
# Pub/Sub Model

This model serves the use case where there are multiple consumers to the time-step 

[![Alt text for your video](https://img.youtube.com/vi/T-D1KVIuvjA/0.jpg)](http://www.youtube.com/watch?v=T-D1KVIuvjA)
