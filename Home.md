# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.

### How can I add a question?
Go into editing mode using the edit button at the top-right. Then scroll the end of the document and add a new line, starting with h3, or three hash-tags.  Type a short title to your question.  Then start a new line and add more information.

### Execute SQL must be the first algorithm in the model
I'm 99% certain I was running `Execute SQL` later in the model earlier this week. After some questions, I'm retesting and I can only get Execute SQL working consistently if it's the first tool: that means it should have inputs of central business district point and of census tracts.
So, you could put the `centroids` and `mean coordinates` in one model on their own. The user would have to run that first.
Then, the direction & distance model can first run `Execute SQL`, and then run the distance `field calculator` afterward.
I don't love this solution... I'll do some more research & possibly submit a bug / feature request for this issue.


### When to expose geometries as text, or not
Many code examples and instructional materials use a `geom_to_wkt()` function in Field Calculator or an `astext()` function in SQL to show you the geometry data in a human-readable form. These functions are almost always just for debugging and instructional purposes, so you normally take them out before using the geometry data in a formula.

### Hints for spatial functions in QGIS Execute SQL
`ST_Distance()` seems to be more reliable than `Distance()`, perhaps all the 'ST_' prefix functions are also more reliable?
`ST_Transform()` seems most reliable when it is the first function run on a geometry, so e.g.
`centroid(transform(geometry, 4326))` works better than
`transform(centroid(geometry),4326)`

### Using dynamic field names (e.g. with a prefix) of calculated fields in models
In Field Calculator: If you can calculate the text string equivalent of a field name, e.g. with the `concat()` function, then you can get the _value_ associated with that field name by using the `attribute()` function.
In Execute SQL: The new field name is embedded in an SQL query through aliasing, e.g. `astext(centroid(geom)) AS PointText` creates a field with the name `PointText`. Because the query input to the Execute SQL algorithm does not accept a pre-calculated value, I do not know any way at this time to make that field name dynamic. More advanced modellers can export their model as a python script in order to program this.

### Problems with transform function when input is a layer or set of selected features
I've seen a few issues with the `layer_property()` function when the input parameter type was a Feature Layer rather than Vector Features, or when a few Vector Features were selected (e.g. for the CBD). The function was not correctly finding the coordinate reference system of inputs other than complete sets of vector features. In turn, this caused the field calculator `transform()` function to fail. I will do more testing on this...
