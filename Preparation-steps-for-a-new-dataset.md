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

* geography codes: linked.nisra.gov.uk currently has definitions for Northern Ireland itself, local government districts, census output areas, super output areas and small areas.  If a dataset needs to refer to other geographical areas, then these should be added to the system. Swirrl can assist with that.
* time periods: at present, only calendar years from 1971 to 2018 are stored in the system.  If other time intervals are referred to in the dataset, then they should be defined.  Again Swirrl can assist and/or provide tools for the NISRA team to manage this themselves.
* other codelists: for any other dimension, if a suitable codelist is not already in the system, then you need to create one (or extend an existing one) as described in [[Codelists]].  The objective is that, where they are applicable, existing codelists should be re-used in new datasets.
