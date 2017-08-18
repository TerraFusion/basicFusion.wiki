* Generation times:  
    - ~30 minutes for no compression
    - ~45 minutes with HDF compression and chunking
* Approximate dataset sizes:
    - 1 granule uncompressed: 20GB to 120GB
    - 1 granule compressed: 20GB to 75GB
    - 1 Year uncompressed BF output (2013): 196.85 TB
    - 1 year compressed BF output (2013, compression level 1): 180 TB
    - 1 year BF input (2013): 54 TB
* Tarring time for 1 year BF input: ~ 7 Days
* Untarring time for 1 year BF input: ~ 7 Days
* Ratio of output file size to input for one orbit: For orbit 69400, input files total 13.3 GB. Output is 41.5 GB. Ratio: **41.5 / 13.3 = 3.12.** NOTE That this ratio is subject to change from orbit to orbit due to subsetting and/or possibly corrupt files.