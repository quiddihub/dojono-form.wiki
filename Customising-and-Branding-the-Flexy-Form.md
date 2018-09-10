## Custom CSS
You can override the form styling by adding a custom local css stylesheet to the `head` of the page. The stylesheet to customise the form must be placed below the HTML import link as shown below.

```HTML
<head>
  <meta http-equiv="content-type" content="text/html; charset=utf-8" />
  <meta name="viewport" content="width=device-width,minimum-scale=1,initial-scale=1">
  <link rel="import" href="https://form.dojono.co.uk/embed/pl-form-progress.html">
  <link rel="stylesheet" href="/assets/css/custom.css"> <!-- Link to your local stylesheet -->
</head>
```

You can override the defined styles for individual elements by using the `#form-template` selector to target the element you want to change.

```CSS
body {
  background: white; }

#form-template .brand-title {
  color: #1e7145; }

#form-template .button-next {
  background-color: red; }
  #form-template .button-next:hover {
    background-color: #cc0000; }

#form-template .plus-minus-input {
  background: gray; }

#form-template .plus-minus-input .input-group-button .circle {
  color: white;
  background: black; }
```