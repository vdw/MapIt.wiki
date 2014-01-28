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
    icon:       'images/marker_red.png',
    title:      'The Hotel',
    open:       false,
    center:     true
  },
  address: '<h2>The Hotel</h2><p>Address 1, Area - County<br />Athens 123 45, Greece</p><p>Tel.: +30 210 123 4567<br />Fax: +30 210 123 4567</p>',
  styles: 'GRAYSCALE',
  locations: [
    [37.999252, 23.733353, 'images/marker_blue.png', 'Cinema Aello 5+1', 'Panagi Tsaldari 140, Athina, Greece', false, '1'],
    [37.996547, 23.732001, 'images/marker_blue.png', 'Cinema Ilion', 'Τροίας 34, Αθήνα, Greece', false, '1'],
    [37.959408, 23.713982, 'images/marker_blue.png', 'Cinema Calipso', 'Megalou Alexandrou ke Kalipsous, Kallithea, Greece', false, '1'],
    [37.977563, 23.714041, 'images/marker_green.png', 'Technopolis', 'Πειραιώς 100, Αθήνα, Greece', false, '2'],
    [37.971436, 23.736695, 'images/marker_green.png', 'Zappeion', 'Greece', false, '2'],
    [37.975030, 23.747751, 'images/marker_green.png', 'Εθνική Πινακοθήκη Μουσείο Αλεξάνδρου Σούτζου', 'Μιχαλακοπούλου 1, Αθήνα, Greece', false, '2'],
    [37.976104, 23.7141811, 'images/marker_green.png', 'Benaki Museum', 'Koumpari 1, Athens, Greece', false, '2']
  ],
  origins: [
    ['37.936294', '23.947394'],
    ['37.975669', '23.733868']
  ]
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