# Build Model for `titles-list`

We are going to build the model for this source step by step.

## Set Semantic Type for `Title Name`
To specify the semantic type for a column, click on the column heading and choose the `Set Semantic Type` option.

![](images/titles-list/01.png)

When Karma has been trained on similar sources, it proposes semantic types for the column based on the values in the column. Often, the appropriate option is in the list of choices.

![](images/titles-list/02.png)

Once you dismiss the semantic type dialogue box, Karma adds the corresponding semantic type to the model.

![](images/titles-list/03.png)

## Set Semantic Type for `Place of Publication`

![](images/titles-list/04.png)

In addition to adding the semantic type for `Place of Publication` to the model, Karma connects the new semantic type to existing nodes in the model. 
Karma uses the domain and range declarations in the ontology to propose the links, which are shown as dashed lines.

![](images/titles-list/05.png)

## Change Link to `Place1`

The proposed link is incorrect, so we need to change it.
Click on the link and select an option to modify the link.
In this case the `From` and `To` are correct as the link is connecting the nodes correctly, but the property on the link is incorrect.
Choose `Change Link`.

![](images/titles-list/06.png)

![](images/titles-list/07.png)

Nos the link uses the correct property.

![](images/titles-list/08.png)

## Set Semantic Type for `Publisher`
![](images/titles-list/09.png)

![](images/titles-list/10.png)

## Set Semantic Type for `Date of Publication`
![](images/titles-list/11.png)

![](images/titles-list/12.png)

## Change Link to `TimeSpan1`
![](images/titles-list/13.png)

![](images/titles-list/14.png)

## Set Semantic Type for `Physical Description`
![](images/titles-list/15.png)

## Set Semantic Type for `BL Record ID`
![](images/titles-list/16.png)

![](images/titles-list/17.png)