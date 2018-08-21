This version of the the Iframe will only contain the form. To implement this type of form you would need to have a file which has contains the form with the progress bar removed. Once this is done you must link the file into an Iframe that would hold the form. An example can be seen below.

```
<iframe src="form_without_progress.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >

```

If the user's browser does not support Iframe , a warning message can appear that alerts the user. An example of this can be seen below:

```
<!--message that will alert the user that the iframe cannot load-->


<p>Your browser does not support iframes.</p>

```