#mjd2cal#
Converts from modified Julian date to Gregorian calendar date (year, month, day). Note that the gregorian calendar date is in UTC time.

See [[cal2mjd]] for the reverse conversion.

###USAGE###
```
mjd2jd <modified julian date> <return format ID>
```
RETURNED: Gregorian calendar date in one of two formats:
   Format ID = 0 : YYYYMMDD.<date fraction>
   Format ID = 1 : YYYY MM DD.<day fraction>

###Example###
The following is an example for getting the Gregorian calendar date with a given modified Julian date associated with a given calendar date of July 4, 2016 at 4:48 am UTC:  
**Input**
```
mjd2cal 57573.2
```
or
```
mjd2cal 57573.2 0
```
**Output**
```
20160704.200000
```
**Input** 
```
mjd2cal 57573.2 1
```
**Output**
```
2016 07 4.2000
```