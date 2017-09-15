# Typical analysis pipeline

![](https://raw.githubusercontent.com/nbren12/geostreams/master/doc/flowchart.png)

# Problems with I/O based pipeline

Surface area of earth is 510,007,200 km^2. In the future, model resolutions might be as small as 1km^2. Storing one snapshot of this model state is then

    8 * 510 Mbyte * (num vertical levels) * (num vars).

If 50 vertical levels are used and 6 variables are outputted, then **each snapshot of the state is 1.2 Tb**, which costs $20/month to store on AWS, Google Cloud, etc. It will never be feasible to store all this data (or even one snapshot). 

This implies that some sort of in memory analysis/data reduction is needed before storing anything to disk. Unfortunately, it is can be difficult to write this sort of complicated analyses in Fortran, and the number of scientists who can effectively write fortran code is decreasing with time. **Solution: stream data to an in memory data store. Use a python client to access this data store**.

# Demonstration

[Bokeh Server](http://35.197.66.213:8889/)

