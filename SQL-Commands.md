## Combine data from multiple PD's to the "all" table
_Last edited 8/15/2017_

Perform the following sql command in carto
1. open the all_2010_2015_by_neighborhoods (and regions)
1. switch to sql mode

### neighborhoods
```sql
UPDATE all_2010_2015_by_neighborhoods a

SET 
_sex_m = lapd._sex_m + lasd._sex_m, 
_sex_f = lapd._sex_f + lasd._sex_f, 
_race_w = lapd._race_w + lasd._race_w, 
_race_p = lapd._race_p + lasd._race_p, 
_race_o2 = lapd._race_o2 + lasd._race_o2, 
_race_o = lapd._race_o + lasd._race_o, 
_race_j = lapd._race_j + lasd._race_j, 
_race_i = lapd._race_i + lasd._race_i, 
_race_h = lapd._race_h + lasd._race_h, 
_race_f = lapd._race_f + lasd._race_f, 
_race_c = lapd._race_c + lasd._race_c, 
_race_b = lapd._race_b + lasd._race_b, 
_cost_old = lapd._cost_old + lasd._cost_old, 
/* 

	_charges doesn't exist for LAPD

_charge_o = lapd._charge_o + lasd._charge_o, 
_charge_m = lapd._charge_m + lasd._charge_m, 
_charge_i = lapd._charge_i + lasd._charge_i, 
_charge_f = lapd._charge_f + lasd._charge_f, 
_charge_d = lapd._charge_d + lasd._charge_d, 

*/

_bookings = lapd._bookings + lasd._bookings, 

/*
	these don't exist in LAPD either

_cost_lapd = lapd._cost_lapd + lasd._cost_lapd, 
_bookings2 = lapd._bookings2 + lasd._bookings2, 

*/

_cost = lapd._cost + lasd._cost, 
_jaildays = lapd._jaildays + lasd._jaildays

FROM 
lapd_2010_2015_by_neighborhoods lapd,
lasd_2010_2015_by_neighborhoods lasd

WHERE a.slug = lapd.slug AND a.slug = lasd.slug
```
### regions
```sql
UPDATE all_2010_2015_by_regions a

SET 
_race_o2 = lapd._race_o2 + lasd._race_o2,
_bookings = lapd._bookings + lasd._bookings,
_jaildays = lapd._jaildays + lasd._jaildays,
_race_b = lapd._race_b + lasd._race_b,
_race_w = lapd._race_w + lasd._race_w,
_race_h = lapd._race_h + lasd._race_h,
_sex_f = lapd._sex_f + lasd._sex_f,
_sex_m = lapd._sex_m + lasd._sex_m,
_cost = lapd._cost + lasd._cost

FROM 
lapd_2010_2015_by_regions lapd,
lasd_2010_2015_by_regions lasd

WHERE a.region = lapd.region AND a.region = lasd.region
```

## Spatial join to add region slug to booking tables
```sql
UPDATE lapd_2010_2015_bookings a 
SET region = b.region from lapd_2010_2015_by_regions b 
WHERE ST_contains(b.the_geom,a.the_geom)
```

## Spatial join to add neighborhood slug to bookings data
```sql
	SELECT 
	b.cartodb_id,
	b.the_geom,
	b.fips_1,
	b.zipcode,
	b.weight,
	b.objectid,
	b.height,
	b._jaildays,
	b.arrest_age,
	b.total_bail,
	b.status,
	b.state,
	b.sex,
	b.release_re,
	b.release_da,
	b.reason_des,
	b.race,
	b.parse_1,
	b.occupation,
	b.loc_desc,
	b.housing_lo,
	b.hair_color,
	b.eyes_color,
	b.date_of_bi,
	b.city,
	b.charge_lev,
	b.charge_des,
	b.booking_lo,
	b.arrestchar,
	b.agency_des,
	b.booking_number,
	b.long,
	b.lat,
	b._sex_m,
	b._sex_f,
	b._race_w,
	b._race_p,
	b._race_o,
	b._race_j,
	b._race_i,
	b._race_h,
	b._race_f,
	b._race_c,
	b._race_b,
	b._charge_o,
	b._charge_m,
	b._charge_i,
	b._charge_f,
	b._charge_d,
	b.arrest_date,
	b.the_geom_webmercator,
	n.slug,
	n.name

	FROM lasd_2010_2015_bookings as b, la_county_neighborhood_v5 as n 
	WHERE ST_Intersects(b.the_geom, n.the_geom) 
```
## Add summarized data to neighborhoods
```sql
	SELECT 
	sum(b._jaildays) as _jaildays,
	sum(b._sex_m) as _sex_m,
	sum(b._sex_f) as _sex_f,
	sum(b._race_w) as _race_w,
	sum(b._race_p) as _race_p,
	sum(b._race_o) as _race_o,
	sum(b._race_j) as _race_j,
	sum(b._race_i) as _race_i,
	sum(b._race_h) as _race_h,
	sum(b._race_f) as _race_f,
	sum(b._race_c) as _race_c,
	sum(b._race_b) as _race_b,
	sum(b._charge_o) as _charge_o,
	sum(b._charge_m) as _charge_m,
	sum(b._charge_i) as _charge_i,
	sum(b._charge_f) as _charge_f,
	sum(b._charge_d) as _charge_d,
	sum(b._cost) as _cost,
	slug

	FROM lasd_2010_2015_bookings as b
	WHERE _jaildays < 1825 /* 5 years */
	GROUP BY b.slug
```