# Model `Topics General`

## Load `topics-general-sample.csv` and Apply `topics-general-model-01.ttl`

Load the `topics-general-sample.csv` and then apply the `01` model so you get a screen like the following.

Using the techniques in the previous steps of the tutorial, you can construct a SKOS model like the following.

I used `PyTransform` to split the `Topic-General` column into two columns based on the ` / ` as it says in the readme file that these are topic and sub-topic.
I modeled each one as a SKOS concept and made the sub-topic narrower than the topic.

I also used a `PyTransform` to create the URIs for the SKOS concepts, removing punctuation, etc. The objective is to make it so that all books that have the same tipics point to the same SKOS object.

I defined a SKOS `ConceptScheme`, but I didn't define a URI for it.
The URI of the `ConceptScheme` is the same for all rows. 
There are two ways to do this, and here I will do it by adding a new column that has the same value in every row.

The other way of doing it would have been to use `Add Outgoing Literal` in the concepts and simply record the URI of the concept scheme, but not define the concept scheme in this model.

![](images/topics-general/01.png)

## Add `scheme_uri` Column

![](images/topics-general/01.png)

## Set Semantic Type for `scheme_uri`

![](images/topics-general/02.png)

![](images/topics-general/03.png)

## Completed Model for Topics General

![](images/topics-general/04.png)

## Combined RDF

Now we have the properties of the source resource, the authors and the topic subjects.

![](images/topics-general/05.png)

