### Asynchronous Resource Loading

Usually, browser-based applications require an asynchronous programming model using callback functions if external data should be loaded. If multiple data files must be loaded, this can lead to complex code to ensure all resources have been loaded before proceeding with their processing. mapmap.js handles the loading of geometry and data internally and exposes a pseudo-synchronous API for primary functionality that ensures all resources have been loaded before any operations are performed on them.

```js
// The map will be drawn and the interaction handler installed
// *after* the geometry file has loaded
map.geometry('admin.topojson', 'iso')
   .choropleth('population')
   .on('click', mapmap.zoom());
```

If you need to execute code after all resources specified so far, you can use the `.then()` method, providing a callback function.

```js
map.geometry('admin.topojson', 'iso')
   .choropleth('population')
   .then(function(){
      console.log("Map loaded!");
   });
```

### Metadata Specification

#### Metadata Selectors

#### Labels

#### Quantitative Scales

#### Ordinal Scales

#### Undefined Values


### Data Processing with Map/Reduce


```js
// This assumes the data is available only for municipalities
// so we have to sum it up
map.geometry('districts.geojson', 'iso')
	.data('population.csv', {
        map: function(d, emit) {
            // only emit units on municipality level
            if (d.code.length == 5) {
                emit(d.code.substring(0,3), d);
            }
        },
        reduce: function(key, values, emit) {
            // sum up population count from municipalities
            var result = {
                pop_count: 0
            };
            for (var i=0; i<values.length; i++) {
                result.pop_count += values[i].pop_count;
            }
            emit(key, result);
        }
    });
```

### Visual Attributes & Symbolization


### Interaction