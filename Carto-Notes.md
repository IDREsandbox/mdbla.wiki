## Public/private settings
* Each layer has a dataset and an equivalent map on Carto
* Dataset must be set on PRIVATE
* Map must be set on LINK

## Map notes
### Popup
* 
### Style
	#layer{
		polygon-fill: #F7F7F7;
		polygon-opacity: 0.8;
		line-color: #000000;
		line-width: 0.5;
		line-opacity: 0.5;
	}
	#layer [ _cost <= 10000000000] {
		polygon-fill: #e31a1c;
	}
	#layer [ _cost <= 200000000] {
		polygon-fill: #636363;
	}
	#layer [ _cost <= 100000000] {
		polygon-fill: #969696;
	}
	#layer [ _cost <= 50000000] {
		polygon-fill: #CCCCCC;
	}
	#layer [ _cost <= 10000000] {
		polygon-fill: #F7F7F7;
	}