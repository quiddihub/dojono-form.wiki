embedded form:

This form will call the form from a separate html file and import it into the main page, the main page will have a progress bar is stored in the header. An example of this form can be seen below:

![An example of an embedded form](http://jack.dojono.co.uk/flexytechimages/embeddedform.jpg)

Fig 1.1: An example of the embedded form

For the form to work we need to link an external file that contains the form to the main page as a html import, an example of this can be seen in the example below:

```

<link rel="import" href="formhtml5.html">

``` 

This link will import the file and allow for the form to be included in the main form as a html import.

If the user wishes to do any changes to the form they will need to go into the file that stores the html form. When this page is loaded up on it own a simple html form is shown. This file contains the main form which is embedded into the form id called 'flexyForm'. An example of how the form would look like when its open on it own's can be seen below: 

![form on its own](http://jack.dojono.co.uk/flexytechimages/filehtml5.jpg)
Fig 1.2: the formhtml5 file when it is loaded on its own. As you can see it is a simple html file with no css styling

JavaScript will also need to be implemented to clone the form into the correct destination. This JavaScript will select the external file that will be imported, the class that needs to be imported as well as the where the form will be placed into the document, an example of this can be seen below:
```

<script>
//selects the import to be implemented
var link = document.querySelector('link[rel="import"]');
//selects the flexyForm class
var el = link.import.querySelector('#flexyForm');
//clones the element into formContainer div
document.querySelector('#formContainer').appendChild(el);
</script>

``` 
![JavaScript that will call the form import](http://jack.dojono.co.uk/flexytechimages/formembeddedjavascript.jpg)
Fig 1.3: An example of the JavaScript that will implement the separate html form on to the main page