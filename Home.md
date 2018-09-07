# Getting Started
This guide documents the process of implementing the Quiddi Affiliate Form. The implementation utilises a [HTML import](https://developer.mozilla.org/en-US/docs/Web/Web_Components/HTML_Imports) and [Web Components](https://www.webcomponents.org/) to embed the form in your web page.

## Version:
All forms are currently on version 0.1 and can be subjected to potential changes and bug removals

## Concepts
Before proceeding with this guide there are a number of concepts the designer and developer need to be aware of.

### Design
The Flexy Form is a lightweight mobile-first web component that is designed to be a fullscreen, standalone, distraction free web application. To provide a distraction free user experience it is recommended that the form is the only element included on the page.

### HTML Imports
HTML imports is a technology that allows you to include HTML documents within other HTML documents. This has a number of benefits, including the ability to create a bundle of HTML, CSS, and JavaScript code that can be shared with other applications on the web. The Flexy Form HTML import is bundled with all the necessary assets to get it working and only requires one additional Javascript file to initialise and embed the form on the page.

Whilst it’s possible to achieve this using AJAX or Iframes, HTML imports provide a much cleaner way to load self-contained components into your web pages. 
