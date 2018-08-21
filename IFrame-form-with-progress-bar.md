This version of the form sets up an Iframe that will call the form as well as the progress bar from a separate html file and then place it into the main page. For this to be achieved a separate file must be created which stores the form and progress bar itself. This form will be called through an Iframe tag. An example can be seen below:

```
<iframe src="form_with_progressbar.html" align="center" frameborder="0" scrolling="no" onload="Resize(this)" >

```

As Iframe's are not supported by certain browser (specifically the oracle browser) , you might want to write a message that would alert the user that the Iframe can not be loaded due to their browser, this can be done by implementing the following line just below the Iframe

```

<!--message that will alert the user that the iframe cannot load-->

<p>Your browser does not support iframes.</p>


```
 