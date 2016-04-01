# Build Model for `titles-list`

We are going to build the model for this source step by step.

## Set Semantic Type for `Title Name`
To specify a semantic type of a column, mouse over the red dot on top of the column heading. A Suggest button appears. Click on the Suggest button. It shows all recommendations available for the column. 

![](images/titles-list/01.png)

When Karma has been trained on similar sources, it proposes semantic types for the column based on the values in the column. Often, the appropriate option is in the list of choices. You can drag the nodes by the red dot to spread them out of the options look too close to understand. 

![](images/titles-list/02.png)

For `Title Name`, click on `title` of `SourceResource1`. Karma adds the corresponding semantic type to the model.

![](images/titles-list/03.png)

## Set Semantic Type for `Place of Publication`

![](images/titles-list/04.png)

Select `prefLabel` of `Place1`

![](images/titles-list/05.png)

## Add Link to `Place1`

Now, we would like to connect `Place1` as being the `spatial` of `SourceResource1`. Mouse over `Place1` and click on the `Suggest` button that appears. 

![](images/titles-list/06.png)

If it has learned any relationships between existing classes, it will show them. In this case, it just shows a link `spatial` between `SourceResource1` and `Place1` and an empty incoming and outgoing link for `Place1`. Click on the checkbox for `spatial`.

![](images/titles-list/07.png)

## Set Semantic Type for `Publisher`
![](images/titles-list/08.png)

Click on checkbox for `publisher` link.

![](images/titles-list/09.png)

## Set Semantic Type for `Date of Publication`
![](images/titles-list/11.png)

Click on `prefLabel` of `TimeSpan1`

![](images/titles-list/12.png)

## Link to `TimeSpan1`

Click on `Suggest` for `TimeSpan1`

![](images/titles-list/13.png)

Select the link `date` from `SourceResource1` 

![](images/titles-list/14.png)

## Set Semantic Type for `Physical Description`

![](images/titles-list/15.png)

Select `format` of `SourceResource1`

![](images/titles-list/16.png)

## Set Semantic Type for `BL Record ID`

![](images/titles-list/17.png)

Choose `identifier` of `SourceResource1`

![](images/titles-list/18.png)

Now the model for the source is almost complete.
Before continuing to flesh it our, let's practice saving your work.

