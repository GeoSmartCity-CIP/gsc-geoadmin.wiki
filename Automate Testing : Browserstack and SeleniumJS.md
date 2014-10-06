# Browserstack and SeleniumJS

## Basics

A simple test can be run using 

`node tests.js -t http://map.geo.admin.ch`

in the folder `test/selenium/`

Be sure to load the BROWSERSTACK_USER and BROWSERSTACK_PASSWORD environment variables locally.

## WebdriverJS functions 
### Maximize the browser resolution (only on desktop browsers) 
`driver.manage().window().maximize();`  
### Resize the browser resolution (only on desktop browsers)  
`driver.manage().window().resize(x,y);`
### Load a page / Refresh  
`driver.get(target + '/?lang=de');`
### Click on an element found in the page using xpath  
`driver.findElement(webdriver.By.xpath("//*[@id='pulldown']")).click();` 
### Push keys in a field found in the page using xpath  
`driver.findElement(webdriver.By.xpath("//*[@type='search']")).sendKeys('Bern');`  
### Compare two URLS (require assert module)
`driver.getCurrentUrl().then(function(url) {`  
 `assert.ok(url.indexOf(QUERYSTRING_OF_BERN) > -1);`  
`});`   

See : https://code.google.com/p/selenium/wiki/WebDriverJs for more functions
or http://selenium-suresh.blogspot.ch/2012/09/selenium-web-driver-command-list.html

## Available Webdrivers 

See : https://www.browserstack.com/automate/capabilities

## Workflow 
### tests.js actual state
* Webdrivers are generated (Capabilities)

* Tests are loaded

* Browserstack sessions are created (one for each webdriver)

* Tests are performed

* Errors are reported

### basic_test.js




