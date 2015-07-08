Most methods in the API specify only a minimum number of arguments - additional parameters can usually be passed through an `options` object.


## Creating the `Map`


### `mapmap(element, [options])`

Argument  | Value
--------- |-------------
`element` | The SVG Element the map should be consturcted with. Either a *DOM element*, or a *String* containing a CSS selector expression.
`options` | An `options` object.

##### `options`

Option | Default | Description
-----|---------|-------------
`language` |  `'en'` | The language code to use. Used for localizing number formatters.

Currently, maps can only be constructed from existing SVG elements. The `width` and `height` attributes of the map element **must** be set to determine the aspect ratio of the map. You can use CSS to size the map independently from its width and height attributes.

Returns a new **map** object.



##### Examples

```js
// creates a new map from the SVG element with id "theMap"
var map = mapmap('#theMap');

// creates a map with some options
var map = mapmap('#theMap', {
    language: 'de'
});

```

## `Map` methods


### `Map.geometry(spec, [options])`

Argument  | Value
--------- |-------------
`spec`    | A *URL* to a geometry file, or a *Function* to generate/transform geometry data.
`options` | A *string* specifying the property to use as a primary key, or an *options* object.

Adds geometry data to the map, wrapped in a named layer. [GeoJSON](http://geojson.org/) is supported out of the box, and [TopoJSON](https://github.com/mbostock/topojson) can be used if the library is available.

Geometry can be joined with data in a subsequent step. To do this, it must be possible to uniquely identify geometry objects by one of their properties. The property to use for data joining can be specified by passing the `key` option (default: `'id'`).

Note that like all asynchronous operations in mapmap, this method returns immediately and manages the loading of the resource internally to make sure the data is loaded before any subsequent operations. This means you can call other methods on the map immediately after calling `geometry()` with mapmap ensuring that the geometry is available.

Returns the **map**.

##### Options

Option | Default | Description
-----|---------|-------------
`key` |  `'id'` | The property to use as a primary key to identify the geometry. This is used to merge geometry with data.
`layers` | *\<generated layer name\>* | A *String* to be used as the name for the geometry layer, of an *Array* of Strings specifying which layers to use in case of formats that contain multiple layers (e.g. TopoJSON)


### `Map.data(spec, [keyOrOptions])`

Argument  | Value
--------- |-------------
`spec`    | A *URL* to a data file, or a *Function* to generate/transform data.
`keyOrOptions` | Either a String containing the key that should be used to join the data with geometry, or an *options* object containing options to set up the process.

Joins data with geometry. JSON and CSV formats are supported out of the box.

Data is joined with geometry by way of a shared key. Geometry objects with a given key will have the corresponding data object merged into their properties.

The data is processed using the map/reduce paradigm before being joined with the geometry, which allows for powerful data processing by specifiying the two functions used for the `map` and `reduce` steps as options.

Note that like all asynchronous operations in mapmap, this method returns immediately and manages the loading of the resource internally to make sure the data is loaded before any subsequent operations. This means you can call other methods on the map immediately after calling `geometry()` with mapmap ensuring that the geometry is available.

Returns the **map**.

##### Options

Option | Default | Description
-----|---------|-------------
`map` | `datadata.map.key(keyOrOptions)` | The function to be used in the map step of the map/reduce algorithm. The function is passed a data object and an emitter function, and can use the emitter function to map data objects to keys.
`reduce` | `datadata.emit.last()` | The function to be used in the reduce step of the map/reduce algorithm. The function is passed a key, an Array of values (as emitted by the map function), and an emitter function, and can use the emitter function to output the final result of the map/reduce algorithm.
`geometryKey` |  `'__key__'` (The natural key calculated for geometry objects) | The property to use as a primary key to identify the geometry. Usually this has been set when calling `map.geometry()` and does not need to be modified.


### `Map.meta(metadata)`

Argument  | Value
--------- |-------------
`metadata` | An object containing metadata descriptors.

