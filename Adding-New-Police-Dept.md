General edits and geocoding Steps

1. create fields names [ _sex_m, _sex_f, _charge_f, _charge_m, _charge_o, _race_b, _race_h, _race_w, _race_o2]
1. filter race, gender, and charge into binary values 0 is false and 1 is true
1. calculate days in jail [release date - arrest date]
1. calculate day in jail cost [total department budget/ total jail days = day in jail cost]
1. calculate cost [days in jail * day in jail cost]
1. edit and geocode addresses
1 .spatial join data set to neighborhood and regional boundaries
1. Summarize the data set to the neighborhood and region level
1. rename the fields to match step step 1 include _bookings field which is the total count of arrests inside the parcel
1. upload the three csv files to carto, bookings, neighborhood, and regions files

Carto preparation

1. On carto add and update the_geom column into all three files
```sql
update ccpd_2010_2015_by_regions ccpd
set the_geom = lapd.the_geom
from lapd_2010_2015_by_regions lapd
where ccpd.region = lapd.region 

update ccpd_2010_2015_by_neighborhoods ccpd
set the_geom = lapd.the_geom
from lapd_2010_2015_by_neighborhoods lapd
where ccpd.slug = lapd.slug

```

2. Create the pop2010 field to neighborhoods, set to number and update  

```sql

update ccpd_2010_2015_by_neighborhoods ccpd
set pop2010 = lapd.pop2010
from lapd_2010_2015_by_neighborhoods lapd
where ccpd.slug = lapd.slug

```
3. Create the pop2010 field to regions, set to number and update 

```sql
update ccpd_2010_2015_by_regions ccpd
set pop2010 = lapd.pop2010
from lapd_2010_2015_by_regions lapd
where ccpd.region = lapd.region

```
Carto map Preparations

1. create map with data set on carto
1. click on map layer and change style design to following code and apply
```css
/*
#layer {
  polygon-fill: ramp([_cost], (#f7f7f7, #cccccc, #969696, #636363, #252525), quantiles);
  line-width: 1;
  line-color: #ffffff;
  line-opacity: 0.5;
}
*/

#layer{
  polygon-fill: #F7F7F7;
  polygon-opacity: 0.8;
  line-color: #000000;
  line-width: 0.5;
  line-opacity: 0.5;
}
#layer [ _cost > 6000000] {
   polygon-fill: #e31a1c;
}
#layer [ _cost <= 6000000] {
   polygon-fill: #636363;
}
#layer [ _cost <= 1000000] {
   polygon-fill: #969696;
}
#layer [ _cost <= 500000] {
   polygon-fill: #CCCCCC;
}
#layer [ _cost <= 100000] {
   polygon-fill: #F7F7F7;
}
```
1. Next change pop-up, choose hover setting light
1. select all, change to html view
1. delete rows between h3 to h3  except for li and apply (will clarify later)
1. click link and set to only accessible with link
1. keep page open to be ready to copy all text after builder/ [it's the api link to refer back to the map] 

Index.html on Sublime
1. open index.html
1. ctrl shift d or duplicate within the body on the following line 
```html
<li><a href="#" id="button-LBPD">Long Beach Police Department (LBPD)</a></li>
```
1. rename LBPD and Long Beach with Dept name
1. open mdbla.config.js
1. add within line 61 mdbla.departments = ['ALL','LASD','LAPD','LBPD',]; the PD name
1. add bookings table in line 86 of mdbla.cartoBookingsTable = {
1. within  mdbla.cartoLayerTable = { add the departments neighborhood and regions table names 
1. within the mdbla.cartoLayerMap = { add the api links for neighborhood and region [ the copied api mentioned in step 5 of Carto map preparations]

Click function
1. enable the click function within the mdbla.query.js file
1. under ```html
mdbla.clickFunctions = function()```
add the click function for the new department
1. at the bottom of the code within the if statement add the else if code for the new department
1. if everything has gone well you've successfully added the new maps onto MBHLA site and will be made available to public after being cleared by the Boss 