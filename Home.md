Welcome to the MapMaker wiki!

The MapMaker is a library, in addition to a standalone tool which can be used to render maps in different projections.

Currently, supported data source types are ESRI shapefiles.

Map projections supported are Mercator, Equirectangular, Wagner VI, Mollweide, Natural Earth, Azimuthal, and Orthographic projections.

Polygon/polyline cutting isn't implemented at the moment, so most projections require their centers to be on Lat/Lon (0.0, 0.0), if using the data sources provided as is.

Orthographic projections have a few visual bugs at the moment when drawing parallels and meridians (see diagonal lines).

![Example Mollweide Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/mollweide.png)

![Example Wagner VI Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/wagner_vi_example.png)

![Example Azimuthal Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/azimuthal.png)

![Example Mercator Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/mercator.png)

![Example Equirectangular Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/equirectangular.png)

![Example Orthographic Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/orthographic.png)

![Example Natural Earth Projection](https://github.com/L337Rabbit/MapMaker/blob/master/examples/natural_earth_example.png)