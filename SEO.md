# Introduction
The main objective of the SEO work is to provide crawlers information about the content of map.geo.admin.ch in order to let the user finds map.geo.admin.ch with a search engine.

# Principles
1. Create sitemaps containing permalinks
1. Create a service adding static metadata information for the crawlers 
1. Redirect crawlers to this service

# Strategy
## Permalink creation
Permalink can be generated based on the following categories:

1. Administrative units (cities, districts, cantons and npa)
1. Layers
1. Features (Addresses, national maps division etc...)
1. Combinatory of categories (cities + hiking layer, cities + national map division etc...)

## Metadata information
Metadata information are placed in the meta information of the static metadata service. In order to avoid cloaking, the main map.geo.admin.ch is used.

# Technical details
[How the crawler will get his snapshot](https://github.com/geoadmin/mf-geoadmin3/wiki/Flow-of-crawling-request)

# Documentation

GOOGLE SEO GUIDE
https://static.googleusercontent.com/media/www.google.com/de//webmasters/docs/search-engine-optimization-starter-guide.pdf

SITEMAP GUIDE
https://support.google.com/webmasters/answer/156184

URL GUIDE
https://support.google.com/webmasters/answer/76329

USE RICH SNIPPETS
https://support.google.com/webmasters/answer/99170?hl=en

AJAX CRAWLING
https://developers.google.com/webmasters/ajax-crawling/?hl=fr

BUT AVOID CLOAKING!
https://support.google.com/webmasters/answer/66355
https://support.google.com/webmasters/answer/79812?hl=en

HOW TO USE METATAGS
http://searchenginewatch.com/article/2067564/How-To-Use-HTML-Meta-Tags
Title and Description: https://support.google.com/webmasters/answer/35624?rd=1

DO WE NEED THE MODIFIED/IF HTTP HEADER TAG?: http://www.feedthebot.com/ifmodified.html
SERVE STATIC
http://backbonetutorials.com/seo-for-single-page-apps/
http://thedigitalself.com/blog/seo-and-javascript-with-phantomjs-server-side-rendering

TESTLINKS/SPIDERTOOLS
http://www.feedthebot.com/tools/spider/

SOME INFO AJAX CRAWLING
http://blog.pamelafox.org/2013/05/frontend-architectures-server-side-html.html

PHANTOMJS, PYTHON, SELENIUM
http://lfhck.com/question/414042/is-there-a-way-to-use-phantomjs-in-python
http://stackoverflow.com/questions/13287490/is-there-a-way-to-use-phantomjs-in-python
http://stackoverflow.com/questions/13944518/how-to-scrape-links-with-phantomjs