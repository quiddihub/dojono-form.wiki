If the users wishes to call the form using a IFrame without a progress bar, they can use the Iframe form without the  progress bar. To call the form they will need to implement it into a IFrame. To do this follow the example below.

`<iframe src="form_without_progress_bar.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >`

Again as some browsers do not support iframes a warning message should be created that alerts the users about this. An example of this can be seen below:
    
`<p>Your browser does not support iframes.</p>`
