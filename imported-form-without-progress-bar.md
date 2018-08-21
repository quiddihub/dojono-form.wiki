This version is exactly like the other import form, however the main change is the removal of a progress bar that was placed into the main page header as well as the header itself. For the form to be imported onto the main page you need to declare a that is similar to the one seen below:

```
 <link rel="import" href="formhtml5.html"> 

```

This will the form to be imported into the main page. Again you need to implement some JavaScript to allow the form to be imported correctly. An example of this can be seen below:

``` 
    //selects the import to be implemented
    var link = document.querySelector('link[rel="import"]'); // refine this
    //selects the flexyForm class
    var el = link.import.querySelector('#flexyForm');
    //clones the element into formContainer div
    document.querySelector('#formContainer').appendChild(el);

```


this will again select the page that contains the import we want, as well as choose what element we want to implement. As well as where the import will be stored. 

As the progress bar is removed, user will need to be aware that the header needs to be remove as well so that a small visual bug of an empty header that appear when users start entering details. An example of a removed header can be seen below.

![embedded form without header](http://jack.dojono.co.uk/flexytechimages/embeddednoheader.jpg)

An example of the code with the removal of the header

 