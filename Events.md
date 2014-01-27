[Table of Contents](https://github.com/vdw/MapIt/wiki/_pages)
### The "_route_" event
* Show directions
* options: _index number of "origins" array_

```javascript
    $('#map_canvas').trigger('route', '0');
```

### The "_show_" event
* Show a category of markers
* options: _category number of "location"_

```javascript
    $('#map_canvas').trigger('show', '1');
```

### The "_hide___all_" event
* Hide all markers of "locations"
* options: -

```javascript
    $('#map_canvas').trigger('hide_all');
```

### The "_reset_" event
* Center the map
* options: -

```javascript
    $('#map_canvas').trigger('reset');
```