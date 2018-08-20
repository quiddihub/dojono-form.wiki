If the user wishes to embed the form and progress bar in a simple manner they can use the Iframe which contains the form and progress bar file, this calls the form and progress bar and embeds into an Iframe.

For this to work the Iframe must be linked to the form, similar to the example seen below:

`<iframe src="form_that_contains_progress_bar.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >`


Users should be aware that Iframe's will not work in all browsers. If this is the case a warning message should appear that alerts the user, something similar to the one below. 

`<p>Your browser does not support iframes.</p> `

 