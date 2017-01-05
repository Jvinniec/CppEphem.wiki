#gal2cirs#
Converts from Galactic coordinates (longitude, latitude) to CIRS coordinates (Earth centric RA,Dec).

###Usage###
Called from the command line via:
```
gal2cirs [options]
```
###Options###
REQUIRED OPTIONS

| Long form |short|Description|
| ----------- |:---:| ------------------------------ |
| --glon      | -L | Galactic longitude (degrees) |
| --glat      | -B | Galactic latitude (degrees)  |

ADDITIONAL OPTIONS:

| Long form |short|Description|
| ------------- |:---:| ------------------------------ |
| --help        | -h | Prints help text
| --juliandate  | -j | Julian Date for query (default=2451545.000000)

###Example###
The following is an example for getting the Galactic coordinates of the Crab nebula:  
**Input**
```
gal2cirs -L 184.551756 -B -5.790391
```
or 
```
gal2cirs --glon 184.551756 --glat -5.790391
```
**Output**
```
******************************************
* Results of Galactic -> CIRS conversion *
******************************************
CIRS Coordinates (output)
    Right Ascension: 83.633300 degrees
    Declination    : +22.014500 degrees
Galactic Coordinates (input)
    Galactic Lon.  : 184.551756 degrees
    Galactic Lat.  : -5.790391 degrees
    Julian Date    : 2451545.000000
```