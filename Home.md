# How it works:
These notes are really for me because I'm totally not going to remember how this fucking thing works a month from now.  There are **three systems at work** (Gulp, Express and the website itself), and they all handle a critical task.  

### Gulp
Gulp is responsible for rebuilding the completed email template.  It uses the information in _instructions/build.json_ to physically build out the final email template contained in _output/template.html_.  It constructs the file according to the data found in _instructions/build.json_ and the template partials contained in html/*.

### Express Server
Uses APIs to upload images as well as update the build.json.  It also saves/loads various loadouts.

### Website
When the site is running, it will fetch data contained from _instructions/build.json_.  This data can then be changed.  When changes are made, it will automatically POST that data.  This triggers Gulp and the email template is rebuilt.  

### How it works
* On the site, changes to the data model are being watched and will trigger createOutput().
* createOutput() will POST the data model and will rewrite _instructions/build.json_.  
* Gulp is watching for changes in this file, and will rebuild _output/template.html_.
* After that happens, it will trigger fetchPreview().  
* fetchPreview() will trigger the refreshIframe() in the _html/iframe.html_, updating the iFrame with the contents of _rebuild/template.html_



# Backend
There is a NodeJS/Express server that handles serving the site and handling the upload.  It works in tangent with Gulp to watch for changes to rebuild 




