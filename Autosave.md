# Autosave

Sometimes, Karma will freeze on you after you do a command. The screen will grey-out like it does for all commands, but then stays grey. 
The only thing you can do is to reload your page.

How about all the work you did since you last did `Publish Model`

Not a problem.
Karma autosaves a file every time you do a command, so it is possible to go back to the model you had before the command that made Karma freeze.

To recover, import your worksheet again.
Then invoke `Apply R2RML Model` `From File` and instead of loading from the directory you were saving you models, go to the `models-autosave` folder in your Karma home directory.

![](images/autosave/01.png)

Select the last model you saved. 
Sorting by time modified is helpful to find the correct `ttl` file.

![](images/autosave/02.png)

Once it loads, you are back in business.

![](images/autosave/02.png)