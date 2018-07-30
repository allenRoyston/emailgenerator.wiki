# How it works:
These notes are really for me because I'm totally not going to remember how this fucking thing works a month from now.  Essentially it works as follows:

1. When the site is running, a Gulp file begins watching for changes in _instructions/build.json_.  
1. Changes to this file are made in the following order:
* When the site is running, changes to the data model are being watched and will trigger createOutput().
* createOutput() will POST the data model and will rewrite _instructions/build.json_.  
* Gulp is watching for changes in this file, and will rebuild _output/template.html_.
* After that happens, it will trigger fetchPreview().  
* fetchPreview() will trigger the refreshIframe() in the _html/iframe.html_, updating the iFrame with the contents of _rebuild/template.html_


# Backend
There is a NodeJS/Express server that handles serving the site and handling the upload.  It works in tangent with Gulp to watch for changes to rebuild 




