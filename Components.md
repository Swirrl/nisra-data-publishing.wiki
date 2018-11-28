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
* Codelist: only required in cases where the value of Component Type is `Dimension`. The value should be the URI of a codelist that describes the possible values of the dimension.  See [[Codelists]] for instructions on how to create and manage those.  The URI will typically be of the form `http://linked.nisra.gov.uk/def/concept-scheme/[...something...]`

To load the components file to PublishMyData, first create or choose a suitable draft (see [[Working with drafts]]).  As only one components vocabulary is needed, and it already exists, the options are to replace it or add to it.

Our recommended process is to maintain a single components CSV file offline. When changes are required, go through the following steps:

* Edit the CSV file to contain the required information, as described above, noting that it should contain entries for all the statistical datasets in the system
* From the `Tools` menu, choose `Vocabularies` then click on `Components ontology`.
* In the `Edit` tab, click on `Delete ontology`.  This will get rid of the current version of the ontology (in the draft only at this point - it won't change anything on the live site until it is published)
* Then create the replacement version: in the `Tools` menu, choose `Pipelines`.  You will see a list of three available pipelines 
* Click on the blue `Run pipeline` button next to the 'Components' entry
* In the `Components CSV` section, click where it says `No file chosen` and select the CSV file prepared earlier
* In the `Graph URI` section enter an identifier for the graph (essentially just a named storage 'bucket' for this chunk of data).  That can in principle be anything, though by convention we typically use `http://linked.nisra.gov.uk/graph/vocab/components` for the components ontology
* Click on `Run Pipeline` - after a short period of seeing the 'Working' message, you should see the newly created set of components.  You can click on each item in the list and look in the API tab to see the detailed definition

When ready, you can publish the draft as described elsewhere.


See [[Table2qb configuration file]] for an explanation of how this relates to the contents of the main data input file.