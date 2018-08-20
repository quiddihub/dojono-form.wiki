If you wish to implement the form from a separate page as well as not having the progress bar you can use this option. Again you will need to link the file that contains the form into the head of the file. An example of this can be seen below.

` <link rel="import" href="formhtml5.html"> `

This will the form to be imported into the main page. Again you need to implement some JavaScript to allow the form to be imported correctly. An example of this can be seen below:

` //selects the import to be implemented
    var link = document.querySelector('link[rel="import"]'); // refine this
    //selects the flexyForm class
    var el = link.import.querySelector('#flexyForm');
    //clones the element into formContainer div
    document.querySelector('#formContainer').appendChild(el);

`


this will again select the page that contains the import we want, as well as choose what element we want to implement. As well as where the import will be stored. 

As the progress bar is removed, user will need to be aware that the header needs to be remove as well so that a small visual bug of an empty header that appear when users start entering details.


 