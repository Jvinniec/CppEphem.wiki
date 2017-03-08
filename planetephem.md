#Overview
This page outlines the executable [planetephem](http://jvinniec.github.io/CppEphem/documentation/html/planetephem_8cpp.html) that provides the ephemeris for a planet over a user specified time interval.

###Usage
USAGE: `planetephem [options]`

###Description
Returns the RA,Dec and observed Az,Alt coordinates for a given planet for a 
given observer. 

###AVAILABLE OPTIONS:
| Short   | LongOption  | Type  | Default    | Desciption 
|-------  |-------------|-------|------------|------------
|  -h     |--help       |<none> | <none>     | Prints out this help information. 
|  -d     |--duration   |double | 1440.000000| Duration for printing out results (in minutes). Results will be printed from 'startJD' to 'startJD + duration'. Default is for one 24 hour period 
|  -e     |--elevation  |double |0.000000    | Observer elevation (meters above sea level) 
|  -a     |--latitude   |double |0.000000    | Observer geographic latitude (degrees) 
|  -l     |--longitude  |double |0.000000    | Observer geographic longitude (degrees, east positive) 
|  -t     |--startJD    |double |current time| Starting time as a Julian date. Default will be the current Julian date 
|  -s     |--step       |double |30.000000   | Number of minutes between each line of the print out.
|  -p     |--planet     |int    |0           | Planet number (1=Mercury, 2=Venus, 4=Mars, 5=Jupiter, 6=Saturn, 7=Uranus, 8=Neptune) 

Note: Type `planetephem -h` for a full description of options in your version.