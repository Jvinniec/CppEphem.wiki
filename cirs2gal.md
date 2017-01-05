#cirs2gal#
Converts from CIRS coordinates (Earth centric RA,Dec) to Galactic coordinates (longitude, latitude). The 'apparent' RA,Dec coordinates (resulting from atmospheric affects on the light being observed) is also provided.
###Usage###
Called from the command line via:
```
cirs2gal [options]
```
###Options###
REQUIRED OPTIONS

| Long form |short|Description|
| ----------- |:---:| ------------------------------ |
| --ra      | -R | Right Ascension (degrees) |
| --dec      | -D | Declination (degrees)  |

ADDITIONAL OPTIONS:

| Long form |short|Description|
| ------------- |:---:| ------------------------------ |
| --help        | -h | Prints help text
| --juliandate  | -j | Julian Date for query (default=2451545.000000)

###Example###
The following is an example for getting the Galactic coordinates of the Crab nebula:  
**Input**
```
cirs2gal -R 83.6333 -D 22.0145
```
or 
```
cirs2gal --ra 83.6333 --dec 22.0145
```
**Output**
```
******************************************
* Results of CIRS -> Galactic conversion *
******************************************
Galactic Coordinates (output)
    Galactic Lon.: 184.551756 degrees
    Galactic Lat.: -5.790391 degrees
CIRS Coordinates (input)
    Right Ascension: 83.633300 degrees
    Declination    : +22.014500 degrees
    Julian Date    : 2451545.000000
```