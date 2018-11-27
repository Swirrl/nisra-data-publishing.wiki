This file, in this github repository, has been prepared to work with table2qb.  

https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/population-by-age-and-gender/northern-ireland-by-single-year-of-age-and-gender-mid-1971-to-mid-2017.csv

It is derived from the dataset published at https://www.opendatani.gov.uk/dataset/population-estimates-for-northern-ireland/resource/bf80a212-7b2b-4548-9e7e-ceb5b6344980

A few simple changes were made to the original CSV file:

* the Geo_name column was removed - because this is redundant when we have the Geo_code column, as the information about each geographical area has separately been set up in linked.nisra.gov.uk (and is viewable in the Atlas section of the site).
* An extra column has been added, with header Measure_Type, with all values in the column set to `Count`.  This is an aspect of the approach that PublishMyData takes to data cubes.  To allow for datasets that include observations with different measures, it always includes a 'measure type dimension', where the measure is explicitly set.  In this example, this is somewhat redundant because all observations have the same measure, but this is not always the case. 
* The column header of the year column has been changed to `Year` from `Mid_Year_Ending`.  This could be something to consider in more detail.  It makes the Year column header and associated time intervals more easily applicable to a wide range of datasets, but it could be argued that the fact that these estimates are mid-year estimates is significant and could be reflected in the values in the time column.  For now we have assumed that that aspect of the data would be documented in the dataset metadata.

Each column of the table corresponds to a statistical dimension or measure of each observation.  (You can also have columns for attributes, such as units or data markers, but there are no attributes in this example).

The values of the cells correspond to the value of a dimension column - in which case the string entry in the cell is transformed into a URI by the table2qb code, based on configuration entries in the [[Table2qb configuration file]].  The values of a measure column (in this case `Population_Estimates` should be numerical and become the numerical value of the corresponding observation.

For a complete representation of the data, and for it to be displayed correctly in the PublishMyData user interface, each dimension column header should correspond to an entry in the [[Components]] vocabulary.  This provides the information needed to create a correct Linked Data description of that dimension.

The Geo_Code column and the Year column are mapped to standard commonly used and pre-defined dimension: 'refArea' and 'refPeriod' respectively, so they do not need to be included in the Components vocabulary.

All possible values of the cells in a particular dimension column should be defined in a corresponding codelist - see [[Codelists]] for more detail.  In this example, we have a codelist for Gender and one for Single Year of Age.

Again the geography and time dimensions get special treatment.  The values of the geography dimension should correspond to codes defined in the Atlas section of the site.  The values of the time (refPeriod) dimension should correspond to an entry in the [Time Intervals](http://linked.nisra.gov.uk/data/time-intervals) dataset.  At the time of writing that only includes whole calendar years. If other time periods are required, eg quarters or months or government years etc, then extra entries will be needed in that dataset.