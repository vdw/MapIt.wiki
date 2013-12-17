[Table of Contents](https://github.com/vdw/Tabslet/wiki/_pages)

## Setup instructions

### Include jQuery at your document's footer
```javascript
<script type="text/javascript" src="jquery-2.0.2.min.js">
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