If the user wishes to import both the form and progress bar from a separate file they can do this by using the imported form and progress bar option. To do this the user would need to link the import page in the head of the file. Similar to the example below.

`<link rel="import" href="formandprogress.html">`

this will allow the main page to allow html imports to work. After this we need to implement some JavaScript to place the correct html imports. An example of this can be seen below.

`
    <script>
    //selects the import to be implemented for the form
    var link = document.querySelector('link[rel="import"]'); 
    //selects the flexyForm class
    var el = link.import.querySelector('#flexyForm');
    var progressel = link.import.querySelector('#progressBar');
    //clones the element into formContainer div
    document.querySelector('#formContainer').appendChild(el);
    document.querySelector('#ProgressContainer').appendChild(progressel);
    </script>
`

As we can see the JavaScript will select the imports that are implemented on the form, as well as choose the classes that will need to be imported as well as the <div>'s that the classes will appear in.