# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.

### SAGA Batch Script for channel analysis is running very slowly
Some potential causes for this include:
* A large flat area in the elevation model, e.g. an ocean or large inland lake. You might want to reclassify this to `nodata`.
* The initialization threshold for `channels` should be appropriate to the measurement units in `flow accumulation`. In our example, our `flow accumulation` units were the number of cells, which is very different from the area in square meters.

### How can I add a question?
Go into editing mode using the edit button at the top-right. Then scroll the end of the document and add a new line, starting with h3, or three hash-tags.  Type a short title to your question.  Then start a new line and add more information.

### Distrusting selected features or layer inputs in Model Builder
Both the `layer_property()` algorithm for getting the coordinate reference system and the `Execute SQL` algorithm are 'acting up' with inputs other than all of the features in a 'features' input type to the model.
To get a single point for your new case study, you may need to just run `centroids` and `mean coordinates` separately.
I have added a bug report [here](https://github.com/qgis/QGIS/issues/31971) 

### Can Execute SQL algorithm only handle inputs directly, as opposed to outputs from other algorithms in the model?
I am starting to wonder if the `Execute SQL` function will only work consistently if its inputs are both original inputs. If you get errors to the effect of "mean coordinates..." layer not found, then you may need to use the central business district point as the input to `Execute SQL`, bypassing `centroids` and `mean coordinates`.

### Not necessary to include the GDAL Convert Format tool in a model
This is not helping, or even working correctly inside of a model. You may leave it out. This problem and advice were more appropriate to an older version of QGIS.

### When to expose geometries as text, or not
Many code examples and instructional materials use a `geom_to_wkt()` function in Field Calculator or an `astext()` function in SQL to show you the geometry data in a human-readable form. These functions are almost always just for debugging and instructional purposes, so you normally take them out before using the geometry data in a formula. Spatial functions will want to use the original geometry format, not the human-readable text.

### Hints for spatial functions in QGIS Execute SQL
`ST_Distance()` seems to be more reliable than `Distance()`, perhaps all the 'ST_' prefix functions are also more reliable? They should generally be interchangeable, but `st_distance()` helps ensure that the function won't be confused with the field calculator `distance()` function.
`ST_Transform()` seems most reliable when it is the first function run on a geometry, so e.g.
`centroid(st_transform(geometry, 4326))` works better than
`st_transform(centroid(geometry),4326)`

### Using dynamic field names (e.g. with a prefix) of calculated fields in models
In Field Calculator: If you can calculate the text string equivalent of a field name, e.g. with the `concat()` function, then you can get the _value_ associated with that field name by using the `attribute()` function.
In Execute SQL: The new field name is embedded in an SQL query through aliasing, e.g. `astext(centroid(geom)) AS PointText` creates a field with the name `PointText`.
The query input to the `Execute SQL` algorithm does not accept a pre-calculated value, therefore I do not know any way at this time to make that field name dynamic. More advanced modellers can export their model as a python script in order to program this.

### Problems with Execute SQL and transform functions when input is a layer or set of selected features
I've seen a few issues with the `layer_property()` function when the input parameter type was a Feature Layer rather than Vector Features, or when a few Vector Features were selected (e.g. for the CBD). The function was not correctly finding the coordinate reference system of inputs other than complete sets of vector features. In turn, this caused the field calculator `transform()` function to fail. 
The `Execute SQL` function fails to find an input layer if it's a set of selected features (as opposed to all the features in the layer). I will do more testing on this...
