# Introduction

This guide describes the technical integration for the multiple types of Quiddi Form. The Form offers users the ability to enter details about a short term loan as well as allow them to enter their personal details . The Guide is intended for use by technical personnel tasked with integrating a Quiddi Form into a client's site. 

# Current Version:

This document is currently on version 0.1 and can be subjected to potential changes. 

# Products:

They are multiple ways to implement the form onto a site page, they are:

1) [embedded form](https://github.com/quiddihub/dojono-form/wiki/embedded-form) - which calls the form from a separate html file and embeds it into the main page as a html import

2) [embedded form no progress bar](https://github.com/quiddihub/dojono-form/wiki/imported-form-without-progress-bar) - which call the form from a separate html file and embeds it into the main page as a html import, the main page does not contain a progress bar or header.  

3) [embedded form and  embedded progress bar](https://github.com/quiddihub/dojono-form/wiki/imported-form-and-progress-bar) - which calls both the embedded form and progress bar from a separate file and embeds it into the main page 

4) [IFrame form with progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-with-progress-bar) - which calls a form contain a progress bar from a separate html file and then loads it into the Iframe form (this option will not work on all browsers).

5) [IFrame form without progress bar](https://github.com/quiddihub/dojono-form/wiki/IFrame-form-without-progress-bar) - which calls a form without a progress bar from a separate html file and then loads it into the Iframe form (this option will not work on all browsers).

Please be aware that most of these forms will need to have JavaScript implemented to allow the form and the progress bar to be implemented on the main page.

