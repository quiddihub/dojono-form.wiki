If the user wishes to import just the form whilst the main page contains the progress bar, they can use this option. For the import to work we will need to declare a <link rel="import">, similar to the one below:

 <link rel="import" href="formimport.html">

here we can see that the html file that contains the form is now linked to the main page. The form is set into it's own form which has a ID which will allow us to call it later when we implement using JavaScript. An example of how the form looks like on it's own can be seen below:

`<form id="flexyForm" novalidate>
  <div class="validation-container">
    <input type="hidden" name="_key" value="">
    <input type="hidden" name="_ga_cookie" value="">
    <input type="hidden" name="_ga_code" value="UA-103972296-2">
    <input type="hidden" name="_redirect" value="loan-processing.html">
    <input type="hidden" name="_decline_path" value="http://qc1.link/decline-flexy">
    <input type="hidden" name="_failure_redirect" value="http://qc1.link/decline-flexy">
    <input type="hidden" name="_affiliate_id" value="Quiddi_091">
    <input type="hidden" name="_affiliate_sub_id" value="">
    <input type="hidden" name="_site_domain" value="flexyfinance.co.uk">
    <input type="hidden" name="_accept_location" value="application-success.html">
    <input type="hidden" name="_reject_location" value="application-rejected.html">
    <input type="text" name="first_name">
    <input type="text" name="last_name">
    <input type="text" name="address_street">
    <input type="text" name="address_postcode">
    <input type="email" name="email">
    <input type="tel" name="phone">
    <input type="tel" name="mobile">
    <input type="text" name="validation_01" value="">
    <input type="text" name="validation_02" value="">
     </form>`
 
 