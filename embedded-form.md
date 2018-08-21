embedded form:

![An example of an embedded form](http://jack.dojono.co.uk/flexytechimages/embeddedform.jpg)

Fig 1.1: An example of the embedded form

This version call's the form from a separate html file and embeds it into the main page as well having as a progress bar which is store in the header of the main file. For this version to work we need to link the external file that contains the form to the main page as a html import, this can be done through the HTML link href attribute that is found in the head attribute as seen in the example below:

```

<link rel="import" href="formhtml5.html">

``` 

This link will import the file and allow for the form to be included in the main form as a html import.

If the user wishes to do any changes to the form they will need to go into the file that stores the html form. When this page is loaded up on it own a simple html form is shown. This file contains the main form which is embedded into the form id called 'flexyForm', if the user needs to do any changes to the form they will need to rework this file. An example of this could be decreasing and increasing how much money that the user can choose as well as increasing or decreasing the amount of months that the loan would need to be paid into.

![form on its own](http://jack.dojono.co.uk/flexytechimages/filehtml5.jpg)
Fig 1.2: the formhtml5 file when it is loaded on its own. As you can see it is a simple html file with no css styling

For the embedded form to work properly JavaScript will need to be implemented near the end of the file. This JavaScript will select the external file that will be imported, the class that needs to be imported as well as the

that the element will be cloned into and where the user will see the form. Some examples of this can be seen below:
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