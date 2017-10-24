# Goal

  Give 99.999% confidence to data users that all input files are processed properly to output files.

# Introduction

  Data validation is very important step in data production. How can you tell whether the final data product is processed correctly without missing data? There are several ways to ensure that the contents of input files are migrated successfully to output files. 

* Sum of input file sizes vs. Output file size: they should be linearly proportional
* Processing error logs: any error message indicates that something went wrong. 

  The final product should be interoperable with netCDF. Thus, the following validation will be also helpful to ensure data interoperability. 

* Comparison of ncdump and h5dump: Both tools should report similar output.
 