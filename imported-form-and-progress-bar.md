This version not only calls the form from a separate html file, it will also call the progress bar from the same file and embeds it into the main file. This file needs to be stored as HTML link href attribute at the head of the page, similar to the one seen below:

` <link rel="import" href="formandprogress.html"> `


Both the form and progress bar are separated into separate form with different id's in the file. The form id is again called 'flexyForm' while the progress bar is set in it's separate form element that is called 'progressbar' (this form element would be where you would implement changes for the progress bar, for example the name of the company who would be using the form), user should be aware that their cannot have the progress bar and the form in one form element as this has caused errors in the site before. An example of multiple form elements id's can be seen below:

`````//selects the flexyForm class var el = link.import.querySelector('#flexyForm'); 
var progressel = link.import.querySelector('#progressBar'); //clones the element into formContainer div document.querySelector('#formContainer').appendChild(el); document.querySelector('#ProgressContainer').appendChild(progressel);`````



![An in-code example that shows both the progress bar and the form](http://jack.dojono.co.uk/flexytechimages/formandprogress.jpg)

fig 1.5: An in-code example that shows both the progress bar and the form

For the form and the progress bar to be implemented properly we will again need to use JavaScript. This needs to be at the bottom of the page. We will need to also need a variable that will select the file that would be imported, something like this:

` 

``

//selects the import to be implemented for the form

``

var link = document.querySelector('link[rel="import"]'); 

``
`



We will also need to create some javascript elements that will call and import the #flexyform element as well as an element that will call the #progressbar. After this we need to set up two queryselects that will chose the

location that the form and progress bar will be placed in. An example of this can be seen below:

`

``

`//selects the flexyForm class var el = link.import.querySelector('#flexyForm'); var progressel =` 

``

`link.import.querySelector('#progressBar'); //clones the element into formContainer div `

`document.querySelector('#formContainer').appendChild(el);`

``

`document.querySelector('#ProgressContainer').appendChild(progressel);`

