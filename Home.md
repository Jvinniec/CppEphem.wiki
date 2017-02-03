#CppEphem#
Below are some links to the various classes in this project:
* [CEBody](http://jvinniec.github.io/CppEphem/documentation/html/classCEBody.html)
* [CECoordinates](http://jvinniec.github.io/CppEphem/documentation/html/classCECoordinates.html)
* [CEDate](http://jvinniec.github.io/CppEphem/documentation/html/classCEDate.html)
* [CEObserver](http://jvinniec.github.io/CppEphem/documentation/html/classCEObserver.html)
* [CEPlanet](http://jvinniec.github.io/CppEphem/documentation/html/classCEPlanet.html)
* [CETime](http://jvinniec.github.io/CppEphem/documentation/html/classCETime.html)

Here are some descriptive links for the various executables that can be run from the command line included in this package:
* Date conversion routines
  - [[cal2jd]]: Gregorian calendar to Julian date
  - [[cal2mjd]]: Gregorian calendar to modified Julian date
  - [[jd2cal]]: Julian date to Gregorian calendar date
  - [[jd2mjd]]: Julian date to modified Julian date
  - [[mjd2cal]]: Modified Julian date to Gregorian calendar date
  - [[mjd2jd]]: Modified Julian date to Julian date
* Coordinate conversion routines (all angles are expected in degrees)
  - [[cirs2obs]]: CIRS to Observed coordinates
  - [[cirs2gal]]: CIRS to Galactic coordinates
  - [[gal2cirs]]: Galactic to CIRS coordinates
  - [[gal2obs]]: Galactic to Observed coordinates
  - [[obs2cirs]]: Observed to CIRS (earth centric) coordinates
  - [[obs2icrs]]: Observed to ICRS (solar system barycenter) coordinates
  - [[obs2gal]]: Observed to Galactic coordinates
* Planet positions
  - [[planetephem]]: Prints RA,Dec and Az,Alt coordinates for a planet from user specified values.
  - [[planetpositions]]: Current planet positions for a given observer (requires ncurses).