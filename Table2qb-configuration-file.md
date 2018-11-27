The currently deployed example of the configuration file is [here](https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/table2qb-columns.csv)

The settings in this file tell the system how to convert entries in the table2qb CSV input file into RDF.  Generally this involves defining a simple template for how values in the CSV file are converted into a URI.

Currently, changes in this file must be deployed by Swirrl on behalf of NISRA.  (This is a quick and simple process but requires direct access to the server).  A 'self-service' approach to editing the file is in preparation.

TO DO: explain the structure of this file