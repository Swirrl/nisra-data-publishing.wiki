Go to the `Tools` menu and click on `New dataset`.

This opens a form where you can enter the dataset metadata.  It is compulsory for the dataset to have a _Title_ and a _URI_ (the unique identifier of the dataset).  When you type something into the Title box, the system automatically suggests a URI for you, based on the title.  You can change the URI from the suggested value if you want, though it should always start with `http://linked.nisra.gov.uk/data/`.  Once the dataset has first been saved, you can't change the URI again.  (If you decide you want a different URI you have to delete this dataset and create a new one with the identifier you want).

All the other metadata items are optional, though it is good practice to be as thorough as possible here.  You can create the dataset then come back later to update the metadata. Some items have default values pre-entered (which can be changed).

The dataset can be associated with a _theme_ which helps users find datasets by browsing.  The list of themes has been pre-configured but can be changed.  See [[Editing the list of themes]].

When you are ready, click on the `Create` button at the foot of the page.  You'll get the "Working" message then the dataset page should appear, with a green success message at the top of the page.  (If something has gone wrong, a red error message will appear at the top).

On the `Edit` tab of the dataset page, you can choose to: 
* `Edit metadata` which takes you back to the same form that appears when you first create the dataset, 
* `Add RDF data to dataset` which allows you to load an RDF file that has been created outside the system, or
* `Delete dataset` to get rid of this dataset entirely.  (The deletion of the data from the live system only happens when the draft is published).

If the dataset already has some contents in it, you get an additional option:
* `Clear dataset contents` - this empties out all the data in the dataset, but leaves the empty dataset and its metadata intact.

However, the most common approach to adding data to a dataset is using the Pipelines tab.  At present there is only a single pipeline configured for linked.nisra.gov.uk, which is the table2qb pipeline to create a _statistical data cube_ dataset.  This is described further in [[Data cube pipeline]].

Note that the dataset page in the admin system looks the same as it will appear to external users after publishing it (except that external users don't see the Edit or Pipeline tabs).  