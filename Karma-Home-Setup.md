# Setting Up Your Karma Home

Suppose you download the zip for the tutorial and unpack it in `c:\tcdl`. 

On my Mac I download the zip file to `/Users/szekely/github/karma-tcdl-tutorial`. Here is what the setup looks like:
```
szeke:karma-tcdl-tutorial szekely> pwd
/Users/szekely/github/karma-tcdl-tutorial
szeke:karma-tcdl-tutorial szekely> ls
LICENSE		README.md	datasets	karma		resources
szeke:karma-tcdl-tutorial szekely> 
```

Copy the contents of the `karma` sub-folder to your `<User home>/karma` directory. `<User home>/karma` is the folder that you see as the "Karma Home" in the footer of your Karma page `http://localhost:8080`.

```
> cd /Users/szekely/karma
> cp -rf /Users/szekely/github/karma-tcdl-tutorial/karma/* ./
```

Now, refresh your page `http://localhost:8080`. This will load all the ontologies and settings for the tutorial.
