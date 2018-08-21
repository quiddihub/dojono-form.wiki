# Getting Started
This guide documents the process of implementing the Quiddi Affiliate Form. The implementation takes a number of forms. Your choice of implementation depends on prevailing conditions and preferences. We broadly offer two main categories of implementation; iframe and embedded.

## Version:
All forms are currently on version 0.1 and can be subjected to potential changes and bug remvoals

## Concepts
Before proceeding with this guide there are a number of concepts the designer and developer need to be aware of.

### Progress bar
The Quiddi form make use of a progress bar that allows the Applicant to see how far they have progressed through the application process. It is specially crafted to show progress in an inverse exponential scale, highlighting the User's investment in the process, reducing the likelihood of an Applicant abandoning the process once they have started.


## iframe
It is possible to embed the form in an IFrame on your website. There are two options, import the form with or without a progress bar. 

### IFrame notes:
The IFrame options will need to have two files, one in which contains both the form and the progress bar. While one will only contain the form with the progress bar removed.

### IFrames

[Iframe form with progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-with-progress-bar) - this option will call the form and progress bar and place it into the iframe.

[IFrame without progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-without-progress-bar) - this option will call the form on its own and place it into the iframe. The progress bar is removed from the file as well.

## Embedded
It is possible to import certain form elements onto your website. There are three options, A version which will import the form on its own from a separate file, A version which will import both the form and progress bar from a separate file. As well as a option which imports the form and removes the progress bar from the header  

### Embedded notes:
Please be aware that all the embedded forms will need to have JavaScript implemented to allow the form and the progress bar to be called on to the main page. This implementation we need to happen near the end of the page

 
### Embedded

[embedded form](https://github.com/quiddihub/dojono-form/wiki/embedded-form) - this option will call the form from a separate file and import it into a chosen document element. This option will also embed the progress bar from a into the header. 

[embedded form as well as progress bar](https://github.com/quiddihub/dojono-form/wiki/imported-form-and-progress-bar) - this option will call the form from a separate file and import it into a chosen document element, it will also call the progress bar and will place it into the it into the header. 


????

[imported form with progress bar removed](https://github.com/quiddihub/dojono-form/wiki/imported-form-with-progress-bar-removed)- this option will call the form from a separate file and then import it into a chosen document element, the header and progress bar has been removed from the main page.
