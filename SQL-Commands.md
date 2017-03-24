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