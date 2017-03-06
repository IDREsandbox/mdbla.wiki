## File Structure

	___maproom
	|____css
	| |____bootstrap.min.css
	| |____cartodb.css
	| |____mapbox.css
	| |____style.css
	|____index.html
	|____js
	  |____bootstrap.min.js
	  |____cartodb.js
	  |____globals.js
	  |____jquery.min.js
	  |____list.min.js
	  |____mapbox.standalone.js
	  |____mdbla.config.js
	  |____mdbla.create.js
	  |____mdbla.display.js
	  |____mdbla.map.js
	  |____mdbla.query.js

## Libraries

### Index.html  
This file governs the basic HTML structure for the site. It imports CSS and javascript libraries, and produces the basic html layout using bootstrap classes. All DIV's come with id's allowing them to be accessed via jQuery.

### CSS
1. [Bootstrap](http://getbootstrap.com/)   
The over all site layout (grids), buttons, and interactions use the Bootstrap library.
2. **cartodb.css** and **mapbox.css**  
The interactive map design elements mostly use the built in css structure from carto. Some elements are borrowed from mapbox, hence the addition of the mapbox.css.
3. **style.css**  
All other styles are defined in style.css. Mostly for the look and feel of the data panel, waffles, etc.

