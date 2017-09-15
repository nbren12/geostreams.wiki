# Typical analysis pipeline

![](https://raw.githubusercontent.com/nbren12/geostreams/master/doc/flowchart.png)


# Problems with I/O based pipeline

1. Disk I/O is slow....
2. It is difficult to store all that data. Especially on cloud resources ($.02/GB/month). 

Surface area of earth is 510,007,200 km^2. In the future, model resolutions might be as small as 1km^2. Storing one snapshot of this model state is then `8 * 510 Mbyte * (num vertical levels) * (num vars).`


# Solutions


