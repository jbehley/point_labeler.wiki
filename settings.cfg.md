In the `settings.cfg` files,
which should be located in `point_labeler/bin`,
you can change the followings options:

<pre>

tile size: 100.0   # size of a tile (the smaller the less scans get loaded.
max scans: 2000    # number of scans to load for a tile. (should be maybe 1000), but this currently very memory consuming.
min range: 2.5    # minimum distance of points to consider.
max range: 50.0   # maximum distance of points in the point cloud.

</pre>

The `min range` parameter specifies the radius of a sphere with center at the current
car position where points are thrown away.
This eliminates most of the points coming from reflections of the car that is recording.
2.5 meters seems to be a good compromise: There are still reflections from the hood of the car,
but increasing this parameter would remove points from other cars that are passing close by.  
