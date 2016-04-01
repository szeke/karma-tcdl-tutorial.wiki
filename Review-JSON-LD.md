# Review JSON-LD

JSON-LD is a file format for storing RDF that is much easier to read than XML-RDF or even Turtle.
JSON-LD is becoming very popular, and Karma offers a super-nice way of formatting your RDF as JSON-LD records.

## Select `Export JSON`
Click on `SourceResource1`. From the dialog, click on the `Export JSON` option from the menu Items on the left

![](images/review-jsonld/01.png)

## Specify Context

The context is used to make the JSON-LD look nice.
You can specify your own context file to tell Karma how to map the RDF classes and properties to JSON attributes.

Karma has a default for building a context file from the model itself, and it usually produces good results.
If you have specific requirements for your JSON, you can start with the default and edit it.

In our projects we use a custom context file, and we put it in GitHub so it is version controlled and available for batch processing.

![](images/review-jsonld/02.png)

## Karma Creates Link to JSON-LD 

After Karma generates the JSON-LD it provides a link to it in the header of the worksheet

![](images/review-jsonld/03.png)

## JSON-LD File
![](images/review-jsonld/04.png)