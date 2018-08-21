This version of the form sets up an Iframe that will call the form as well as the progress bar from a separate html file and then place it into the main page. For this to be achieved a separate file must be created which stores the form and progress bar itself. This form will then be called into Iframe. An example of an IFrame can be seen below:

```
<iframe src="form_with_progressbar.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >

```

If the Iframe is not supported by the user's browser , you might want to write an alert message that would alert the user that the Iframe can not be loaded due to this, the affiliate can implementing the following warning just below the Iframe

```

<!--message that will alert the user that the iframe cannot load-->

<p>Your browser does not support iframes.</p>


```
 