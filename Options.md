[Table of Contents](https://github.com/vdw/MapIt/wiki/_pages)

### Default Options
```javascript
$('#map_canvas').mapit({
  latitude:    37.970996,
  longitude:   23.730542,
  zoom:        16,
  type:        'ROADMAP',
  scrollwheel: false,
  marker: {
    latitude:   37.970996,
    longitude:  23.730542,
    icon:       '',
    title:      '',
    open:       false,
    center:     true
  },
  address:   '',
  styles:    'GRAYSCALE',
  locations: [],
  origins:   []
});
```

## General map options

### "_latitude_" option
* Set the latitude of the map
* options: _coord_
    
```javascript
$('#map_canvas').mapit({
  latitude: 37.970996
});
```

### "_longitude_" option
* Set the longitude of the map
* options: _coord_
    
```javascript
$('#map_canvas').mapit({
  longitude: 23.730542
});
```

### "_zoom_" option
* Set the zoom level of the map
* options: _number_
    
```javascript
$('#map_canvas').mapit({
  zoom: 16
});
```

### "_type_" option
* Set the map type
* options: _ROADMAP, SATELLITE, HYBRID, TERRAIN_
    
```javascript
$('#map_canvas').mapit({
  type: 'ROADMAP'
});
```

### "_scrollwheel_" option
* Enable/disable zoom by mouse wheel
* options: _true, false_
    
```javascript
$('#map_canvas').mapit({
  scrollwheel: false
});
```

## Marker options

### "_latitude_" option
* Set the latitude of the main map
* options: _coord_
    
```javascript
$('#map_canvas').mapit({
  latitude: 37.970996
});
```

### "_longitude_" option
* Set the longitude of the main map
* options: _coord_
    
```javascript
$('#map_canvas').mapit({
  longitude: 23.730542
});
```

### "_icon_" option
* Set the icon of the main marker
* options: _image filename_
    
```javascript
$('#map_canvas').mapit({
  icon: 'images/marker_red.png'
});
```