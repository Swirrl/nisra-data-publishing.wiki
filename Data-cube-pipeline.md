To add data to a statistical dataset using the Data cube pipeline, first navigate to the dataset you want to edit (or create it first if it does not yet exist - see [[Creating a dataset and loading data]]).

In the top section of the page, headed 'Input CSV' click where it says 'No file chosen' - that opens a file selector menu where you can choose a file from your local file system.

That file needs to follow a specific template for the pipeline to work.  Also the contents of the file need to be coordinate with definition of the statistical [[Components]] and [[Codelists]], as well as the main [[Table2qb configuration file]]. 

As an example, you can upload the [population by age and gender](https://github.com/Swirrl/nisra-data-publishing/blob/master/examples/population-by-age-and-gender/northern-ireland-by-single-year-of-age-and-gender-mid-1971-to-mid-2017.csv) file stored in this repository.  This file is associated with the [Gender](http://linked.nisra.gov.uk/resource?uri=http%3A%2F%2Flinked.nisra.gov.uk%2Fdef%2Fconcept-scheme%2Fgender) and [Single year of age](http://linked.nisra.gov.uk/resource?uri=http%3A%2F%2Flinked.nisra.gov.uk%2Fdef%2Fconcept-scheme%2Fsingle-year-of-age) vocabularies that have already been defined. (Look on the API tab of those vocabularies to see a list of all the members of the codelist).

Select the file then click on `Run pipeline`. After a minute or two the summary page of your current draft should appear, showing a 'Pipeline succeeded' message. This page will link to the dataset that has just been updated.  If you follow that link, the dataset page should list the dimensions and dimension values of the dataset that has just been loaded.

See [[Example input - population by age and gender]] for a detailed explanation of the required structure.

The idea for overall management of the statistical data is that the components and codelists needed for the overall collection are managed as a separate activity, looking for opportunities to re-use codelists where possible.  So for the first few datasets to be added, or for a new collection of data on a particular theme then there will be new components and codelists to define before the data itself is loaded.  But as time goes on, it will often be the case that the necessary components and codelists are already there and can simply be referred to in the main data contents.