# Define URIs

In Karma we use Python scripts to define the URIs.
This may sound scary to many people as it requires knowing a little bit of Python scripting to do it.
The good part is that for most situations the Python scripts to define the URIs are very simple and you can copy paste them from other models.
The even better part is that more often than not, you have some data that requires cleaning before modeling it or using it to construct URIs.
Python gives you a great deal of flexibility for doing this.

## File of Python Transformations

We recommend storing your Python code in a file, and then using the functions in the file during the modeling process.
You can also type the Python statements directly in Karma.
Having them in a file is good because you can share the functions between different models, and later, if you change your mind about how you want to clean your data or specify your URIs, you can edit the Python file without having to open the models in Karma again.

You can have as many Python files as you want.
Put them in the `python` directory inside your Karma home directory.

Here is the Python file I used for the tutorial.

![](images/uris/01.png)

## Invoke `PyTransform` on `BL Record ID`

The URIs for our records will use the `BL Record ID` to distinguish each record.
We are going to add a new column with the URIs for the `Aggregation` class.

The idea is similar to how you use formulas in a spreadsheet: the values for the new column are a function of the values of other columns.
The difference between Karma and a spreadsheet is that the formula language is Python rather than the special formula language in a spreadsheet, and, very importantly, every row gets transformed using the same formula (this makes it simpler).

![](images/uris/02.png)

## Specify Python Script To Create `aggregation_uri`

In our Python file we defined a `blAggregationUri` function to compute the URI for aggregations. 
It uses the record id as an argument, and in this simple example I defined it to just return the record id.
This means that the URI for aggregations will be the base plus the record id. 

In the comment in the Python file you see how you could have used a hash (long string of numbers and letters) to specify the URI.
The DPLA uses this scheme, but I decided not to do this in the tutorial because it makes it difficult to know what is what.

In the scripts we use the `getValue` function to refer to the values of the columns in our worksheet.

After specifying the Python script, click `Preview Results` to see if your script does the right thing.
![](images/uris/03.png)

## New Column Created

Now we have a column with the values we want to use for URIs.
Here it is the same as the `BL Record ID`, but should we decide to use the hash scheme, we only need to change the Python file, and the change will affect all models that create URIs for aggregations.

![](images/uris/04.png)

## Specify Python Script To Create `source_resource_uri`

Follow a similar procedure to define the URI for source record.

![](images/uris/05.png)

## Specify Semantic Type for `source_resource_uri`

After defining the new columns to hold the URIs, we are ready to extend the model to make use of these URIs.

Click on the `source_resource_uri` column and select the `Set Semantic Type` command.
Then, select the `Edit` button in the `uri of Class` option and select the `dpla:SourceResource` class.

![](images/uris/07.png)

Once you click `Save` a new link will appear in your model to record the URI setting.
Note: the screenshot also includes the URI for `Aggregation`, this is a mistake in the screenshot.

![](images/uris/08.png)

## Specify Semantic Type for `aggregation_uri`


![](images/uris/06.png)