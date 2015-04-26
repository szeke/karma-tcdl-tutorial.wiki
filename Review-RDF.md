# Review RDF

Karma generates RDF in ntriples format.
Use the `Publish RDF` to generate the RDF.

## Select `Publish RDF`

![](images/review-rdf/01.png)

## Specify Graph or Context for Triple Store

Karma generates RDF in a file and also loads it in a triple store.
By default, Karma loads the RDF in the triple store that comes built-in in Karma.

When loading the RDF in a triple store, you need to specify a context for it.
The context is a URI that is used to keep different sets of RDF triples organized.
Create a new context for the RDF for this tutorial.

![](images/review-rdf/02.png)

Once Karma generates the RDF, it gives you a link to it in the header of the worksheet.
Click on it to view the RDF.

![](images/review-rdf/03.png)

## Raw RDF

Note that the RDF you get uses blank nodes for every subject.
This is not what you want most of the time, and it happens because we have not specified URIs for our classes.
We will specify the URIs next.

![](images/review-rdf/04.png)