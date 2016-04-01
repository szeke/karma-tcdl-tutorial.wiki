# Define Aggregation

Before defining the URIs, let's add one more class to the model as required by the DPLA ontology.

## Select `Add Incoming Link`

We need an `Aggregation` class at the top of the model. 
To add this class we can use the `Add Incoming Link` (this is another way for add nodes and link. We earlier showed how to do so using the `Suggest` button). Click on `SourceResource1` and then click on `Add Incoming Link` button from the left menu.

![](images/aggregation/01.png)

## Specify From and Property

When we add an incoming link, we need to specify the origin of the link.
This is where we will specify our `Aggregation` class.
We also specify the property to connect our new class to the model.

![](images/aggregation/02.png)

Now the model has the `Aggregation` class at the top.

![](images/aggregation/03.png)

## Specify Data Provider

In our model we want to specify the data provider of the data we are modeling.
The data provider is the same for every row in our spreadsheet.

To add this type of link, we use `Add Outgoing Literal`, which means that we will specify a value to be used for all records in our source.

![](images/aggregation/04.png)

We specify the value and the property we want to use.

![](images/aggregation/05.png)

Now the model has a link from `Aggregation1` to the value we want.

![](images/aggregation/06.png)

We are going to specify the URIs next.
Note that you can specify URIs at any time during the modeling process.
Here we are doing it at the end, but often I do it at the beginning because URI design is so important and I want to get it right before I start modeling.