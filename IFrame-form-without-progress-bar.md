This version of the the Iframe is exactly the same as the other IFrame. However the main difference is that this form contains no progress bar. To implement this type of form you would need to follow the same steps as the form above, however the main difference would be changing the link that embedded into the Iframe that would hold the form. An example can be seen below.

```
<iframe src="form_without_progress.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >

```

Again as IFrames are not supported by all browsers a warning message should appear, An example of this can be seen below:

```
<!--message that will alert the user that the iframe cannot load-->


<p>Your browser does not support iframes.</p>

```