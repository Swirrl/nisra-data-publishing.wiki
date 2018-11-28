The currently deployed example of the configuration file is [here](https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/table2qb-columns.csv)

The settings in this file tell the system how to convert entries in the table2qb CSV input file into RDF.  Generally this involves defining a simple template for how values in the CSV file are converted into a URI.

Currently, changes in this file must be deployed by Swirrl on behalf of NISRA.  (This is a quick and simple process but requires direct access to the server).  A 'self-service' approach to editing the file is in preparation.

The table2qb pipeline is configured with a CSV file (e.g. `columns.csv`) describing the components it can expect to find in the observation data file. The location of this file is specified with the `--column-config` parameter.

This CSV file should have the following columns:

- `title` - a human readable title for a component, that is used as a column header in the observations input file. Each row of the configuration file (and hence each column of an observations file) must have a different title.
- `name` - a machine-readable identifier used in uri templates. Each row of the configuration file (and hence each column of an observations file) must have a different title.
- `component_attachment` - how the component defined by this row of the configuration file should be attached to the Data Structure Definition (i.e. one of `qb:dimension`, `qb:attribute`, `qb:measure`, or just a blank cell if the configuration file row is defining the value of the observation).
- `property_template` - the predicate used to attach the (cell) values to the observations.  This can either be a full URI, or it can be a URI template, where the `name` of any item in the configuration file can be inserted inside {} to indicate which column of the pipeline input file should be used to provide a value.
- `value_template` - the URI template applied to the cell values. The argument inside the {} should match the corresponding value of the `name` column.
- `datatype` - how the cell value should be parsed (typically `string` for everything except the value column which will be `number`)
- `value-transformation` - possible values here are: `slugize`, `unitize` or blank. `slugize` converts column values into URI components, e.g. `(slugize "Some column value")` is `some-column-value`. `unitize` works similarly to `slugize` and in addition also translates literal `£` into `GBP`, e.g. `(unitize "£ 100")` is `gpb-100`. Other unit-related special cases will be added to `unitize` in future.

The configuration file should contain one row for each dimension, measure and attribute used in any input file. 
