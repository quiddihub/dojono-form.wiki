# Introduction

This guide describes the technical integration for the multiple types of Quiddi Form. The Form offers users the ability to enter details about a short term loan as well as allow them to enter their personal details . The Guide is intended for use by technical personnel tasked with integrating a Quiddi Form into a client's site. 

# Current Version:

This document is currently on version 0.1 and can be subjected to potential changes. 

# Products:

They are multiple ways to implement the form onto a site page, they are:

1) embedded form - which calls the form from a separate html file and embeds it into the main page as a html import

2) embedded form no progress bar - which call the form from a separate html file and embeds it into the main page as a html import, the main page does not contain a progress bar or header.  

3) embedded form and progress bar - which calls both the embedded form and progress bar from a separate file and embeds it into the main page 

4) embedded progress bar - which calls the progress bar from a separate form and embed it into the whilst having the form placed into the main file. 

5) Iframe form with progress bar - which calls a form contain a progress bar from a separate html file and then loads it into the Iframe form (this option will not work on all browsers).

6) Iframe form without progress bar - which calls a form without a progress bar from a separate html file and then loads it into the Iframe form (this option will not work on all browsers).

Please be aware that most of these forms will need to have JavaScript implemented to allow the form and the progress bar to be implemented on the main page.

embedded form:

![embedded form example](http://jack.dojono.co.uk/flexytechimages/embeddedform.jpg)

>Fig 1.1: An example of the embedded form

This version call's the form from a separate html file and embeds it into the main page as well having as a progress bar which is store in the header of the main file. For this version to work we need to link the external file that contains the form to the main page as a html import, this can be done through the HTML link href attribute that is found in the head attribute as seen in the example below:

`

    <link rel="import" href="formhtml5.html">

`
This link will import the file and allow for the form to be included in the main form as a html import.  

If the user wishes to do any changes to the form they will need to go into the file that stores the html form. When this page is loaded up on it own a simple html form is shown. This file contains the main form which is embedded into the form id called 'flexyForm', if the user needs to do any changes to the form they will need to rework this file. An example of this could be decreasing and increasing how much money that the user can choose as well as increasing or decreasing the amount of months that the loan would need to be paid into.

![form on its own](http://jack.dojono.co.uk/flexytechimages/filehtml5.jpg)

Fig 1.2: the formhtml5 file when it is loaded on its own. As you can see it is a simple html file with no css styling

For the embedded form to work properly JavaScript will need to be implemented near the end of the file. This JavaScript will select the external file that will be imported, the class that needs to be imported as well as the <div> that the element will be cloned into and where the user will see the form. Some examples of this can be seen below:

`

    <script>
    //selects the import to be implemented
    var link = document.querySelector('link[rel="import"]');
    //selects the flexyForm class
    var el = link.import.querySelector('#flexyForm');
    //clones the element into formContainer div
    document.querySelector('#formContainer').appendChild(el);
    </script>
`
![JavaScript embedded](http://jack.dojono.co.uk/flexytechimages/formembeddedjavascript.jpg)

Fig 1.3: An example of the JavaScript that will implement the separate html form on to the main page

# embedded form no progress bar: 


This version is exactly like the version above, it will call the form from a separate html file, however the main change is the removal of a progress bar that was placed into the main page header as well as the header itself. For the form to be imported onto the main page you need to declare a <link rel="import"> that is similar to the one seen below:  

`<link rel="import" href="formhtml5.html">`

Not only is the progress bar removed, the header itself is removed as a small visual bug is shown that can cause a small blank header to appear when the user starts using the form. 

Again for the form to be implemented properly and placed into the correct position, JavaScript is used to implement the form to the file and the <div> in which its needs to rest. An example of this can be seen below:

`

    <script>
    
    //selects the import to be implemented

    var link = document.querySelector('link[rel="import"]');
    
    //selects the flexyForm class
   
    var el = link.import.querySelector('#flexyForm');
   
    //clones the element into formContainer div

    document.querySelector('#formContainer').appendChild(el);
     </script>
`
![embedded page with no header](http://jack.dojono.co.uk/flexytechimages/embeddednoheader.jpg)

fig 1.4.: In this code we see that the header is removed to remove the small visual bug.

# embedded form and progress bar:

This version not only calls the form from a separate html file, it will also call the progress bar from the same file and embeds it into the main file. This file needs to be stored as HTML link href attribute at the head of the page, similar to the one seen below:

`    <link rel="import" href="formandprogress.html">
`

Both the form and progress bar are separated into separate form with different  id's in the file. The form id is again called 'flexyForm' while the progress bar is set in it's separate form element that is called 'progressbar' (this form element would be where you would implement changes for the progress bar, for example the name of the company who would be using the form), user should be aware that their cannot have the progress bar and the form in one form element as this has caused errors in the site before. An example of multiple form elements id's can be seen below:

`
<!--Form id that holds the progress bar-->     
    <form id="progressBar" novalidate>
     </form>
     <!--Form id that holds the form--> 
     <form id="flexyForm" novalidate>
     </form>
`

![form and progress bar in separate form id's](http://jack.dojono.co.uk/flexytechimages/formandprogress.jpg)

fig 1.5: An in-code example that shows both the progress bar and the form 

For the form and the progress bar to be implemented properly we will again need to use JavaScript. This needs to be at the bottom of the page. We will need to  also need a variable that will select the file that would be imported, something like this:

`

    //selects the import to be implemented for the form
      var link = document.querySelector('link[rel="import"]'); 
`

We will also need to create some javascript elements that will call and import the #flexyform element as well as an element that will call the #progressbar. After this we need to set up two queryselects that will chose the <div> location that the form and progress bar will be placed in. An example of this can be seen below:

` 
//selects the flexyForm class
    var el = link.import.querySelector('#flexyForm');
    var progressel = link.import.querySelector('#progressBar');
    //clones the element into formContainer div
    document.querySelector('#formContainer').appendChild(el);
    document.querySelector('#ProgressContainer').appendChild(progressel); 
`


# embedded progress bar:

this version will have the main form on the main page, but will now call the progress bar from a separate html file. This is again done through calling an HTML link rel Attribute at the head of the main page. An example of this can be found below. 

`<link rel="import" href="progressbar.html">`

If the file containing the progressbar is open on it own users might see that it contains a single line of text, this is us how the page is set up and should not cause any panic.

![progress bar code on it's own](http://jack.dojono.co.uk/flexytechimages/progressbar.jpg)

fig 1.6: How the progress bar file should look like when it is open on the browser

when the progressbar file page source is open users will see that the progress bar is in a form that is called 'progressbar' (exactly like the embedded form). Here is where the user will need to make changes on the progress bar. 

![progress bar code and form id](http://jack.dojono.co.uk/flexytechimages/progressbarcode.jpg)

fig 1.7: the progress bar in its own form id  

For the progress bar to be called properly, we must again use JavaScript to have the progress bar to be called and be placed in the correct position, an example can be seen below. 

`<script>
     //selects the import to be implemented for the form
    var link = document.querySelector('link[rel="import"]'); // refine this
    //selects the flexyForm class
    var progressel = link.import.querySelector('#progressBar');
    //clones the element into formContainer div
    document.querySelector('#ProgressContainer').appendChild(progressel);
    </script>
`

# Iframe form (with progress bar): 

This version of the form sets up an Iframe that will call the form as well as the progress bar from a separate html file and then place it into the main page. For this to be achieved a separate file must be created which stores the form and progress bar itself. This form will be called through an Iframe tag. An example can be seen below: 

`

    <iframe src="formV2.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >
`

As Iframe's are not supported by certain browser (specifically the oracle browser) , you might want to write a message that would alert the user that the Iframe can not be loaded due to their browser, this can be done by implementing the following line just below the Iframe

`

    <!--message that will alert the user that the iframe cannot load-->
    <p>Your browser does not support iframes.</p>

`

This is one of the most simple option if the site only want to embed the form in a quick and easy way.

# Iframe form (with progress bar): 

This version of the the Iframe is exactly the same as above. However the main difference is that this form contains no progress bar. To implement this type of form you would need to follow the same steps as the form above, however the main difference would be changing the link that embedded into the Iframe that would hold the form. An example can be seen below.

``  <iframe src="form_without_header.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >
``

Again as IFrames are not supported by all browsers a warning message should appear, An example of this can be seen below:

`

    <!--message that will alert the user that the iframe cannot load-->
    <p>Your browser does not support iframes.</p>

`
 
This is one of the most simple option if the site only want to embed the form in a quick and easy way.
