# Apply R2RML Model

## Start Karma and Load Full `titles-list` File
Make sure to select the `titles-list.csv` file from the `raw` folder, which includes the full dataset. 
![](images/apply-model/01.png)

## Select `Apply R2RML Model From File`
`Apply R2RML Model` applies a previously saved model to a worksheet.
Even though only a small number of records are visible in the worksheet, the model will be applied to all the records in the worksheet.

![](images/apply-model/02.png)

![](images/apply-model/03.png)

## Model Applied to Full File
![](images/apply-model/04.png)

## Select `Publish RDF`
You can generate RDF for the complete worksheet using the `Publish RDF` command.

![](images/apply-model/05.png)

![](images/apply-model/06.png)

## Look At Triples in OpenRDF
Select the `OpenRDF` button at the top right of the Karma screen to call up the OpenRDF window.
Once there, select the `karma_data` repository, and the the context you used for your data (e.g., `http://ex.com/bl`).
You can see all the triples generated from the titles-list worksheet.

![](images/apply-model/07.png)


