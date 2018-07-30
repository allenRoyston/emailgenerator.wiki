# Quickstart
This is all you need to do to get started immediately.  If this doesn't work something is broken.
```javascript
git clone https://github.com/allenRoyston/emailgenerator
cd emailgenerator
npm install
npm run build
gulp
```

# How it works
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



# Dev Mode vs App Mode
```javascript
// development mode
npm run dev

// app mode
npm run build
gulp
```
While the site is in **Dev Mode** the server is not running (it will be using Webpack).  **Use this to the develop the site only.**  It will not use save/load actual data but will instead utilize unchangeable dummy data.  **Dev Mode** will also display a huge orange banner at the top of the page to eliminate any confusion.  

**App Mode** is the site running using live data.  Changes made in **Dev Mode** must be compiled first. Gulp will start the server (and begin watching for changes in instructions/build.json).


# NPM Commands
```javascript
// start dev mode (see above)
npm run dev

// force a webpack build of the most up to date code (generally ran if you've made changes in dev mode)
npm run build

// start the server (primarilly used to test APIs)
npm run server
```

# GULP Commands
Generally speaking you shouldn't have to run these at all, sans the main _gulp _command.  However, in a few instances it might be worth running for diagnostic reasons.
```javascript
// starts server, watches for changes in instructions/build.json
gulp 

// will rebuild the email template (outputs to output/template.html)
gulp build

// removes output/template.html 
gulp clean
```