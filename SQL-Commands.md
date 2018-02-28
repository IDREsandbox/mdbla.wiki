## Combine data from multiple PD's to the "all" table
_Last edited 8/15/2017_

Perform the following sql command in carto
1. open the all_2010_2015_by_neighborhoods (and regions)
1. switch to sql mode

### neighborhoods
```sql
UPDATE all_2010_2015_by_neighborhoods a

SET 
_sex_m = lapd._sex_m + lasd._sex_m + lbpd._sex_m, 
_sex_f = lapd._sex_f + lasd._sex_f + lbpd._sex_f, 
_race_w = lapd._race_w + lasd._race_w + lbpd._race_w, 
_race_o2 = lapd._race_o2 + lasd._race_o2 + lbpd._race_o2, 
_race_h = lapd._race_h + lasd._race_h + lbpd._race_h, 
_race_b = lapd._race_b + lasd._race_b + lbpd._race_b, 
_bookings = lapd._bookings + lasd._bookings + lbpd._bookings, 
_cost = lapd._cost + lasd._cost + lbpd._cost, 
_jaildays = lapd._jaildays + lasd._jaildays + lbpd._jaildays

FROM 
lbpd_2010_2015_by_neighborhoods lbpd,
lapd_2010_2015_by_neighborhoods lapd,
lasd_2010_2015_by_neighborhoods lasd

WHERE a.slug = lapd.slug AND a.slug = lasd.slug AND a.slug = lbpd.slug
```
### regions
```sql
UPDATE all_2010_2015_by_regions a

SET 
_race_o2 = lapd._race_o2 + lasd._race_o2 + lbpd._race_o,
_bookings = lapd._bookings + lasd._bookings + lbpd._bookings,
_jaildays = lapd._jaildays + lasd._jaildays + lbpd._jaildays,
_race_b = lapd._race_b + lasd._race_b + lbpd._race_b,
_race_w = lapd._race_w + lasd._race_w + lbpd._race_w,
_race_h = lapd._race_h + lasd._race_h + lbpd._race_h,
_sex_f = lapd._sex_f + lasd._sex_f + lbpd._sex_f,
_sex_m = lapd._sex_m + lasd._sex_m + lbpd._sex_m,
_cost = lapd._cost + lasd._cost + lbpd._cost

FROM 
lapd_2010_2015_by_regions lapd,
lbpd_2010_2015_by_regions lbpd,
lasd_2010_2015_by_regions lasd

WHERE a.region = lapd.region AND a.region = lasd.region AND a.region = lbpd.region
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
## Adding Binary Columns to bookings arrests
```sql
-- updating lasd data with binary columns
update lasd_2012_2016_shp set "_race_o2" = 1 where race not IN ('W','H','B');
update lasd_2012_2016_shp set "_race_o2" = 0 where race IN ('W','H','B');
update lasd_2012_2016_shp set "_race_b" = 1 where race = 'B';
update lasd_2012_2016_shp set "_race_b" = 0 where NOT race = 'B';
update lasd_2012_2016_shp set "_race_w" = 1 where  race = 'W';
update lasd_2012_2016_shp set "_race_w" = 0 where not race = 'W';
update lasd_2012_2016_shp set "_race_h" = 1 where race ='H';
update lasd_2012_2016_shp set "_race_h" = 0 where not race = 'H';
update lasd_2012_2016_shp set "_race_m" = 1  where "_sex_m" = 'M';
update lasd_2012_2016_shp set "_race__m" = 0  where not "_sex_m" = 'M';
update lasd_2012_2016_shp set "_race_f" = 1  where  "_sex_f" = 'F');
update lasd_2012_2016_shp set "_race_f" = 0 where not "_sex_f" = 'F';
update lasd_2012_2016_shp set "_charge_f" = 1  where charge_lev = 'F';
update lasd_2012_2016_shp set "_charge_m" = 1  where charge_lev = 'M';
update lasd_2012_2016_shp set "_charge_o" = 1  where charge_lev = 'O';
update lasd_2012_2016_shp set "_charge_f" = 0  where not charge_lev = 'F';
update lasd_2012_2016_shp set "_charge_m" = 0  where not charge_lev = 'M';
update lasd_2012_2016_shp set "_charge_o" = 0  where not charge_lev = 'O'
```
 Summarizing Data by Neighborhoods
```sql
 update lapd_2012_2016_by_neighborhoods lapd_n
set 
    "_bookings" = pra._bookings_sum,
    "_sex_m" = pra._sex_m_sum,
    "_sex_f" = pra._sex_f_sum,
    "_race_b" = pra._race_b_sum,
    "_race_h" = pra._race_h_sum,
    "_race_w" = pra._race_w_sum,
    "_race_o2" = pra._race_o2_sum,
    "_jaildays" = pra._jaildays_sum,
   -- "_cost" = pra._cost_sum,
    "_charge_f" = pra._charge_f_sum,
    "_charge_m" = pra._charge_m_sum,
    "_charge_o" = pra._charge_o_sum
from
(
    select     slug, 
            count(*) _bookings_sum,
            sum("_sex_m") _sex_m_sum,
            sum("_sex_f") _sex_f_sum,
            sum("_race_b") _race_b_sum,
            sum("_race_h") _race_h_sum,
            sum("_race_w") _race_w_sum,
            sum("_race_o2") _race_o2_sum,
            sum("_jaildays") _jaildays_sum,
           -- sum("_cost") _cost_sum,
            sum("_charge_f") _charge_f_sum,
            sum("_charge_m") _charge_m_sum,
            sum("_charge_o") _charge_o_sum
    from lapd_pra3_shp
    group by slug
) pra
where lapd_n.slug = pra.slug;