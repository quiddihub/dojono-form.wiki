# Introduction

This guide describes the technical integration for the multiple types of Quiddi Form. The Form offers users the ability to enter details about a short term loan as well as allow them to enter their personal details . The Guide is intended for use by technical personnel tasked with integrating a Quiddi Form into a client's site. 

# Current Version:

This document is currently on version 0.1 and can be subjected to potential changes. 

# Notes: 



# Products:

They are multiple ways to implement the form onto a site page, they are:
## Embedded 

### Embedded notes:
Please be aware that all the embedded forms will need to have JavaScript implemented to allow the form and the progress bar to be called on to the main page. 

1) [embedded form](https://github.com/quiddihub/dojono-form/wiki/embedded-form) - this option will embed the form into a html file as a html import, this one also contains a progress bar which is stored in the header of the main file.

2) [embedded form no progress bar](https://github.com/quiddihub/dojono-form/wiki/imported-form-without-progress-bar) - this option will embed the form into a html file as a html import, the main difference to this option is the removal of the header which contains the progress bar as well the progress bar itself.

3) [embedded form and  embedded progress bar](https://github.com/quiddihub/dojono-form/wiki/imported-form-and-progress-bar) - this option will not only embeded the form into a html file as a import, but will also allow the progress bar to be imported into the header of the page. 

## IFrames:

### IFrame notes:

The IFrame options will need to have two files, one in which contains both the form and the progress bar. While one will only contain the form with the progress bar removed.
 
4) [IFrame form with progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-with-progress-bar) - this option will call the form (as well as the progress bar) from a seperate file and then implement it into a IFrame on the main page.

5) [IFrame form without progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-without-progress-bar) - this option will call a form (which has the progress bar removed) from a separate form and then implement it into a IFrame on the main page . 


