IN PROGRESS:

Each statistical dimension has a set of possible values, typically a classification scheme of some form.  Each of these values should have an identifier and a label.  The set of possible values is held in a _codelist_.  In PublishMyData this is represented as a _concept scheme_ following the [Simple Knowledge Organization System](https://www.w3.org/2004/02/skos/), a W3C standard.

To create a codelist, you need a CSV file that matches the following simple template.  For an example of this, see the existing file for the [Gender codelist](https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/population-by-age-and-gender/gender.csv). 

The file should have three columns, with the following headings:

`Label,Notation,Parent Notation`

The file should have one row for each code in the list.  The values of the cells in each column should be as follows:

* Label: a text label for the code.  This should indicate to a user of the data what the code refers to.  It should ideally be relatively short.  
* Notation: this is the basis of the identifier for the code.  (The word 'notation' is part of SKOS terminology). The notation is used to generate the URI for the code by appending it to a prefix, so the notation must be unique within this codelist file: i.e. all rows in the file must have different notations.  The value for notation should be a string with no spaces and only containing characters that are allowed in URIs.  If any punctuation is required, it's best to stick to hyphens and underscores.
* Parent Notation: this column is optional and can be used to define hierarchical concept schemes.  If present, the value in this column must correspond to the `Notation` of one of the other codes in the list.

There should be one PublishMyData vocabulary for each codelist.

To create a codelist in PublishMyData, follow these steps:

* Edit the CSV file to contain the required information, as described above
* If you are uploading a replacement for an existing codelist, for find and delete the old version:
** From the `Tools` menu, choose `Vocabularies` then click on the codelist to be deleted (which will appear in the Concept Schemes section of the page).
** In the `Edit` tab, click on `Delete Concept Scheme`.  This will get rid of the current version of the codelist (in the draft only at this point - it won't change anything on the live site until it is published)

* To create a new codelist: in the `Tools` menu, choose `Pipelines`.  You will see a list of three available pipelines 
* Click on the blue `Run pipeline` button next to the 'Codelist' entry
* In the `Codelist CSV` section, click where it says `No file chosen` and select the CSV file prepared earlier
* Enter a name for the codelist where it says 'Codelist name'.  This can be anything but should ideally be short and self-explanatory
* In the `Graph URI` section enter an identifier for the graph (essentially just a named storage 'bucket' for this chunk of data).  That can in principle be anything, as long as it is unique, though by convention we typically use `http://linked.nisra.gov.uk/graph/vocab/[code-list-name]` where the `code-list-name` is a version of the name with lower case letters and hyphens instead of any spaces.
* Click on `Run Pipeline` - after a short period of seeing the 'Working' message, you should see the newly created codelist.  (Due to a minor bug due to be fixed soon, the codes in the list do not appear on the web page describing the codelist, but you can see the members and other details by going to the API tab).

When ready, you can publish the draft as described elsewhere.

See [[Table2qb configuration file]] for an explanation of how this relates to the contents of the main data input file.
 