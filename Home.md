# How it works:
These notes are really for me because I'm totally not going to remember how this fucking thing works a month from now.  Essentially it works as follows:

* When the site is running, a Gulp file begins watching for changes in _instructions/build.json_.  
* This file gets changed when the user makes changes to partial properties on the site.  
* (In _src/components/elements/EmailGenerator/emailGenerator.ts_, there is a watch that will send a POST with updated values).  
* When the _build.json_ is changed, it triggers a rebuild of the _output/template.html_
* 


# Backend
There is a NodeJS/Express server that handles serving the site and handling the upload.  It works in tangent with Gulp to watch for changes to rebuild 




