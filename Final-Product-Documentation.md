# Items to include

* MOPITT time conversion function needs to be periodically updated to include future leap seconds. Function will cause program to fail if it attempts to convert a time value using an out-of-date conversion value.
* MOPITT track count value comes from the subsetted size of the dataset
* BF program MUST be run using HDF5 version 1.10.0, not any earlier version. Later versions may or may not be okay. Using an earlier HDF5 version will cause some HDF function calls to return unexpected values.
* CERES geolocation values converted to latitude and longitude
* If BF fails to open a file, it skips the entire granule (except for CERES. CERES will simply skip whatever camera failed to open).
* You cannot assume that CERES FM1 and FM2 cameras will always be paired together. There may be instances where only one or the other are present.

* ORBITS 995 (start of mission) through 85302 (end of 2015) included in first initial processing