[Table of Contents](https://github.com/vdw/MapIt/wiki/_pages)

## Setup instructions

### Include jQuery at your document's footer
```javascript
<script type="text/javascript" src="jquery-2.0.2.min.js">
```

### Include Google Maps API and your API KEY ([get API key](https://developers.google.com/maps/documentation/javascript/get-api-key))
```javascript
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>
```

### Include MapIt
```javascript
<script type="text/javascript" src="jquery.mapit.min.js">
```

### Create the following html structure
```html
<div id='map_canvas'></div>
```

### Initialize MapIt using the following two ways

**Default way**
```javascript
$(document).ready(function() {
	$('#map_canvas').mapit();
});
```

**Using a data attribute**
```html
<div id='map_canvas' data-toggle="mapit">
```