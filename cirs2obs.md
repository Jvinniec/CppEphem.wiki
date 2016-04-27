#cirs2obs#
Converts from CIRS coordinates (Earth centric RA,Dec) to observed coordinates (Altitude, Zenith angle). Altitude angle is also printed for those who prefer 'Altitude' over 'Zenith angle'. The 'apparent' RA,Dec coordinates (resulting from atmospheric affects on the light being observed) is also provided.
###Options###
REQUIRED OPTIONS

| Long form |short|Description|
| ----------- |:---:| ------------------------------ |
| --longitude | -X | Observer longitude (degrees, East-positive) |
| --latitude  | -Y | Observer latitude (degrees)  |
| --ra        | -R | Right Ascension (degrees)    |
| --dec       | -D | Declination (degrees)        |

ADDITIONAL OPTIONS:

| Long form |short|Description|
| ------------- |:---:| ------------------------------ |
| --help,       | -h | Prints help text
| --juliandate, | -j | Julian Date for query (default is current time)
| --elevation   | -e | Observer elevation (meters above sea-level, default=0.000000)
| --humidity    | -r | Observer's relative humidity (0-1, default=0.000000)
| --pressure,   | -p | Observer's atmospheric pressure (hPa, default=1013.250000)
| --temperature,| -t | Observer's temperature (degrees Celsius, default=15.050000)
| --wavelength, | -w | Wavelength of light being observed (micrometers, default=0.5)
| --xpolar,     | -x | x-polar motion (default=0, best to leave alone)
| --ypolar,     | -y | y-polar motion (default=0, best to leave alone)

###Example###
The following is an example for getting the observed position of the Crab nebula as observed in Times Square in New York City:  
**Input**
```
cirs2obs -R 83.6333 -D 22.0145 -X -73.9851 -Y 40.7589
```
or 
```
cirs2obs --ra 83.6333 --dec 22.0145 --longitude -73.9851 --latitude 40.7589
```
**Output**
```
******************************************
* Results of CIRS -> Observed conversion *
******************************************
Observed Coordinates (output)
    Azimuth        : 71.561007 degrees
    Zenith         : +77.396850 degrees
    Altitude       : +12.603150 degrees
CIRS Coordinates (input)
    Right Ascension: 83.633300 degrees
    Declination    : +22.014500 degrees
    Julian Date    : 2457506.081898
Apparent CIRS Coordinates
    Right Ascension: 83.516690
    Declination    : +22.102506
    Hour Angle     : -92.242269
Observer Info
    Longitude      : -73.985100 deg
    Latitude       : +40.758900 deg
    Elevation      : 0.000000 meters
    Pressure       : 1013.250000 hPa
    Temperature    : 15.050000 Celsius
    Relative Humid.: 0.000000
```