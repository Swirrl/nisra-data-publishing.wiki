IN PROGRESS...

A single _Components_ file is used to describe the set of dimensions, measures and attributes used across the whole collection of datasets.

We use _component_ as a generic term in the RDF data cube model, to cover the different kinds of properties used to define a statistical observation: namely _dimensions_, _measures_ and _attributes_.

Some basic information about each component is defined in a CSV file with a specific structure.  You can then load this into PublishMyData via a pipeline, that converts the contents of the CSV file into the required RDF representation.

The pipeline puts the output into a _vocabulary_ called 'Components Ontology'.  This can be accessed in the `Vocabularies` menu item in the `Tools` menu, available in the Data section of the site.

The current version of the components ontology is [here](http://linked.nisra.gov.uk/resource?uri=http%3A%2F%2Flinked.nisra.gov.uk%2Fdef%2Fontology%2Fcomponents).


 
A simple example components CSV file can be seen at:

https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/population-by-age-and-gender/components.csv

The components file is in CSV format and always has the same four columns, with headers:

`Label,Description,Component Type,Codelist`

These columns should contain the following information:

* Label: this text will be used in the user interface to describe the component.  Also, it will be used as the basis of the URI for the component. For a dimension, the URI consists of a prefix `http://linked.nisra.gov.uk/def/dimension/` followed by the label converted to lower case and with any spaces or punctuation replaced by hyphens.  (For a measure or attribute the `/dimension/` part of the URI is `/measure/` or `/attribute/` instead.
* Description: a text explanation of what the component means
* Component Type: the value must be one of `Dimension`, `Measure`, `Attribute`
* Codelist: only required in cases where the value of Component Type is `Dimension`. The value should be the URI of a codelist that describes the possible values of the dimension.  See [[Codelists]] for instructions on how to create those.  The URI will typically be of the form `http://linked.nisra.gov.uk/def/concept-scheme/[...something...]`

...how you use this pipeline in the admin tool...
....append or replace?

Explain relation to the table2qb config file