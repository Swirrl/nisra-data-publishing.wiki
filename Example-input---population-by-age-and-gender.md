This file, in this github repository, has been prepared to work with table2qb.  

https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/population-by-age-and-gender/northern-ireland-by-single-year-of-age-and-gender-mid-1971-to-mid-2017.csv

It is derived from the dataset published at https://www.opendatani.gov.uk/dataset/population-estimates-for-northern-ireland/resource/bf80a212-7b2b-4548-9e7e-ceb5b6344980

A few simple changes were made to the original CSV file:

* the Geo_name column was removed - because this is redundant when we have the Geo_code column, as the information about each geographical area has separately been set up in linked.nisra.gov.uk (and is viewable in the Atlas section of the site).
* An extra column has been added, with header Measure_Type, with all values in the column set to `Count`.  This is an aspect of the approach that PublishMyData takes to data cubes.  To allow for datasets that include observations with different measures, it always includes a 'measure type dimension', where the measure is explicitly set.  In this example, this is somewhat redundant because all observations have the same measure, but this is not always the case. 
* The column header of the year column has been changed to `Year` from `Mid_Year_Ending`.  This could be something to consider in more detail.  It makes the Year column header and associated time intervals more easily applicable to a wide range of datasets, but it could be argued that the fact that these estimates are mid-year estimates is significant and could be reflected in the values in the time column.  For now we have assumed that that aspect of the data would be documented in the dataset metadata.

