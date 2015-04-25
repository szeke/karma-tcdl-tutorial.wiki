# Model Authors People

## Start Karma and Load `authors-people-sample.csv` 

If you want, load the full `authors-people.csv` from the raw directory

![](images/authors-people/01.png)

![](images/authors-people/02.png)

## Apply R2RML Model from `authors-people-model.ttl`

The `authors-people-model.ttl` is in the `authors-people` directory.
I like to create a directory for each source I model. 
In that directory I put a sample file, I store the various versions of the model I create, and I put other files associated with the model such as the report and image (more on this later).

![](images/authors-people/03.png)

## The Model for Authors

This model is very simple. 
Many of the columns we had already modeled in `titles-list`, so we don't need to model them again.
The key thing is to model the `source_resource_uri` so that we can join the authors with their creations.

I defined a `source_resource_uri` and did a `PyTransfor` to generate the URIs using the exact same template I had used in the `titles-list` model. 
This is why I like to assemble a file of Python transformations to generate the URIs, as this enables me to use the same function to generate the URIs.
An added bonus is that if later I change my mind about the URI templates, I can go to the Python file and change the appropriate Python functions.
All the models that use these functions will pick up the change. 
The only think I need to do is to re-aplly the models.

![](images/authors-people/04.png)

## Clean Data Using `PyTransform`

In this dataset, sometimes the authors have a trailing `.`.
I can clean this type of problems using simple Python scripts.

In this example I use a very simple script that strips leading and trailing spaces and then replaces `.` by nothing

```
def blCleanAgent(name):
	return name.strip().replace('.','')
```

![](images/authors-people/05.png)

## JSON-LD for Authors

![](images/authors-people/06.png)

![](images/authors-people/07.png)

Note the simplicity of the JSON. 
It has the URI for the source resource, and then all the info we have about authors.
Notice that we nicely removed all trailing dots.

![](images/authors-people/08.png)

## Publish RDF

![](images/authors-people/09.png)

![](images/authors-people/10.png)

The RDF triples are also simple.

![](images/authors-people/11.png)

Look at the RDF in OpenRDF.
You can see that the information about the titles and the authors got merged as we wanted.

![](images/authors-people/12.png)

