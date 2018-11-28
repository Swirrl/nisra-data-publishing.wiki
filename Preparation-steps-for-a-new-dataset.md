The example described in [[Example input - population by age and gender]] relied on two codelists and a set of component definitions that had been prepared in advance.  This page explains the steps to go through when preparing a new dataset with new codelists.

After some experience, this process becomes reasonably straightforward, but there are a number of interacting aspects, so always feel free to contact Swirrl for advice.

The steps to follow for a new dataset are:

### Dimensions

* what are the dimensions of this dataset?
* what is the measure property?
* are these dimensions and measures already defined in the Components ontology?
** if not, update the components ontology to add them.  Also add a new row in the [[Table2qb configuration file]]. (In the short term, contact Swirrl to apply those updates to the server.  This is a 1 minute job.)
* Create an input file in the one-observation-per-row format described in [[Example input - population by age and gender]] removing any redundant columns, for example geographic area names. Ensure there is a Measure_Type column

### Dimension values

* geography codes
* time periods
* other codelists
